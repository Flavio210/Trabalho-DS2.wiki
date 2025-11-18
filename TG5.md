# Visão de alto nível do sistema do projeto
O diagrama de componentes representa a estrutura modular do sistema Tutor Virtual, demonstrando como cada módulo se relaciona funcionalmente para atender às operações principais do sistema. A seguir, são apresentados os motivos que justificam cada conexão existente entre os componentes do projeto.|

## Descrição das Conexões entre os Componentes

### 1. InterfaceAluno → GerenciadorPerguntas

A InterfaceAluno está conectada ao GerenciadorPerguntas porque todas as requisições realizadas pelo aluno — como enviar perguntas, consultar respostas ou solicitar interações — são encaminhadas a esse componente, que centraliza o fluxo de processamento.
Dessa forma, a interface permanece responsável apenas pela interação visual, enquanto a lógica de processamento é conduzida pelo gerenciador.

### 2. GerenciadorPerguntas → TutorVirtual

O GerenciadorPerguntas se conecta ao TutorVirtual para encaminhar as solicitações de auxílio feitas pelo aluno.
O TutorVirtual é o módulo responsável por analisar a solicitação, gerar uma resposta e iniciar um novo registro de interação quando necessário.
Essa conexão existe porque o GerenciadorPerguntas atua como intermediário entre a interface e o módulo de inteligência, repassando ao TutorVirtual apenas as requisições validadas e necessárias.

### 3. TutorVirtual → SGBD

O TutorVirtual acessa o SGBD para consultar informações relevantes que possam melhorar a resposta criada, além de registrar dados estruturados durante o processamento.
Essa conexão existe porque o TutorVirtual necessita consultar e armazenar informações persistentes, e o SGBD é o provedor dessas operações de persistência.

### 4. HistóricoEstudos → SGBD

O componente HistóricoEstudos acessa o SGBD para salvar e recuperar registros das interações realizadas anteriormente.
Essa ligação existe porque o armazenamento real dos dados não é feito no módulo de histórico, mas sim no SGBD.
O HistóricoEstudos funciona como um componente de domínio que organiza e interpreta dados, enquanto o SGBD é responsável pela persistência.

### 5. GerenciadorContas → SGBD

O GerenciadorContas está conectado ao SGBD porque deve consultar e armazenar dados relacionados aos perfis dos alunos, incluindo informações de cadastro, preferências e configurações da conta.
Essa ligação garante que o GerenciadorContas manipule informações atualizadas e persistentes.

### 6. Autenticador → SGBD

O Autenticador se conecta ao SGBD para verificar credenciais e recuperar informações necessárias à validação de acesso.
O módulo precisa consultar dados persistidos para confirmar se um usuário existe e se suas informações estão corretas.

[Diagrama-Componentes.drawio.pdf](https://github.com/user-attachments/files/23611082/Diagrama-Componentes.drawio.pdf)
