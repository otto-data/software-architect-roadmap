# Aplicação web — Mapa do Arquiteto

Dashboard responsivo para acompanhar a trilha de 960 horas, registrar sessões de estudo, realizar avaliações e visualizar a evolução.

## Stack
- HTML, CSS e JavaScript (sem etapa de build).
- Supabase Auth para contas e login.
- Supabase PostgreSQL para progresso, tentativas de avaliação e sessões de estudo.
- Row Level Security (RLS): cada usuário só consulta e altera seus próprios registros.

## Executar localmente
1. Crie um projeto em [Supabase](https://supabase.com/).
2. Abra **SQL Editor** no painel e execute todo o conteúdo de [schema.sql](schema.sql).
3. Em **Project Settings → API**, copie Project URL e anon/public key.
4. Copie `config.example.js` para `config.js` e preencha as duas credenciais.
5. Inclua a configuração no HTML, antes de `app.js`, adicionando:
   `<script src="config.js"></script>`
   logo antes da linha que carrega `app.js`.
6. Sirva a pasta `app` com um servidor HTTP local (por exemplo, VS Code Live Server). Não abra o HTML via `file://`.

## Publicar
A pasta `app` pode ser publicada como site estático em Netlify, Vercel ou GitHub Pages. Configure `config.js` com a URL e a chave anon/public do Supabase antes da publicação. A chave anon é própria para uso no cliente quando RLS está corretamente habilitado; **nunca** coloque a chave `service_role` no navegador ou no GitHub.

## O que já funciona
- Cadastro e login por e-mail/senha.
- Dashboard com percentual de módulos concluídos, horas estudadas, módulos concluídos e média das avaliações.
- Trilha visual dos 12 módulos, com objetivos, conteúdo, entregáveis e status.
- Registro de sessões com data, módulo, horas e notas.
- Avaliação inicial de lógica e Python (5 questões), correção automática e histórico de tentativas.
- Persistência no PostgreSQL e isolamento de dados por usuário.

## Regra de evolução
O percentual geral usa a carga horária dos módulos marcados como concluídos, dividida por 960 horas. Horas de estudo e notas de avaliações aparecem em indicadores separados, evitando confundir tempo investido com domínio comprovado. A conclusão do módulo é um marco manual e deve ocorrer somente quando os critérios de entrega forem atendidos.

## Próximas evoluções recomendadas
- Cadastro de aulas e avaliações para os 12 módulos.
- Rubricas de projetos e validação de entregáveis.
- Gráficos de horas por semana e evolução de notas.
- Recuperação de senha e confirmação de e-mail customizada.
- Testes automatizados e pipeline de deploy.
