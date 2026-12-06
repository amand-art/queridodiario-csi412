# 05 — A Evolução Proposta

> Proposta fundamentada em evidências coletadas na investigação do repositório (`02-processo` e `03-requisitos`).

## 1. Proposta de Evolução

* **Problema:** Quando o portal de uma prefeitura altera sua estrutura HTML, muda URLs de publicação ou ativa mecanismos de bloqueio, o raspador correspondente frequentemente finaliza a execução sem lançar exceções de rede, resultando em **0 itens coletados** com status aparente de conclusão normal (`finish_reason: finished`). Isso gera "quebras silenciosas" na coleta diária dos municípios.
* **Usuário afetado:** Mantenedor(a) da OKBR (Persona 2), responsável por monitorar e manter centenas de raspadores em produção.
* **Evidência:** Documentada na investigação do repositório (impacto de mudanças externas e bloqueios de Cloudflare no commit `c865658`) e na História de Usuário **HU04 – Cenário 2**, onde o encerramento sem diários coletados gera apenas um arquivo CSV vazio sem sinalização explícita de anomalia operacional.
* **Solução proposta:** Implementar uma extensão nativa do framework Scrapy (`ZeroItemsAlertExtension`) integrada ao ciclo de encerramento dos *spiders*. Ao finalizar uma coleta, a extensão consulta as estatísticas do crawler (`item_scraped_count`) e, caso nenhum diário válido tenha sido extraído em uma execução concluída normalmente (`reason == "finished"`), incrementa uma métrica dedicada nas estatísticas (`qd/zero_items_alert = 1`) e emite um log estruturado de severidade `WARNING` contendo o nome do *spider*, o código IBGE (`TERRITORY_ID`) e o intervalo de datas consultado (`start_date` e `end_date`).
* **Benefício esperado:** Reduzir o tempo de detecção de raspadores quebrados por mudanças nos sites das prefeituras, facilitando a triagem automatizada de logs e evitando lacunas prolongadas na base pública de diários oficiais.
* **Prioridade:** Alta — impacta diretamente a confiabilidade e a completude dos dados disponibilizados pela plataforma.

## 2. MVP (Produto Mínimo Viável)

### O que será desenvolvido
1. Classe `ZeroItemsAlertExtension` em `querido_diario_raspadores/gazette/extensions.py`, conectada ao sinal `scrapy.signals.spider_closed`.
2. Verificação automática do contador `item_scraped_count == 0` combinada ao motivo de encerramento `reason == "finished"`.
3. Registro do alerta estruturado via `spider.logger.warning(...)` (com fallback seguro via `getattr` para `TERRITORY_ID`, `start_date` e `end_date`) e marcação da estatística `qd/zero_items_alert = 1`.
4. Registro da extensão em `EXTENSIONS` no arquivo `querido_diario_raspadores/gazette/settings.py` (prioridade `700`) e suíte de testes unitários em `querido_diario_raspadores/tests/test_extensions.py`.

### Qual valor será entregue
Visibilidade imediata nos logs de execução e nas estatísticas finais do Scrapy sempre que um município encerrar uma coleta sem retornar diários, eliminando a necessidade de inspeção manual de arquivos CSV vazios.

### O que ficará fora do MVP
1. Integração com APIs externas de notificação (abertura automática de Issues no GitHub, envio de mensagens no Discord/Slack ou disparo de e-mails).
2. Consulta histórica ao banco de dados para diferenciar municípios sem publicação em fins de semana/feriados de quebras reais de layout.

### Justificativa das escolhas
Focar o MVP na detecção local e na emissão de telemetria/log estruturado no encerramento do crawler evita dependências externas, tokens de autenticação e alterações no esquema do banco de dados, garantindo uma entrega coesa, isolada e alinhada à arquitetura baseada em sinais do Scrapy.

## 3. Análise de Impacto

| Camada / Artefato | Elemento Afetado | Tipo de Impacto | Descrição da Mudança |
| :--- | :--- | :--- | :--- |
| **Módulo / Arquivo Existente** | `querido_diario_raspadores/gazette/extensions.py` | Alteração (Adição de classe) | Implementação da classe `ZeroItemsAlertExtension` com os métodos `from_crawler` e `spider_closed`, mantendo intacta a classe existente `StatsPersist`. |
| **Configuração** | `querido_diario_raspadores/gazette/settings.py` | Alteração | Registro de `"gazette.extensions.ZeroItemsAlertExtension": 700` no dicionário `EXTENSIONS`, logo após `StatsPersist` (`600`). |
| **Classes Existentes** | `BaseGazetteSpider` (`gazette/spiders/base/__init__.py`) | Leitura (sem quebra) | A extensão lê os atributos `name`, `TERRITORY_ID`, `start_date` e `end_date` expostos pelos *spiders* utilizando `getattr` com valor padrão `"Unknown"`. |
| **Spiders Individuais** | `gazette/spiders/<uf>/*.py` | Nenhum impacto direto | Por atuar via sinal global (`signals.spider_closed`) no engine do Scrapy, nenhum *spider* municipal precisou ser modificado. |
| **Banco de Dados e APIs** | `gazette/database/models.py` | Nenhum impacto | Não há alteração em tabelas SQL ou contratos de saída CSV/JSON. |
| **Testes Automatizados** | `querido_diario_raspadores/tests/test_extensions.py` | Criação | Novos testes unitários com `pytest` e `MagicMock` validando os cenários com 0 itens, com itens coletados e encerramento por `shutdown`. |
| **Documentação** | `README.md` (raiz do trabalho) | Atualização documental | Inclusão das instruções de execução dos testes da nova extensão; sem impacto na documentação dos raspadores individuais. |
