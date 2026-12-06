# 03 — Requisitos do Software

> Reconstrução de requisitos baseada no commit `c865658114970927df95ce3baa7ae99e833a2ab4` (10/11/2026) / branch `main`. Evidências marcadas como **[E#]**.

## 1. Requisitos Funcionais

* **RF01 — Execução de coleta por município:** O sistema deve coletar diários oficiais de um município a partir do site publicador, executando um *spider* pelo nome (`scrapy crawl <nome>`). **[E1, E2]**
* **RF02 — Filtragem por intervalo de datas:** O sistema deve permitir limitar o período da coleta pelos argumentos `start_date` e `end_date` (`AAAA-MM-DD`); se `end_date` for omitido, deve usar a data atual. **[E1, E2, E3]**
* **RF03 — Armazenamento e exportação de metadados:** O sistema deve salvar os diários coletados e seus metadados (diretório `data` e modelo de banco de dados), podendo exportar uma tabela CSV com `-o`. **[E1, E3, E4, E5]**
* **RF04 — Validação de esquema e código IBGE:** O sistema deve validar os dados coletados contra um esquema JSON e associar cada município ao seu código territorial do IBGE. **[E5, E6, E7]**

| ID | Descrição resumida | Evidência no código / documentação |
| :--- | :--- | :--- |
| **RF01** | Coleta por município via `scrapy crawl <nome>` | `README.md` ("Como executar"); `gazette/spiders/` por UF (ex.: `gazette/spiders/mg/mg_contagem.py`) e `BaseGazetteSpider` (`gazette/spiders/base/__init__.py`). |
| **RF02** | Limite de período (`start_date` e `end_date`) | `README.md` ("Dicas de execução" / "Limite de data"); `BaseGazetteSpider` (`gazette/spiders/base/__init__.py`) e `GazetteDateFilteringPipeline` (`gazette/pipelines.py`). |
| **RF03** | Salvamento em `data`, banco SQL e CSV (`-o`) | `README.md` ("Tabela de raspagem"); `CONTRIBUTING.md`; `GazetteItem` (`gazette/items.py`), `QueridoDiarioFilesPipeline`, `SQLDatabasePipeline` (`gazette/pipelines.py`) e `gazette/database/models.py`. |
| **RF04** | Validação contra esquema JSON e tabela IBGE | `CONTRIBUTING.md` ("Validando raspagens"); arquivos em `gazette/resources/` e configuração `SPIDERMON_VALIDATION_SCHEMAS` / `ItemValidationPipeline` em `gazette/settings.py`. |

## 2. Requisitos Não Funcionais

* **RNF01 (Manutenibilidade / Extensibilidade):** Novos municípios que utilizam o mesmo sistema de publicação devem ser adicionados com pouco código, herdando de *spiders* base. **[E2, E5]**
* **RNF02 (Manutenibilidade / Padronização):** Todo código deve seguir estilo único (Black e isort); a integração contínua (CI) deve falhar quando o código estiver mal formatado. **[E5, E8, E9]**
* **RNF03 (Qualidade / Testabilidade):** Contribuições devem passar por testes automatizados e por checklist de Pull Request (modelo de código, campos obrigatórios e arquivos de coleta-teste). **[E1, E5, E9, E10]**
* **RNF04 (Portabilidade / Reprodutibilidade):** O ambiente de desenvolvimento deve ser reproduzível em Linux e Windows (nativo ou WSL), com versão de Python e dependências gerenciadas pelo `uv`. **[E1, E5, E11]**

| ID | Categoria | Evidência no código / documentação |
| :--- | :--- | :--- |
| **RNF01** | Manutenibilidade / Extensibilidade | `CONTRIBUTING.md` (label `spider-base` e "município replicado"); classes base em `gazette/spiders/base/` e *spiders* individuais simplificadas em `gazette/spiders/`. |
| **RNF02** | Manutenibilidade / Padronização | `CONTRIBUTING.md` ("Formatação automática de código"); `.pre-commit-config.yaml`, `.isort.cfg`, `Makefile` na raiz e workflows em `.github/workflows/`. |
| **RNF03** | Qualidade / Testabilidade | Badge `Run tests` no `README.md`; `.github/pull_request_template.md`, workflows de teste em `.github/workflows/` e seção "Revisão de raspadores" do `CONTRIBUTING.md`. |
| **RNF04** | Portabilidade / Reprodutibilidade | `README.md` ("Ambiente de desenvolvimento"); `CONTRIBUTING.md` ("Em Linux/Em Windows"); `querido_diario_raspadores/pyproject.toml` e `querido_diario_raspadores/uv.lock`. |

## 3. Histórias de Usuário e Cenários de Teste

### HU01 — Geração de esqueleto de raspador via template

> **Como** pessoa contribuidora, **quero** gerar um esqueleto de raspador a partir de um template, **para** começar já no padrão do projeto.

* **Cenário 1 (Caminho feliz):**
  * **Dado que** estou em `querido_diario_raspadores` com o ambiente instalado,
  * **Quando** executo `uv run scrapy genspider -t qdtemplate <uf_municipio> <url>`,
  * **Então** um arquivo `<uf_municipio>.py` é criado em `gazette/spiders/` com a estrutura básica preenchida.
* **Cenário 2 (Fora do padrão de nomenclatura):**
  * **Dado que** o nome ou pasta do *spider* não segue o padrão `gazette/spiders/<uf>/<uf>_<nome_do_municipio>.py` (minúsculas e sem acentos),
  * **Quando** abro o PR,
  * **Então** o erro é identificado na revisão pelo checklist do `CONTRIBUTING.md` antes do merge.

### HU02 — Limite de período na raspagem

> **Como** pessoa contribuidora, **quero** limitar o período da raspagem, **para** testar meu *spider* rapidamente sem baixar todo o histórico.

* **Cenário 1 (Intervalo completo informado):**
  * **Dado que** o *spider* `ba_acajutiba` existe,
  * **Quando** executo `scrapy crawl ba_acajutiba -a start_date=2024-01-01 -a end_date=2024-01-31`,
  * **Então** apenas diários entre as duas datas são coletados.
* **Cenário 2 (Omissão de `end_date`):**
  * **Dado que** informo apenas `start_date`,
  * **Quando** executo a coleta,
  * **Então** `end_date` assume automaticamente a data atual de execução.

### HU03 — Checklist padronizado de revisão no PR

> **Como** pessoa revisora, **quero** um checklist padronizado no PR, **para** avaliar de forma objetiva se um raspador está pronto.

* **Cenário 1 (Exibição do template de PR):**
  * **Dado que** abri um PR de raspador,
  * **Quando** o PR é criado,
  * **Então** o template (`.github/pull_request_template.md`) com a lista de validações é exibido para preenchimento.
* **Cenário 2 (Falha de formatação na CI):**
  * **Dado que** o código não está formatado conforme Black/isort,
  * **Quando** a CI roda,
  * **Então** o build falha e o PR não pode ser aprovado.

### HU04 — Acompanhamento da saída da coleta em tabela

> **Como** mantenedor(a), **quero** acompanhar a saída da coleta em tabela, **para** entender como o raspador está se comportando.

* **Cenário 1 (Coleta com itens retornados):**
  * **Dado que** executo um *spider* com `-o municipio.csv`,
  * **Quando** a coleta termina,
  * **Então** o CSV lista os diários coletados e seus metadados.
* **Cenário 2 (Coleta sem itens — falha silenciosa):**
  * **Dado que** o site do município mudou ou não há edições no período e o *spider* não encontra diários,
  * **Quando** a coleta termina,
  * **Então** o arquivo CSV fica vazio e o log do Scrapy/Spidermon registra 0 itens coletados (`finish_reason: finished` ou erro de parsing).

## Índice de evidências

| ID | Artefato / Fonte | Local no repositório |
| :--- | :--- | :--- |
| **E1** | Documentação de execução, ambiente e badges | `README.md` |
| **E2** | Spiders por UF e classe base | `gazette/spiders/base/__init__.py` e `gazette/spiders/mg/mg_contagem.py` |
| **E3** | Filtragem de datas, download e banco | `gazette/pipelines.py` |
| **E4** | Estrutura de item e modelos SQL | `gazette/items.py` e `gazette/database/models.py` |
| **E5** | Guia de contribuição e revisão | `CONTRIBUTING.md` |
| **E6** | Tabelas IBGE e esquemas JSON | `gazette/resources/` |
| **E7** | Configurações Scrapy e Spidermon | `gazette/settings.py` |
| **E8** | Hooks e regras de formatação | `.pre-commit-config.yaml`, `.isort.cfg` e `Makefile` |
| **E9** | Workflows de testes e estilo na CI | `.github/workflows/` |
| **E10** | Checklist obrigatório de Pull Request | `.github/pull_request_template.md` |
| **E11** | Gerenciamento de dependências com `uv` | `querido_diario_raspadores/pyproject.toml` e `querido_diario_raspadores/uv.lock` |
