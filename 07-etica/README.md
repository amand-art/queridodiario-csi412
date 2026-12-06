# 07 — Ética e Responsabilidade

> Análise de questões éticas aplicadas ao **Querido Diário** (`querido_diario_raspadores`), considerando arquitetura de raspagem, impacto social e responsabilidades do engenheiro de software.

## 1. Privacidade e Exposição de Dados Pessoais Sensíveis (LGPD)

### O problema
Embora os Diários Oficiais municipais sejam documentos públicos por força legal, suas publicações frequentemente contêm dados pessoais e sensíveis de cidadãos — como números de CPF, RG, endereços residenciais, nomes de menores de idade, informações de saúde (ex.: licenças médicas de servidores) e detalhes de processos administrativos ou judiciais.

Ao raspar, centralizar e tornar esses documentos facilmente pesquisáveis em escala nacional, o software amplifica exponencialmente o alcance, a indexação e a facilidade de cruzamento desses dados, criando tensão direta com os princípios de **minimização**, **necessidade** e **finalidade** previstos na **Lei Geral de Proteção de Dados (LGPD)**.

### Responsabilidade do Engenheiro de Software
* **Privacy by Design:** Projetar o fluxo de dados pensando na proteção desde a camada de coleta (`querido_diario_raspadores`), armazenando apenas os metadados estritamente necessários para identificar e auditar cada edição oficial (`GazetteItem` e `gazette/database/models.py`).
* **Anonimização e mascaramento:** Apoiar ou integrar mecanismos de detecção e mascaramento de identificadores pessoais sensíveis antes da indexação pública em texto aberto.
* **Desindexação e governança:** Garantir que a arquitetura permita atender rapidamente a pedidos legais de remoção ou desindexação quando houver determinação judicial ou risco comprovado à privacidade.

## 2. Confiabilidade da Informação Pública e Sobrecarga de Infraestrutura Municipal

### O problema
O Querido Diário é utilizado por jornalistas investigativos, pesquisadores acadêmicos e organizações de controle social (como a Transparência Internacional) para fiscalizar contratos, licitações e atos públicos. Esse cenário gera dois riscos éticos e operacionais relevantes:

1. **Falsa impressão de ausência de atos públicos (quebra silenciosa):** Se um *spider* falha silenciosamente ou retorna `0` itens devido a bloqueios (como Cloudflare, observado no commit `c865658`) ou mudanças no portal da prefeitura, análises externas podem concluir erroneamente que não houve publicações oficiais naquele município.
2. **Impacto em serviços públicos digitais:** A execução descontrolada de requisições automatizadas contra portais de prefeituras de pequeno porte — muitas vezes hospedados em servidores com baixa capacidade — pode degradar a performance ou derrubar sites municipais essenciais.

### Responsabilidade do Engenheiro de Software
* **Transparência operacional sobre falhas:** Sinalizar explicitamente coletas vazias ou anômalas em vez de tratá-las como sucesso silencioso — motivação direta da evolução implementada neste trabalho (`ZeroItemsAlertExtension` em `gazette/extensions.py`).
* **Coleta responsável (*politeness*):** Configurar e respeitar limites de taxa de requisições no Scrapy (`DOWNLOAD_DELAY`, `CONCURRENT_REQUESTS` e cabeçalhos HTTP de controle), assegurando que a busca pela transparência ativa não comprometa a disponibilidade da infraestrutura pública.

## 3. Síntese das Questões Éticas

| Questão Ética | Risco / Impacto Principal | Responsabilidade do Engenheiro |
| :--- | :--- | :--- |
| **Privacidade e LGPD** | Amplificação e indexação nacional de dados pessoais sensíveis presentes em diários públicos. | Aplicar *Privacy by Design*, coletar apenas metadados necessários e viabilizar anonimização/desindexação. |
| **Confiabilidade e Infraestrutura** | Falsas conclusões por falhas silenciosas (0 itens) e sobrecarga de portais municipais pequenos. | Emitir alertas explícitos de anomalia (`ZeroItemsAlertExtension`) e manter políticas responsáveis de *rate limiting*. |
