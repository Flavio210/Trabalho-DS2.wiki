## 1. Padrão Creator (Criador)## 

### Aplicação:### 
O padrão Creator foi implementado na classe TutorAI, que tem a função de gerar o objeto Interacao.

### Justificativa:### 
O TutorAI possui todas as informações essenciais, como o prompt fornecido pelo usuário, o contexto da dúvida e a referência ao estudante, sendo assim o componente ideal para criar novas interações. Isso preserva o encapsulamento e a coesão, pois a instância do objeto “Interacao” se realiza no ambiente que realmente utiliza suas informações, evitando que outras classes precisem acessar os detalhes internos da estrutura da interação.

## 2. Padrão Controller (Controlador)## 

### Aplicação:### 
O CtlTutor funciona como Controlador, recebendo as requisições provenientes da interface (InterfaceTutor) e gerenciando o fluxo de mensagens entre a interface, o TutorAI, o MotorIA e o Histórico.

### Justificativa:### 
O CtlTutor centraliza a lógica de controle para a funcionalidade “Solicitar Auxílio ao Tutor Virtual”, aplicando o princípio GRASP de baixo acoplamento entre a interface e a lógica de negócio. Com isso, a InterfaceTutor se limita a enviar comandos e exibir respostas, sem que precise lidar com regras de processamento ou gerenciamento de dados, promovendo uma boa organização e separação de responsabilidades.

## 3. Alta Coesão (High Cohesion)## 

### Aplicação:### 
Cada classe no diagrama possui uma responsabilidade clara e específica:

InterfaceTutor → exibe e recolhe informações do usuário.

CtlTutor → gerencia o fluxo e atua como mediador entre as camadas.

TutorAI → analisa a dúvida e cria a interação.

ModelIA → realiza o processamento do prompt e produz a saída.

Historico → guarda as respostas e interações anteriores.

### Justificativa:### 
A alta coesão assegura que cada componente realize uma função específica, sem sobreposição de tarefas. Isso torna a manutenção e a evolução mais fáceis, já que alterações em uma funcionalidade impactam apenas uma classe.

## 4. Baixo Acoplamento (Low Coupling)## 

### Aplicação:### 
O diagrama ilustra que as classes se comunicam por meio de mensagens necessárias e claramente definidas, tais como:

A InterfaceTutor se relaciona unicamente com o CtlTutor, sem interagir diretamente com a IA.

O TutorAI se conecta com o ModelIA e o Historico, mas sem depender de sua implementação interna.

O Historico apenas recebe informações para armazenar, sem ter conhecimento da lógica envolvida na geração da resposta.

### Justificativa:### 
Esse afastamento reduz as dependências diretas entre as classes, permitindo que partes do sistema, como o MotorIA, sejam substituídas ou atualizadas sem impactar os demais componentes. Isso assegura flexibilidade, facilidade de manutenção e um baixo impacto com futuras mudanças.

![Diagrama-de-Sequencia](https://github.com/user-attachments/assets/bc983678-3d3c-4c57-914e-05826fe1fcb7)

