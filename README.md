# Graph-Obsidian — Relatório de Ferramentas e Inventário da Máquina

> **Tema:** Obsidian, Graphify e CodeGraph — documentação técnica, instalação local e inventário completo de skills e extensões desta máquina, com foco na integração com o **VS Code** e com a pasta **`C:\Users\user\Documents`**.
>
> **Data do levantamento:** 10/12/2026 · **Sistema:** Windows (PowerShell 5.1) · **Repositório-alvo:** `https://github.com/FoxTailCons/Graph-Obsidian.git`

---

## Índice

1. [Resumo executivo](#1-resumo-executivo)
2. [As três ferramentas: Obsidian, Graphify e CodeGraph](#2-as-três-ferramentas)
3. [Integração observada nesta máquina (VS Code + Documents + Obsidian)](#3-integração-observada-nesta-máquina)
4. [Arquivos Markdown (`.md`) da pasta Documents](#4-arquivos-markdown-md-da-pasta-documents)
5. [Inventário completo de skills instaladas](#5-inventário-completo-de-skills-instaladas)
6. [Extensões do VS Code (176)](#6-extensões-do-vs-code-176)
7. [Referência local de versões e comandos](#7-referência-local-de-versões-e-comandos)
8. [Fontes públicas](#8-fontes-públicas)
9. [Apêndice A — Lista completa das 176 extensões](#apêndice-a--lista-completa-das-176-extensões-do-vs-code)
10. [Apêndice B — Arquivos de dados complementares](#apêndice-b--arquivos-de-dados-complementares)
11. [Apêndice C — Artefatos do Graphify e CodeGraph](#apêndice-c--artefatos-do-graphify-e-codegraph-enviados-em-data)
12. [Apêndice D — Conjunto prioritário para uso imediato](#apêndice-d--conjunto-prioritário-para-uso-imediato)
11. [Apêndice C — Artefatos do Graphify e CodeGraph](#apêndice-c--artefatos-do-graphify-e-codegraph-enviados-em-data)

---

## 1. Resumo executivo

| Ferramenta | Papel nesta máquina | Onde vive |
|---|---|---|
| **Obsidian 1.15.0** | Banco de notas local em Markdown; frontend de leitura/navegação dos grafos gerados | Vault `C:\Users\user\Documents\Brain` (+ 11 sub-vaults `*-graph`) |
| **Graphify 0.9.124** | Construtor de knowledge graph a partir de código, docs, PDFs e imagens; gera o vault Obsidian dos projetos | CLI em `C:\Users\user\.local\bin\graphify.exe`; saídas em `graphify-out/` |
| **CodeGraph 1.6.7** | Índice semântico de código em SQLite, exposto via MCP para agentes de IA; focado em repositórios | CLI em `C:\Users\user\AppData\Roaming\npm\codegraph.ps1`; índice em `Catalogo-Placetech\.codegraph\` |

**Fluxo observado:** os projetos em `Documents` têm seus códigos/documentos analisados pelo **Graphify** (saída `graphify-out/graph.json` + visualização HTML) e exportados como sub-vaults Markdown do **Obsidian** (`Brain\05-Projetos\*-graph`, cada um com `graph.canvas`); projetos de software como o **Catalogo-Placetech** usam o **CodeGraph** para dar contexto pré-indexado a agentes (Claude Code, Kilo, Continue etc.) que rodam no **VS Code**.

**Totais do inventário:**

- **601 pastas de skill** distribuídas por 9 raízes de frameworks de agente (com sobreposição de skills compartilhados).
- **176 extensões** instaladas no VS Code.
- **~11.856 arquivos `.md`** em `Documents` (5.423 apenas no vault Brain).
- **8 diretórios `graphify-out/`** e **1 diretório `.codegraph/`** localizados.

---

## 2. As três ferramentas

### 2.1 Obsidian

#### 2.1.1 O que é

Obsidian é um aplicativo de **toma de notas e base de conhecimento local** (desenvolvimento independente, modelo user-supported). As notas ficam armazenadas como **arquivos Markdown de texto puro** dentro de uma pasta chamada **vault**; não há bloqueio de formato, os dados nunca saem da máquina por padrão, e o aplicativo não coleta telemetria.

Características centrais:

- **Vault local em arquivos `.md`**: cada nota é um arquivo; busca full-text nativa; funciona offline.
- **Links internos (`[[wikilinks]]`) e backlinks**: conectam notas; o que aponta para cada nota aparece em seu painel de backlinks.
- **Tags e propriedades (frontmatter YAML)** para classificação.
- **Graph view (plugin central)**: círculos = notas (nós), linhas = links; quanto mais referências, maior o nó; suporta filtros de tags, anexos, arquivos órfãos (orphans) e exclusão de pastas; zoom por roda do mouse/teclado; clique abre a nota.
- **Canvas (plugin central)**: tela infinita 2D para arrastar notas, anexos e páginas web em mapas visuais.
- **Bases (plugin central)**: visões semelhantes a banco de dados sobre as notas (tabelas dinâmicas, filtros, agrupamentos).
- **Ecossistema de plugins da comunidade** (milhares); exemplos citados oficialmente: Calendar, Kanban, Dataview, Outliner, Tasks.
- **Serviços opcionais:** Obsidian Sync (criptografia E2EE AES-256) e Obsidian Publish.

#### 2.1.2 Edições e preços (tabela oficial)

| Item | Preço | Observações |
|---|---|---|
| Uso pessoal | **Grátis, sem limites** | Sem cadastro obrigatório; dados locais |
| Sync | US$ 4/usuário/mês (cobrado anual) ou US$ 5 (mensal) | Criptografia de ponta a ponta, histórico de versões, vaults compartilhados |
| Publish | US$ 8/site/mês (anual) ou US$ 10 (mensal) | Publica notas na web; busca textual e graph search |
| Catalyst | US$ 25 únicos | Acesso beta antecipado, badges da comunidade |
| Commercial | US$ 50/usuário/ano | Suporte ao uso organizacional (não exigido, mas incentivado) |

Estudantes e organizações sem fins lucrativos têm 40% de desconto em Sync e Publish.

#### 2.1.3 Instalação nesta máquina

| Item | Valor |
|---|---|
| Executável | `C:\Users\user\AppData\Local\Programs\obsidian\Obsidian.exe` |
| Versão do produto | **Obsidian 1.15.0.0** (FileVersion 1.15.0) |
| Vault registrado em `%APPDATA%\obsidian\obsidian.json` | `C:\Users\user\Documents\Brain` (status `open: true`) |
| `community-plugins.json` | `[]` (nenhum plugin comunitário habilitado no momento) |
| Pasta de plugin existente | `Brain\.obsidian\plugins\3d-graph` (**3D Graph v1.0.5**, autor Alexander Weichart; atualmente desabilitado, `main.js` com 1,2 MB) |

#### 2.1.4 Estrutura do vault `Brain`

- **5.423 arquivos `.md`** no total; subpastas:

| Pasta | Arquivos | Papel provável |
|---|---|---|
| `05-Projetos` | 3.413 | Sub-vaults gerados por projeto (inclui os `*-graph`) |
| `core` | 3.933 | Corpus principal indexado (`core\graphify-out\graph.json` com 2,58 MB) |
| `.codex` / `.opencode` | 56 cada | Configurações/contexto dos agentes Codex e OpenCode |
| `.claude` | 26 | Skills e contexto do Claude Code (ver Seção 5.4) |
| `.kilo` | 12 | Contexto do Kilo Code |
| `.obsidian` | 16 | Configurações e plugins do Obsidian |
| `00-Inbox`, `01-Conhecimento`, `02-Indices`, `Wiki`, `docs`, `scripts`, `brain-cli`, `Bruto`, `Saida` | 1–5 cada | Áreas de captura, referência e automação |
| Raiz | `AGENTS.md`, `Bem-vindo.md`, `2026-10-10.md` | Orientação de agentes e nota de boas-vindas |

- **11 sub-vaults `*-graph`** sob `05-Projetos`, cada um com `.obsidian` e um `graph.canvas` (ver Seção 3.3).

---

### 2.2 Graphify

#### 2.2.1 O que é

**Graphify** (`Graphify-Labs/graphify`) é uma ferramenta open-source que transforma qualquer pasta — código-fonte, documentação, PDFs, imagens e até vídeo/áudio — em um **knowledge graph consultável**, sem vetores/embeddings: é um grafo real de nós e arestas que se percorre por consultas.

- **Licenças:** Apache-2.0 (repositório) e MIT; snapshots públicos: ~157 mil estrelas / ~15,1 mil forks (10/12/2026); laboratório YC S26; site `graphify.com`, docs `docs.graphify.com`.
- **Pacote PyPI oficial:** `graphifyy` (com duplo y); o comando continua `graphify`.
- **Motor de código:** parsing **AST via tree-sitter** (determinístico, local, sem LLM) em cerca de 40 linguagens; docs/PDF/imagens usam passada semântica do próprio agente ou chave Gemini opcional.
- **Auditoria das arestas:** `EXTRACTED` (explícito no fonte), `INFERRED` (resolvido pelo graphify) ou `AMBIGUOUS`.
- **Detecção de comunidades:** algoritmo Leiden, com rotulagem local; "god nodes" (nós mais conectados) e surpresas de conexão.
- **Não é um vector index:** sem embeddings e sem vector store.

#### 2.2.2 Três saídas padrão em `graphify-out/`

```
graphify-out/
├── graph.html        # Visualização interativa force-directed no navegador (clique, filtro, busca)
├── GRAPH_REPORT.md   # Relatório em linguagem natural: conceitos-chave, conexões surpreendentes, perguntas sugeridas
├── graph.json        # Grafo completo, pronto para GraphRAG; consultado via CLI sem reler arquivos
├── manifest.json     # Cache por arquivo: mtime, ast_hash, semantic_hash (atualização incremental)
├── .graphify_analysis.json  # Comunidades, cohesão, nós-god, tokens usados
└── cache/            # Cache SHA-256 por arquivo (só reprocessa mudanças)
```

Saídas extras por flag: `--wiki` (wiki estilo index.md por comunidade), `--neo4j`/`--falkordb` (cypher), `--svg`, `--graphml` (Gephi/yEd), `--mcp` (servidor MCP stdio), `--obsidian` (vault Markdown, ver abaixo).

#### 2.2.3 Instalação e plataformas

Pré-requisitos: **Python 3.11.5–3.14** e `uv` (recomendado) ou `pipx`.

```bash
uv tool install graphifyy      # ou: pipx install graphifyy
graphify install               # detecta e registra no assistente (Claude Code padrão)
graphify cursor install        # exemplos de plataforma
graphify vscode install       # VS Code Copilot Chat
```

Suporta 20+ assistentes: Claude Code, Cursor, Codex, Gemini CLI, GitHub Copilot (incl. VS Code), Kilo, Aider, OpenCode, Trae, Kimi, MiniMax, Kiro, Pi, Devin, Antigravity, entre outros; macOS, Linux e Windows.

#### 2.2.4 Pipeline e comandos observados (CLI 0.9.124)

**Uso no agente (`/graphify`):**

```text
/graphify <path>                 # pipeline completo no diretório
/graphify . --update             # incremental: só arquivos novos/alterados
/graphify . --cluster-only       # reruns do agrupamento sobre o grafo existente
/graphify . --mode deep          # extração semântica mais profunda
/graphify . --obsidian --obsidian-dir ~/vaults/projeto   # exporta vault Obsidian
/graphify query "<pergunta>"     # BFS de contexto; --dfs para traçar caminho
/graphify path "A" "B"           # caminho mais curto entre dois nós
/graphify explain "X"            # explicação em linguagem natural do nó e vizinhos
/graphify section "X"            # texto de uma seção Markdown do corpus
```

**CLI direta (ajuda local):**

| Comando | Função |
|---|---|
| `install [--platform P]` | Copia o skill para a plataforma de IA (claude, codex, cursor, vscode, agents…) |
| `uninstall [--purge]` | Remove o graphify das plataformas detectadas; `--purge` apaga `graphify-out/` |
| `path "A" "B"` | Menor caminho entre dois nós (direcionado ou `--undirected`) |
| `explain "X"` | Nó + conexões (padrão: 20 mais conectados; `--all` para todas) |
| `section "X"` | Extrai seção de Markdown (`docs/api.md#X`), `--max-chars N` |
| `clone <github-url>` | Clona repositório e já prepara o pipeline |
| `merge-graphs g1 g2` | Une dois ou mais grafos JSON em grafo cross-repo |
| `merge-driver` | Driver de merge Git para unir `graph.json` (com `hook install`) |
| `add <url>` | Baixa URL, salva em `./raw` e atualiza o grafo |
| `diagnose multigraph` | Audita risco de colapso de arestas de mesmo par |

#### 2.2.5 Integração com Obsidian

A flag `--obsidian` (ou `graphify export obsidian --dir <pasta>`) escreve um vault: um arquivo `.md` por nó, com `[[wikilinks]]` para os nós vizinhos (viram backlinks no Obsidian), além de um `graph.canvas` agrupando as comunidades. É exatamente o padrão dos sub-vaults `*-graph` vistos em `Brain\05-Projetos`.

#### 2.2.6 Benchmarks públicos do projeto

| Benchmark | Métrica | graphify |
|---|---|---|
| LOCOMO (n=300) | recall@10 | **0,497** (mem0 0,048; supermemory 0,149) |
| LOCOMO (n=300) | acurácia QA | 45,3% |
| LongMemEval-S (n=50) | acurácia QA | **76%** |
| ERPNext (n=6) | cobertura de fatos-chave | **82,0%** (baseline grep/read 70,8%) |
| Build do grafo | créditos LLM no código | **0** (AST local) |

#### 2.2.7 Uso nesta máquina

| Item | Valor |
|---|---|
| CLI | `C:\Users\user\.local\bin\graphify.exe` — **graphify 0.9.124** |
| `graphify-out` em `Documents` | 8 diretórios (ver tabela na Seção 3.3) |
| Exemplo `api-firebird` | `graph.json` 29 KB; `.graphify_analysis.json` com 6 comunidades e 10 nós-god; 0 tokens LLM no build |
| Exemplo `PDV-Cafe` | `graph.json` 2,12 MB; `manifest.json` 58 KB; análise 114 KB |
| Exemplo `PDV-Generico` | `graph.json` 2,05 MB; `manifest.json` 56 KB; análise 112 KB |
| `Brain\core\graphify-out` | `graph.json` 2,58 MB (corpus principal do vault) |

---

### 2.3 CodeGraph

#### 2.3.1 O que é

**CodeGraph** (`colbymchenry/codegraph`, licença MIT) é um **grafo de conhecimento de código pré-indexado** que roda 100% localmente e é exposto aos agentes de IA por meio de **servidor MCP**. Em vez de o agente gastar chamadas com `grep`/`Read` arquivo por arquivo, ele consulta o grafo e recebe de uma vez a fonte dos símbolos relevantes, os caminhos de chamada e o raio de impacto de uma mudança.

- Snapshot público: ~79,6 mil estrelas / ~5,3 mil forks (10/12/2026); npm `@colbymchenry/codegraph`.
- **Kernel Rust nativo** (parsing compilado; em versões recentes o motor foi portado para Rust); banco **SQLite local** (pasta `.codegraph/`).
- **Sincronização automática:** observador de arquivos atualiza o índice em cada mudança; sem rebuild manual.
- **Agentes suportados:** Claude Code, Cursor, Codex, Gemini, OpenCode, Hermes Agent, Antigravity, Kiro, GitHub Copilot (VS Code / Copilot CLI / JetBrains), IBM Bob, Factory Droid, Windsurf, Qwen Code, DeepSeek, Grok Build, Kimi, Qoder, Pi.
- **Linguagens (30+):** TypeScript, JavaScript/ArkTS, Python, Go, Rust, Java, C#, PHP, Ruby, C/C++, Objective-C, Metal, CUDA, Swift, Kotlin, Scala, Dart, Svelte, Vue, Astro, Liquid, Pascal/Delphi, Lua, Luau, R, CFML, COBOL, VB.NET, Erlang, Solidity, Terraform/OpenTofu, Nix.

#### 2.3.2 Fluxo de uso

```powershell
# 1. Instalar (Windows) — sem Node.js obrigatório
irm https://raw.githubusercontent.com/colbymchenry/codegraph/main/install.ps1 | iex
# alternativa com npm:
npm i -g @colbymchenry/codegraph

# 2. Conectar aos agentes detectados (configura o MCP de cada um)
codegraph install

# 3. Em cada projeto, criar o índice
cd seu-projeto
codegraph init          # cria .codegraph/ e constrói o grafo inicial

# Atualizações são automáticas pelo daemon; comandos manuais:
codegraph index         # rebuild completo
codegraph sync          # sincroniza mudanças pendentes
codegraph status        # estatísticas do índice
```

#### 2.3.3 Comandos da CLI (ajuda local, v1.6.7)

| Comando | Função |
|---|---|
| `init [path]` | Cria `.codegraph/` e constrói o índice inicial |
| `uninit [path]` | Remove CodeGraph do projeto (apaga `.codegraph/`) |
| `index [path]` | Rebuild completo do zero |
| `sync [path]` | Sincroniza mudanças desde o último índice |
| `status [path]` | Estado e estatísticas do índice |
| `query <search>` | Busca de símbolos por nome |
| `explore <query...>` | Retorna símbolos relevantes + caminhos de chamada em uma resposta (mesma saída da ferramenta MCP `codegraph_explore`) |
| `context <task...>` | Monta contexto da tarefa: símbolos, relações e blocos de código |
| `node [name]` | Fonte de um símbolo + rastro de chamadores/ chamados; ou arquivo com dependentes |
| `files` | Estrutura de arquivos vista pelo índice |
| `daemon` / `daemons` | Gerencia os processos de sincronização em segundo plano |
| `upgrade` | Atualiza a instalação (bundle, npm ou npx); `--check` avalia disponibilidade |
| `uninstall` | Remove configurações dos agentes e a CLI; `--keep-cli` preserva a CLI |

Ferramentas MCP expostas ao agente: `codegraph_explore` (ferramenta padrão única de entrada), `codegraph_node`, além de consultas de chamadores/chamados e análise de impacto.

#### 2.3.4 Benchmarks públicos (re-medidos em 05/08/2026, Claude Opus 4.8, 7 repositórios reais)

Resultado geral mediano por braço: **88% menos chamadas de ferramenta, 53% mais rápido, 62% menos tokens, 44% mais barato, leitura de arquivos zerada nos 7 repositórios**. Exemplos: VS Code (TypeScript, ~11 mil arquivos) — 2 vs 28 chamadas, 2,2× mais rápido, 77% menos tokens, 71% mais barato; Excalidraw — 2 vs 43 chamadas, 3,6× mais rápido, 84% menos tokens.

> Ressalva técnica documentada pelos autores: o grafo reduz tokens **processados**, mas deixa ~80% mais contexto de recuperação residindo na janela em sessões longas (no VS Code, ~67 mil tokens contra ~18 mil no agente sem grafo).

#### 2.3.5 Uso nesta máquina

| Item | Valor |
|---|---|
| CLI | `C:\Users\user\AppData\Roaming\npm\codegraph.ps1` — **codegraph 1.6.7** |
| Índice local | `C:\Users\user\Documents\Catalogo-Placetech\.codegraph\` |
| Banco | `codegraph.db` (8,61 MB) + `codegraph.db-wal` (7,85 MB) + `codegraph.db-shm` (32 KB) |
| Daemon | `daemon.log` (22,4 KB), `daemon.pid`, `writer.pid`; última atualização em 09/12/2026 15:55 |
| Projeto | `Catalogo-Placetech` também contém `.continue`, `.kilo`, `.superpowers`, `.playwright-mcp`, `.git` e `.verification` |

---

### 2.4 Comparação direta

| Dimensão | Obsidian | Graphify | CodeGraph |
|---|---|---|---|
| **Categoria** | App de notas / PKM local | Construtor de knowledge graph (código + docs + mídia) | Grafo semântico de código para agentes MCP |
| **Entrada** | Notas escritas à mão, Markdown, Canvas | Repositório, pasta de docs, PDFs, imagens, vídeo, URL, repo Git | Repositório de código-fonte (linguagens de programação) |
| **Saída** | Vault `.md`, Graph view, Canvas, Bases | `graph.html`, `GRAPH_REPORT.md`, `graph.json`; opcional vault Obsidian, Neo4j, MCP | SQLite `.codegraph/` + ferramentas MCP (`explore`, `node`, `query`…) |
| **Motor** | Renderização própria de Markdown | tree-sitter AST (código, local, grátis) + passada semântica opcional | Kernel Rust + indexador local com watcher |
| **Privacidade** | Arquivos locais; sem telemetria; Sync com E2EE | 100% local no código; nenhuma chave obrigatória | 100% local; sem API key; sem nuvem |
| **Consumidor principal** | Humano (leitura, linking, canvas) | Humano **e** agente; consulta via `query/path/explain` | Agentes de IA (Claude Code, Cursor, Codex, Kilo…) |
| **Conexão com Obsidian** | Ele próprio é o destino | Exporta vault `.md` + `graph.canvas` via `--obsidian` | Não gera notas; complementa o CodeGraph dos projetos referenciados no vault |
| **Custo / licença** | Grátis para uso pessoal; Sync/Publish/Catalyst/Commercial pagos; fonte fechada | Apache-2.0 / MIT; gratuito; serviço comercial Graphify para SDLC | MIT; gratuito; builds com atestado de assinatura |
| **Quando usar** | Escrever e conectar notas, conhecimento pessoal, mapas mentais | Entender um corpus/projeto inteiro e persistir contexto entre sessões | Dar ao agente contexto estruturado de código sem reler arquivos |

---

## 3. Integração observada nesta máquina

### 3.1 Arquitetura local

```
C:\Users\user\Documents\
├── Brain\                         # Vault Obsidian principal (1.15.0)
│   ├── .obsidian\plugins\3d-graph # plugin 3D Graph v1.0.5 (desabilitado)
│   ├── core\graphify-out\         # graph.json do corpus principal (2,58 MB)
│   ├── .claude\skills\            # 7 skills voltados ao Obsidian (Seção 5.4)
│   └── 05-Projetos\*-graph\       # 11 sub-vaults exportados pelo Graphify
├── <projetos>\graphify-out\       # 8 grafos JSON/HTML do Graphify
├── Catalogo-Placetech\.codegraph\ # índice SQLite do CodeGraph 1.6.7
└── *.md (raiz) e docs por projeto # documentação (Seção 4)

VS Code (176 extensões) ── MCP/configs ── Claude Code, Kilo, Continue, OpenAI ChatGPT, Codex, Ollama
```

### 3.2 VS Code — ambiente e extensões

- **Configuração:** `%APPDATA%\Code\User\settings.json` (108 linhas). Destaques:
  - Tema `Noctis Obscuro`; ícones `vscode-icons`; formatador padrão `esbenp.prettier-vscode`, com `rvest.vs-code-prettier-eslint` para JSX; `formatOnSave` e `source.fixAll.eslint` ao salvar.
  - GitHub Copilot habilitado para `python`, `dotenv`, `javascript`, `yaml`, `plaintext`; sugestões de próxima edição e code search ativados.
  - **Kilo Code** configurado com modelo `mistralai/codestral-2508`, aprovação automática de tarefas; **Claude Code** fixado no painel lateral.
  - Hooks de agente lidos em `.claude/settings.json`, `~/.claude/settings.json` e `~/.copilot/hooks`; `chat.useClaudeHooks: true`.
  - Git: `autofetch`, `confirmSync: false`, `enableSmartCommit`; GitLens com gráfico de histórico.
  - Pacote de idioma **pt-BR** instalado; verificador ortográfico em português (BR e PT); `cSpell.enabled: false`.
  - Extensões de agente/IA diretas: `anthropic.claude-code`, `codeflow-studio.claude-code-extension`, `saoudrizwan.claude-dev` (Cline), `continue.continue`, `openai.chatgpt`, `openai.codex-audio`, `genieai.chatgpt-vscode`, `kilocode.kilo-code`, `evaanchowdhry.opencodex-agent`, `diegosouzapw.omnicopilot`, `meteorstudio.cursorcode`, `wix.glean`, `ollama.ollama`, `ms-azuretools.vscode-azure-mcp-server`.
- **Total de extensões:** **176** (lista completa no [Apêndice A](#apêndice-a--lista-completa-das-176-extensões-do-vs-code)); agrupamento funcional na [Seção 6](#6-extensões-do-vs-code-176).

### 3.3 Pasta `Documents` — projetos, grafos e vaults

**Pastas de primeiro nível (presença de grafos e volume Markdown):**

| Pasta | `.md` recursivos | Grafos presentes |
|---|---:|---|
| `Brain` | 5.423 | Vault Obsidian + 8 `graphify-out` indiretos; `core\graphify-out` |
| `Pessoal` | 2.878 | `PDV-Generico\graphify-out`, `PDV-Simples\graphify-out` |
| `Catalogo-Placetech` | 980 | `.codegraph\` (CodeGraph) |
| `SistemaPlace` | 967 | — |
| `vetx-ray` | 925 | Documentação do projeto Raio-X (Seção 4) |
| `MarcenariaColi` | 422 | — |
| `PDV-Cafe` | 182 | `graphify-out` (2,12 MB) |
| `base de dados de teste` | 47 | `graphify-out`; automação fiscal Firebird |
| `Dashboard design request` | 22 | — |
| `CavaloDeTroia` | 2 | `CONTEUDO.md` |
| `Pagina Placetech` | 1 | — |
| `api-firebird` | 1 | `graphify-out` (exemplo de 6 comunidades) |

**Diretórios `graphify-out/` mapeados:**

| Caminho | Conteúdo observado |
|---|---|
| `Documents\api-firebird\graphify-out` | `graph.json` 29 KB; `manifest.json`; `.graphify_analysis.json` (6 comunidades, 10 nós-god, 0 tokens LLM) |
| `Documents\base de dados de teste\graphify-out` | Índice do corpus fiscal/Firebird |
| `Documents\PDV-Cafe\graphify-out` | `graph.json` 2,12 MB; `manifest.json` 58 KB; `.graphify_analysis.json` 114 KB; `cache\` |
| `Documents\Pessoal\PDV-Generico\graphify-out` | `graph.json` 2,05 MB; `manifest.json` 56 KB; análise 112 KB; `cache\` |
| `Documents\Pessoal\PDV-Simples\graphify-out` | Índice do PDV simples |
| `Documents\Brain\core\graphify-out` | `graph.json` 2,58 MB (corpus do vault principal) |
| `Documents\Brain\05-Projetos\gstack-graph\source\graphify-out` | Fonte do sub-vault gstack |
| `Documents\Brain\05-Projetos\MeuCaminho-graph\source\graphify-out` | Fonte do sub-vault MeuCaminho |

**Sub-vaults `*-graph` (exportados no Obsidian), com contagem de notas e canvas:**

| Sub-vault (`Brain\05-Projetos\`) | Notas `.md` | `graph.canvas` | Vault `.obsidian` |
|---|---:|:---:|:---:|
| `pdv-cafe-graph` | 1.244 | 1 | sim |
| `Restaurante-PDV-graph` | 579 | 1 | sim |
| `ERPConstrutora-graph` | 567 | 1 | sim |
| `PousadaRecanto-graph` | 331 | 1 | sim |
| `SmartPrint-graph` | 153 | 1 | sim |
| `PDV-Mern-graph` | 182 | 1 | sim |
| `base de dados de teste-graph` | 142 | 1 | sim |
| `DeliveryLinkHub-graph` | 95 | 1 | sim |
| `api-firebird-graph` | 39 | 1 | sim |
| `Automacao NFe-graph` | 17 | 1 | sim |
| `gstack-graph` | 2 | 0 | sim |
| `MeuCaminho-graph` | 1 | 0 | não |
| `pdv-cafe` (sem sufixo) | 2 | 0 | não |

---

## 4. Arquivos Markdown (`.md`) da pasta Documents

### 4.1 Arquivos `.md` na raiz de `Documents`

| Arquivo | Tamanho | Modificado | Assunto / resumo |
|---|---:|---|---|
| `especificacao-detalhada-fases.md` | 88.516 B | 09/12/2026 | Especificação técnica completa do **PWA de Histórico de Raio-X Veterinário**: 17 seções (requisitos, modelo de dados PostgreSQL 16, arquitetura, API, pipeline DICOM, retenção legal de 5 anos, fases F0–F6). Stack: React+Vite / Node+Express+TypeScript / MinIO ou S3-compatível. |
| `plano-raiox-veterinario.md` | 27.246 B | 09/12/2026 | Plano de escopo por fases do mesmo projeto: decisões registradas, requisitos funcionais/não funcionais, estimativa (≈260 imagens/mês, ≈15,6 mil em 5 anos), modelo de dados. |
| `leis-do-ux.md` | 9.352 B | 06/11/2026 | Guia prático de leis de UX/UI baseado em lawsofux.com; leis essenciais marcadas com ⭐ e checklist para wireframes e revisões. |
| `30-leis-ux-ui.md` | 7.497 B | 06/11/2026 | Lista técnica de 30 leis (Fitts, Hick, Zeigarnik, Jakob, Miller, Gestalt, Von Restorff, Peak-End etc.) com fórmulas quando aplicáveis e aplicação prática. |
| `integracao-mimo.md` | 2.272 B | 08/12/2026 | Como conectar a assistente "Muse" à API da Marcenaria Coli para ler boletos por foto: `MIMO_API_KEY`, `POST https://coli-marcenaria-api.onrender.com/api/integrations/mimo/boleto`, contrato JSON e códigos de erro (401/404/400/503). |
| `grill-me.md` | 1.418 B | 24/10/2026 | Prompt de skill: o agente interroga o plano decisão por decisão, uma pergunta por turno, antes de escrever código. |
| `SKILL.md` | 1.424 B | 24/10/2026 | Frontmatter canônico do skill `grill-me` (`name` + `description`); equivalente ao skill instalado nas raízes de agentes. |

> Observação: `vetx-ray\` contém cópias de `especificacao-detalhada-fases.md` e `plano-raiox-veterinario.md` (mesmo tamanho/hora), além de `implantacao.md` e `README.md` próprios.

### 4.2 Arquivos `.md` na raiz dos projetos

| Pasta | Arquivo(s) | Resumo |
|---|---|---|
| `api-firebird` | `README.md` (7,3 KB) | API REST Node.js sobre banco Firebird `.fdb`; auth por chave de API; sincronização segura a cada 30 s com `gbak`; aviso de não copiar `.fdb` em uso. |
| `base de dados de teste` | `LEIA-ME-AutomacaoFiscal.md` (19,1 KB) | Automação fiscal SGBR: compacta Firebird em ZIP, relatórios PDF de NF-e/NFC-e por empresa, envio SMTP; instalador Windows Python 3.11–3.14, tarefa agendada. |
| `Brain` | `AGENTS.md` (3,7 KB), `Bem-vindo.md`, `2026-10-10.md` (vazio) | Orientações para agentes no vault; nota de boas-vindas. |
| `CavaloDeTroia` | `CONTEUDO.md` (5,1 KB) | Conteúdo do projeto homônimo. |
| `Dashboard design request` | `AGENTS.md` (2,3 KB), `CLAUDE.md` (11 B) | Instruções de agente para o dashboard de solicitações. |
| `MarcenariaColi` | `README.md` (2,4 KB), `ARCHITECTURE.md` (2,7 KB) | MVP React+TS+Vite / Express+TS / MongoDB; deploy no Render; leitura de boletos com OpenAI/Gemini; etapas de entrega. |
| `PDV-Cafe` | `README.md`, `AGENTS.md`, `CHANGELOG.md`, `CORRECOES.md`, `REVISAO_GERAL.md`, `RUNBOOK.md` | PDV de cafeteria: comandas, consumo interno com custo no DRE, impressão térmica Bluetooth/USB, configuração fiscal, execução local. |
| `Pessoal` | `MODO-DEMO.md` (19,9 KB) | Portfólio Fox Tail Consultoria: correções de 3 problemas recorrentes (404 de SPA, SEO/head fraco, ausência de Open Graph) por projeto; tabela de 13 sistemas com situação para demo. |
| `SistemaPlace` | `README.md` (1,0 KB) | Visão geral do sistema. |
| `vetx-ray` | `README.md` (12,6 KB), `implantacao.md` (22,7 KB), `plano-raiox-veterinario.md`, `especificacao-detalhada-fases.md` | Fases 5–6 implementadas (retenção, holds legais, backups, auditoria, portal do tutor, agenda, financeiro); stack: Node 22/Express 4/TS/Drizzle/PostgreSQL 16, React 18/Vite 5/Tailwind, MinIO/S3, DICOM. |

### 4.3 Distribuição recursiva de `.md`

Contagem por pasta de primeiro nível em `Documents` (inclui subpastas):

| Pasta | `.md` |
|---|---:|
| `Brain` | 5.423 |
| `Pessoal` | 2.878 |
| `Catalogo-Placetech` | 980 |
| `SistemaPlace` | 967 |
| `vetx-ray` | 925 |
| `MarcenariaColi` | 422 |
| `PDV-Cafe` | 182 |
| `base de dados de teste` | 47 |
| `Dashboard design request` | 22 |
| `CavaloDeTroia` | 2 |
| `Pagina Placetech` | 1 |
| Demais pastas (assets, mídias, Sixth, `.claude`) | 0 |
| **Raiz de `Documents`** | **7** |
| **Total aproximado** | **≈ 11.856** |

---

## 5. Inventário completo de skills instaladas

### 5.1 Resumo por raiz

| # | Raiz (caminho) | Qtd. de pastas de skill |
|---:|---|---:|
| 1 | `C:\Users\user\.kilo\skills` | 390 |
| 2 | `C:\Users\user\.claude\skills` | 88 |
| 3 | `C:\Users\user\.agents\skills` | 55 |
| 4 | `…\.dola\agent_mode\workspace\.skills` (Dola) | 28 |
| 5 | `C:\Users\user\.continue\skills` | 20 |
| 6 | `C:\Users\user\.codex\skills` | 11 (+1 dir `.system`) |
| 7 | `C:\Users\user\Documents\Brain\.claude\skills` | 7 |
| 8 | `C:\Users\user\Documents\.claude\skills` | 1 |
| 9 | `C:\Users\user\Documents\Catalogo-Placetech\.superpowers\sdd` | 1 |
| | **Total de pastas** | **601** |

> Há sobreposição deliberada: skills como `prompt-master`, `gsap-*`, `particle-system`, `shader-glsl`, `threejs-animation`, `scroll-craft`, `systematic-debugging` e `test-driven-development` aparecem em mais de um framework.

### 5.2 `~/.claude/skills` — 88 skills (Claude Code)

| Skill | Função resumida |
|---|---|
| autopoplan | Pipeline automático de revisões CEO, design, engenharia e DX |
| autoplan | (sem descrição frontal; orquestrador de plano) |
| benchmark | Detecção de regressão de performance web (gstack) |
| benchmark-models | Benchmark cruzado entre modelos para skills gstack |
| browse | Navega em navegador real: abrir página, clicar, capturar tela, verificar erros de console |
| build-check | Roda checagens e testes até ficarem verdes (gstack) |
| canary | Monitoramento canário pós-deploy (gstack) |
| careful | Guardrails de segurança para comandos destrutivos (gstack) |
| codex | Wrapper do Codex CLI: review, segunda opinião, desafio externo |
| connect-chrome | Abre o GStack Browser (Chromium controlado por IA) |
| context-restore | Restaura contexto salvo pelo `context-save` |
| context-save | Salva estado e progresso da sessão |
| design-consultation | Consultoria de design: sistema estético, tipografia, cor, motion |
| design-html | Finaliza design em HTML/CSS pronto para produção |
| design-motion | Anima UI em código ou converte design em MP4/GIF |
| design-review | QA de designer: inconsistências visuais, hierarquia, "AI slop" |
| design-shotgun | Gera múltiplas variantes de design e itera por feedback |
| deslop-shared-libs | Extrai bibliotecas compartilhadas que valem a pena (gstack) |
| devex-review | Auditoria viva de experiência do desenvolvedor |
| diagram | Converte descrição em fonte Mermaid + `.excalidraw` + SVG/PNG |
| document-generate | Gera documentação faltante para feature/módulo/projeto |
| document-release | Audita documentação após entrega (o que mudou) |
| eval-plan | Planejamento de avaliação de modelos/skills |
| freeze | Bloqueia edições a um diretório na sessão (gstack) |
| gsap-core | GSAP core API: tweens, easing, stagger, matchMedia |
| gsap-frameworks | GSAP em Vue/Svelte e outros não-React |
| gsap-performance | Otimização de performance de animações (transforms, layout thrashing) |
| gsap-plugins | Plugins GSAP: ScrollTrigger, Flip, Draggable, SplitText, Observer… |
| gsap-react | GSAP com React: `useGSAP`, refs, `gsap.context()`, cleanup |
| gsap-scrolltrigger | Animações ligadas a scroll: pin, scrub, parallax |
| gsap-timeline | Timelines, posicionamento e reprodução |
| gsap-utils | `clamp`, `mapRange`, `normalize`, `random`, `snap`, `toArray` |
| gstack | Roteador: escolhe o skill gstack para planning, review, QA, ship, docs, design |
| gstack-ship | Merge, testes, changelog, push e PR (gstack) |
| gstack-upgrade | Atualiza o gstack para a última versão |
| guard | Modo de segurança completo: avisos + escopo de diretório |
| health | Dashboard de qualidade de código (gstack) |
| ios-clean | Remove DebugBridge e wiring `#if DEBUG` de app iOS |
| ios-design-review | Auditoria visual de app iOS em hardware real |
| ios-fix | Corretor autônomo de bugs iOS |
| ios-qa | QA de SwiftUI em dispositivo real |
| ios-sync | Regenera ponte DebugBridge com templates mais recentes |
| land-and-deploy | Merge e deploy em produção (gstack) |
| landing-report | Fila de lançamentos e versões pendentes (gstack) |
| learn | Gerencia aprendizados do projeto (gstack) |
| make-pdf | Converte Markdown em PDF pronto; não codifica ReportLab/WeasyPrint/fpdf à mão |
| modern-web-guidance | Diretrizes de web moderna (frontmatter multilinha) |
| modernize | Rebase/moderniza PR antiga: decidir MODERNIZE, REWORK ou CLOSE |
| office-hours | Modo "YC Office Hours": brainstorm e validação de ideia |
| open-gstack-browser | Abre GStack Browser com extensão lateral (gstack) |
| pair-agent | Emparelha agente remoto ao navegador do usuário |
| particle-system | Sistema de partículas: confetes, neve, dots conectados, GPU Points/Three.js |
| plan-ceo-review | Review de plano em modo CEO/fundador (estratégia, escopo) |
| plan-design-review | Review de plano com olhar de designer |
| plan-devex-review | Review de plano com foco em DX |
| plan-eng-review | Review de arquitetura, fluxos de dados, diagramas, casos de borda |
| plan-tune | Ajuste de sensibilidade a perguntas do gstack |
| prompt-master | Gera prompts otimizados para ferramentas de IA (quando solicitado) |
| qa | Testa site/API/CLI e corrige bugs (gstack) |
| qa-only | Apenas relata bugs de navegador/API/CLI/webhook, sem corrigir |
| retro | Retrospectiva semanal de engenharia |
| review | Review de diff local, branch ou PR antes do merge |
| runaway-stopper | Localiza e encerra threads/subagentes perdidos |
| scrape | Extrai dados de páginas web pela sessão logada real no navegador |
| screenpipe-api | Consulta gravações, áudio, reuniões e memórias via API local :3030 |
| screenpipe-cli | Instala e opera o screenpipe no terminal (gravação always-on, busca local) |
| screenpipe-durable-learning | Transforma correções recorrentes em aprendizado reutilizável |
| screenpipe-focus-review | Review de foco e trocas de contexto em período escolhido |
| screenpipe-meeting-follow-up | Decisões e compromissos pós-reunião em follow-up conciso |
| screenpipe-meeting-prep | Prepara reunião futura com identidade e contexto prévio |
| screenpipe-recall | Busca decisão/documento/conversa antiga com fonte |
| screenpipe-research-synthesis | Sintetiza temas recorrentes em conversas pesquisadas |
| screenpipe-shareable-recap | Recapitulativo compartilhável, minimizando dados privados |
| screenpipe-worklog | Reconstrói worklog diário/semanal a partir de atividade observada |
| scroll-craft | Criação de rolagem/animações de scroll (skill visual) |
| setup-browser-cookies | Importa cookies do Chromium real para a sessão headless |
| setup-deploy | Configura alvo de deploy para `land-and-deploy` |
| setup-gbrain | Instala CLI do cérebro local (PGLite/Supabase), registra MCP |
| shader-glsl | Shaders GLSL: fragment shaders, ruído/FBM, transições, SDF, Three.js |
| skill-creator | Cria e melhora skills de agente |
| skillify | Codifica o fluxo de `/scrape` recém-sucesso em skill permanente |
| spec | Converte intenção vaga em especificação executável em 5 fases |
| sync-gbrain | Mantém o cérebro em sincronia com o repositório e atualiza CLAUDE.md/AGENTS.md |
| test-audit | Encontra testes de baixo valor/duplicados e código mantido só por eles |
| threejs-animation | Cenas 3D/WebGL, R3F, câmera, GLTF, instancing, bloom/DOF, disposal |
| ubicloud | Roda suites pesadas em VM efêmera de 16 vCPUs na Ubicloud |
| unfreeze | Remove o bloqueio de diretório do `freeze` |
| write-skill | Escreve nova skill com dieta de tamanho e verificações |
| _gstack-command | Roteador interno equivalente ao `gstack` |

### 5.3 `~/.agents/skills` — 55 skills (padrão Agent-Skills, shared por frameworks)

**Azure / nuvem Microsoft (25):**

| Skill | Função resumida |
|---|---|
| airunway-aks-setup | Instala AI Runway em AKS: cluster, controller, GPU, primeiro deploy |
| appinsights-instrumentation | Instrumentação de webapps com Application Insights |
| azure-ai | Azure AI Search, Speech, Document Intelligence, OpenAI, tradução, visão |
| azure-aigateway | Azure API Management como gateway de IA (cache, políticas, MCP) |
| azure-app-onboard | Orquestrador: ideia/app → deploy Azure com estimativa de custos |
| azure-app-onboard-prereq | Avalia se o código está pronto para deploy (pré-infraestrutura) |
| azure-appservice-deploy | Deploy em Linux App Service (Python, Node, .NET, Java, PHP) |
| azure-cloud-migrate | Migração cross-cloud para Azure (Lambda, Heroku, ECS…) |
| azure-compliance | Auditorias de conformidade com `azqr` e expiração de Key Vault |
| azure-compute | VM/VMSS: tamanhos, preços, autoscale, reservas |
| azure-deploy | Executa deploy de app já preparado com `azd up` / terraform apply |
| azure-diagnostics | Diagnóstico de produção: AppLens, Monitor, NSG, pods, Service Bus |
| azure-enterprise-infra-planner | Arquitetura landing zone em Bicep/Terraform |
| azure-kubernetes | Planeja e opera clusters AKS (SKU, rede, segurança, autoscale) |
| azure-kusto | Consultas KQL no Azure Data Explorer/ADX |
| azure-messaging | Event Hubs e Service Bus: erros de SDK, lock, dead-letter |
| azure-prepare | Prepara projeto azd: `azure.yaml`, Bicep/Terraform, Dockerfiles |
| azure-quotas | Checagem e aumento de cotas por provedor/região |
| azure-reliability | Confiabilidade de Functions/App Service: ZRS, failover, remediação |
| azure-resource-lookup | Lista e encontra recursos por tipo/assinatura/tag |
| azure-resource-visualizer | Diagramas Mermaid de arquitetura de resource groups |
| azure-storage | Blob, File Shares, Queue, Table, Data Lake e tiers de acesso |
| azure-upgrade | Upgrade de planos/SKUs e modernização de SDK Azure |
| azure-validate | Validação pré-deploy: RBAC, identidade gerenciada, Bicep/Terraform |
| entra-agent-id | Identidades de agente Microsoft Entra e troca de tokens OAuth |
| entra-app-registration | Registro de apps Entra ID, OAuth, MSAL |
| microsoft-foundry | Ciclo completo de agentes Foundry: build, eval, fine-tune, deploy |

**Engenharia de processo / superpowers (16):**

| Skill | Função resumida |
|---|---|
| brainstorming | Explora requisitos e design antes de qualquer trabalho criativo |
| diagnosing-superpowers | Diagnostica sessão que deu errado e gera relatório de bug |
| discover-azure-skills | Busca skills Azure no catálogo e recomenda instalação |
| dispatching-parallel-agents | Dispara 2+ tarefas independentes sem estado compartilhado |
| executing-plans | Executa plano de implementação na sessão corrente |
| find-skills | Descobre e instala skills por demanda do usuário |
| finishing-a-development-branch | Decide como integrar o trabalho ao concluir/testar |
| grill-me | Interroga o plano uma pergunta por vez antes de codar (pt-BR) |
| prompt-master | Otimização de prompts sob demanda explícita |
| receiving-code-review | Recebe feedback de review com rigor técnico, sem obediência cega |
| requesting-code-review | Pede review ao concluir feature/major change |
| security-review | Checklist de autenticação, entrada de dados, segredos, pagamentos |
| subagent-driven-development | Executa plano com tarefas independentes via subagentes |
| systematic-debugging | Método de depuração antes de propor correção |
| test-driven-development | TDD ao implementar feature ou correção |
| using-git-worktrees | Garante workspace isolado antes de planos/features |
| using-superpowers | Estabelece como localizar e invocar skills |
| verification-before-completion | Exige evidência/comandos antes de declarar sucesso |
| writing-plans | Escreve plano multietapas antes de tocar código |
| writing-skills | Cria e verifica novas skills antes do deploy |

**Frontend / animação visual (14):** `gsap-core`, `gsap-frameworks`, `gsap-performance`, `gsap-plugins`, `gsap-react`, `gsap-scrolltrigger`, `gsap-timeline`, `gsap-utils`, `hallmark` (design de páginas com aparência de projeto), `modern-web-guidance`, `particle-system`, `ponytail`, `scroll-craft`, `shader-glsl`, `threejs-animation`.

### 5.4 Skills do workspace Dola (`.skills`) — 28

| Skill | Função resumida |
|---|---|
| ab-experiment-analysis | Desenho e análise de experimentos A/B (amostragem, SRM, decisão de lançamento) |
| ad-creative-set | Conjunto de variações de criativos de anunciante a partir de uma foto de produto |
| beauty | Assistente de estética (salão, barbeiro, estúdio de beleza) |
| browser-use-automation | Automação de navegador pela backend Aha Browser (cliques, upload, captura, login por intervenção) |
| creative-design | Cria e edita imagens completas: cartazes, banners, capas, carrosséis, logos, embalagens |
| dola-creative-video | Gera e revisa vídeos: comerciais, UGC, demonstrações, narrativos |
| dola-cron-scheduler | Tarefas agendadas: lembretes únicos, recorrentes, regras complexas, monitorização |
| dola-identity | Identidade do agente (frontmatter estruturado) |
| dola-interpretation | Interpretação simultânea em tempo real com transcrição e tradução |
| dola-recording | Gravação de conversas/reuniões com transcrição e atas ao encerrar |
| dola-visualization | Renderização de visualizações HTML no chat (dashboard, gráficos) |
| founder-growth-coaching | Coaching de fundadores: prioridades, validação de cliente, MVP, preço |
| html | Páginas HTML autocontidas para navegador/links Dola (landing, protótipos, dashboards) |
| lark-base | Sites e apps sobre Base/Bitable com páginas, SQL/FaaS, tabelas e permissões |
| lark-doc | Leitura, criação e edição de documentos online Lark/Dola |
| lark-drive | Busca, upload, download, importação e organização de arquivos no Lark Drive |
| lark-im | Mensageria Lark: chats, grupos, cards interativos, reações, arquivos |
| lark-whiteboard | Consulta e edição de quadros brancos do Lark |
| marketing-search-skill | Análise financeira/de mercado de empresa por produtos, tecnologia e fundamentos |
| menu-poster | Cartaz de cardápio semanal a partir de pratos e preços do dono do restaurante |
| pc-optimizer | Limpeza segura de disco e melhoria de desempenho Windows/macOS |
| pdf | Leitura, criação, conversão, extração e organização de PDFs |
| performance-review-development | Pacotes de avaliação de desempenho, calibração e desenvolvimento (feedbacks, rotas de recurso) |
| ppt | Criação e edição de slides do Lark Slides |
| real-selling-video | Vídeo de vendas com aparência real de celular (Seedance 2.5; quatro pilares de realismo) |
| sheet | Fluxos completos de planilhas: Excel/CSV locais e Lark Sheets/Doubao |
| skill-creator-for-work | Guia para criar skills efetivas e estender capacidades do agente |
| super-analyst | Consultoria analítica profunda com busca web e estruturação (v2.0) |
| word | Criação e edição de documentos Word Office (não Lark nem PDF) |

### 5.5 Demais raízes

**`~/.continue/skills` (20):** `brainstorming`, `gsap-core`, `gsap-frameworks`, `gsap-performance`, `gsap-plugins`, `gsap-react`, `gsap-scrolltrigger`, `gsap-timeline`, `gsap-utils`, `modern-web-guidance`, `particle-system`, `ponytail`, `prompt-master`, `scroll-craft`, `shader-glsl`, `systematic-debugging`, `test-driven-development`, `threejs-animation`, `using-superpowers`, `writing-plans`.

**`~/.codex/skills` (11 + `.system`):** `prompt-master`; família `screenpipe-*` (api, cli, durable-learning, focus-review, meeting-follow-up, meeting-prep, recall, research-synthesis, shareable-recap, worklog).

**`Documents\Brain\.claude\skills` (7, voltados ao Obsidian):**

| Skill | Função resumida |
|---|---|
| defuddle | Extrai Markdown limpo de páginas HTML via Defuddle CLI |
| json-canvas | Cria e edita arquivos `.canvas` (nós, arestas, grupos, conexões) |
| knap | Renderiza Markdown a partir de templates e dados (JSON/CSV) via Knap CLI |
| obsidian-bases | Cria e edita Bases (`.base`) com visões, filtros, fórmulas e resumos |
| obsidian-cli | Usa a CLI do Obsidian para ler, criar, buscar e gerenciar notas e propriedades; suporte a plugin/tema |
| obsidian-markdown | Markdown sabor Obsidian: wikilinks, embeds, callouts, propriedades |
| obsidian-skills | Pacote de plugin (contém os anteriores em `.claude-plugin/marketplace.json`) |

**Outras:** `Documents\.claude\skills\grill-me` (1); `Catalogo-Placetech\.superpowers\sdd` (1).

### 5.6 `~/.kilo/skills` — 390 skills (lista completa, nomes)

<details>
<summary>Expandir lista completa (390 itens)</summary>

```text
accessibility, agent-architecture-audit, agent-eval, agent-harness-construction,
agent-introspection-debugging, agent-payment-x402, agent-runtime-gateway-smoke-test,
agent-security-hardening, agent-self-evaluation, agent-sort, agentic-engineering,
agentic-os, ai-first-engineering, ai-regression-testing, android-clean-architecture,
angular-developer, api-connector-builder, api-design, architecture-decision-records,
article-writing, automation-audit-ops, autonomous-agent-harness, autonomous-loops,
autoplan, backend-patterns, benchmark, benchmark-methodology, benchmark-models,
benchmark-optimization-loop, bengali-nlp, blender-motion-state-inspection, blueprint,
brand-discovery, brand-voice, brownfield-retrospective, browse, browser-qa,
build-check, bun-runtime, canary, canary-watch, captain, careful,
carrier-relationship-management, change-impact, cisco-ios-patterns, ck,
click-path-audit, clickhouse-io, code-tour, codebase-onboarding, codehealth-mcp,
codex, coding-standards, competitive-platform-analysis, competitive-report-structure,
compose-multiplatform-patterns, config-gc, config-health, configure-ecc,
connections-optimizer, content-engine, content-hash-cache-pattern, context-and-decisions,
context-budget, context-restore, context-save, continuous-agent-loop,
continuous-learning, continuous-learning-v2, contract-first, conventional-commit-review,
cost-aware-llm-pipeline, cost-tracking, council, council-multi-model,
counterparty-channel-discipline, cpp-coding-standards, cpp-testing, crosspost,
csharp-testing, customer-billing-ops, customs-trade-compliance, dart-flutter-patterns,
dashboard-builder, data-scraper-agent, data-throughput-accelerator, database-migrations,
deep-research, deepseek-harness-setup, defi-amm-security, delivery-gate,
deployment-patterns, design-consultation, design-html, design-motion, design-review,
design-shotgun, design-system, deslop-shared-libs, dev-team, devex-review, devfleet,
diagram, django-celery, django-patterns, django-security, django-tdd,
django-verification, dmux-workflows, docker-patterns, docs-governance, document-generate,
document-release, documentation-lookup, dotnet-patterns, dynamic-workflow-mode,
e2e-testing, ecc-benchmark, ecc-contribution-review, ecc-guide, ecc-recipes,
ecc-security-review, ecc-tools-cost-audit, email-ops, energy-procurement,
enterprise-agent-ops, error-handling, esign-field-placement, eval-harness, eval-plan,
evm-token-decimals, exa-search, fal-ai-media, fastapi-patterns, finance-billing-ops,
flox-environments, flutter-dart-code-review, foundation-models-on-device, freeze,
frontend-a11y, frontend-design-direction, frontend-patterns, frontend-slides,
fsharp-testing, gan-style-harness, gateguard, generating-python-installer, git-workflow,
github-ops, godot-patterns, godot-testing, golang-patterns, golang-testing,
google-workspace-ops, growth-log, gstack-ship, gstack-upgrade, guard, health,
healthcare-cdss-patterns, healthcare-emr-patterns, healthcare-eval-harness,
healthcare-phi-compliance, hermes-imports, hexagonal-architecture, hipaa-compliance,
homelab-network-readiness, homelab-network-setup, homelab-pihole-dns,
homelab-vlan-segmentation, homelab-wireguard-vpn, hookify-rules, i18n-sync,
inherit-legacy-style, intent-driven-development, inventory-demand-planning,
investor-materials, investor-outreach, ios-clean, ios-design-review, ios-fix,
ios-icon-gen, ios-qa, ios-sync, issue-review, iterative-retrieval, ito-baskets,
ito-compute, ito-inference, ito-training, java-coding-standards, jira-integration,
jpa-patterns, knowledge-ops, kotlin-coroutines-flows, kotlin-exposed-patterns,
kotlin-ktor-patterns, kotlin-patterns, kotlin-testing, kubernetes-patterns,
land-and-deploy, landing-report, laravel-patterns, laravel-plugin-discovery,
laravel-security, laravel-tdd, laravel-verification, latency-critical-systems,
lead-intelligence, leanrea, learn, liquid-glass-design, living-docs-governance,
llm-trading-agent-security, logistics-exception-management, loop-design-check,
mailtrap-email-integration, make-interfaces-feel-better, make-pdf, manim-video,
market-research, marketing-campaign, master-agreement-generator, mcp-dependency-review,
mcp-server-patterns, messages-ops, ml-adoption-playbook, mle-workflow, modernize,
module-governance, module-regression, motion-advanced, motion-foundations,
motion-patterns, mybatis-patterns, mysql-patterns, nanoclaw-repl, nasiko-control-plane,
nestjs-patterns, netmiko-ssh-automation, network-bgp-diagnostics, network-config-validation,
network-interface-health, nextjs-turbopack, nodejs-keccak256, nutrient-document-processing,
nuxt4-patterns, office-hours, open-gstack-browser, openclaw-persona-forge,
opensource-pipeline, operator-approval-loop, orch-add-feature, orch-build-mvp,
orch-change-feature, orch-fix-defect, orch-pipeline, orch-refine-code, osint-investigation,
pair-agent, parallel-execution-optimizer, perl-patterns, perl-security, perl-testing,
plan-canvas, plan-ceo-review, plan-design-review, plan-devex-review, plan-eng-review,
plan-orchestrate, plan-tune, plankton-code-quality, platform-factory, postgres-patterns,
prediction-market-oracle-research, prediction-market-risk-review, prisma-patterns,
product-capability, product-lens, production-audit, production-scheduling, project-flow-ops,
prompt-caching-strategy, prompt-master, prompt-optimizer, python-patterns,
python-testing, pytorch-patterns, qa, qa-only, quality-nonconformance, quarkus-patterns,
quarkus-security, quarkus-tdd, quarkus-verification, rails-patterns, rails-security,
ralphinho-rfc-pipeline, react-native-patterns, react-patterns, react-performance,
react-testing, recsys-pipeline-architect, recursive-decision-ledger, redis-patterns,
regex-vs-llm-structured-text, remotion-video-creation, repo-scan, research-ops, retro,
returns-reverse-logistics, review, roundhouse-x402, rules-distill, runaway-stopper,
rust-patterns, rust-testing, safety-guard, santa-method, scientific-db-openalex-database,
scientific-db-pubmed-database, scientific-db-uspto-database, scientific-pkg-gget,
scientific-thinking-literature-review, scientific-thinking-scholar-evaluation, scrape,
search-first, security-bounty-hunter, security-scan, seo, setup-browser-cookies,
setup-deploy, setup-gbrain, short-video-distribution, skill-comply, skill-host-compat,
skill-scout, skill-stocktake, skillify, social-graph-ranker, social-publisher, spec,
springboot-patterns, springboot-security, springboot-tdd, springboot-verification,
story-lifecycle, strategic-compact, swift-actor-persistence, swift-concurrency-6-2,
swift-protocol-di-testing, swiftui-patterns, sync-gbrain, taste, taste-application,
taste-distillation, tasteforge-video, tdd-workflow, team-agent-orchestration, team-builder,
terminal-opener, terminal-ops, terraform-patterns, test-audit, test-collaboration,
tinystruct-patterns, token-budget-advisor, token-card, typescript-patterns, ubicloud,
ui-canvas, ui-demo, ui-to-vue, uncloud, unfreeze, unified-memory, unified-notifications-ops,
verification-loop, video-editing, videodb, visa-doc-translate, vite-patterns, vue-patterns,
web-perimeter-owasp-2025-audit, windows-desktop-e2e, workspace-surface-audit,
write-skill, x-api, yoruba-localization-testing
```

</details>

---

## 6. Extensões do VS Code (176)

Agrupamento por afinidade funcional (IDs e versões completas no Apêndice A):

- **Agentes de IA / copilotos / MCP (20):** Claude Code (`anthropic.claude-code`), extensão Claude Code (`codeflow-studio`), Cline (`saoudrizwan.claude-dev`), Continue, ChatGPT (`openai.chatgpt` + `codex-audio`), ChatGPT VS Code (`genieai`), Kilo Code, OpenCodex Agent, OmniCopilot, CursorCode, Glean, Ollama, Azure GitHub Copilot, Azure MCP Server, TokenLens, Mojo (2), Windows AI Studio, Chat Customizations Evaluations.
- **Git, GitHub e DevOps (12):** GitLens, Git History, GitIgnore, GitHub Actions, GitHub Pull Requests (2 versões), Version Lens, Azure Resource Groups, Containers, Netlify, Thunder Client, Rest Client, Remote-WSL.
- **Frontend web — JS/TS/React/Angular/Tailwind/HTML/CSS (~45):** Tailwind CSS e Twin snippets, ES7/React snippets (3 variantes), Rocketseat ReactJS, snippets de Bootstrap 3/4/5 (12 variantes), Angular Essentials + console HTML + Angular Console, IntelliSense de npm/path, auto-import, TS import helpers, Prettier, Prettier-ESLint, ESLint, Standard, Stylelint, Turbo Console Log, HTML/CSS IntelliSense, completor de classes CSS, HTML format, close tag, CSS Comb, snippet CSS, boilerplate HTML5, HTML→JSX, SVG Preview, Figma, Code Runner, Live Server, indent-rainbow, Error Lens, JavaScript Booster, Jest snippets, Quokka, Karma matcher, Test Explorer, Markdownlint, Jinja, Haml, regex, snippet de CSS, mojo.
- **Backend e bancos de dados (~30):** Python pack (environment manager + 6 extensões Microsoft: debugpy, flake8, isort, python, pylance, envs), MagicPython, indent Python, autodocstring, Django; Java (redhat.java + 9 extensões vscjava + Spring Boot pack/tooling + Azure migrate); .NET (C# Dev Kit, C#, .NET Runtime, NetCore pack, NuGet, LibMan); MongoDB, Rockset, Mongo snippets, SQL Server (4 extensões).
- **Temas, ícones e aparência (~18):** Shades of Purple, OneLight Pro, Code Plus, Rainglow, Dracula, Copilot Theme, FreeCodeCamp Dark, Noctis, Night Owl, Theme 3.1, GitHub Theme, Material Theme, Great Icons, Material Icon/Product Icons, VSCode Icons, Icon Fonts, Color Tag Name, Colorize, Peacock (cores de janela).
- **Utilidades e produtividade (~51):** Bookmarks, Todo Tree, Guides, Rainbow CSV, CodeSnap, Terminal Commands, Toggle Hidden, PonyTail, PowerShell, Spell Checker (3 idiomas), Playwright, Edge DevTools, REST/Thunder clients, e demais extensões editoriais (ver Apêndice A).

> A contagem total é de **176 extensões** segundo `code --list-extensions --show-versions`; o Apêndice A reproduz a lista exata.

---

## 7. Referência local de versões e comandos

### 7.1 Versões instaladas

| Componente | Versão | Caminho |
|---|---|---|
| Obsidian | 1.15.0.0 | `C:\Users\user\AppData\Local\Programs\obsidian\Obsidian.exe` |
| Graphify CLI | 0.9.124 | `C:\Users\user\.local\bin\graphify.exe` |
| CodeGraph CLI | 1.6.7 | `C:\Users\user\AppData\Roaming\npm\codegraph.ps1` |
| Node.js | v22.23.2 | PATH global |
| Python | 3.14.7 | PATH global |
| Git | 2.56.0.windows.1 | PATH global; credential helper `manager` |
| VS Code | Extensões em `%USERPROFILE%\.vscode\extensions` | `code --list-extensions --show-versions` |

### 7.2 Comandos úteis no dia a dia

```powershell
# Graphify
graphify --help
graphify . --update                          # rebuild incremental do grafo local
graphify query "como o componente X se conecta a Y"
graphify path "AuthModule" "Database"
graphify explain "index.js"
graphify install --platform agents           # deixa o skill visível a frameworks genéricos

# CodeGraph
codegraph status
codegraph explore "fluxo de login e permissões"
codegraph query "nomeDaFuncao"
codegraph files
codegraph upgrade

# Obsidian
# Abrir o vault: C:\Users\user\Documents\Brain (registrado como vault aberto no obsidian.json)
# Plugin 3D Graph instalado em .obsidian\plugins\3d-graph mas não habilitado (community-plugins.json = [])
```

### 7.3 Pastas-chave

| Caminho | Conteúdo |
|---|---|
| `C:\Users\user\Documents\Brain` | Vault Obsidian principal (5.423 `.md`) |
| `C:\Users\user\Documents\Brain\05-Projetos\*-graph` | 11 sub-vaults com `graph.canvas` |
| `C:\Users\user\Documents\Catalogo-Placetech\.codegraph` | Índice SQLite do CodeGraph |
| `C:\Users\user\.claude\skills` | 88 skills do Claude Code |
| `C:\Users\user\.kilo\skills` | 390 skills do Kilo Code |
| `C:\Users\user\.agents\skills` | 55 skills compartilhados (Azure + superpowers + visual) |
| `%APPDATA%\Code\User\settings.json` | Config do VS Code (108 linhas) |

---

## 8. Fontes públicas

**Obsidian**

- Site oficial: https://obsidian.md/
- Graph view (ajuda oficial): https://obsidian.md/help/plugins/graph
- Preços e serviços: https://obsidian.md/pricing
- Referência geral (Wikipedia): https://en.wikipedia.org/wiki/Obsidian_(app)
- Review com uso de Graph View e Canvas: https://geekflare.com/software/obsidian-review/

**Graphify**

- Repositório: https://github.com/Graphify-Labs/graphify
- Skill oficial (uso e flags): https://raw.githubusercontent.com/Graphify-Labs/graphify/v8/graphify/skill.md
- Documentação: https://docs.graphify.com/ · Site: https://graphify.com/
- PyPI: https://pypi.org/project/graphifyy/
- Artigo explicativo (parte 2 da KB): https://zharconsulting.com/contents/ai/llm/knowledge-base---part-2---graphify
- Curso em PT-BR (Graphify + Obsidian): https://inematds.github.io/segundo-cerebro/en/curso/trilha2/
- Comparativo com CodeGraph e outros: https://ai.dosa.dev/blog/code-knowledge-graph-tools-ai-coding-agents

**CodeGraph**

- Repositório: https://github.com/colbymchenry/codegraph
- Site/documentação: https://colbymchenry.github.io/codegraph/
- Análise técnica (tekkix): https://tekkix.com/articles/ai/2026/05/codegraph-a-code-graph-for-claude-code-to-rep
- Visão geral em russo (comandos MCP): https://ai-ping.ru/article/codegraph-graf-koda-dlya-ii-agentov
- Tradução do README (fluxo Windows/PowerShell): https://rudaks.tistory.com/entry/CodeGraph-번역-Pre-indexed-code-knowledge-graph-for-Claude-Code-Codex-Gemini-Cursor-OpenCode-AntiGravity-Kiro-and-Hermes-Agent

**Contexto da máquina**

- Dados locais coletados diretamente dos diretórios e CLIs listados na Seção 7 (10/12/2026); contagens derivadas de varredura dos diretórios `Documents`, `.claude`, `.kilo`, `.agents`, `.continue`, `.codex`, `.superpowers` e do diretório de extensões do VS Code.

---

## Apêndice A — Lista completa das 176 extensões do VS Code

```text
adpyke.codesnap@1.3.4
adrianwilczynski.libman@1.0.1
adrianwilczynski.terminal-commands@1.0.5
adrianwilczynski.toggle-hidden@1.0.2
ahmadawais.shades-of-purple@7.3.6
alefragnani.bookmarks@14.2.0
anbuselvanrocky.bootstrap5-vscode@0.5.0
andrewm098.onelight-pro@1.0.1
andys8.jest-snippets@2.0.1
anthropic.claude-code@2.1.341
babobski.bootstrap-5-snippets@0.2.0
batisteo.vscode-django@1.15.0
be5invis.vscode-custom-css@7.5.1
benjaminbenais.copilot-theme@1.1.0
bradlc.vscode-tailwindcss@0.16.0
burkeholland.simple-react-snippets@1.2.8
ceciljacob.code-plus-theme@1.28.0
chakrounanas.turbo-console-log@3.30.1
christian-kohler.npm-intellisense@1.4.5
christian-kohler.path-intellisense@2.10.0
chrmarti.regex@0.6.0
codeflow-studio.claude-code-extension@0.1.10
coderfoundry.bootstrap-5-snippets-by-coder-foundry@1.2.1
codezombiech.gitignore@0.10.0
compulim.compulim-vscode-closetag@1.2.0
continue.continue@2.0.0
cristianadamo.mojo@0.0.2
crozzo.the-powerful-bootstrap@1.2.4
davidanson.vscode-markdownlint@0.63.1
daylerees.rainglow@1.5.2
dbaeumer.vscode-eslint@3.0.34
diegosouzapw.omnicopilot@1.5.4
doggy8088.netcore-extension-pack@1.10.0
donjayamanne.githistory@0.6.20
donjayamanne.python-environment-manager@1.2.7
donjayamanne.python-extension-pack@1.7.0
dracula-theme.theme-dracula@2.25.1
dsznajder.es7-react-js-snippets@4.4.3
dudemelo.php-essentials@2.0.1
eamodio.gitlens@19.7.0
ecmel.vscode-html-css@2.1.0
emmanuelbeziat.vscode-great-icons@2.1.125
esbenp.prettier-vscode@12.4.0
evaanchowdhry.opencodex-agent@0.3.0
figma.figma-vscode-extension@0.4.8
formulahendry.code-runner@0.12.2
freecodecamp.freecodecamp-dark-vscode-theme@1.0.0
genieai.chatgpt-vscode@0.0.13
ghaschel.vscode-angular-html@2.13.2
github.github-vscode-theme@6.3.5
github.vscode-github-actions@0.32.3
github.vscode-pull-request-github@0.186.0
gruntfuggly.todo-tree@0.0.226
hansuxdev.bootstrap5-snippets@1.2.5
hbenl.vscode-test-explorer@2.22.1
hex-ci.stylelint-plus@2.2.2
himel.react-bootstrap4@1.1.0
humao.rest-client@0.25.1
idleberg.icon-fonts@2.5.4
ign97.fuse-vscode@0.0.1
infeng.vscode-react-typescript@1.3.1
jmrog.vscode-nuget-package-manager@1.1.6
johnpapa.angular-essentials@22.0.1
johnpapa.vscode-peacock@4.3.4
justinmahar.react-bootstrap-snippets@2.1.6
jvitor83.types-autoinstaller@2.4.0
jzmstrjp.color-the-tag-name@0.24.0
kamikillerto.vscode-colorize@0.17.1
karsten7.mojo-vscode@1.0.3
kevinrose.vsc-python-indent@1.21.0
kilocode.kilo-code@7.8.40
lightyen.tailwindcss-intellisense-twin@3.0.0
liviuschera.noctis@10.43.3
lsadam0.reactflowsnippets@0.2.17
magicstack.magicpython@1.1.0
mechatroner.rainbow-csv@3.24.1
meteorstudio.cursorcode@0.2.1
miladfathy.css-snippet-complate@0.0.7
mohd-akram.vscode-html-format@0.1.6
mongodb.mongodb-vscode@1.16.1
mrmlnc.vscode-csscomb@5.3.2
ms-azuretools.vscode-azure-github-copilot@1.0.256
ms-azuretools.vscode-azure-mcp-server@3.0.53
ms-azuretools.vscode-azureresourcegroups@0.13.3
ms-azuretools.vscode-containers@2.5.3
ms-ceintl.vscode-language-pack-pt-br@1.148.2026120321
ms-dotnettools.csdevkit@11.12.10
ms-dotnettools.csharp@11.10.7
ms-dotnettools.vscode-dotnet-runtime@3.1.0
ms-edgedevtools.vscode-edge-devtools@2.1.14
ms-mssql.data-workspace-vscode@0.6.3
ms-mssql.mssql@1.44.1
ms-mssql.sql-bindings-vscode@0.4.1
ms-mssql.sql-database-projects-vscode@1.6.2
ms-playwright.playwright@1.1.19
ms-python.debugpy@2026.6.0
ms-python.flake8@2026.8.0
ms-python.isort@2026.8.0
ms-python.python@2026.14.0
ms-python.vscode-pylance@2026.4.1
ms-python.vscode-python-envs@1.46.0
ms-vscode-remote.remote-wsl@1.104.7
ms-vscode.powershell@2025.4.0
ms-vscode.test-adapter-converter@0.2.1
ms-vscode.vscode-chat-customizations-evaluations@1.0.9
ms-vscode.vscode-typescript-next@6.0.20260416
ms-windows-ai-studio.windows-ai-studio@1.6.24
nick-lvov-dev.typescript-explicit-types@0.0.9
nishikanta12.bootstrap5snippets@2.1.1
njpwerner.autodocstring@0.6.1
nrwl.angular-console@18.101.1
nucllear.vscode-extension-auto-import@1.4.3
oderwat.indent-rainbow@8.4.0
ollama.ollama@0.0.14
openai.chatgpt@26.1204.51411
openai.codex-audio@26.1204.51411
pflannery.vscode-versionlens@1.30.0
pkief.material-icon-theme@5.37.0
pkief.material-product-icons@1.7.1
pmneo.tsimporter@2.0.1
prarysoft.tokenlens-copilot-insights@0.1.0
primafuture.open-php-html-js-in-browser@2.5.0
pustelto.bracketeer@1.3.1
rangav.vscode-thunder-client@3.2.7
rctay.karma-problem-matcher@1.0.1
redhat.java@1.55.0
retsam19.typescript-types-view@0.3.2
riazxrazor.html-to-jsx@0.0.1
ritwickdey.liveserver@5.7.10
rocketseat.rocketseatreactjs@3.0.2
rocksetinc.rockset-vscode@0.6.3
rodrigovallades.es7-react-js-snippets@1.9.3
roerohan.mongo-snippets-for-node-js@1.3.12
rvest.vs-code-prettier-eslint@6.0.0
saoudrizwan.claude-dev@4.1.28
sburg.vscode-javascript-booster@14.0.1
sdras.night-owl@2.1.1
shailen.netlify@1.6.3
sidthesloth.html5-boilerplate@1.1.1
simonsiefke.svg-preview@2.8.3
simontest.simontest@1.9.10
spywhere.guides@0.9.3
standard.vscode-standard@2.1.3
streetsidesoftware.code-spell-checker@4.10.0
streetsidesoftware.code-spell-checker-portuguese@2.0.4
streetsidesoftware.code-spell-checker-portuguese-brazilian@2.2.4
suming.react-proptypes-generate@1.7.6
swumplurd.bootstrap-5-snippets-extension@1.4.0
tal7aouy.theme@3.1.0
tanming363.bootstrap-v4@2.0.0
thekalinga.bootstrap4-vscode@6.1.0
ue.alphabetical-sorter@2.0.1
usernamehw.errorlens@3.30.0
vmware.vscode-boot-dev-pack@0.2.2
vmware.vscode-spring-boot@2.5.0
volvo-antoniacanizares.ponytail-vscode@1.2.0
vscjava.migrate-java-to-azure@1.24.26091501
vscjava.vscode-gradle@3.19.0
vscjava.vscode-java-debug@0.60.0
vscjava.vscode-java-dependency@0.27.7
vscjava.vscode-java-pack@0.31.1
vscjava.vscode-java-test@0.46.0
vscjava.vscode-maven@0.45.3
vscjava.vscode-spring-boot-dashboard@0.14.0
vscjava.vscode-spring-initializr@0.12.1
vscode-icons-team.vscode-icons@13.0.0
wallabyjs.quokka-vscode@1.0.771
wcwhitehead.bootstrap-3-snippets@1.0.0
wholroyd.jinja@0.0.10
wilfison.haml-boostrap@1.2.0
wix.glean@5.2.2
xabikos.reactsnippets@2.4.0
yatki.vscode-surround@1.5.0
zaczero.bootstrap-v4-snippets@1.1.3
zhuangtongfa.material-theme@3.20.7
zignd.html-css-class-completion@1.20.0
```

---

*Relatório gerado automaticamente a partir de varredura local (10/12/2026) e documentação pública das ferramentas. Os endereços dos repositórios e as versões podem mudar; confira nas fontes da Seção 8.*

---

## Apêndice B — Arquivos de dados complementares

| Arquivo | Descrição |
|---|---|
| `vscode-extensions.txt` | Saída crua de `code --list-extensions --show-versions` (176 extensões no formato `id@versão`) |
| `skills-inventory.csv` | Varredura de todas as raízes de skills: colunas `root`, `root_path`, `skill`, `description` (610 registros) |
| `documents-md-inventory.csv` | Arquivos `.md` de `Documents` com `relative_path`, `bytes` e `modified` (5.872 registros; exclui `node_modules`, `.venv`, `.git`, `.codegraph` e caches de build) |

> Observação: os arquivos binários dos projetos (banco SQLite do CodeGraph, `graph.json` grandes, `node_modules`, código-fonte) **não** foram enviados por conterem código e dados de negócio; os CSVs preservam apenas metadados de inventário. Se algum desses artefatos específicos precisar de upload, basta indicar a pasta/arquivo.

---

## Apêndice C — Artefatos do Graphify e CodeGraph (enviados em `data/`)

### C.1 Graphify — `data/graphify/<projeto>/`

| Projeto | Origem local | Conteúdo mantido | Tamanho |
|---|---|---|---:|
| `api-firebird` | `Documents\api-firebird\graphify-out` | `graph.json`, `manifest.json`, `.graphify_analysis.json` | 0,03 MB |
| `base-de-dados-teste` | `Documents\base de dados de teste\graphify-out` | `graph.json`, `manifest.json`, `.graphify_analysis.json` | 0,18 MB |
| `PDV-Cafe` | `Documents\PDV-Cafe\graphify-out` | `graph.json`, `manifest.json`, `.graphify_analysis.json` | 2,18 MB |
| `PDV-Generico` | `Documents\Pessoal\PDV-Generico\graphify-out` | `graph.json`, `manifest.json`, `.graphify_analysis.json` | 2,12 MB |
| `PDV-Simples` | `Documents\Pessoal\PDV-Simples\graphify-out` | `graph.json`, `manifest.json`, `.graphify_analysis.json` | 0,24 MB |
| `brain-core` | `Documents\Brain\core\graphify-out` | `graph.json` | 2,46 MB |
| `gstack-graph` | `Brain\05-Projetos\gstack-graph\source\graphify-out` | `graph.json` (36,9 MB), `graph.html`, `GRAPH_REPORT.md`, `manifest.json`, `.graphify_analysis.json`, `.graphify_build.json` | 39,31 MB |
| `meucaminho-graph` | `Brain\05-Projetos\MeuCaminho-graph\source\graphify-out` | `graph.json`, `graph.html`, `GRAPH_REPORT.md` | 0,81 MB |

Regra de cópia: mantidos `graph.json`, `manifest.json`, `.graphify_analysis.json`, `.graphify_build.json`, `graph.html` e `GRAPH_REPORT.md`; **excluídos** `cache/` (cache AST por arquivo), `.graphify_partition_cache.json`, arquivos `.gfy-*.tmp` e marcadores `.pid` — todos regeneráveis por `graphify --update`.

### C.2 CodeGraph — `data/codegraph/Catalogo-Placetech/`

| Arquivo | Descrição |
|---|---|
| `codegraph.db` | Banco SQLite principal (8,61 MB) |
| `codegraph.db-wal` | Write-ahead log do SQLite (7,85 MB) |
| `codegraph.db-shm` | Shared memory do SQLite (32 KB) |
| `daemon.log` | Log do daemon de sincronização automática |
| `status.txt` | Saída de `codegraph status`: **232 arquivos, 2.108 nós, 4.913 arestas**; backend `node:sqlite`, journal `wal`; tipos: 737 funções, 506 constantes, 375 imports, 213 arquivos, 124 variáveis, 103 rotas, 31 métodos, 8 classes, 5 campos, 3 namespaces |
| `files.txt` | Saída de `codegraph files`: árvore dos 232 arquivos indexados com contagem de símbolos |

Excluídos: `daemon.pid` e `writer.pid` (processos efêmeros).

---

## Apêndice D — Conjunto prioritário para uso imediato (10/12/2026)

### D.1 Grafos que alimentam o PR de hoje (vaults no Obsidian `Brain`)

| Vault | Notas `.md` | Canvas | Conteúdo commitado |
|---|---:|:---:|---|
| `ERPConstrutora-graph` (ConstruERP) | 567 | 1 | `vaults/ERPConstrutora-graph/` (notas + `graph.canvas`); manifesto de export (737 entradas) em `data/obsidian-exports/` |
| `pdv-cafe-graph` (PDV Café) | 1.244 | 1 | `vaults/pdv-cafe-graph/`; `data/graphify/PDV-Cafe/graph.json` (2,12 MB); manifesto (2.044 entradas) |
| `Restaurante-PDV-graph` | 579 | 1 | `vaults/Restaurante-PDV-graph/`; manifesto (949 entradas) |

Observação: a pasta `.obsidian/` (estado local da interface e cache) não foi copiada; todas as notas `.md` e o `graph.canvas` de cada vault estão versionados em `vaults/`. O `graph.json` do ERPConstrutora e do Restaurante não foi preservado em disco após a exportação; para regenerar, rode `graphify <pasta-do-repositorio> --obsidian` na origem e o `graph.json` gerado pode ser commitado em `data/graphify/`.

Uso: abrir o vault localmente no Obsidian (Graph view / `graph.canvas`) ou alimentar o agente com as notas e, quando existir, o `graph.json` via `graphify query "<pergunta>"`, `graphify path "A" "B"` e `graphify explain "<simbolo>"`.

### D.2 CodeGraph — índice do Catalogo-Placetech

- `data/codegraph/Catalogo-Placetech/codegraph.db` (8,61 MB) + WAL/SHM + `daemon.log`; `status.txt`: **232 arquivos, 2.108 nós, 4.913 arestas**; `files.txt`: árvore dos arquivos indexados.
- Comandos no projeto: `codegraph explore "<tarefa>"`, `codegraph node <simbolo>`, `codegraph files`, `codegraph status`.

### D.3 Skills selecionadas — `skills-selecionadas/`

| Skill | Origem | Quando usar |
|---|---|---|
| `verification-before-completion` | agents | Só declarar pronto com evidência (comandos que provam o resultado) |
| `systematic-debugging` | agents | Depuração sistemática antes de propor qualquer correção |
| `test-driven-development` | agents | Implementar com TDD (vermelho–verde–refatorar) |
| `writing-plans` | agents | Escrever plano multietapas antes de tocar no código |
| `executing-plans` | agents | Executar o plano já escrito na sessão atual |
| `grill-me` (pt-BR) | agents | Interroga o plano uma pergunta por turno antes de implementar |
| `requesting-code-review` | agents | Pede review ao concluir feature ou mudança maior |
| `receiving-code-review` | agents | Recebe feedback com rigor técnico, sem obediência cega |
| `security-review` | agents | Checklist: autenticação, entrada de dados, segredos, pagamentos |
| `brainstorming` | agents | Explora requisitos e design antes de criar algo novo |
| `dispatching-parallel-agents` | agents | Dispara 2+ tarefas independentes sem estado compartilhado |
| `review` | claude | Review de diff local, branch ou PR |
