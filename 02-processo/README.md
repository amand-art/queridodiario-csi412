# 02 — Processo de Desenvolvimento

> Investigação baseada no commit `c865658114970927df95ce3baa7ae99e833a2ab4` (10/11/2026) / branch `main`. Evidências marcadas como **[E#]**.

## 1. Modelo de desenvolvimento

O projeto é hospedado no GitHub e mantido pela **Open Knowledge Brasil (OKBR)** com forte participação de comunidade voluntária. O desenvolvimento ocorre de forma distribuída e assíncrona na branch `main`, com integração via Pull Requests, revisão padronizada pelos mantenedores e comunicação/mentoria de apoio no Discord **[E6]**.

## 2. Versionamento e entregas

* **Ausência de releases versionadas:** Na investigação realizada, o repositório não utiliza releases empacotadas por versão semântica; a evolução ocorre por **merges contínuos na branch `main`** (ex.: commit `c865658`) **[E1]**, com organização do trabalho apoiada por quadros e *milestones*.
* **Entregas por município:** Cada novo raspador ou ajuste entra como um incremento independente na base, permitindo escalar a cobertura sem interromper os municípios já operacionais **[E3]**.

### 2.1 Marcos relevantes da evolução do software

A análise do histórico de commits e Pull Requests no GitHub evidencia três marcos importantes na trajetória do projeto:

1. **Criação dos spiders base e template `qdtemplate` (`fd64fbe`, em 2020) — Padronização e Reuso [E2]:**
   * Introdução do módulo de classes base (`gazette/spiders/base/`, como `BaseGazetteSpider` e `BaseSistemaSpider`) e do template `qdtemplate`.
   * Permitiu integrar dezenas de municípios que utilizam o mesmo portal publicador reaproveitando uma mesma classe-pai.
2. **Expansão incremental por municípios (ex.: PR `#354` / commit `02364e2`) — Escala rumo aos 5.570 municípios [E3]:**
   * Adoção de entregas isoladas organizadas por UF (`gazette/spiders/<uf>/`), frequentemente agrupadas em lotes pequenos (5 a 10 cidades), avançando gradualmente em direção à cobertura nacional.
3. **Modernização de ferramentas e resposta a bloqueios (`f9be6f3` e `c865658`, em 2026) — Manutenibilidade e Operação [E4, E1]:**
   * Migração do gerenciamento de ambiente de `venv + pip` para `uv + pyproject.toml` dentro de `querido_diario_raspadores` (`f9be6f3`), padronizando a reprodutibilidade do ambiente em Linux e Windows.
   * Manutenção contínua diante de quebras externas causadas por mudanças em portais de prefeituras e bloqueios de Cloudflare (como observado em `c865658`).

## 3. CI/CD e automação (GitHub Actions) [E5]

| Artefato / Fluxo | O que faz |
| :--- | :--- |
| Workflows em `.github/workflows/` | Executam a suíte de testes automatizados (badge *Run tests* no `README.md`) e validam a formatação de código (Black e isort) em Pull Requests. |
| `.github/pull_request_template.md` | Padroniza o checklist obrigatório de revisão dos PRs (modelo de código, campos obrigatórios e arquivos de coleta-teste). |

## 4. Práticas de qualidade de código [E6, E7]

* **Formatação automática obrigatória:** Uso de **Black**, **isort** e ganchos de **`pre-commit`** (`.pre-commit-config.yaml`, `.isort.cfg` e `Makefile` na raiz); o build na CI falha quando o código está fora do padrão.
* **Convenção estrita de nomenclatura:** Os raspadores seguem o padrão `gazette/spiders/<uf>/<uf>_<nome_do_municipio>.py` (em minúsculas e sem acentos).
* **Testes e validação de dados:** Testes automatizados com `pytest` (`uv run pytest`) e validação dos itens coletados contra esquemas JSON e tabela IBGE (`gazette/resources/`) via Spidermon (`SPIDERMON_VALIDATION_SCHEMAS`).
* **Documentação guiada:** O `CONTRIBUTING.md` detalha o passo a passo de configuração de ambiente, criação de spiders, validação de raspagens e revisão.

## 5. Fluxo de contribuição [E6]

1. **Jornada guiada de entrada:** O `CONTRIBUTING.md` orienta o contribuidor voluntário em uma progressão de complexidade: município replicado → município individual → sistema replicável → revisão.
2. **Geração via template:** Novos raspadores iniciam com o comando `uv run scrapy genspider -t qdtemplate <uf_municipio> <url>`.
3. **Submissão via Pull Request:** O contribuidor preenche o template de PR (`.github/pull_request_template.md`) com evidências da coleta-teste.
4. **Validação automática e revisão humana:** A CI verifica testes e formatação; em seguida, mantenedores revisam o código (com apoio e mentoria via Discord antes/durante o processo).

## 6. Análise crítica: relação com conceitos de processos de software

O Querido Diário não segue rigidamente um framework prescritivo completo (como Scrum, RUP ou Modelo Spotify), pois depende fortemente de contribuições voluntárias assíncronas. Ainda assim, suas práticas concretas se relacionam diretamente com conceitos estudados na disciplina:

* **Desenvolvimento Incremental:** Em vez de grandes entregas monolíticas no estilo **Cascata**, a cobertura cresce município a município (PRs de 5 a 10 cidades) **[E3]**, onde cada spider é um entregável isolado. *Limite:* a ausência de releases publicadas faz com que o incremento não seja empacotado em versões, ocorrendo por merge e deploy contínuo.
* **Reuso de Software:** O projeto pratica reuso arquitetural por herança com spiders base (`BaseGazetteSpider`, `BaseSistemaSpider`), geração por template (`qdtemplate`) e reutilização de tabela IBGE/esquemas em `gazette/resources/` **[E2]**. *Limite:* o reuso cria acoplamento externo com fornecedores de portais municipais — quando um fornecedor muda o site ou ativa bloqueios, o impacto atinge vários municípios simultaneamente **[E1]**.
* **Manifesto Ágil e Extreme Programming (XP):** Observam-se colaboração contínua com a comunidade, *software funcionando* como medida de progresso, resposta rápida a mudanças (manutenção em prioridade) e valorização de indivíduos e interações (Discord e mentoria na revisão), além de **integração contínua**, **testes automatizados** e **padronização de código** típicas de XP **[E5, E6, E7]**. *Limite:* não há cerimônias ágeis formais (como *sprints*, *daily standups* do Scrum ou *pair programming* contínuo), e o projeto depende de documentação extensa (`CONTRIBUTING.md`) para coordenar contribuidores assíncronos.

| Conceito | Onde aparece | Limites observados |
| :--- | :--- | :--- |
| **Desenvolvimento Incremental** | Cobertura cresce município a município (PRs de 5 a 10 cidades); meta gradual rumo aos 5.570. | Não há releases versionadas publicadas; a entrega se dá por merge e deploy contínuo na `main`. |
| **Reuso** | Spiders base (`BaseSistemaSpider`), template `qdtemplate`, tabela IBGE em `gazette/resources/`. | Depende de padrões de sites de terceiros; mudanças de fornecedor quebram vários municípios de uma vez. |
| **Manifesto Ágil / XP** | Colaboração comunitária, manutenção prioritária, CI com testes, Black/isort e revisão via PR. | Documentação extensa para onboarding assíncrono; sem cerimônias ágeis formais. |

## 7. Implicações para nossa intervenção (`06-implementacao`)

* Nossa evolução experimental será desenvolvida em **fork próprio** (`amand-art/querido-diario`), em branch dedicada (`feat/zero-items-alert`) integrada via Pull Request (`PR #1`) com revisão pelo outro integrante da dupla.
* Seguiremos as práticas reais do projeto: gerenciamento com `uv`, testes automatizados com `pytest` (`uv run pytest`) e implementação isolada via sinal do Scrapy (`signals.spider_closed`), evitando alterações nos spiders municipais existentes.

## Índice de evidências

| ID | Evidência | Local / Referência |
| :--- | :--- | :--- |
| **E1** | Commit mais recente analisado e impacto de bloqueios (Cloudflare) | Commit `c865658114970927df95ce3baa7ae99e833a2ab4` (10/11/2026) |
| **E2** | Criação do módulo de spiders base | Commit `fd64fbe` (2020) e `gazette/spiders/base/` |
| **E3** | Adição incremental de municípios | PR `#354` / commit `02364e2` |
| **E4** | Modernização para `uv` e `pyproject.toml` | Commit `f9be6f3` (2026) e `querido_diario_raspadores/pyproject.toml` |
| **E5** | Pipelines de CI e template de Pull Request | `.github/workflows/` e `.github/pull_request_template.md` |
| **E6** | Guia de contribuição, jornada guiada e revisão | `CONTRIBUTING.md` e `README.md` |
| **E7** | Padronização automática de estilo e ambiente | `.pre-commit-config.yaml`, `.isort.cfg`, `Makefile` e `uv.lock` |
