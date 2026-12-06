## 1. Diagramas Produzidos

### 1.1 Diagrama de Contexto
<img src="./diagrama-contexto.png" alt="Diagrama de Contexto" />

### 1.2 Diagrama de Pacotes
<img src="./diagrama-pacotes.png" alt="Diagrama de Pacotes" />

### 1.3 Diagrama de Classes
<img src="./diagrama-classes.png" alt="Diagrama de Classes" />

### 1.4 Diagrama de Atividades
<img src="./diagrama-atividades.png" alt="Diagrama de Atividades" />

### 1.5 Diagrama de Sequência
<img src="./diagrama-sequencia.png" alt="Diagrama de Sequência" />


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
