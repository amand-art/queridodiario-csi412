# Trabalho Prático — Software Archaeology (CSI412)

Investigação, compreensão, modelagem e evolução experimental de um software livre existente, desenvolvida para a disciplina **CSI412 – Engenharia de Software I** (UFOP – ICEA/DECSI, 2026/2), ministrada pelo Prof. Igor Muzetti Pereira.

## Integrantes

* **Amanda Kathelyn Duarte Fernandes** (`@amand-art`)
* **[Nome Completo do Integrante 2]** (`@[usuario-github-2]`)

## Software Analisado

* **Projeto:** Querido Diário (`querido_diario_raspadores`)
* **Repositório original:** https://github.com/okfn-brasil/querido-diario
* **Versão (commit) analisada:** `c865658114970927df95ce3baa7ae99e833a2ab4` (10/11/2026)
* **Licença:** MIT

## Objetivo do Trabalho

Compreender o funcionamento real, o histórico de evolução, os requisitos e as práticas de engenharia de software do repositório de raspadores do Querido Diário, modelar sua arquitetura em UML com rastreabilidade ao código e propor e implementar experimentalmente uma melhoria baseada em evidências.

## Resumo da Proposta de Evolução

* **Problema identificado:** Quando portais de prefeituras mudam de layout ou ativam bloqueios, os raspadores frequentemente encerram sem erro explícito (`finish_reason: finished`), gerando 0 itens coletados ("quebras silenciosas").
* **Solução implementada (`ZeroItemsAlertExtension`):** Extensão Scrapy inscrita no sinal `scrapy.signals.spider_closed` que, ao detectar encerramento normal (`reason == "finished"`) com `item_scraped_count == 0`, registra a estatística `qd/zero_items_alert = 1` e emite um log `WARNING` estruturado com nome do spider, `TERRITORY_ID`, `start_date` e `end_date`.
* **Arquivos modificados/criados:**
  * `querido_diario_raspadores/gazette/extensions.py`
  * `querido_diario_raspadores/gazette/settings.py`
  * `querido_diario_raspadores/tests/test_extensions.py`
* **Pull Request da intervenção:** [PR #1](https://github.com/amand-art/querido-diario/pull/1) (branch `feat/zero-items-alert` integrada à `main`).

## Instruções para Executar a Intervenção e os Testes

Pré-requisitos: Python e gerenciador `uv` instalados.

1. Acesse o diretório dos raspadores e sincronize as dependências:
   ```bash
   git clone https://github.com/amand-art/querido-diario.git
   cd querido-diario/querido_diario_raspadores
   uv sync
   uv run pytest tests/test_extensions.py
