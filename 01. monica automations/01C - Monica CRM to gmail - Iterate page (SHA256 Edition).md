# 01C - Monica CRM to gmail - Iterate page (SHA256 Edition)

Sincroniza contatos do **Monica CRM** para o **Google Contacts (People API)**.
O Monica é a fonte de verdade: o fluxo só escreve no Google, nunca lê de lá para
escrever no Monica.

- **Workflow n8n:** `lQs7QfUhctiE1Deu`
- **Sub-workflow usado:** `01B - Monica CRM to gmail - Find Contact By other field`
- **Data Table:** `monica_crm_to_google_contact`
- **Base atual:** ~164 contatos, 2 páginas com `limit=100`

---

## Como roda

O workflow processa **uma página por execução** e se re-invoca para a página
seguinte (`Call '01C ...'` com `waitForSubWorkflow: false`). Isso evita
empilhar execução e mantém a profundidade constante.

| entrada | origem |
|---|---|
| `When clicking 'Execute workflow'` | manual, começa na página 1 |
| `Start` (executeWorkflowTrigger) | recursão, recebe `currentPage` |

O fim da cadeia é o Telegram "Terminou". **Se ele não chegar, a sincronização
parou no meio** — vale investigar, porque a paginação inteira depende de a
execução da última página sobreviver.

---

## Contrato da Data Table

Chave: `monica_profile_url`. Uma linha por contato.

| coluna | escrita por | para quê |
|---|---|---|
| `monica_profile_url` | ambos os upserts | chave; derivada do `hash_id` do Monica |
| `monica_email_id` | ambos | e-mail interno `<md5>@internal...`, usado para achar o contato no Google |
| `google_id` | ambos | `resourceName` (`people/c…`); decide se usa `people.get` ou busca |
| `etag` | upsert final | do último payload lido do Google |
| `sha256` | **só o upsert final** | o gate: se bate, não há o que sincronizar |
| `avatar_url` | upsert final | URL do avatar no Monica; decide se baixa a imagem |

> `Upsert row(s)` (logo após criar contato em branco) **não grava `sha256` de
> propósito**. Se a execução morresse entre a criação e o update, um `sha256`
> já gravado faria o contato ser pulado para sempre.
>
> A coluna `avatar_hash` existiu e ficou sem uso — a URL substituiu o MD5 da
> imagem como sinal de mudança. Pode ser removida da tabela.

---

## Fluxo por página

```mermaid
flowchart TD
    P[Pagination] --> G["Get contacts paginated<br/>?limit=100&with=contactfields"]
    G --> E[Extract data1]
    E --> LG[List Google contact groups]
    LG --> TG[Tags sem grupo na página]
    TG --> PC{Precisa criar grupo?}
    PC -->|sim| CG[Create contact group]
    PC -->|não| MG[Mapa de grupos]
    CG --> MG
    MG --> PROC[Process contact<br/>splitInBatches = 1]
    PROC -->|done| NX[Code in JavaScript1 → If5]
    NX -->|tem próxima| REC["Call '01C' (recursivo)"]
```

A resolução de grupos acontece **uma vez por página**, antes do loop: a
listagem do Monica já traz as tags de todos os contatos, então dá para
descobrir de uma vez quais grupos faltam criar no Google.

---

## Fluxo por contato

```mermaid
flowchart TD
    A[Create Profile URL] --> B[Generate Internal UUID<br/>MD5 - NÃO TROCAR]
    B --> C[Generate Unique Email]
    C --> D[Get Local SHA256]
    D --> E{Tem atividades?<br/>statistics.number_of_activities}
    E -->|> 0| F[Retrieve contact activities]
    E -->|= 0| G[Retrieve contact pets]
    F --> G
    G --> H{Avatar mudou?<br/>URL vs avatar_url}
    H -->|sim| I[Retrieve avatar → base64 → MD5]
    H -->|não| J[Merge Data]
    I --> J
    J --> K[Transform to Google Contact<br/>calcula _canonical_string]
    K --> L[Generate SHA256]
    L --> M{Check if SHA256 Changed}
    M -->|igual| N[No Changes → próximo]
    M -->|mudou| O{Já conhece o resourceName?}
    O -->|sim| P["people.get"]
    O -->|não| Q["searchContacts"]
    P --> R{resourceName ainda vale?}
    R -->|200| S[Resolve Google Person]
    R -->|404| Q
    Q --> T{If: achou com o e-mail interno?}
    T -->|sim| S
    T -->|não| U[01B por e-mail → 01B por nome → criar em branco]
    U --> P
    S --> V[Add Google Intel result<br/>merge]
    V --> W[Add Timestamp → PATCH contato]
    W --> X{Has Photo?}
    X -->|baixou imagem| Y[PATCH foto]
    X --> Z[Upsert Updated Contact → próximo]
    Y --> Z
```

### Escada de identidade

1. `google_id` na tabela → **`people.get`** (read comum, sem indexação)
2. sem `google_id`, ou `people.get` devolveu 404 (contato apagado ou mesclado
   no Google, o que troca o `resourceName`) → **`searchContacts`**
3. não achou → `01B` pelos e-mails do contato
4. não achou → `01B` pelo nome completo
5. não achou → cria contato em branco com o e-mail interno

Os passos 3, 4 e 5 já terminam com o `resourceName` em mãos e voltam **direto
ao `people.get`** — não existe espera de indexação no fluxo.

---

## O gate de hash

`Transform to Google Contact` calcula `_canonical_string` sobre uma projeção
**explícita e só de dados do Monica**:

```
names, work, description, contacts, addresses, tags,
birthdate, birthdateYearUnknown, isStarred, avatar(URL)
```

`Generate SHA256` (type **SHA256**) transforma isso no `_sha256`, comparado com
o `sha256` da tabela. Se bater, o contato é pulado antes de qualquer chamada ao
Google.

**Por que a URL do avatar e não o MD5 da imagem:** a URL muda quando a foto
muda (nome de arquivo aleatório no upload; timestamp por arquivo nos avatares
default). Se o hash usasse o MD5 e o download fosse pulado, o campo viria vazio
e o hash mudaria sozinho a cada execução — o gate nunca fecharia.

> ⚠️ **Qualquer mudança no conteúdo do `paraHash` invalida todos os `sha256`
> guardados e a execução seguinte ressincroniza a base inteira.** Se precisar
> mexer, agrupe as mudanças num commit só para pagar um full sync em vez de
> vários.

---

## Mapeamento Monica → Google

| Monica | Google (People API) | semântica |
|---|---|---|
| `first_name` / `middle_name` / `last_name` / `complete_name` | `names[0]` | sobrescreve |
| `nickname` | `nicknames[0].value` | sobrescreve |
| `information.career.job` / `.company` | `organizations[0].title` / `.name` | sobrescreve |
| `information.dates.birthdate` | `birthdays[0].date` | dia/mês, e ano se conhecido |
| `contactFields` tipo email | `emailAddresses[]` | **união** |
| `contactFields` tipo telefone | `phoneNumbers[]` | **união**, com `PHONE_LABEL_MAP` |
| `contactFields` LinkedIn/Website + profile_url | `urls[]` | **união** |
| `addresses` | `addresses[]` | **união**, dedupe por rua+cidade+CEP |
| `tags` | `memberships[]` (grupos) | **união** — remover tag não remove grupo |
| `is_starred` | `contactGroups/starred` | **bidirecional** — desmarcar remove |
| descrição, notas, atividades, como conheci, comida, relacionamentos, pets, tags | `biographies[0].value` | campo narrativo, sobrescreve, nessa ordem — tags por último, já que existem como grupos |
| avatar | `updateContactPhoto` | só quando a URL mudou |

**Rótulos de telefone** (`PHONE_LABEL_MAP` no `Transform`): `Whatsapp` e
`Pessoal` → `home`; `Corporativo` → `work`; resto → `other`. São os valores
predefinidos do Google, que o cliente localiza ("Casa", "Trabalho"). Para o
rótulo literal, basta trocar o valor no mapa por uma string custom.

**Gênero não é sincronizado.** O Monica tem `gender_type`, mas o Google não
armazena mais esse dado — o PATCH era aceito e o campo descartado. Foi removido
do payload e do hash para não gerar sincronização inútil. Se algum dia precisar
do dado visível no Google, o único campo com UI é `userDefined`.

**`contactGroups/myContacts` é sempre garantido no payload.** É o grupo de
sistema; sem ele o contato some da lista principal do Google Contacts.

**A biografia recebe um carimbo de sincronização** (`[CRM - Sincronizado em …]`)
*depois* do hash ser calculado, e na execução seguinte é sobrescrita pela
`description` do Monica antes de hashear. Por isso o hash é estável e não gera
update infinito. **Não inverta essa ordem.**

---

## Tratamento de erro

Nós de API: **5 tentativas com 10s** entre elas.

Erro persistente **pula o contato e continua o loop** — as saídas de erro de
`Get Google Contact`, `Get Google Contact by resourceName`, `If`,
`Resolve Google Person`, `Retrieve contact activities`, `pets` e `avatar` voltam
todas para `Process contact`. Um 429 do Google custa um contato, não a base.

Os `executeWorkflow` (`01B` e a chamada recursiva) **não têm retry** de
propósito: reexecutar duplicaria trabalho, e na recursão duplicaria a paginação.

---

## Volume de chamadas

Base de 164 contatos, por execução completa:

| | original | atual |
|---|---|---|
| Monica — listagem | 17 | 2 |
| Monica — detalhe por contato | 164 | 0 (a listagem já traz tudo) |
| Monica — atividades | 164 | ~70 (só quem tem contagem > 0) |
| Monica — pets | 164 | 164 |
| Monica — avatar (imagens) | 164 | ~0 em regime |
| Google — leitura | 164 `searchContacts` | ~1 `people.get` por contato alterado |
| Google — grupos | — | 1 por página |

---

## Limitações conhecidas

- **Pets não têm sinal de mudança.** `statistics` traz
  `number_of_activities` e `number_of_notes`, mas não `number_of_pets`. Por
  isso o endpoint de pets é chamado para todo contato.
- **Sem sincronização de exclusão.** E-mails, telefones, sites e tags usam
  união: apagar no Monica não apaga no Google. Só `is_starred` é bidirecional.
- **Edição direta no Google é sobrescrita** na próxima vez que o contato mudar
  no Monica. É o comportamento esperado de single source of truth.
- **`updated_at` do contato não reflete entidades relacionadas.** Atividades,
  pets, notas e relacionamentos moram em tabelas próprias no Monica. Por isso o
  fluxo **não** filtra por data — o gate é o hash.
- **Credenciais do Cloudflare Access estão em texto puro** nos nós HTTP do
  Monica. O caminho para resolver é uma credencial **Custom Auth** do n8n com
  os dois headers no JSON.
- **Execuções longas:** `limit=100` com `batchSize=1` processa 100 contatos em
  série numa execução. O workflow não define `executionTimeout`, então usa o
  default da instância.

## Não verificado

- Se visualizar um contato no Monica sobe o `updated_at` (irrelevante hoje,
  volta a importar se alguém tentar filtrar por data).

---

## Ao editar

1. **Nunca troque o algoritmo do `Generate Internal UUID`.** Ele é MD5 e gera o
   e-mail que identifica o contato no Google. Trocar desconecta a base inteira.
2. **`Get Local SHA256` precisa continuar antes das chamadas ao Monica.** A
   decisão de baixar o avatar depende do `avatar_url` guardado.
3. **Mudou o `paraHash`? Vai ter full sync.** Agrupe as mudanças.
4. **Saídas de erro devem voltar para `Process contact`**, nunca terminar em nó
   morto — isso trava o loop e a página inteira para em silêncio.
5. O nó `Send a text message` (desabilitado) fica no caminho principal de
   propósito, como ferramenta de debug. Nós desabilitados repassam os dados.
