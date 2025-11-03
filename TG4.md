Aplicação dos Padrões GRASP

A modelagem do caso de uso “Solicitar Auxílio ao Tutor Virtual (IA)” utilizou quatro princípios fundamentais do conjunto de padrões GRASP — Criador, Controlador, Alta Coesão e Baixo Acoplamento — para definir adequadamente a distribuição de responsabilidades entre os objetos do sistema.

 1. Criador (Creator)

O padrão Criador foi aplicado à classe TutorVirtual, que é responsável pela criação de objetos da classe Interacao. Essa escolha se baseia no fato de que o Tutor Virtual possui as informações e o contexto necessários para gerar novas interações, como o aluno solicitante e o conteúdo da dúvida.
Motivo da utilização: essa abordagem mantém o encapsulamento dos dados e evita dependências externas desnecessárias, assegurando coesão entre as responsabilidades do TutorVirtual e o ciclo de vida da Interacao.

 2. Controlador (Controller)

A classe ControladorPergunta foi introduzida para atuar como intermediária entre a interface do usuário e as classes de negócio. Ela coordena o fluxo de execução do caso de uso, recebendo a dúvida do aluno, encaminhando-a ao Tutor Virtual, e posteriormente registrando o resultado no histórico.
Motivo da utilização: o uso do padrão Controlador evita que a interface do usuário (InterfaceAluno) fique sobrecarregada com regras de negócio, promovendo baixo acoplamento entre a camada de apresentação e a lógica do sistema, além de centralizar o controle do processo de interação.

 3. Alta Coesão (High Cohesion)

O sistema foi projetado com classes que possuem responsabilidades únicas e bem definidas.

InterfaceAluno: responsável apenas pela comunicação com o usuário.

ControladorPergunta: gerencia o fluxo de requisição e resposta.

TutorVirtual / MotorIA: executam o processamento da dúvida e a geração da resposta.

HistoricoDeEstudos: mantém o registro das interações realizadas.

Motivo da utilização: ao garantir que cada classe tenha uma função clara e específica, o sistema se torna mais fácil de manter e evoluir. Isso reduz o risco de sobrecarga de funções e melhora a legibilidade do código, atendendo diretamente ao princípio de alta coesão.

 4. Baixo Acoplamento (Low Coupling)

O projeto também adotou o princípio de baixo acoplamento, assegurando que os componentes do sistema interajam apenas por meio de interfaces bem definidas e sem dependências diretas entre si.

A InterfaceAluno comunica-se apenas com o ControladorPergunta, sem conhecer a implementação da IA.

O MotorIA opera de forma independente, processando apenas os dados recebidos.

O HistoricoDeEstudos é atualizado por meio de chamadas controladas, sem dependência direta das classes de interface.

Motivo da utilização: essa estrutura reduz o impacto de mudanças e facilita a substituição de componentes, como a troca do motor de IA, sem necessidade de modificar outras partes do sistema.