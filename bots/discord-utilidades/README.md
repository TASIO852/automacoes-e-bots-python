# Bot Discord

> Parte do [automacoes-e-bots-python](../../README.md).

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | Bot de Discord que consulta clima e Google Analytics e publica num canal. |
| **Tipo** | Exercício de curso |
| **Tecnologias** | Python, hikari, lightbulb, Google API Client |
| **Como rodar** | Crie os arquivos de credencial na raiz (ver README), `pip install -r requirements.txt` e `python src/bot.py`. |
| **Segurança** | Os arquivos de token e chave listados acima ficam fora do git. |
| **Decisão (revisão 2026)** | Fundir no projeto modelo como chat-ops de métricas (fase 5). |
<!-- ficha-fase0:fim -->

<!-- estrutura:inicio -->
## Sobre o projeto

Bot de Discord feito em curso da Asimov Academy, com comandos de barra para utilidades do dia a dia e um relatório do Google Analytics publicado num canal.

## Comandos

| Comando | O que faz |
| --- | --- |
| `/msg_asmv` | Saudação |
| `/calculadora` com `soma`, `subtracao`, `multiplicacao` e `divisao` | Operações básicas |
| `/temperatura` | Temperatura atual de uma cidade, pela API do OpenWeather |
| `/piada` | Piada aleatória |
| `/analytics` e `/relatory` | Métricas do Google Analytics (Reporting API v4) de uma data |

## Estrutura

```text
Bot Discord/
├── src/
│   └── bot.py                       # bot (hikari + lightbulb) com todos os comandos
├── token.txt                        # token do bot              (local, fora do git)
├── ds_channel_id.txt                # id do servidor/canal      (local, fora do git)
├── api_weather_key.txt              # chave do OpenWeather      (local, fora do git)
├── id_ga.txt                        # id da view do Analytics   (local, fora do git)
├── google_analytics_api_infos.json  # conta de serviço do GA    (local, fora do git)
├── doc/                             # insumos para agentes e skills
├── requirements.txt
└── README.md
```

## Como rodar

O bot lê as credenciais dos arquivos acima, a partir da pasta onde é executado. Rode sempre da raiz do projeto:

```bash
python -m venv .venv
.venv\Scripts\activate          # no Linux ou macOS: source .venv/bin/activate
pip install -r requirements.txt
python src/bot.py
```

## Próximos passos

Na revisão de 2026, a ideia vira o chat-ops de métricas do [lakehouse-brasil-aberto](https://github.com/TASIO852/lakehouse-brasil-aberto). Antes disso, as credenciais devem ir para variáveis de ambiente e a Reporting API v4, que foi descontinuada com o Universal Analytics, deve ser trocada pela Data API do GA4.
<!-- estrutura:fim -->
