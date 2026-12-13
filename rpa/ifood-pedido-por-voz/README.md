# Ifood

> Parte do [automacoes-e-bots-python](../../README.md).

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | Assistente de voz que faz pedidos no iFood com Selenium e reconhecimento de fala. |
| **Tipo** | Projeto autoral (esboço) |
| **Tecnologias** | Python, Selenium, SpeechRecognition, playsound |
| **Como rodar** | Crie `passwords/` localmente, `pip install -r requirements.txt` e `python src/main.py` a partir da raiz (exige Chrome e microfone). |
| **Segurança** | `passwords/` (dados de cartão e senha) fica fora do git. |
| **Decisão (revisão 2026)** | Arquivar. A ideia renasce como o *garçom com IA* do produto de agentes. |
<!-- ficha-fase0:fim -->

<!-- estrutura:inicio -->
## Sobre o projeto

Assistente de voz que faz pedidos no iFood: você fala o pedido, a assistente ("Alicia") entende, confirma por voz e um robô ("Isimov") abre o iFood no Chrome, faz login com o código recebido por e-mail e conclui a compra.

## Como funciona

| Arquivo | Papel |
| --- | --- |
| `src/main.py` (antigo `last_file.py`) | Ponto de entrada: liga a assistente de voz e o robô em threads |
| `src/speech_class.py` | Classe `Alicia`: reconhecimento de fala (SpeechRecognition), resposta falada (gTTS + playsound) e áudios fixos de `assets/audios/` |
| `src/ifood_class.py` | Classe `Isimov`: automação do iFood com Selenium, leitura do código de login no Gmail (imbox) e pagamento com o cartão salvo localmente |

## Estrutura

```text
Ifood/
├── src/
│   ├── main.py
│   ├── speech_class.py
│   └── ifood_class.py
├── assets/
│   └── audios/       # greeting, talk, error e pedido_filter (.mp3)
├── passwords/        # senha do Gmail e card.json (local, fora do git)
├── doc/              # insumos para agentes e skills
├── requirements.txt
└── README.md
```

## Como rodar

```bash
python -m venv .venv
.venv\Scripts\activate          # no Linux ou macOS: source .venv/bin/activate
pip install -r requirements.txt
python src/main.py
```

Rode da raiz do projeto: o código procura `assets/audios/` e `passwords/` a partir da pasta atual.

## Situação

Arquivado na revisão de 2026. Guardar dados de cartão em JSON e automatizar a compra pelo site são práticas a não repetir. A ideia renasce como o "garçom com IA" do produto de agentes de WhatsApp.
<!-- estrutura:fim -->
