✅ Diagrama de Componentes – Visão de Alto Nível do Sistema (Tutor Virtual IA)

A arquitetura em componentes do sistema Tutor Virtual foi organizada considerando os principais módulos funcionais e suas responsabilidades. Abaixo está a descrição textual do diagrama de componentes, seguida da explicação de por que cada componente se conecta aos outros.

🔷 Componentes do Sistema
1. InterfaceAluno (Front-end Web ou App)

Responsável por:

Capturar perguntas do aluno

Exibir as respostas geradas pela IA

Listar histórico de interações

2. ControladorPergunta

Responsável por coordenar:

Recebimento das perguntas

Encaminhamento ao TutorVirtual

Recebimento da resposta

Registro no histórico

3. TutorVirtual (IA Orquestrador)

Módulo central responsável por:

Criar e gerenciar Interações

Enviar dados ao MotorIA

Integrar resposta e contexto

4. MotorIA (Mecanismo de IA)

Sistema responsável por:

Processar a pergunta

Consultar modelos de linguagem

Acessar dados externos de aprendizado

5. BaseDeConhecimento

Repositório com:

Materiais acadêmicos

Textos

Exemplos de código

Conteúdo pedagógico

6. HistoricoDeEstudos

Armazena:

Todas as interações feitas pelo aluno

Timestamp, pergunta, resposta

Dados para relatórios de progresso

🚀 Diagrama de Componentes (Descrição Textual)

O diagrama é composto pelos seguintes componentes e conexões:

InterfaceAluno → ControladorPergunta → TutorVirtual → MotorIA → BaseDeConhecimento
                   ↓                                      ↑
                   └──────────── HistoricoDeEstudos ──────┘

Justificativa das Conexões Entre os Componentes

1. InterfaceAluno → ControladorPergunta

Motivo:

A interface não deve conter lógica de negócio.

Toda requisição do usuário é enviada ao controlador.

Esse acoplamento segue o padrão Controller.

2. ControladorPergunta → TutorVirtual

Motivo:

O TutorVirtual é o módulo que sabe como processar uma dúvida.

O Controlador apenas direciona o fluxo, sem implementar lógica interna.

Promove baixo acoplamento e alta coesão.

3. TutorVirtual → MotorIA

Motivo:

O TutorVirtual é responsável por criar Interações (padrão Creator) e solicitar processamento ao MotorIA.

Ele envia apenas dados necessários: pergunta, contexto e parâmetros de IA.

4. MotorIA → BaseDeConhecimento

Motivo:

O MotorIA pode consultar banco de materiais didáticos para gerar respostas mais contextualizadas.

O TutorVirtual não precisa conhecer a estrutura interna da base.

Garante encapsulamento e especialização das responsabilidades.

5. TutorVirtual → HistoricoDeEstudos

Motivo:

Depois que a resposta é gerada, o TutorVirtual (via Controlador) registra a interação.

O histórico é um módulo isolado, independente do processamento da IA.

Esse isolamento melhora a manutenibilidade.

6. ControladorPergunta → HistoricoDeEstudos

Motivo:

Centraliza o registro das interações.

Garante rastreamento completo para futuras análises.

<img width="1536" height="1024" alt="Diagrama-d-Componentes" src="https://github.com/user-attachments/assets/f88ac555-4d28-46e8-b792-02db06f5ebfd" />
