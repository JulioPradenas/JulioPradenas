<h1 align="center">Julio Pradenas</h1>
<p align="center"><b>Data Scientist | Applied AI | Decision Systems</b></p>
<p align="center">Concepción, Chile · Santiago / remoto · <a href="mailto:pradnas@gmail.com">pradnas@gmail.com</a> · <a href="https://www.linkedin.com/in/jpradenas/">LinkedIn</a></p>

Construyo sistemas de datos, ML e IA que terminan en una decisión. Me interesan los problemas donde el dato no alcanza a simple vista: forecasting con incertidumbre, riesgo, anomalías, geodatos y agentes que responden con evidencia. Tengo más de 5 años en BI y analítica, y formación en Biología y Data Analytics.

**Disponible para roles de Data Scientist / Applied AI en Chile (Santiago, Concepción o remoto).** Actualmente en curso: FAN y Price Intelligence.

---

## Selected work

| Proyecto | Industria | Qué demuestra | Resultado | Demo |
|---|---|---|---|---|
| **[Radar normativo CMF](https://github.com/JulioPradenas/radar-normativo-cmf)** | Regtech / Fintech | Grafo de normas + RAG híbrido + agente LangGraph con citas validadas | Eval de 27 preguntas; exact match de citas 1,00; recall@3 1,00; costo 0 con free tier | [Guía de demo](https://github.com/JulioPradenas/radar-normativo-cmf/blob/main/docs/demo.md) |
| **[Relaves](https://github.com/JulioPradenas/relaves-exposicion-chile)** | Minería / Geoespacial | Índice de exposición de 839 depósitos con 1.000 escenarios Monte Carlo, API y mapa | 831 depósitos rankeados; exposición ≠ probabilidad de falla | [Runbook](https://github.com/JulioPradenas/relaves-exposicion-chile/blob/main/docs/07_runbook.md) |
| **[Agente WhatsApp](https://github.com/JulioPradenas/agente-comercio-whatsapp)** | Retail / Agentes | Agente multiagente con router, tools, RAG, memoria y guardrails | 30/30 rutas y herramientas; 16/16 adversarial; 80% contención; US$0,0011 por conversación | [KPIs](https://datastudio.google.com/s/iz6B29uACno) |
| **[Hierarchical Forecasting](https://github.com/JulioPradenas/Hierarchical-Demand-Forecasting-System)** | Retail / Forecasting | Pronóstico jerárquico a 6 niveles con LightGBM, MinT y conformal | 3.049 series; MASE -14,8%; 135 tests | [Streamlit](https://hierarchical-demand-forecasting-system.streamlit.app/) |
| **[Anomaly detection + LLM](https://github.com/JulioPradenas/anomaly-detection-llm)** | ITOps / MLOps | Detección de anomalías en 4,7M eventos + agente de investigación con herramientas | LOF F1 0,947; 90 tests; Evidently y MLflow | [Streamlit](https://anomaly-detection-llm.streamlit.app/) |
| **[Document authentication CV](https://github.com/JulioPradenas/document-authentication-cv)** | Visión computacional | EfficientNet-B0 + Grad-CAM para autenticación documental (dataset sintético) | 272 tests; 87% cobertura; demo en vivo | [Hugging Face](https://huggingface.co/spaces/Pradnas/document-authentication-dashboard) |

## En curso

- **[FAN salmonicultura](https://github.com/JulioPradenas/fan-salmonicultura-chile)** — Alerta temprana de floraciones algales nocivas con clorofila satelital, Copernicus, anomalías y catálogo de eventos con LLM y citas. S2 en curso.
- **[Price Intelligence de la canasta](https://github.com/JulioPradenas/price-intelligence-canasta)** — Forecasting probabilístico de precios ODEPA, transmisión mayorista → retail y alertas. dbt, Dagster, DuckDB, LightGBM y conformal; fases 1–7 completas.

## Más proyectos

| Proyecto | Qué aporta |
|---|---|
| [retail-order-sync-hub](https://github.com/JulioPradenas/retail-order-sync-hub) | Outbox + DLQ + MCP server con IAM por scope y audit log: tool layer para agentes |
| [credit-scoring-ml](https://github.com/JulioPradenas/credit-scoring-ml) | Scorecard WoE/IV + XGBoost, AUC 0,866, SHAP y FastAPI |
| [fraude-tarjeta-credito](https://github.com/JulioPradenas/fraude-tarjeta-credito) | Fraude con costo asimétrico, PR-AUC y thresholds por costo; 44 tests |
| [seguros-colectivos-renovacion](https://github.com/JulioPradenas/seguros-colectivos-renovacion) | IBNR, GLM frecuencia-severidad y credibilidad para seguros colectivos |
| [meli-shipping-forecast](https://github.com/JulioPradenas/meli-shipping-forecast) | 311 tests; forecasting cost-sensitive y conformal |
| [pricing-health-check-mlc](https://github.com/JulioPradenas/pricing-health-check-mlc) | Auditoría de pricing y simulación de repricing en MercadoLibre Chile |

**BI / Analytics Engineering:** [staff sizing](https://github.com/JulioPradenas/staff-sizing-portfolio) · [KORA logística](https://github.com/JulioPradenas/kora-logistica-bq) · [Meli Fulfillment](https://github.com/JulioPradenas/meli-fulfillment-bq) · [postventa retail](https://github.com/JulioPradenas/retail-postventa-analytics) · [torre de control](https://github.com/JulioPradenas/torre-control-contact-center) · [ecommerce analytics](https://github.com/JulioPradenas/ecommerce-analytics-pipeline).

## Stack

- **Datos:** Python, SQL, BigQuery, dbt, DuckDB, GCP, Azure ML, Databricks.
- **ML:** LightGBM, XGBoost, scikit-learn, PyTorch, statsforecast, conformal prediction, Optuna, SHAP.
- **IA y agentes:** LangGraph, LangChain, Gemini, Claude, RAG, pgvector, function calling, MCP, LLM-as-judge.
- **Producción:** FastAPI, Docker, MLflow, Evidently, GitHub Actions, Langfuse, Streamlit, Looker Studio, Power BI.

## Cómo trabajo

- **El dato manda:** incertidumbre explícita, backtesting y validación fuera de tiempo; si el dato no alcanza, se dice.
- **IA con evidencia:** citas validadas, abstención, guardrails y evaluación. El LLM interpreta; el código y el humano controlan.
- **Costo y latencia son parte del producto:** tokens, costo por consulta y p95.
- **Reproducibilidad:** tests, CI, Docker, MLflow/Evidently y README con límites declarados.

## Experiencia

- **Analista BI — CSA Ingeniería** (2023–2025): pipelines ELT en BigQuery, dbt, Looker Studio/Power BI y forecasting para planificación de recursos.
- **Especialista en Datos y Analítica — BBosch Chile** (2019–2023): gobierno de datos, integración, reportería y automatización.
- **Analista de Datos Operacionales — Sernapesca** (2018–2019): datos georreferenciados y reportes institucionales.

## Formación

- Licenciatura en Biología, Universidad Católica de la Santísima Concepción.
- Carrera Data Analyst con Python (280 h), Desafío Latam (2023–2024).

Español nativo · Inglés avanzado (TOEFL).

---

<p align="center">¿Conversamos? <a href="mailto:pradnas@gmail.com">pradnas@gmail.com</a> · <a href="https://www.linkedin.com/in/jpradenas/">LinkedIn</a></p>
