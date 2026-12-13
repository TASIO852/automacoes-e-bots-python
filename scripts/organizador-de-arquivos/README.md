# Organizador de arquivos bucket

> Parte do [automacoes-e-bots-python](../../README.md).

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | Scripts que movem arquivos entre pastas de acordo com a extensão. |
| **Tipo** | Projeto autoral |
| **Tecnologias** | Python |
| **Como rodar** | Na pasta a organizar, rode `python <caminho>/src/organizar.py`. Para desfazer, `python <caminho>/src/desfazer.py`. |
| **Decisão (revisão 2026)** | Fundir como a Lambda *landing-router* do projeto modelo. |
<!-- ficha-fase0:fim -->

<!-- estrutura:inicio -->
## Sobre o projeto

Dois scripts que organizam a pasta atual por tipo de arquivo, como um "bucket" local: cada extensão ganha uma subpasta.

| Arquivo | O que faz |
| --- | --- |
| `src/organizar.py` (antigo `in.py`) | Cria uma pasta por extensão e move cada arquivo para a sua pasta. Ignora arquivos `.py` |
| `src/desfazer.py` (antigo `out.py`) | Move os arquivos das subpastas de volta para a pasta atual |

## Estrutura

```text
Organizador de arquivos bucket/
├── src/
│   ├── organizar.py
│   └── desfazer.py
├── doc/              # insumos para agentes e skills
└── README.md
```

## Como rodar

Só usa a biblioteca padrão do Python. Os scripts agem sobre a pasta de onde são chamados:

```bash
cd /pasta/que/quero/organizar
python "<caminho do projeto>/src/organizar.py"
```

Teste antes numa cópia da pasta: os arquivos são movidos de verdade.

## Próximos passos

Na revisão de 2026, a ideia vira a Lambda *landing-router* do [lakehouse-brasil-aberto](https://github.com/TASIO852/lakehouse-brasil-aberto), que classifica e particiona os arquivos que chegam ao S3.
<!-- estrutura:fim -->
