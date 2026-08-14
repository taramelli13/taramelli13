# Ygor Taramelli

Sou nutricionista e comecei a programar por um motivo bem prático: **os softwares que eu
usava no trabalho nunca resolviam tudo o que eu precisava.**

Durante bastante tempo mantive várias assinaturas ao mesmo tempo, alternando entre
sistemas diferentes para acompanhar pacientes, consultas, treinos e outras partes da
rotina. Acompanho a evolução das IAs há muito tempo, e em algum momento me pareceu mais
interessante aprender a construir algumas dessas soluções do que continuar esperando pela
ferramenta ideal. Foi assim que entrei em programação.

Hoje os problemas que conheço da prática são o meu ponto de partida. Alguns dos projetos
abaixo são usados por mim e pelos meus pacientes, o que me deixa acompanhar o ciclo
inteiro: construir, colocar no ar, receber feedback, encontrar problemas e continuar
melhorando.

---

## O que estou construindo agora

### Sistema de acompanhamento nutricional — repositório privado

Meu projeto mais recente nasceu da mesma ideia que me fez começar a programar: diminuir a
quantidade de ferramentas necessárias para acompanhar um paciente. A aplicação centraliza
plano alimentar, registro de refeições, adesão e evolução num lugar só.

A parte que mais me interessa é a IA integrada ao app, pensada para o momento social.
O paciente está num restaurante e o que ele planejou comer não está no cardápio: em vez de
sair da dieta ou abrir mão do jantar, ele troca pelo que tem ali mantendo as mesmas
calorias e macros. O objetivo é tirar a culpa e a privação da conta — que é o que faz
paciente abandonar acompanhamento.

No backend, Java 21 com Spring Boot e PostgreSQL, migrations em Flyway e testes de
integração rodando contra um Postgres real via Testcontainers. As entidades de persistência
são separadas do domínio, e 15 regras de ArchUnit quebram o build se alguém atravessar
essa fronteira: a arquitetura é verificada pelo CI, não confiada à boa vontade de quem
escreve. As decisões que não são óbvias ficam registradas em ADRs, com o custo assumido.

A base atual tem **179 testes unitários e 49 de integração**.

O repositório fica fechado enquanto o projeto lida com dado real de paciente. Posso mostrar
o código numa conversa.

`Java` · `Spring Boot` · `PostgreSQL` · `Flyway` · `Testcontainers` · `Docker`

## Em produção

### [retorno-recall](https://github.com/taramelli13/retorno-recall) — no ar, cerca de 30 pacientes ativos

Criei para resolver uma tarefa da minha rotina: descobrir quais pacientes estavam próximos
do período de retorno e precisavam ser contatados. Hoje o sistema faz isso sozinho, toda
manhã, e é o que eu abro às 8h.

A regra de negócio mora em SQL e é testada contra Postgres real, porque uma lista que erra
uma vez deixa de ser usada. Foi também o primeiro projeto em que lidei com o que aparece
quando o software deixa de ser exercício: autenticação, migrations, tarefas agendadas,
deploy e testes.

`Next.js 16` · `TypeScript` · `PostgreSQL` · `Prisma` · `Vitest` · `Vercel`

## Em desenvolvimento

### [hipertrofia-ai](https://github.com/taramelli13/hipertrofia-ai)

Assistente de treino que responde citando a fonte científica de cada afirmação. RAG com
busca vetorial local — sem citação verificável, um assistente de saúde é um gerador de
palpite confiante.

Construí para aprender RAG na prática. A ideia é montar uma base de conhecimento de
nutrição e integrá-lo ao app principal, para os pacientes tirarem dúvidas.

`Next.js` · `TypeScript` · `RAG` · `busca vetorial` · `Claude`

## Dados e modelos

Antes de construir produto eu passei um tempo em modelagem, e ainda uso isso.

| Projeto                                                                                                | O que é                                                  | Ferramenta                  |
| ------------------------------------------------------------------------------------------------------ | --------------------------------------------------------- | --------------------------- |
| [favorita-forecasting](https://github.com/taramelli13/favorita-forecasting)                             | Previsão de vendas diárias, 90 features, NWRMSLE 0.5236 | LightGBM + XGBoost          |
| [datarisk-credit-scoring](https://github.com/taramelli13/datarisk-credit-scoring)                       | Probabilidade de default com validação temporal         | LightGBM                    |
| [solinfitec-solix-disease-detection](https://github.com/taramelli13/solinfitec-solix-disease-detection) | Doenças em lavoura, detecção multimodal                | Swin + Temporal Transformer |
| [customer-segmentation-rfm](https://github.com/taramelli13/customer-segmentation-rfm)                   | Segmentação RFM sobre o UCI Online Retail               | KMeans                      |

Todos usam dado público ou sintético. São estudos, não trabalho de cliente.

---

## Stack

- **Backend** — Java 21 · Spring Boot · Spring Security (JWT, BCrypt) · JPA/Hibernate · PostgreSQL · Flyway
- **Web** — TypeScript · Next.js (App Router, Server Components) · React · Prisma · Tailwind · shadcn/ui
- **Testes** — JUnit 5 · AssertJ · ArchUnit · Testcontainers · Vitest · Testing Library
- **Dados e modelagem** — Python · pandas · scikit-learn · LightGBM · XGBoost · PyTorch
- **Infraestrutura** — Docker · GitHub Actions · Vercel · Supabase

## Formação

- **Análise e Desenvolvimento de Sistemas** — PUCPR · 2025–2028

---

📍 Araçatuba/SP · ✉️ [nutriygortaramelli@gmail.com](mailto:nutriygortaramelli@gmail.com) · 💼 [LinkedIn](https://linkedin.com/in/ygor-taramelli)
