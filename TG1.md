# TG1 – Cenário de Negócio, Concepção do Sistema e Modelo de Caso de Uso.

##  Cenário de Negócio / Concepção – Sistema de Apoio a Estudos com IA.

Problema ou Oportunidade Percebida:
A educação convencional frequentemente falha em acomodar as particularidades de cada estudante. Alunos enfrentam desafios para estruturar seus estudos, entender assuntos difíceis e encontrar bons recursos educacionais. Existe uma demanda por uma plataforma digital que proporcione ensino adaptado e assistência constante.

Razão ou Justificativa:
O Sistema de Apoio a Estudos com IA permitirá que alunos tenham acesso a um tutor virtual 24/7, capaz de gerar conteúdos personalizados, esclarecer dúvidas e organizar histórico de estudo. A presença do Tutor/Curador garante que os conteúdos produzidos pela IA sejam pedagógica e didaticamente confiáveis.

Descrição Sucinta do Produto de Software:
* Faça login e acesse seu perfil;
* Pesquise temas de estudo e receba materiais sugeridos pela IA;
* Faça perguntas e obtenha respostas explicativas;
* Visualize seu histórico de pesquisas e interações;
* Receba recomendações personalizadas com base em seu progresso.
O Tutor/Curador revisa e aperfeiçoa materiais educacionais, enquanto o Administrador supervisiona os usuários e avalia a eficácia do sistema.

Clientes, Usuários e Envolvidos/Impactados:
* Clientes: Alunos do ensino médio, universitário ou cursos técnicos que buscam otimizar seu aprendizado.
* Usuários: Alunos cadastrados, tutores/curadores de conteúdo, professores que eventualmente acessam relatórios.
* Envolvidos/Impactados: Instituições de ensino, pais/responsáveis, desenvolvedores da plataforma.

Critérios de Qualidade para o Produto:
* Usabilidade: Interface intuitiva e responsiva, fácil para todos os usuários.
* Segurança: Proteção de dados pessoais e histórico de estudos.
* Confiabilidade: Alta disponibilidade do sistema e respostas consistentes da IA.
* Escalabilidade: Suporte a múltiplos usuários simultâneos, com capacidade de expansão.
* Eficiência: Respostas rápidas e relevantes da IA, otimizando o tempo de estudo.

##  Modelo de Caso de Uso
### Atores e Casos de Uso:

**Aluno**
* Realizar login e logout
* Pesquisar um tema de estudo.
* Receber resumos e materiais sugeridos pela IA.
* Fazer perguntas rápidas e receber respostas explicativas.
* Visualizar histórico de pesquisas.

**Administrador do Sistema**
* Gerenciar usuários e permissões.
* Monitorar logs e desempenho da IA.

**Tutor / Curador de Conteúdo**
* Revisar conteúdos gerados pela IA.
* Atualizar conteúdos didáticos.
* Validar recomendações personalizadas de estudo.
* Monitorar eficácia do aprendizado.

Descrição Resumida de Casos de Uso:
Fazer login e logout (Aluno): O estudante insere suas informações de acesso; o sistema verifica e concede entrada. O logout finaliza a sessão com segurança.
Buscar tema de estudo (Aluno): O estudante informa um tópico; a inteligência artificial apresenta conteúdos e materiais recomendados.
Receber resumos e materiais (Aluno): O sistema elabora resumos do tópico buscado e sugere materiais adicionais.
Realizar perguntas rápidas (Aluno): O estudante levanta dúvidas; a inteligência artificial responde de acordo com o nível do aluno.
Ver histórico de pesquisas (Aluno): O estudante consulta o histórico de interações, podendo rever os conteúdos aprendidos.
Gerenciar usuários e permissões (Administrador): Adiciona, modifica ou exclui usuários e define níveis de acesso.
Monitorar registros e desempenho da IA (Administrador): Analisa métricas de uso e performance, assegurando a qualidade do sistema.
Revisar conteúdos gerados pela IA (Tutor/Curador): Valida ou ajusta os materiais para assegurar a qualidade educacional.
Atualizar conteúdos didáticos (Tutor/Curador): Insere novos materiais, fontes e referências confiáveis no sistema.
Validar recomendações de estudo (Tutor/Curador): Confirma se as sugestões de estudo são apropriadas para o progresso e o perfil do estudante.
Monitorar eficácia do aprendizado (Tutor/Curador): Acompanha as métricas de desempenho e indica melhorias nos conteúdos e na IA.

Caso de Uso Crítico / Mais Importante:
Pesquisar um tema de estudo (Aluno)
* Ator Primário: Aluno
* Objetivo: Receber conteúdos relevantes e explicações detalhadas sobre um tema.
* Pré-condição: Aluno autenticado no sistema.
Fluxo Principal:
1. Estudante coloca o tópico ou palavra-chave.
2. Sistema faz uma solicitação à IA para tratar o tópico.
3. IA cria um resumo, recomenda materiais extras e mostra exemplos.
4. Sistema apresenta os resultados ao estudante.
5. Estudante é capaz de interagir com a IA, fazendo perguntas adicionais.

Pós-condição: O estudante recebe informações pertinentes, e o registro é renovado.

Exceções: Se não houver conteúdo disponível, a IA sugere tópicos correlatos ou aponta fontes externas confiáveis.


<img width="660" height="611" alt="image" src="https://github.com/user-attachments/assets/db7995aa-95d9-4f23-8dfc-3cbeb7ed1476" />




