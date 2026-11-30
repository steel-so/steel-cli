# Steel CLI

`steel` é o Steel no terminal: entre pelo navegador, chame a API pública v1
em scripts e no CI, e receba os webhooks do Steel na sua máquina. Este
repositório também traz o SDK TypeScript `@steel-so/sdk`.

## Instalação

**Homebrew** (macOS e Linux):

```bash
brew install steel-so/tap/steel
```

**Script** (macOS e Linux; confere o SHA-256 antes de instalar em
`~/.local/bin`):

```bash
curl -fsSL https://raw.githubusercontent.com/steel-so/steel-cli/main/install.sh | sh
# versão e pasta específicas:
curl -fsSL https://raw.githubusercontent.com/steel-so/steel-cli/main/install.sh | STEEL_VERSION=0.1.2 STEEL_INSTALL_DIR=/usr/local/bin sh
```

**npm** (Node.js 22.12 ou mais novo):

```bash
npm install -g @steel-so/cli
```

**Binário avulso:** cada [release](https://github.com/steel-so/steel-cli/releases)
traz `steel-<sistema>-<cpu>` para `linux-x64`, `linux-arm64`, `darwin-x64`,
`darwin-arm64` (`.tar.gz`) e `windows-x64` (`.zip`), sem precisar de Node.js.
No Windows, descompacte o `.zip` e coloque o `steel.exe` numa pasta do `PATH`.

### Conferir o download

Toda release publica `SHA256SUMS` e uma atestação de proveniência assinada
pelo GitHub Actions (Sigstore) para cada arquivo:

```bash
sha256sum --ignore-missing -c SHA256SUMS          # macOS: shasum -a 256 -c
gh attestation verify steel-linux-x64.tar.gz --repo steel-so/steel-cli
```

Os pacotes npm (`@steel-so/cli` e `@steel-so/sdk`) são publicados pelo
GitHub Actions com *trusted publishing* e atestação de proveniência, a partir
da 0.1.1. A 0.1.0 foi publicada à mão e **não** tem essa atestação. Para
conferir numa instalação:

```bash
# numa pasta de teste: o npm audit signatures confere as dependências instaladas
npm install @steel-so/cli@0.1.2 @steel-so/sdk@0.1.2
npm audit signatures    # conta os pacotes com "verified attestations"
```

A página do pacote no npmjs.com também mostra a proveniência (o commit e o
workflow que publicaram a versão).

### Versão instalada

```bash
steel --version        # steel 0.1.2 (<commit>, <data do build>)
steel version          # versão, commit, data do build, plataforma e instalação
steel version --json
```

## Primeiros passos

```bash
steel login            # abre o navegador; confirme o código e escolha o workspace
steel whoami           # usuário, workspace, escopos, módulos e validade do token
steel api GET /me      # qualquer rota da API v1
steel logout           # revoga o token no Steel e apaga a cópia local
```

O `steel login` usa o fluxo de dispositivo: o terminal mostra um código, você
confirma em `/device` no Steel, escolhe workspace, módulos e escopo
(`api:read` ou `api:write`), e o CLI recebe um token pessoal (`stl_pat_...`).

O token fica no **chaveiro do sistema** (Keychain no macOS, Gerenciador de
Credenciais no Windows, Secret Service no Linux). Sem chaveiro disponível, vai
para `~/.config/steel/credentials` com permissão 600. O `steel logout`
revoga o token salvo no Steel e apaga a cópia local; se o Steel não responder,
ele apaga a cópia mesmo assim e avisa — aí revogue em **Configurações ›
Segurança › Tokens de API**. Um token em `STEEL_TOKEN` não é revogado.

## Painel interativo

`steel` sem comando, num terminal, abre um painel em tela cheia com o perfil,
o workspace e o usuário no topo e quatro abas:

| Aba | O que mostra | Ações no detalhe |
| --- | --- | --- |
| **ServiceDesk** | a sua fila (chamados abertos com você), estourados e em risco primeiro | `c` comenta (Tab alterna público/interno), `m` move de fase (só as fases para onde o fluxo deixa ir) |
| **CRM** | oportunidades por etapa do funil, com quantidade e valor de cada etapa; `p` troca o funil | `m` move de etapa |
| **Comunicação** | conversas aguardando atendimento (sem responsável), as mais antigas primeiro, com a fila (equipe) e as que estão com a IA | contato, última mensagem e o comando para responder |
| **Webhooks** | eventos do workspace ao vivo, como no `steel listen` (OWNER/ADMIN) | corpo do evento e assinatura |

| Tecla | Faz |
| --- | --- |
| `←`/`→`, `Tab` ou `1`–`4` | troca de aba |
| `↑`/`↓` ou `j`/`k` | move na lista (`PgUp`/`PgDn`, `Home`/`End`) |
| `Enter` | abre o detalhe |
| `/` | filtra a lista (Enter aplica, Esc limpa) |
| `r` | atualiza a aba (no Webhooks, reconecta) |
| `?` | ajuda com todos os atalhos |
| `Esc` | volta; na lista, sai |
| `q` ou `Ctrl+C` | sai |

Toda alteração pede confirmação (`s/N`) antes de ir para o Steel, como nos
comandos. Cada aba carrega na primeira vez que é aberta: um módulo fora do
token ou um erro (sem rede, `403`) aparece só na aba, com a dica do que
fazer; token vencido ou revogado pede `steel login`. O painel se ajusta ao
tamanho do terminal e respeita `NO_COLOR`/`--no-color` (a linha selecionada
é marcada com `›`). Use `steel --profile <nome>` para abrir outro perfil.

Fora de um terminal (pipe, CI), `steel` sem comando só mostra a ajuda.

## Perfis

Cada perfil tem uma URL e o seu próprio login.

```bash
steel profile list                       # perfis; * marca o atual
steel profile use homologacao            # troca o perfil atual
steel profile add local --url http://localhost:3001 --use
steel whoami --profile homologacao       # um comando em outro perfil
```

Perfis prontos: `homologacao` (`https://homologacao.stratustelecom.com.br`,
o padrão) e `producao` (a URL de produção ainda será definida).

## `steel api`

```bash
steel api GET /servicedesk/tickets -q limit=5 -q status=open
steel api POST /crm/leads -d '{"name":"Ana","emails":["ana@exemplo.com"],"source":"script"}'
steel api POST /crm/leads -d @lead.json
cat lead.json | steel api POST /crm/leads -d @-
```

O caminho é relativo a `/api/v1` (`/me` e `/api/v1/me` são a mesma rota). A
resposta sai em JSON no stdout, inclusive em erro; o código de saída indica o
resultado.

## ServiceDesk, CRM e Comunicação

```bash
steel sd ticket list --assignee me --status aguardando   # só os abertos, sem --status
steel sd ticket view 42                                   # id ou número
steel sd ticket create --type incidente --title "VPN fora do ar"
steel sd ticket comment 42 -m "Já estamos olhando" --internal
steel sd ticket move 42 --phase Resolvido --solution @solucao.md   # nome ou id da fase
steel sd phases --type incidente                          # fases e para onde cada uma vai
steel sd catalog --type requisicao

steel crm lead list --stage qualificado
steel crm lead create --name "Ana Souza" --email ana@exemplo.com
steel crm lead import leads.csv --source Feira             # até 5.000 linhas
steel crm opportunity list --pipeline <id>
steel crm opportunity move <id> --stage Proposta --pipeline Vendas
steel crm pipelines

steel zap waiting                                         # fila: sem responsável, mais antigas primeiro
steel zap waiting --team <id> --connection <id>
steel zap templates                                       # aprovados; --status todos
steel zap send --template boas_vindas --to 5511999990000 --var 1=Ana
steel zap send --text "Olá, Ana!" --conversation <id>   # texto livre (Meta: até 24 h após o cliente)
steel zap send --media https://exemplo.com/proposta.pdf --file-name proposta.pdf --to 5511999990000
steel zap broadcast status <id>
```

- **Listas** vêm em páginas: `--limit` (1 a 100, padrão 25), `--cursor`
  (o próximo é sugerido no fim da tabela) e `--all` (todas as páginas).
  Em JSON, a saída é `{ "items": [...], "nextCursor": "..." | null }`.
- **No terminal**, o que faltar (tipo e título do chamado, etapa, template,
  número, variáveis...) é perguntado, e toda alteração pede confirmação.
  `--yes` pula a confirmação. Fora de um terminal (scripts, CI) nada é
  perguntado: falta de opção obrigatória é erro de uso (código 2).
- `--type`, `--status` e `--stage` aceitam o nome em português
  (`incidente`, `aguardando`, `em-contato`) ou o valor da API (`INCIDENT`).
- Textos longos (`--description`, `-m`, `--solution`) aceitam `@arquivo` ou
  `@-` (stdin).
- `steel sd ticket move` aceita o **nome** da fase (acentos e maiúsculas
  não importam) ou o id, dentro do fluxo do tipo do chamado, e recusa antes
  de enviar uma fase para onde o fluxo não deixa ir. Sem `--phase`, no
  terminal, mostra só as fases permitidas e, se a fase exige solução, pede
  a solução. `steel sd phases` mostra o fluxo: coluna **Vai para** com as
  fases seguintes (`qualquer` = fluxo livre do tipo; `—` = sem saída).
- `steel zap waiting` segue as Equipes do dono do token: a fila geral e as
  filas das equipes dele (o dono e administradores fora de equipes veem
  todas). Responda com `steel zap send --conversation <id> --template <nome>`;
  a coluna **IA** marca as conversas que a IA está atendendo (envio manual
  bloqueado até tirá-la no Steel).
- `steel crm lead import` sai com código 1 quando alguma linha volta com
  erro; a resposta lista cada linha.
- `steel zap send`: variáveis do corpo como `--var 1=Ana` (ou
  `--var nome=Ana`), do cabeçalho como `--var header.1=valor`. Em vez de
  `--to`, use `--contact <id>` (com `--connection`) ou `--conversation <id>`.
- `steel zap send --text` e `--media` (URL https; `--type`, `--caption`,
  `--file-name`) não usam template; use só um entre `--template`, `--text` e
  `--media`.

## Webhooks na sua máquina

`steel listen` recebe em tempo real os eventos de webhook do workspace (é
preciso ser OWNER/ADMIN) e, com `--forward`, repassa cada um para o seu app
local com o **mesmo corpo e os mesmos cabeçalhos** que o Steel envia
(`Steel-Webhook-Id`, `Steel-Webhook-Timestamp`, `Steel-Signature`). Assim a
verificação de assinatura do seu app roda igual à de produção.

```bash
steel listen                                          # todos os eventos
steel listen --events crm.lead.created,crm.deal.won   # só estes tipos
steel listen --forward localhost:3001/api/webhooks/steel
steel listen --print                                  # mostra o corpo de cada evento
```

Ao conectar, o `steel listen` mostra o **segredo de assinatura** da escuta
(`whsec_...`): configure-o no app local para validar as requisições
repassadas. Cada linha mostra a hora, o tipo, o id do evento e, com
`--forward`, o código HTTP e o tempo de resposta do seu app. Se a conexão
cair, o CLI reconecta sozinho (1, 2, 4… até 30 s). Ctrl+C encerra.

Fora de um terminal (ou com `--json`), cada evento sai como uma linha JSON
(NDJSON) no stdout, bom para `jq`:

```bash
steel listen --json | jq -r 'select(.type == "webhook") | .eventType'
```

Para gerar um evento de teste com os dados de exemplo do catálogo, em outro
terminal:

```bash
steel trigger crm.lead.created                    # chega a quem está com steel listen
steel trigger crm.deal.won --endpoint <id>        # e também a este endpoint
```

### Endpoints e entregas

```bash
steel webhooks events                             # catálogo de eventos
steel webhooks endpoints list
steel webhooks endpoints create --url https://erp.exemplo.com/steel --events "*"
steel webhooks endpoints create --url https://bot.exemplo.com/fila --events communication.conversation.waiting
steel webhooks endpoints test <id>                # envia um steel.ping e mostra a resposta
steel webhooks endpoints delete <id>              # pede confirmação; --yes em scripts
steel webhooks deliveries list --endpoint <id> --status FAILED
steel webhooks deliveries retry <id>              # reenvia (mesmo corpo e mesmo id)
```

O segredo de um endpoint novo só aparece na criação: guarde-o na hora.
`communication.conversation.waiting` chega quando uma conversa entra na fila
de atendimento (nova, reaberta sem responsável ou devolvida para a fila) —
a mesma fila do `steel zap waiting`.

## Scripts e CI

| Variável | Para quê |
| --- | --- |
| `STEEL_TOKEN` | token pessoal; tem precedência sobre o login salvo |
| `STEEL_URL` | URL do Steel; tem precedência sobre a do perfil |
| `STEEL_PROFILE` | perfil a usar, como `--profile` |
| `STEEL_CONFIG_DIR` | pasta de configuração (padrão `~/.config/steel`) |
| `STEEL_NO_KEYCHAIN` | não usa o chaveiro; guarda o token no arquivo |
| `STEEL_NO_UPDATE_NOTIFIER` | não avisa sobre versão nova |
| `STEEL_MCP_TOKEN` | token de acesso do MCP para o `steel mcp`; tem precedência sobre o `steel mcp login` |
| `STEEL_MCP_NO_LOGIN` | o `steel mcp` nunca abre o navegador sozinho |
| `NO_COLOR` | saída sem cores |

Com `--json`, ou quando a saída não é um terminal, os comandos escrevem JSON
estável no stdout, sem cores. Erros saem no stderr como
`{"error":{"code","message","hint"}}`.

| Código de saída | Significado |
| --- | --- |
| 0 | sucesso |
| 1 | erro (rede, tempo esgotado, limite de requisições, servidor, qualquer outra resposta HTTP de erro) |
| 2 | uso incorreto (comando, opção ou argumento) |
| 3 | autenticação ou permissão: sem login, sem login do MCP, ou **qualquer** resposta 401/403 (token inválido, vencido ou revogado, sem o escopo `api:write`, módulo fora do token, sem o papel necessário) — inclusive no `steel api`. Em `API_TOKEN_SCOPE_REQUIRED` (inclusive nas rotas de webhooks), a dica diz qual escopo falta (`details.requiredScope`) |
| 130 | cancelado (Ctrl+C) |

## Autocomplete

```bash
steel completion bash > ~/.local/share/bash-completion/completions/steel
steel completion zsh > "${fpath[1]}/_steel"
steel completion fish > ~/.config/fish/completions/steel.fish
```

## `steel mcp`

Ponte stdio para o servidor MCP do Steel (`<URL do perfil>/api/mcp`), para
clientes de IA que só falam MCP por stdio ou não fazem o OAuth do Steel. O
`steel mcp` repassa cada mensagem sem alterar e envia o token como
`Authorization: Bearer`.

Autorize uma vez por perfil:

```bash
steel mcp login --profile homologacao   # abre o navegador; escolha workspace, módulos e escopos
```

Depois, configure o cliente MCP sem token nenhum:

```json
{
  "mcpServers": {
    "steel": {
      "command": "steel",
      "args": ["mcp", "--profile", "homologacao"]
    }
  }
}
```

- O `steel mcp login` faz o OAuth 2.1 do MCP do Steel (código de autorização
  com PKCE): descobre o servidor de autorização pela URL do perfil, registra
  o CLI como app, abre o navegador na tela de consentimento e recebe a
  resposta em `http://127.0.0.1:<porta>/callback`, só na sua máquina. Com
  `--no-browser`, só mostra o link (abra no navegador da mesma máquina).
- Pede os escopos `mcp:read mcp:write offline_access`; na tela de
  consentimento você pode tirar a escrita. O `offline_access` traz o
  refresh token.
- Os tokens ficam no mesmo lugar do token do `steel login` (chaveiro do
  sistema ou, sem ele, `~/.config/steel/credentials` com permissão 600), numa
  entrada própria do perfil: um não apaga o outro.
- O token de acesso vale 1 hora e o `steel mcp` renova sozinho um minuto
  antes de vencer, ou na hora se o Steel responder 401 (e repete a
  requisição uma vez). Vários `steel mcp` no mesmo perfil revezam a
  renovação, porque o Steel troca o refresh token a cada uso.
- O refresh token vale 30 dias e se renova a cada uso. Se vencer ou for
  revogado, o cliente recebe um erro JSON-RPC pedindo `steel mcp login`.
- Sem login salvo, o `steel mcp` tenta autorizar sozinho na primeira vez:
  abre o navegador e espera. Se não conseguir abrir um navegador, ou com
  `--no-login`, `CI` ou `STEEL_MCP_NO_LOGIN` definidas, termina na hora com
  `MCP_LOGIN_REQUIRED` (saída 3).
- `steel mcp logout` revoga no Steel e apaga os tokens do perfil. Também dá
  para revogar em **Configurações › Segurança › Apps conectados**.
- `STEEL_MCP_TOKEN` (ou `--token`) continua valendo e passa na frente do
  login salvo: o token é enviado como está, sem renovação. Útil em CI.
- O stdout é do protocolo: avisos e erros saem no stderr.
- Se o Steel recusar uma requisição (token inválido, sem permissão, fora do
  ar), o cliente recebe um erro JSON-RPC na hora, sem ficar esperando.

## SDK

```ts
import { createSteelClient } from '@steel-so/sdk'

const steel = createSteelClient({
  baseUrl: 'https://homologacao.stratustelecom.com.br',
  token: process.env.STEEL_TOKEN,
})

const me = await steel.me()
if (me.ok) console.log(me.data.workspace.name)
else console.error(me.error.code)

// Cliente tipado de toda a API v1 (openapi-fetch):
const { data } = await steel.api.GET('/api/v1/me')
```

O SDK não lança exceção em erro HTTP ou de rede: toda chamada resolve em
`{ ok: true, data }` ou `{ ok: false, error: { status, code, message } }`.

### Verificar a assinatura de um webhook

```ts
import { verifySignature } from '@steel-so/sdk'

// rawBody: o corpo exato recebido, antes de qualquer JSON.parse
const valid = verifySignature(
  process.env.STEEL_WEBHOOK_SECRET ?? '',
  request.headers.get('steel-signature'),
  request.headers.get('steel-webhook-timestamp'),
  rawBody,
)
if (!valid) return new Response('assinatura inválida', { status: 401 })
```

A assinatura é `v1=<hex do HMAC-SHA256 de "<timestamp>.<corpo>">` com o
segredo do endpoint. `verifySignature` compara em tempo constante, aceita
várias assinaturas separadas por vírgula (troca de segredo) e recusa
timestamps a mais de 5 minutos do relógio local (ajuste com
`{ toleranceSeconds }`). Nunca lança exceção.

Os módulos têm atalhos tipados: `steel.servicedesk.tickets.list()`,
`steel.servicedesk.phases({ ticketType })`, `steel.crm.leads.import(csv)`,
`steel.whatsapp.conversations.waiting()`, `steel.whatsapp.sendTemplate(...)`,
`steel.whatsapp.sendText(...)`, `steel.whatsapp.sendMedia(...)`
e o `collectAll(...)` para percorrer todas as páginas de uma lista.

O SDK também expõe `steel.webhooks` (catálogo, endpoints, entregas,
`trigger`) e `steel.webhooks.listen()`, o stream SSE usado pelo
`steel listen`. `isConversationWaitingEvent(event)` tipa o `data` de
`communication.conversation.waiting` (conversa, contato e o motivo:
`new`, `reopened` ou `returned_to_queue`).

## Licença

Proprietária. © Stratus Telecom. Veja [LICENSE](LICENSE).
