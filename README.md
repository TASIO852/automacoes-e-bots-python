# Automações e bots em Python

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | Coleção de automações do dia a dia em Python: app desktop multifunções, RPA de e-mail e de pedidos por voz, bot de Discord e scripts de organização de arquivos. |
| **Tipo** | Acervo de projetos |
| **Tecnologias** | Python, PySimpleGUI, Selenium, pyautogui, win32com (Outlook), smtplib, SpeechRecognition, gTTS, hikari (Discord), pandas |
| **Como rodar** | Cada projeto tem o próprio `requirements.txt` e README. Rode a partir da pasta do projeto. |
| **Segurança** | Senhas, tokens e dados de cartão ficam em arquivos locais (`.env`, `passwords/`, `token.txt`), fora do git. Destinatários de e-mail vêm de variável de ambiente. |
| **Decisão (revisão 2026)** | Unificado em dez/2026 a partir de cinco repositórios de automação que usavam as mesmas bibliotecas. |
<!-- ficha-fase0:fim -->

Todos os projetos automatizam uma tarefa repetitiva do computador. Eles se dividem em três jeitos de automatizar:

| Jeito | Quando usar | Projetos |
| --- | --- | --- |
| **Desktop** | Ferramenta com interface para quem não programa | `desktop/ferramenta-multifuncoes` |
| **RPA** (simular a pessoa no navegador ou no Office) | Quando não há API | `rpa/envio-de-email`, `rpa/ifood-pedido-por-voz` |
| **Bot e script** | Comandos por chat ou tarefas no sistema de arquivos | `bots/discord-utilidades`, `scripts/organizador-de-arquivos` |

## Projetos

| Projeto | O que faz |
| --- | --- |
| [`desktop/ferramenta-multifuncoes`](desktop/ferramenta-multifuncoes) | App desktop (PySimpleGUI) que converte XML e PDF, junta planilhas, gera diagramas e envia relatórios por e-mail |
| [`rpa/envio-de-email`](rpa/envio-de-email) | Relatório de vendas por e-mail pelo Outlook (win32com) ou pelo Gmail no navegador (pyautogui) |
| [`rpa/ifood-pedido-por-voz`](rpa/ifood-pedido-por-voz) | Assistente de voz que faz pedidos no iFood com Selenium e lê o código de login no Gmail |
| [`bots/discord-utilidades`](bots/discord-utilidades) | Bot de Discord com calculadora, clima, piadas e relatório do Google Analytics |
| [`scripts/organizador-de-arquivos`](scripts/organizador-de-arquivos) | Organiza uma pasta por extensão de arquivo e desfaz a organização |

O envio de relatório por e-mail aparece em dois projetos: o `envio-de-email` é o exercício original, e o módulo `Email.py` da ferramenta é a versão integrada ao app.

## Estrutura

```text
automacoes-e-bots-python/
├── desktop/ferramenta-multifuncoes/
├── rpa/
│   ├── envio-de-email/
│   └── ifood-pedido-por-voz/
├── bots/discord-utilidades/
├── scripts/organizador-de-arquivos/
├── doc/
├── .claude/
└── README.md
```

## Origem

| Pasta | Repositório de origem |
| --- | --- |
| `desktop/ferramenta-multifuncoes` | Ferramenta |
| `rpa/envio-de-email` | Envio de email |
| `rpa/ifood-pedido-por-voz` | Ifood |
| `bots/discord-utilidades` | Bot Discord |
| `scripts/organizador-de-arquivos` | Organizador de arquivos bucket |

A consulta SQL de qualidade de dados que estava no Ferramenta foi para o repositório privado [bigquery-qualidade-e-linhagem](https://github.com/TASIO852/bigquery-qualidade-e-linhagem), junto com as outras ferramentas de BigQuery.

## Próximos passos

O RPA de navegador quebra a cada mudança de tela. As versões novas devem usar APIs oficiais: SES ou a API do Gmail para e-mail e a WhatsApp Cloud API para pedidos, como no [agentes-whatsapp-n8n](https://github.com/TASIO852/agentes-whatsapp-n8n).
