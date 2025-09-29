## Introdução
Este documento atua como um adendo aos casos de uso do Sistema Tutor Virtual com Inteligência Artificial, reunindo requisitos funcionais e não funcionais que não estão claramente delineados nos diagramas. O objetivo é garantir que o alcance e a qualidade esperados do sistema sejam bem entendidos, orientando tanto o processo de desenvolvimento quanto a avaliação do produto final.

## Funcional
O sistema deve promover o aprendizado dos alunos ao oferecer os seguintes recursos:
• Autenticação de usuários para acesso a um ambiente personalizado.
• Pesquisa de tópicos e disposição de resumos elaborados pela IA.
• Capacidade de gerar perguntas abertas, com respostas que se ajustem ao nível do aluno.
• Monitoramento do histórico, permitindo que o estudante revise suas interações anteriores.
• Atualização e supervisão de conteúdos pelos tutores, garantindo a confiabilidade pedagógica.
• Gestão de usuários e avaliação do desempenho pelo administrador do sistema.

## Segurança
• O acesso ao sistema requer autenticação do usuário.
• Informações pessoais e históricos de estudo precisam ser armazenados de forma segura, utilizando criptografia tanto em repouso quanto em trânsito.
• Para tutores e administradores, recomenda-se a utilização de autenticação em dois fatores, que aumenta a segurança contra acessos não autorizados.
• Todas as atividades dos alunos devem ser registradas para assegurar a rastreabilidade.

## Usabilidade
• A interface precisa ser intuitiva, utilizando uma linguagem clara e acessível para alunos de diferentes níveis.
• O sistema deve ser flexível, operando em navegadores e em dispositivos móveis.
• A navegação deve ser simples, permitindo que os alunos localizem rapidamente o recurso desejado (pesquisa, perguntas, histórico).
• Recomenda-se a adoção de cores e contrastes adequados, evitando combinações que possam dificultar a visualização para pessoas com daltonismo.
• A experiência do usuário deve ser enriquecedora, transmitindo clareza e incentivando o aluno a prosseguir com seus estudos.

## Confiabilidade
• O sistema deve assegurar alta disponibilidade, proporcionando acesso contínuo (24/7) ao tutor virtual.
• Em caso de falha de comunicação com serviços externos (como uma base de conhecimento da IA), o sistema deve alertar o usuário e, se possível, sugerir soluções locais.
• As respostas da IA devem ser coerentes em um nível pedagógico e ajustadas regularmente pelo tutor ou curador.

## Desempenho
• O tempo de resposta para perguntas simples não deve exceder 3 segundos.
• Perguntas mais complexas, que necessitam de processamento adicional, devem ser respondidas em até 10 segundos em 90% das ocorrências.
• O sistema precisa ser capaz de atender a múltiplos alunos simultaneamente, escalando recursos conforme necessário.

## Requisitos Funcionais (Detalhado)

Os requisitos funcionais detalham as ações que o sistema deve realizar, sendo estritamente relacionados aos casos de uso planejados.

****RF01 – Autenticação de Usuário  
O sistema deve permitir que os usuários façam login e logout, assegurando um acesso seguro aos perfis de aprendizado dos alunos.

****RF02 – Pesquisa de Tema de Estudo  
O estudante deve ser capaz de buscar um tema e receber resumos e materiais organizados por meio da inteligência artificial.

****RF03 – Realizar Pergunta ao Tutor Virtual (UC01)  
O aluno deve ter a possibilidade de fazer perguntas abertas, recebendo respostas detalhadas que se adequem ao seu nível de conhecimento.

****RF04 – Histórico de Estudos  
O sistema deve conservar um registro de pesquisas, perguntas e recomendações, permitindo que o aluno revise conteúdos previamente explorados.

****RF05 – Atualização de Conteúdo Didático (UC02)  
O tutor ou curador deve ter a função de revisar, adicionar e atualizar os materiais disponíveis no sistema, garantindo a confiabilidade pedagógica.

****RF06 – Administração de Usuários  
O administrador deve gerir as contas de alunos e tutores, bem como configurar as permissões de acesso.

****RF07 – Monitoramento do Desempenho da IA  
O administrador deve acompanhar métricas de desempenho, como a disponibilidade e a qualidade das respostas geradas.

## Regras de Negócio
• Apenas usuários autenticados podem formular perguntas e acessar seu histórico.
• Todas as interações devem ser registradas automaticamente no perfil do aluno.
• A curadoria de conteúdo é de responsabilidade exclusiva de tutores ou curadores de conteúdo autorizados.
• Se a IA não conseguir fornecer uma resposta satisfatória, deve sugerir materiais complementares ou indicar fontes externas confiáveis.
• O sistema deve priorizar respostas pedagógicas que se adequem ao nível do aluno, levando em consideração seu histórico de progresso.