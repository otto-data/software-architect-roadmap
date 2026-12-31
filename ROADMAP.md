# Roadmap de formação — Software Architect

**Carga total:** 960 horas · **Ritmo:** 10 horas/semana · **Duração estimada:** 96 semanas (cerca de 22 meses)

## Objetivo

Desenvolver, de forma progressiva, a capacidade de projetar, implementar, avaliar e evoluir sistemas de software, conectando engenharia de software, arquitetura de soluções, arquitetura corporativa, cloud, dados e IA.

O ponto de partida considera experiência prévia em Cloud Architecture e Data Architecture, mas fundamentos de programação e engenharia de software serão construídos desde o início.

## Distribuição dos módulos

| # | Módulo | Horas | Pré-requisitos |
|---|---|---:|---|
| 01 | Fundamentos de programação — Python e lógica | 100 | Nenhum |
| 02 | Ciência da computação e fundamentos de sistemas | 80 | 01 |
| 03 | Desenvolvimento web, APIs e bancos de dados | 90 | 01–02 |
| 04 | Engenharia de software e qualidade | 90 | 03 |
| 05 | Design e arquitetura de software | 100 | 03–04 |
| 06 | Dados, integração e contratos | 70 | 03–05 |
| 07 | Sistemas distribuídos e microsserviços | 100 | 05–06 |
| 08 | Cloud, containers, DevOps e plataformas | 90 | 02–07 |
| 09 | Segurança, observabilidade e confiabilidade | 70 | 03–08 |
| 10 | Solution Architecture e Enterprise Architecture | 70 | 05–09 |
| 11 | Data Architecture e AI Architecture | 50 | 03, 06–10 |
| 12 | Liderança, arquitetura evolutiva e projeto final | 50 | Todos |

## Rotina semanal sugerida

| Dia | Atividade | Horas |
|---|---|---:|
| Segunda | Conceitos e aulas | 2 |
| Terça | Exercícios de programação | 2 |
| Quarta | Leitura e documentação técnica | 2 |
| Quinta | Laboratório prático | 2 |
| Sábado | Projeto, revisão e documentação | 2 |
| **Total** | | **10** |

Distribuição orientativa: 3h teoria, 4h exercícios/implementação, 2h projeto e 1h revisão/documentação. Ajuste conforme a dificuldade do módulo.

## Conteúdo e entregáveis por módulo

### 01 — Fundamentos de programação (100h)
- Lógica, algoritmos, variáveis, tipos, operadores, condicionais e laços.
- Funções, módulos, estruturas de dados, arquivos, exceções e ambiente Python.
- Git básico e depuração.
- **Projeto:** gerenciador de tarefas em Python, com persistência em arquivo e testes básicos.
- **Conclusão:** resolver problemas pequenos sem copiar soluções; explicar o código e tratar entradas inválidas.

### 02 — Ciência da computação e sistemas (80h)
- Algoritmos, complexidade, estruturas de dados, memória e processos.
- Linux, shell, sistemas operacionais, redes, DNS, HTTP/TLS e fundamentos de computação.
- **Laboratório:** analisar uma aplicação local, processos, portas, DNS e tráfego HTTP.
- **Conclusão:** explicar os fundamentos de execução e comunicação entre sistemas.

### 03 — Web, APIs e bancos de dados (90h)
- HTML/CSS/JavaScript em nível de leitura e integração; HTTP, REST e JSON.
- Python para APIs, autenticação básica, SQL, PostgreSQL, modelagem relacional e índices.
- **Projeto:** API REST de tarefas ou catálogo com PostgreSQL, documentação e migrações.
- **Conclusão:** construir, testar e documentar uma API persistente.

### 04 — Engenharia de software e qualidade (90h)
- Git e GitHub, organização de código, princípios SOLID, refatoração e code review.
- Testes unitários, integração e contrato; CI, lint e qualidade.
- **Projeto:** adicionar suíte de testes e pipeline CI à API do módulo 03.
- **Conclusão:** demonstrar mudanças rastreáveis, testadas e reproduzíveis.

### 05 — Design e arquitetura de software (100h)
- Modularidade, coesão, acoplamento, camadas, ports and adapters, clean architecture.
- Design patterns, domain-driven design (fundamentos), atributos de qualidade e trade-offs.
- C4 Model: Context, Container e Component; ADRs.
- **Projeto:** evoluir a API para um modular monolith e documentar arquitetura.
- **Conclusão:** justificar limites de módulos, dependências e decisões com requisitos concretos.

### 06 — Dados, integração e contratos (70h)
- Modelagem de dados, APIs, eventos, filas, integração síncrona e assíncrona.
- Versionamento de contratos, idempotência, schema evolution e consistência.
- **Laboratório:** integrar dois componentes usando eventos e documentar contratos.
- **Conclusão:** selecionar padrões de integração e explicar suas consequências.

### 07 — Sistemas distribuídos e microsserviços (100h)
- Consistência, disponibilidade, particionamento, latência e falhas parciais.
- Comunicação, descoberta, gateway, saga, outbox, retry, timeout e circuit breaker.
- **Projeto:** decomposição justificada de um domínio em serviços, com testes de falha.
- **Conclusão:** explicar quando não usar microsserviços e demonstrar resiliência básica.

### 08 — Cloud, containers, DevOps e plataformas (90h)
- Docker, imagens, redes, volumes, Kubernetes fundamentos e infraestrutura como código.
- CI/CD, ambientes, configuração, secrets e estratégias de implantação.
- **Projeto:** empacotar e implantar a aplicação; provisionar infraestrutura com Terraform.
- **Conclusão:** reproduzir implantação e explicar escolhas operacionais e de custo.

### 09 — Segurança, observabilidade e confiabilidade (70h)
- Threat modeling, identidade, autorização, OWASP, gestão de segredos e supply chain.
- Logs, métricas, traces, SLI/SLO, alertas, backup, recuperação e continuidade.
- **Projeto:** threat model, instrumentação e runbook operacional.
- **Conclusão:** identificar riscos prioritários e propor controles verificáveis.

### 10 — Solution Architecture e Enterprise Architecture (70h)
- Requisitos funcionais/não funcionais, stakeholders, capability maps e arquitetura atual/alvo.
- TOGAF e ArchiMate em nível introdutório; governança, roadmaps e análise de opções.
- **Projeto:** arquitetura de solução e roadmap de transformação para um caso empresarial.
- **Conclusão:** conectar objetivos de negócio, capacidades, aplicações, dados e tecnologia.

### 11 — Data Architecture e AI Architecture (50h)
- Data platforms, lakehouse, pipelines, governança, qualidade, linhagem e segurança de dados.
- Fundamentos de arquitetura de IA, RAG, embeddings, avaliação, segurança e observabilidade de aplicações com LLM.
- **Projeto:** protótipo RAG sobre dados documentais, com avaliação e limites documentados.
- **Conclusão:** desenhar fluxo de dados/IA considerando qualidade, custo, privacidade e confiabilidade.

### 12 — Liderança, arquitetura evolutiva e capstone (50h)
- Comunicação executiva, facilitação, influência, gestão de riscos e decisões.
- Fitness functions, evolução arquitetural, modernização e gestão de dívida técnica.
- **Projeto final:** arquitetura ponta a ponta de uma solução empresarial, com C4, ADRs, requisitos, segurança, operação, custos e roadmap.
- **Conclusão:** apresentar e defender decisões, alternativas, trade-offs e plano de evolução.

## Projetos de portfólio

1. Gerenciador de tarefas em Python.
2. Coleção de exercícios de algoritmos e estruturas de dados.
3. API REST com PostgreSQL.
4. Pipeline de testes e CI.
5. Modular monolith com diagramas C4.
6. Integração por eventos e contratos.
7. Sistema distribuído com cenários de falha.
8. Implantação cloud com Terraform.
9. Threat model, observabilidade e runbook.
10. Arquitetura corporativa e roadmap.
11. Protótipo RAG com avaliação.
12. Capstone de arquitetura empresarial.

## Critérios gerais de conclusão

Um módulo só deve ser marcado como concluído quando:
- os conceitos centrais puderem ser explicados com palavras próprias;
- os exercícios e laboratórios estiverem versionados;
- houver ao menos um entregável verificável;
- decisões arquiteturais relevantes estiverem registradas;
- limitações, riscos e aprendizados estiverem documentados.

## Recursos iniciais

- [CS50's Introduction to Programming with Python](https://cs50.harvard.edu/python/)
- [CS50x — Introduction to Computer Science](https://cs50.harvard.edu/x/)
- [Pro Git — edição em português](https://git-scm.com/book/pt-br/v2)
- [C4 Model](https://c4model.com/)
- [CS50 SQL](https://cs50.harvard.edu/sql/)
- [Docker Get Started](https://docs.docker.com/get-started/)
- [Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/)
- [Terraform Tutorials](https://developer.hashicorp.com/terraform/tutorials)
- [Azure Well-Architected](https://learn.microsoft.com/azure/well-architected/)
- Livro: *Fundamentals of Software Architecture*, Mark Richards e Neal Ford.
- Livro: *Software Architecture: The Hard Parts*, Neal Ford et al.
- Livro: *Designing Data-Intensive Applications*, Martin Kleppmann.

## Princípio de adaptação

As horas são estimativas de planejamento, não prazos rígidos. Se um tópico já estiver dominado, produza uma evidência curta e avance. Se não estiver, aprofunde antes de seguir. O objetivo é competência demonstrável, não apenas cumprir calendário.
