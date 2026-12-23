# FFUF + SecLists — Descoberta Controlada e Relatório Auditável (Google Colab)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nks1097/ffuf-seclists-relatorio-auditavel-colab/blob/main/FFUF_SecLists_Relatorio_Auditavel_google_colab.ipynb)
[![Download .ipynb](https://img.shields.io/badge/Download-.ipynb-2ea44f.svg)](https://github.com/nks1097/ffuf-seclists-relatorio-auditavel-colab/releases/download/v1.0.0/FFUF_SecLists_Relatorio_Auditavel_google_colab.ipynb)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![FFUF](https://img.shields.io/badge/FFUF-Latest_Release-red.svg)](https://github.com/ffuf/ffuf)
[![SecLists](https://img.shields.io/badge/Wordlists-SecLists-orange.svg)](https://github.com/danielmiessler/SecLists)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

### Notebook Google Colab em português para descoberta web controlada com FFUF + SecLists, heurística anti-soft-404 e relatórios auditáveis

Este projeto disponibiliza um notebook desenvolvido para o **Google Colab** que automatiza a instalação oficial do **FFUF**, o download sob demanda de wordlists da coleção **SecLists**, a execução controlada com limite de taxa (`threads` e `req/s`) e a geração de **relatórios completos e resumidos auditáveis** em **JSON**, **CSV** e **HTML**.

[![Download Notebook (.ipynb)](https://img.shields.io/badge/Download_Notebook-.ipynb-2ea44f?style=for-the-badge&logo=jupyter&logoColor=white)](https://github.com/nks1097/ffuf-seclists-relatorio-auditavel-colab/releases/download/v1.0.0/FFUF_SecLists_Relatorio_Auditavel_google_colab.ipynb)

> **Acesso rápido:**
> - **Baixar direto (.ipynb):** [Clique aqui para baixar `FFUF_SecLists_Relatorio_Auditavel_google_colab.ipynb`](https://github.com/nks1097/ffuf-seclists-relatorio-auditavel-colab/releases/download/v1.0.0/FFUF_SecLists_Relatorio_Auditavel_google_colab.ipynb)
> - **Abrir no Google Colab:** [Abrir diretamente no Colab](https://colab.research.google.com/github/nks1097/ffuf-seclists-relatorio-auditavel-colab/blob/main/FFUF_SecLists_Relatorio_Auditavel_google_colab.ipynb)
> - **Visualizar código no GitHub:** [`FFUF_SecLists_Relatorio_Auditavel_google_colab.ipynb`](FFUF_SecLists_Relatorio_Auditavel_google_colab.ipynb)

---

## 1. Destaques do Notebook

- **Instalador Dinâmico Oficial do FFUF:** consulta a API oficial do GitHub (`repos/ffuf/ffuf/releases/latest`), detecta automaticamente a arquitetura da instância do Colab (`amd64` / `arm64`) e extrai o `.tar.gz` correspondente sem depender de nomes fixos ou pacotes `.deb`.
- **Painel Interativo (`ipywidgets`):** configuração visual do alvo, seleção de wordlist, controle de concorrência (`Threads: 1–50`) e limite de taxa (`Req/s: 1–50`).
- **Trava de Segurança Contra Execução Acidental:** valida se a URL é `http://` ou `https://` e bloqueia a execução caso a URL padrão de exemplo (`SEU-DOMINIO-AUTORIZADO.example`) não tenha sido substituída.
- **Wordlists SecLists Sob Demanda:** baixa apenas a wordlist selecionada para `/content/ffuf_audit`, economizando espaço e banda:
  - `common.txt`
  - `big.txt`
  - `raft-medium-directories.txt`
  - `raft-large-directories.txt`
  - `raft-medium-files.txt`
  - `raft-large-files.txt`
  - `combined_directories.txt`
- **Detecção Heurística de Soft-404:** identifica padrões repetidos de tamanho de resposta (`length`) em status `200–399` e marca a coluna `possible_soft404`.
- **Relatório Resumido e Auditável:** além dos artefatos brutos, gera uma versão consolidada que:
  1. Agrupa respostas idênticas para evitar milhares de linhas repetidas.
  2. Separa redirecionamentos genéricos.
  3. Prioriza achados de maior relevância.
  4. Exporta relatórios prontos para auditoria e download no Colab.

---

## 2. Fluxo de Execução (Etapas no Colab)

| Etapa | Descrição |
| :--- | :--- |
| **1. Instalar FFUF** | Detecta a arquitetura do runtime e instala a versão mais recente do `ffuf` via GitHub Releases API. |
| **2. Configuração** | Define a URL autorizada, wordlist, threads e limite de requisições por segundo. |
| **3. Download da Wordlist** | Baixa somente a wordlist escolhida da coleção oficial SecLists para `/content/ffuf_audit`. |
| **4. Executar FFUF** | Executa o fuzzing controlado gerando a saída bruta estruturada em `ffuf_raw.json`. |
| **5. Analisar Respostas** | Converte os resultados em DataFrame (`pandas`) e aplica heurística de detecção de `possible_soft404`. |
| **6. Exportar CSV e HTML** | Gera `ffuf_report.csv` e `ffuf_report.html` completos. |
| **7. Baixar Relatórios** | Disponibiliza download direto no navegador do Colab (`ffuf_raw.json`, `ffuf_report.csv`, `ffuf_report.html`). |
| **8. Relatório Resumido** | Agrupa respostas repetidas, isola redirecionamentos genéricos e exporta `relatorio_ffuf.html` e `relatorio_ffuf.csv`. |

---

## 3. Artefatos Gerados

Todos os arquivos são salvos no diretório de trabalho `/content/ffuf_audit/`:

- `ffuf_raw.json` — Registro bruto completo da execução do FFUF (preservado para trilha de auditoria).
- `ffuf_report.csv` & `ffuf_report.html` — Relatório completo com coluna heurística `possible_soft404`.
- `relatorio_ffuf.csv` & `relatorio_ffuf.html` — Relatório resumido agrupado por resposta e priorizado para análise humana.

---

## 4. Boas Práticas e Aviso Legal

- **Utilize somente em aplicações próprias ou com autorização formal explícita.**
- Um status HTTP (ex.: `200` ou `302`) isoladamente não comprova exposição de conteúdo sensível; muitas aplicações retornam páginas personalizadas para rotas inexistentes (*soft-404*).
- Comece com taxas conservadoras (`Threads` e `Req/s` baixos) e ajuste conforme o escopo autorizado.
- Preserve o arquivo `ffuf_raw.json` como evidência técnica da auditoria.

---

## Referências Oficiais

- [FFUF (Fuzz Faster U Fool)](https://github.com/ffuf/ffuf)
- [SecLists (Daniel Miessler)](https://github.com/danielmiessler/SecLists)
- [Google Colab](https://colab.research.google.com/)

---

## Licença

Distribuído sob a licença **MIT**. Consulte o arquivo [LICENSE](LICENSE) para mais informações.
