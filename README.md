# Oi, eu sou a Mari Costa 👋

**Engenheira de Dados · Analytics Engineer**

Vim da análise de dados para a engenharia. Por isso construo pipelines pensando em quem vai **consumir** o dado: modelagem com grão bem definido, métrica que fecha com a fonte e teste de qualidade antes do dashboard.

No trabalho: **Databricks (PySpark), Azure DevOps, Python, SQL e Power BI**.
Nos projetos pessoais, testo stacks de **custo zero**: dlt, dbt, Postgres/Supabase, GitHub Actions e Vercel.

<p align="left">
  <a href="https://maricoxta.github.io"><img alt="Portfólio" src="https://img.shields.io/badge/Portf%C3%B3lio-maricoxta.github.io-D4A72C?style=for-the-badge&logo=githubpages&logoColor=white"/></a>
  <a href="https://www.linkedin.com/in/marianna-coosta"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
</p>

---

## 🛠️ Projetos em destaque

> Os cases completos, com arquitetura e decisões de engenharia, estão no **[portfólio](https://maricoxta.github.io)**.

### 📈 [traffic-brain](https://github.com/maricoxta/traffic-brain): pipeline de Meta Ads com dlt + dbt
Ingestão incremental da Meta Marketing API com **reprocessamento de janela de 28 dias** (a Meta revisa conversões passadas), modelagem em camadas no dbt (staging → intermediate → marts), **snapshots SCD2**, testes de reconciliação e leads com **PII em SHA-256 (LGPD)**. CI roda a pipeline inteira num Postgres descartável a cada push.
`Python` `dlt` `dbt-core` `Postgres/Supabase` `GitHub Actions` `n8n`

### 🏛️ [legislativo-dashboard](https://github.com/maricoxta/legislativo-dashboard): dados abertos da Câmara e do Senado
Dois jobs diários no GitHub Actions: um carrega a situação dos PLs a partir dos arquivos anuais da Câmara (upsert idempotente, falha se o layout do CSV mudar), e outro **classifica os PLs por tema** com TF-IDF + Regressão Logística, com divisão temporal treino/validação/teste e avaliação gravada a cada execução. Painel em Next.js com cache de API no Postgres.
`Python` `scikit-learn` `Supabase` `GitHub Actions` `Next.js` · [🔗 no ar](https://legislativo-dashboard.vercel.app/)

### 🐺 [painel-de-gastos](https://painel-de-gastos-alcateia.vercel.app): finanças pessoais para uma mentoria
Ingestão de extratos em **OFX, CSV, XLSX e PDF** com detecção de formato pelo conteúdo, deduplicação, projeção de parcelas e categorização por regras aprendidas. Isolamento por usuária com **Row Level Security**, concorrência otimista e trilha de auditoria.
`Python` `Flask` `Supabase (RLS)` `Vercel`

### 📅 [meu-planner](https://github.com/maricoxta/meu-planner): planner integrado ao Google Agenda
OAuth com o refresh token guardado só no servidor (Edge Function), RLS por usuária e compartilhamento só leitura.
`Supabase` `Edge Functions` `Google Calendar API` · [🔗 no ar](https://meu-planner-gray.vercel.app)

---

## 🧰 Stack

| Área | Ferramentas |
|---|---|
| Linguagens | Python, SQL |
| Ingestão e transformação | PySpark, dlt, dbt-core, pandas |
| Plataformas | Databricks, Azure (DevOps), Supabase/Postgres |
| Orquestração e CI | GitHub Actions, Azure DevOps, n8n |
| Visualização | Power BI, Next.js + Recharts |

## 📌 No que estou trabalhando

- **traffic-brain:** conector real da plataforma de pagamento, para medir custo por **venda** com dados reais (a atribuição já está pronta no dbt).
