# 08 — Uso de Inteligência Artificial (`ia.md`)

> Registro de transparência do uso de Inteligência Artificial generativa durante a investigação, modelagem e implementação experimental. Nenhuma saída gerada por IA foi utilizada como evidência sem verificação direta no código-fonte.

## 1. Ferramentas Utilizadas

| Ferramenta | Finalidade no Trabalho |
| :--- | :--- |
| **Google Gemini (Web)** | Análise arquitetural, apoio à modelagem UML e estruturação documental. |
| **Gemini Code Assist (VS Code — modo Agente)** | Auxílio na codificação inicial da extensão `ZeroItemsAlertExtension` e dos testes unitários. |

## 2. Objetivo do Uso

* Compreender o funcionamento interno de sinais, *spiders* e *pipelines* do Scrapy no repositório `okfn-brasil/querido-diario`.
* Elaborar os cinco diagramas UML representativos do sistema atual (*as-is*).
* Estruturar a especificação da evolução proposta (MVP e análise de impacto).
* Gerar o esqueleto inicial da classe `ZeroItemsAlertExtension` e de sua suíte de testes unitários em `pytest`.

## 3. Principais Prompts Utilizados

1. **Compreensão e modelagem UML:**
   > *"Analise a estrutura do diretório querido_diario_raspadores e gere os 5 diagramas UML (Contexto, Pacotes, Classes, Atividades e Sequência) refletindo o código real."*
2. **Implementação da evolução e testes:**
   > *"Implemente a feature ZeroItemsAlertExtension conectada ao sinal scrapy.signals.spider_closed em gazette/extensions.py, registre em gazette/settings.py e crie testes unitários com pytest."*
3. **Revisão e documentação de impacto:**
   > *"Revise o diff do Pull Request #1 e formule a análise de impacto, implementação experimental e questões éticas alinhadas ao código desenvolvido."*

## 4. Resultados Utilizados vs. Resultados Descartados

### Resultados utilizados
* Estruturação dos 5 diagramas UML e da tabela de rastreabilidade entre elementos dos diagramas e arquivos concretos do projeto.
* Esqueleto da classe `ZeroItemsAlertExtension`, registro com prioridade `700` em `EXTENSIONS` (`gazette/settings.py`) e os 3 cenários de teste em `tests/test_extensions.py`.
* Revisão técnica do código antes do *merge* do Pull Request #1.

### Resultados descartados
* **Primeira versão do Diagrama de Atividades:** A IA inicialmente modelou o fluxo de contribuição/GitHub Actions; a dupla descartou essa abordagem após revisão crítica para modelar o fluxo real de execução em *runtime* (`scrapy crawl`).
* **Alertas para serviços externos no MVP:** Sugestões de envio automático de notificações para *webhooks* do Discord ou abertura automática de issues via API do GitHub foram descartadas para manter o MVP coeso, isolado e sem dependências externas.

## 5. Como as Informações Foram Verificadas

| Tipo de Informação | Forma de Verificação no Software Real |
| :--- | :--- |
| **Caminhos, classes e configurações** | Conferência manual pela dupla no código-fonte clonado de `okfn-brasil/querido-diario` (`BaseGazetteSpider`, `GazetteItem`, `StatsPersist`, `GazetteDateFilteringPipeline`, `ItemValidationPipeline`, `QueridoDiarioFilesPipeline`). |
| **Histórico e evidências de evolução** | Verificação direta dos hashes de commits (`c865658`, `fd64fbe`, `f9be6f3`) e Pull Requests no histórico do Git/GitHub. |
| **Código da extensão e testes** | Execução local da suíte de testes automatizados (`uv run pytest`) e inspeção arquivo por arquivo no *diff* do [PR #1](https://github.com/amand-art/querido-diario/pull/1). |
