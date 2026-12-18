# PGLoader — estudo de caso

Plataforma DataOps com IA que deu autonomia aos times de Operação e Implantação sobre as cargas de dados de uma fintech. Case premiado no PGStars 2026.

Estudo de caso público: sem código, telas ou dados da empresa.

## O problema
Os times dependiam da engenharia para reprocessar carga, consultar status e entender falha. Diagnóstico levava cerca de 2 horas.

## A solução
Painel web integrado via API REST ao Apache Airflow, com monitoramento e disparo de DAGs, módulo de IA que traduz logs em diagnóstico em linguagem natural, dashboards de KPIs e SLAs e ciclo DevOps completo com Docker, Nginx, CI/CD e qualidade medida.

## Decisões
- Autonomia com rastreabilidade, não acesso liberado ao Airflow.
- IA como tradutora do log, não como operadora: quem executa é a pessoa, com trilha de auditoria.
- Produto interno com padrão de produto externo.

## Resultado
- 308 horas por mês devolvidas aos times
- Diagnóstico de cerca de 2 horas para segundos
- ROI documentado de 455%, payback de aproximadamente 9 dias
- Score 97,9 de qualidade no SonarQube
- Em produção desde abril de 2026, premiado no PGStars

## Stack
React 19 · TypeScript · Vite · FastAPI · Python · PostgreSQL · Docker · Nginx · Apache Airflow · Claude API · OpenRouter · SonarQube · OCI
