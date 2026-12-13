# Ferramenta multi-funções

> Parte do [automacoes-e-bots-python](../../README.md).

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | App desktop com várias funções: conversor de XML e PDF, extrator de PDF, junção de planilhas, diagramas e envio de e-mail. |
| **Tipo** | Projeto autoral |
| **Tecnologias** | Python, PySimpleGUI, PyPDF2, pandas, diagrams |
| **Período** | 11/2022 |
| **Como rodar** | Copie `.env.example` para `.env`, `pip install -r requirements.txt` e `python src/ferramenta` a partir da raiz. |
| **Segurança** | O e-mail e a senha do Gmail saíram do código e foram para o `.env` local. O destinatário do relatório vem da variável `EMAIL_DESTINATARIO`. |
| **Decisão (revisão 2026)** | Reescrever no futuro como extrator de NF-e e documentos com LLM. |
<!-- ficha-fase0:fim -->

<!-- estrutura:inicio -->
## Estrutura

```text
Ferramenta/
├── src/ferramenta/       # app PySimpleGUI: __main__.py e um módulo por função
├── .env.example          # GMAIL_SENDER, GMAIL_APP_PASSWORD e EMAIL_DESTINATARIO
├── requirements.txt
└── README.md
```

## Como rodar

```bash
python -m venv .venv
.venv\Scripts\activate          # no Linux ou macOS: source .venv/bin/activate
pip install -r requirements.txt
python src/ferramenta
```
<!-- estrutura:fim -->

---

Ferramenta criada com multiplas funçoes para facilitar coisas simples com excel e arquivos de diversos formatos

> Funcionalidades

- Conversor XML
- Conversor PDF
- Diagrama generator
- Envio de email
- Junção de pastas de excel e pastas csv
- Extrator de PDF
- .......

> Libs Principais

- PysimpleGUI
- diagrams
- PyPDF2

Ferramenta em Construção ....

