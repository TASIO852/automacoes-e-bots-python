# Automação de Processos

> Parte do [automacoes-e-bots-python](../../README.md).

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | Automação que lê as vendas do dia e envia um resumo por e-mail com pyautogui e Outlook. |
| **Tipo** | Exercício de curso |
| **Tecnologias** | Python, pandas, pyautogui, pywin32 |
| **Período** | 11/2022 |
| **Como rodar** | `pip install -r requirements.txt` e `python src/email_gmail_pyautogui.py` (ou `src/email_outlook.py` no Windows com Outlook) a partir da raiz. |
| **Segurança** | A apostila do curso fica só na cópia local e não é publicada. |
| **Decisão (revisão 2026)** | Fundir como camada de entrega: relatório diário via SES com narrativa de LLM. |
<!-- ficha-fase0:fim -->

<!-- estrutura:inicio -->
## Estrutura

```text
Envio de email/
├── src/
│   ├── email_gmail_pyautogui.py  # monta o e-mail no Gmail pelo navegador com pyautogui
│   └── email_outlook.py          # envia pelo Outlook com win32com
├── data/raw/                     # Vendas - Dez.xlsx (a apostila do curso fica fora do git)
├── doc/
├── requirements.txt
└── README.md
```

## Como rodar

```bash
python -m venv .venv
.venv\Scripts\activate          # no Linux ou macOS: source .venv/bin/activate
pip install -r requirements.txt
python src/email_outlook.py
```
<!-- estrutura:fim -->

---

- Todos os dias, o nosso sistema atualiza as vendas do dia anterior.
- O seu trabalho diário, como analista, é enviar um e-mail para a diretoria, assim que começar a trabalhar, com o faturamento e a quantidade de produtos vendidos no dia anterior

E-mail da diretoria: seugmail+diretoria@gmail.com<br>
[Local onde o sistema disponibiliza as vendas do dia anterior](https://drive.google.com/drive/folders/149xknr9JvrlEnhNWO49zPcw0PW5icxga?usp=sharing)

- Para resolver isso, vamos usar o **pyautogui**, uma biblioteca de automação de comandos do mouse e do teclado

[Comandos pyautogui](https://pyautogui.readthedocs.io/en/latest/quickstart.html)
