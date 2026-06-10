# Reproduzir localmente (perspectiva do professor)

> **Meta:** clone → produto rodando em **≤5 minutos**.

## Pré-requisitos

- Python 3.10+
- Git
- Navegador Chrome ou Firefox

## Passo a passo

```bash
git clone https://github.com/higorhg/terraops-fusion-gs49.git
cd terraops-fusion-gs49/1TIAO/Global-Solution-1/src

python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

python scripts/run_pipeline.py     # Gera dados + snapshot + ML + SQL
streamlit run dashboard/app.py     # Abre http://localhost:8501
```

## O que fazer na UI

| # | Ação | O que ver |
|---|------|-----------|
| 1 | Clicar **Executar fusão** (sidebar) | Pipeline roda; mensagem de sucesso |
| 2 | Mission Control (área principal) | 3 zonas com StressFusion e divergência |
| 3 | Abrir `dashboard/mission_control/index.html` (opcional) | Versão HTML estática |

## Vídeo

https://www.youtube.com/watch?v=ufqJxUwcyr0
