# Arquitetura em Camadas – Visão Geral do Sistema
## 1. Camada de Apresentação

### Pacotes:
UIFazerPergunta
UIAnalisarPergunta
UIEntrarConta

Esta camada abrange tudo o que o usuário pode visualizar. Ela coleta informações do aluno, como perguntas e credenciais de login, e encaminha estas solicitações para a camada de Aplicação.
A camada de apresentação não deve processar regras de negócio — sua função é apenas facilitar a interação do usuário. Portanto, cada interface de usuário envia suas requisições para o pacote correspondente dentro da Aplicação.

## 2. Camada de Aplicação

### Pacotes:
ControladorPergunta
ControladorContas

Esta camada é incumbida de gerenciar o fluxo entre a interface de usuário e as regras de negócio. Ela recebe os pedidos da Apresentação, valida essas solicitações e as encaminha para a camada de Negócio.

### Conexões importantes:
UIFazerPergunta → ControladorPergunta

UIAnalisarPergunta → ControladorPergunta
Ambas as conexões estão relacionadas a atividades que envolvem o uso do Tutor Virtual.

UIEntrarConta → ControladorContas
Responsável por gerenciar o processo de autenticação e o controle de contas.

## 3. Camada de Negócio

### Pacotes:
TutorVirtual
Cliente
Autenticador

Nesta camada estão as regras fundamentais do sistema.

TutorVirtual: encarregado de resolver as questões dos alunos.

Cliente: representa o usuário no sistema.

Autenticador: possui a lógica relacionada à validação de login e à segurança.

Esta camada recebe chamado da aplicação porque nela estão as decisões e comportamentos que verdadeiramente determinam o funcionamento do sistema, enquanto a Aplicação apenas organiza.

## 4. Camada de Persistência

### Pacotes:
DAOTutorVirtual
DAOCliente
DAOAutenticador

Essa camada é responsável pelo acesso direto ao banco de dados. Cada DAO tem a tarefa de armazenar e recuperar dados pertinentes ao seu objeto de negócio.

### Conexões importantes:
TutorVirtual → DAOTutorVirtual

Cliente → DAOCliente

Autenticador → DAOAutenticador

A camada de Negócio delega ao DAO a responsabilidade de armazenar e buscar dados, mantendo sua lógica limpa e desvinculada do SGBD.

[Diagrama-Camadas.drawio.pdf](https://github.com/user-attachments/files/23700261/Diagrama-Camadas.drawio.pdf)
