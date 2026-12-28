<h1 align="center">Julio Pradenas</h1>
<p align="center"><b>Data Engineer &amp; BI Analyst | Data Science aplicado</b></p>
<p align="center">Santiago, Chile · remoto / híbrido · <a href="mailto:pradnas@gmail.com">pradnas@gmail.com</a> · <a href="https://www.linkedin.com/in/jpradenas/">LinkedIn</a> · <a href="https://codebasics.io/portfolio/Julio-Pradenas">Portafolio</a></p>

Construyo sistemas de datos end-to-end: pipelines ETL/ELT en GCP, modelos dimensionales en BigQuery, dashboards en Power BI / Looker Studio y modelos de forecasting, ML y agentes con LLM. Más de 5 años en analítica, Business Intelligence y ciencia de datos, con foco en que el dato termine en una decisión y no en un dashboard que nadie usa.

**Disponible para roles de Data Engineer, Analytics Engineer, BI Analyst o Data Scientist/ML aplicado.**

---

## Qué construyo

- **Data Engineering / Analytics Engineering:** ETL/ELT batch y streaming, arquitecturas bronze/silver/gold, modelos estrella, dbt, Airflow/Dagster, Terraform, CI/CD y calidad de datos.
- **BI / Analytics:** KPIs con una sola definición por indicador, dashboards por audiencia en Power BI, Looker Studio y Tableau, análisis de funnel, pricing y postventa.
- **Data Science / ML aplicado:** forecasting probabilístico, predicción conformal, scoring de crédito, fraude con costo asimétrico, visión computacional, detección de anomalías y seguros.
- **IA generativa / agentes:** RAG con citas verificadas, LangGraph, function calling, guardrails, evaluación adversarial y text-to-SQL sobre BigQuery.

## Proyectos destacados

### Data Engineering / Analytics Engineering

| Proyecto | Stack | Qué demuestra |
|---|---|---|
| **[Retail Order Sync Hub](https://github.com/JulioPradenas/retail-order-sync-hub)** | Python, Pub/Sub, dbt, BigQuery, Terraform, Cloud Run, GitHub Actions, MCP | Sincronización event-driven ERP ↔ marketplaces con outbox, DLQ, webhooks HMAC idempotentes, CI ≥85% y servidor MCP con IAM por scope y audit log |
| **[Torre de Control — Contact Center](https://github.com/JulioPradenas/torre-control-contact-center)** | Pub/Sub, Apache Beam, BigQuery, Looker Studio | Pipeline de streaming event-by-event con ventanas de 60 s, DLQ y 7 KPIs operacionales (SLA, AHT, FCR, abandono, CSAT, CPO) |
| **[KORA Deportes — Logística](https://github.com/JulioPradenas/kora-logistica-bq)** | BigQuery, dbt, GCP, Looker Studio | WMS + last-mile → arquitectura medallón bronze/silver/gold con un solo número para OTIF, lead time y salud de stock |
| **[CSA — Avance de obra](https://github.com/JulioPradenas/csa-obra-bq)** | BigQuery, Looker Studio, Python | Modelo estrella para avance físico vs contrato, HH por unidad y desviación de materiales, con porcentajes SUM/SUM |
| **[Retail Postventa Analytics](https://github.com/JulioPradenas/retail-postventa-analytics)** | BigQuery, dbt, Power BI, Looker Studio, Python | Analítica end-to-end de postventa con 17 modelos dbt, pruebas de calidad, CI y dashboards por audiencia |
| **[Staff Sizing & Headcount Planning](https://github.com/JulioPradenas/staff-sizing-portfolio)** | BigQuery, Python, Looker Studio | Pipeline ELT sobre 7 fuentes, modelo estrella de 276 mil registros diarios, forecast de dotación y recomendación de contratación 2027 |

### Data Science / ML aplicado

| Proyecto | Stack | Resultado |
|---|---|---|
| **[Meli Shipping Forecast](https://github.com/JulioPradenas/meli-shipping-forecast)** | LightGBM, Prophet, conformal prediction, FastAPI, Docker, Streamlit | Forecasting de demanda en 27 estados de Brasil, evaluación cost-sensitive y 311 tests · [Demo](https://meli-shipping-forecast.streamlit.app/) |
| **[Hierarchical Demand Forecasting](https://github.com/JulioPradenas/Hierarchical-Demand-Forecasting-System)** | LightGBM, MinT, DuckDB, conformal, FastAPI, Streamlit | 3.049 series de M5 Walmart, 6 niveles jerárquicos, MASE −14,8% y 135 tests · [Demo](https://hierarchical-demand-forecasting-system.streamlit.app/) |
| **[Price Intelligence de la canasta](https://github.com/JulioPradenas/price-intelligence-canasta)** | Dagster, dbt, DuckDB, LightGBM, conformal, FastAPI, Render | 1.614 series de ODEPA, MASE 1,647 vs 1,690 AutoARIMA, 44.346 alertas → 170 con FDR, 322 tests · [Dashboard](https://price-intelligence-canasta-api.onrender.com/dashboard) |
| **[Credit Scoring ML](https://github.com/JulioPradenas/credit-scoring-ml)** | WoE/IV, XGBoost, Optuna, SHAP, FastAPI, Docker | Scorecard + XGBoost con AUC-ROC 0,866, explicabilidad y API lista para producción · [Demo](https://credit-scoring-ml-vzrhysf4yc82rka48vzptk.streamlit.app) |
| **[Fraude tarjeta de crédito](https://github.com/JulioPradenas/fraude-tarjeta-credito)** | LightGBM, XGBoost, Optuna, FastAPI, Streamlit | Fraude con 0,17% de positivos, optimización de PR-AUC y thresholds por costo asimétrico; 44 tests |
| **[Document Authentication CV](https://github.com/JulioPradenas/document-authentication-cv)** | PyTorch, EfficientNet-B0, Grad-CAM, FastAPI | Detección de documentos falsificados con explicación visual; 272 tests y 87% de cobertura · [Demo](https://huggingface.co/spaces/Pradnas/document-authentication-dashboard) |
| **[Anomaly Detection + LLM](https://github.com/JulioPradenas/anomaly-detection-llm)** | LOF, MLflow, Evidently, LangGraph, FastAPI, Streamlit | 4,7M de eventos, LOF F1 0,947, agente de investigación y monitoreo de drift; 97 tests · [Demo](https://anomaly-detection-llm.streamlit.app/) |
| **[Seguros colectivos — renovación](https://github.com/JulioPradenas/seguros-colectivos-renovacion)** | DuckDB, GLM frecuencia-severidad, IBNR, credibilidad | Renovación y suficiencia de primas en salud y vida con cartera sintética calibrada |

### BI / Analytics

| Proyecto | Qué aporta |
|---|---|
| **[Meli Fulfillment en BigQuery](https://github.com/JulioPradenas/meli-fulfillment-bq)** | Un solo número para promesa vs entrega real, atrasos y cancelaciones logísticas |
| **[Latam Uniforms — demanda y stock](https://github.com/JulioPradenas/latam-uniforms-portfolio)** | ~9.000 transacciones, plan de compra de 14.838 unidades, escenarios y safety stock en Looker Studio |
| **[E-commerce Analytics Pipeline](https://github.com/JulioPradenas/ecommerce-analytics-pipeline)** | GA4 → BigQuery → QA → funnel → Looker Studio; hallazgo mobile: 58% del tráfico y 3,2× menos conversión |
| **[Pricing Health Check MELI](https://github.com/JulioPradenas/pricing-health-check-mlc)** | Auditoría competitiva, elasticidad y simulación de repricing con bandits Thompson Sampling |
| **[Power BI — Mantenimiento OT](https://github.com/JulioPradenas/powerbi-mantenimiento-ot)** | Analítica de mantenimiento industrial de órdenes de trabajo en Power BI |

### IA generativa / agentes

| Proyecto | Stack | Qué demuestra |
|---|---|---|
| **[Agente de comercio WhatsApp](https://github.com/JulioPradenas/agente-comercio-whatsapp)** | LangGraph, RAG, function calling, guardrails, Looker Studio | 30/30 rutas y herramientas, 16/16 pruebas adversariales, 80% de contención y US$0,0011 por conversación |
| **[Radar Normativo CMF](https://github.com/JulioPradenas/radar-normativo-cmf)** | LangGraph, BigQuery, dbt, Dagster, Gemini, RAG híbrido | Grafo de normas, vigencia, citas validadas y evaluación de 27 preguntas; exact match de citas 1,00 |
| **[Base Viva / RAG-AXIA](https://github.com/JulioPradenas/RAG-AXIA)** | MCP, permisos por grupo, citas y vigencia documental | Servidor MCP que respeta permisos por departamento y advierte documentos vencidos |
| **[FAN Salmonicultura](https://github.com/JulioPradenas/fan-salmonicultura-chile)** | Datos satelitales, Copernicus, anomalías, LLM | Monitor semanal de floraciones algales nocivas y estudio de factibilidad con resultado negativo documentado |

## Stack

- **Datos:** Python, SQL avanzado, BigQuery, dbt, Airflow, Dagster, DuckDB, GCP, AWS, Databricks Lakehouse, Delta Lake.
- **ML:** LightGBM, XGBoost, scikit-learn, PyTorch, Prophet, statsforecast, conformal prediction, Optuna, SHAP, MLflow.
- **IA y agentes:** LangGraph, LangChain, Gemini, Claude, RAG, function calling, MCP, text-to-SQL, guardrails.
- **BI y producción:** Power BI, Looker Studio, Tableau, FastAPI, Docker, GitHub Actions, Terraform, Evidently, Streamlit, Render.

## Cómo trabajo

- **El dato manda:** incertidumbre explícita, backtesting, validación fuera de tiempo y límites declarados.
- **IA con evidencia:** citas verificadas, abstención, guardrails y evaluación; el LLM interpreta, el código y el humano controlan.
- **Costo y latencia son parte del producto:** tokens, costo por consulta y latencia.
- **Reproducibilidad:** tests, CI, Docker, MLflow/Evidently y READMEs con métricas y límites.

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
