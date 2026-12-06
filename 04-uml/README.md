# 04 — UML e Compreensão do Sistema

> Modelagem baseada no código-fonte real do repositório (`querido_diario_raspadores`), commit `c865658114970927df95ce3baa7ae99e833a2ab4` (10/11/2026).

## 1. Diagramas Produzidos

### 1.1 Diagrama de Contexto
[./diagrama-contexto.png]

### 1.2 Diagrama de Pacotes
[./diagrama-pacotes.png]

### 1.3 Diagrama de Classes
[./diagrama-classes.png]

### 1.4 Diagrama de Atividades
[./diagrama-atividades.png]

### 1.5 Diagrama de Sequência
[./diagrama-sequencia.png]

## 2. Correspondências entre Diagramas e Código Real

| Elemento no Diagrama | Tipo UML | Arquivo / Módulo Concreto no Repositório |
| :--- | :--- | :--- |
| `BaseGazetteSpider` | Classe | `querido_diario_raspadores/gazette/spiders/base/__init__.py` |
| `MgContagemSpider` | Classe | `querido_diario_raspadores/gazette/spiders/mg/mg_contagem.py` |
| `GazetteItem` | Classe | `querido_diario_raspadores/gazette/items.py` |
| `GazetteDateFilteringPipeline` | Classe / Participante | `querido_diario_raspadores/gazette/pipelines.py` |
| `ItemValidationPipeline` | Classe / Participante | `querido_diario_raspadores/gazette/pipelines.py` (configurado em `gazette/settings.py`) |
| `QueridoDiarioFilesPipeline` | Classe / Participante | `querido_diario_raspadores/gazette/pipelines.py` |
| Pacote `spiders` | Pacote | Diretório `querido_diario_raspadores/gazette/spiders/` |
| Pacote `resources` | Pacote | Diretório `querido_diario_raspadores/gazette/resources/` (esquemas JSON e tabela IBGE) |
| Pacote `database` | Pacote | `querido_diario_raspadores/gazette/database/models.py` |
