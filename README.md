# Ygor Taramelli

**Nutricionista em Araçatuba/SP. Escrevo o software que uso no consultório.**

Não escolhi esses problemas num catálogo de projetos: eu os tinha. O paciente termina a
consulta, sai e some; três meses depois desistiu do acompanhamento e eu só percebo pela
agenda vazia. Isso não é um exercício de portfólio — é a minha segunda-feira. O usuário
dos sistemas abaixo sou eu, e é por isso que eles precisam funcionar de verdade.

Escrevo em TypeScript e Python. Gosto de deixar a regra de negócio explícita e testada
antes de existir interface, e de não instalar dependência para resolver o que trinta
linhas resolvem.

---

## Em produção

### [retorno-recall](https://github.com/taramelli13/retorno-recall) — no ar, cerca de 30 pacientes ativos

Toda manhã, uma lista curta e confiável de quem precisa remarcar consulta. A regra de
negócio mora em SQL e é testada contra Postgres real, porque uma lista que erra uma vez
deixa de ser usada. Autenticação própria com token assinado (HMAC-SHA256), migrations
versionadas e resumo diário por cron.

`Next.js 16` · `TypeScript` · `PostgreSQL` · `Prisma` · `Vitest` · `Vercel`

## Em desenvolvimento

### [intervalo](https://github.com/taramelli13/intervalo)

Mudança de comportamento alimentar entre uma consulta e outra — a parte do trabalho que
não cabe nos 50 minutos do consultório. Protocolo clínico versionado, seed executável e
escores calculados por TRI. Políticas de acesso por linha no banco, porque é dado de saúde.

`TypeScript` · `Supabase` · `PostgreSQL` · `RLS` · `GitHub Actions` · `Vitest`

### [hipertrofia-ai](https://github.com/taramelli13/hipertrofia-ai)

Assistente de treino que responde citando a fonte científica de cada afirmação. RAG com
busca vetorial local — sem citação verificável, um assistente de saúde é um gerador de
palpite confiante.

`Next.js` · `TypeScript` · `RAG` · `busca vetorial` · `Claude`

## Dados e modelos

Antes de construir produto eu passei um tempo em modelagem, e ainda uso isso.

| Projeto | O que é | Ferramenta |
|---|---|---|
| [favorita-forecasting](https://github.com/taramelli13/favorita-forecasting) | Previsão de vendas diárias, 90 features, NWRMSLE 0.5236 | LightGBM + XGBoost |
| [datarisk-credit-scoring](https://github.com/taramelli13/datarisk-credit-scoring) | Probabilidade de default com validação temporal | LightGBM |
| [solinfitec-solix-disease-detection](https://github.com/taramelli13/solinfitec-solix-disease-detection) | Doenças em lavoura, detecção multimodal | Swin + Temporal Transformer |
| [customer-segmentation-rfm](https://github.com/taramelli13/customer-segmentation-rfm) | Segmentação RFM sobre o UCI Online Retail | KMeans |

Todos usam dado público ou sintético. São estudos, não trabalho de cliente.

---

## Stack

- **Dia a dia** — TypeScript · Next.js (App Router, Server Components) · PostgreSQL · Prisma · Tailwind · Vitest · Vercel
- **Dados** — Python · pandas · scikit-learn · LightGBM · XGBoost · PyTorch
- **Também** — Git · SQL · Supabase · GitHub Actions

## Formação

- **MBA em Data Science e Analytics** — USP/ESALQ · 2025–2027
- **Tecnólogo em Big Data e Inteligência Analítica** — PUCPR · 2024–2026
- **Nutrição** — a razão de os problemas acima serem reais

---

📍 Araçatuba/SP · ✉️ [nutriygortaramelli@gmail.com](mailto:nutriygortaramelli@gmail.com) · 💼 [LinkedIn](https://linkedin.com/in/ygor-taramelli)
