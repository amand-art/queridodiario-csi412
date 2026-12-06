# 01 — Discovery: O que é o Querido Diário?

## 1. O que é o software?

O Querido Diário (`querido_diario_raspadores`) é o repositório responsável pela raspagem automatizada de diários oficiais municipais brasileiros a partir dos sites publicadores das prefeituras. O projeto coleta esses documentos dispersos e os estrutura com metadados padronizados para viabilizar acesso público e busca.

* Definição do próprio projeto: *"Diários oficiais brasileiros acessíveis a todos"* — descrição do repositório no GitHub (`README.md`, primeira seção).
* Versão analisada: Commit SHA `c865658114970927df95ce3baa7ae99e833a2ab4`, em 10/11/2026.

### O problema que o software resolve

Diários oficiais municipais são publicados em milhares de portais diferentes, cada um com sua própria estrutura HTML, formato de arquivo e regras de navegação, o que dificulta o acesso, o acompanhamento e a busca centralizada por cidadãos e pesquisadores. A meta declarada no `CONTRIBUTING.md` é cobrir todos os **5.570 municípios brasileiros**, reunindo essas publicações em uma base acessível.

### Como funciona (modelo de uso)

1. Cada município possui um *spider* dedicado em `gazette/spiders/<uf>/<uf>_<municipio>.py` (ou herda de uma classe base em `gazette/spiders/base/` para portais replicáveis).
2. A pessoa usuária ou mantenedora executa a coleta via linha de comando com `scrapy crawl <nome>` (podendo limitar o intervalo por `start_date` e `end_date` no formato `AAAA-MM-DD`).
3. O *spider* extrai os links e metadados dos diários no formato `GazetteItem` (`gazette/items.py`).
4. Os itens passam pelo pipeline do Scrapy (`gazette/pipelines.py`): filtragem por data (`GazetteDateFilteringPipeline`), validação contra esquema JSON e tabela IBGE (`ItemValidationPipeline`), download dos arquivos para o diretório `data` (`QueridoDiarioFilesPipeline`) e persistência no banco (`SQLDatabasePipeline`, modelos em `gazette/database/models.py`).
5. Opcionalmente, a execução pode exportar uma tabela CSV com os metadados coletados usando a flag `-o`.

## 2. Público-alvo e principais usuários

Público-alvo: jornalistas investigativos, pesquisadores acadêmicos, organizações de controle social (como a Transparência Internacional) e cidadãos interessados em transparência pública.

Principais usuários: pessoa contribuidora voluntária (desenvolvedores que criam e mantêm raspadores), mantenedor(a) da Open Knowledge Brasil (OKBR), pesquisador/jornalista e cidadão.

## 3. Principais funcionalidades

* **Spiders por município:** Raspadores organizados por unidade federativa (`gazette/spiders/<uf>/`) para coleta individual de cada prefeitura.
* **Spiders base para sistemas replicáveis:** Classes reutilizáveis em `gazette/spiders/base/` que permitem integrar dezenas de municípios que compartilham o mesmo sistema publicador com pouco código.
* **Coleta por intervalo de datas:** Filtragem por `start_date` e `end_date` (assumindo a data atual quando `end_date` é omitido).
* **Exportação e persistência de metadados:** Armazenamento dos diários em `data`, persistência em modelo SQL (`gazette/database/models.py`) e exportação tabular em CSV via `-o`.
* **Template de spider (`qdtemplate`):** Geração padronizada de esqueleto de novos raspadores com `uv run scrapy genspider -t qdtemplate`.
* **Validação automática de coleta:** Conferência dos dados raspados contra esquemas JSON e códigos territoriais do IBGE (`gazette/resources/`) via Spidermon (`ItemValidationPipeline`).

## 4. Tecnologias utilizadas

Linguagem: Python  
Framework de raspagem: Scrapy (com validação via Spidermon)  
Gerenciador de dependências e ambiente: `uv` (`pyproject.toml` e `uv.lock`)  
Qualidade e automação: `pre-commit`, Black, isort, Make e GitHub Actions  

## 5. Licença

**MIT License**

Declarada no arquivo `LICENSE.md` e sinalizada por *badge* no `README.md` do repositório.

**Implicação prática:** licença permissiva — permite uso, cópia, modificação, redistribuição e uso comercial, desde que o aviso de copyright e o texto da licença sejam mantidos.

## 6. Mantenedor e comunidade

O projeto é mantido pela **Open Knowledge Brasil (OKBR)** com apoio de uma comunidade voluntária e apoiadores (`README.md`), operando com revisão de Pull Requests, canais de comunicação (Discord) e documentação guiada de entrada (`CONTRIBUTING.md`).

## 7. Personas

### Persona 1 — Pessoa contribuidora voluntária (dev iniciante a intermediário)

* **Contexto:** Quer praticar Python e Scrapy enquanto contribui com projetos de *civic tech*.
* **Comportamento:** Segue a "jornada guiada" descrita no `CONTRIBUTING.md`: município replicado → município individual → sistema replicável → revisão.
* **Necessidade:** Ter padrões claros, template pronto (`qdtemplate`) e checklist objetivo para saber exatamente o que precisa entregar em um Pull Request.

**JTBD (Job to Be Done):** Quando quero contribuir com um projeto de impacto cívico sem muita experiência, quero adicionar o raspador de um município seguindo um padrão claro, para ter minha contribuição aceita e aprender no processo.

### Persona 2 — Mantenedor(a) da OKBR

* **Contexto:** Responsável por manter em produção centenas de raspadores que dependem de portais de prefeituras, os quais sofrem alterações ou bloqueios sem aviso.
* **Comportamento:** Executa coletas, monitora logs, realiza triagem de falhas e revisa Pull Requests enviados pela comunidade.
* **Necessidade:** Identificar rapidamente quando um raspador quebra e revisar contribuições de forma padronizada e automatizada.

**JTBD (Job to Be Done):** Quando o site de um município muda e o raspador quebra, quero identificar e corrigir rapidamente e revisar contribuições de forma padronizada, para que a coleta de diários continue completa e confiável.
