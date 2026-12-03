# Protótipo navegável

Protótipo do AssessPro para validar fluxo e layout antes do MVP. Usa dados simulados, não tem back-end e não chama a API do Claude.

## Como abrir

Abra `index.html` em qualquer navegador. É um arquivo único, sem instalação. Os dados ficam no navegador (localStorage); o botão "Reiniciar dados" volta ao estado inicial.

Na faixa do topo, alterne entre **Candidato** e **Admin**.

- Conta de candidato de exemplo: `ana.ribeiro@example.com` / `demo123`
- Admin: o acesso de exemplo já vem preenchido.

## O que cobre

**Candidato (PT/EN, celular e desktop)**
- Cadastro com nome, e-mail, senha, empresa, cargo, idade, LinkedIn e consentimento (texto LGPD em definição).
- Escolha da profissão: Analista de Dados, Gerente de Projetos, Arquiteto de Soluções, Arquiteto Corporativo e Arquiteto TOGAF.
- Questionário em duas etapas, com aviso entre elas:
  - **Hard Skills:** perguntas técnicas em dificuldade crescente e de experiência.
  - **Soft Skills:** situações do dia a dia ("Como você agiria?"), com respostas abertas avaliadas pela IA e justificativa opcional nas de escolha.
- Relatório com nota final comentada, notas e comentários separados de Hard Skills e Soft Skills, competências, pontos altos, desafios, considerações finais e plano de aprimoramento.
- Simulação do e-mail e do PDF enviados ao candidato e ao admin, com anexo de perguntas e respostas.
- Histórico de assessments e opção de refazer o teste.

**Admin**
- Visão geral com indicadores e distribuição por nível.
- CRUD de profissões com nível de referência.
- Geração de perguntas por IA (simulada) com revisão antes de publicar e checagem da composição do questionário.
- Candidatos com filtros, exportação CSV e relatório completo com as respostas.
- Vagas compatíveis no LinkedIn (só para o admin): links para buscas reais por profissão e nível, e cards ilustrativos.

## Arquivos

- `index.html`: o protótipo.
- `exemplo-relatorio-thiago-ramos.pdf`: exemplo do PDF enviado ao candidato (candidato fictício), com o anexo de perguntas e respostas.

## Limitações conhecidas

- Os textos dos relatórios são exemplos fixos por profissão; no MVP, o Claude escreve cada relatório a partir das respostas.
- A geração de perguntas por IA usa modelos de pergunta; no MVP, o Claude gera perguntas específicas da profissão.
- O LinkedIn não oferece API pública de vagas. Os botões abrem buscas reais; os cards são ilustrativos.
