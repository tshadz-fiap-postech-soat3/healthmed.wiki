# Introdução

## Arquitetura Geral

1. API Gateway:

* Ponto de entrada único para todas as requisições do cliente.
* Autenticação, autorização, rate limiting, roteamento e agregação de respostas.

2. Orquestrador:

* Gerencia a lógica de negócios e o fluxo de trabalho entre os diferentes serviços.
* Lida com transações distribuídas, consistência de dados e tratamento de falhas.

3. APIs de CRUD:

* APIs específicas para gerenciar dados de médicos, consultas e pacientes.
* Cada API é responsável por operações de Create, Read, Update e Delete para suas respectivas entidades.

## Uso de Pub/Sub para Orquestração
Pub/Sub pode ser utilizado para orquestrar o processo de agendamento de consultas, permitindo uma maior escalabilidade e desacoplamento dos componentes do sistema. Aqui está como você pode integrá-lo:

1. Recepção de Solicitações de Agendamento:

* Quando um usuário solicita um agendamento, a solicitação é enviada para um tópico do Pub/Sub.

2. Processamento de Solicitações:

* Um serviço de subscrição (por exemplo, uma Cloud Function ou um serviço no Cloud Run) é configurado para receber mensagens do tópico Pub/Sub.
* Este serviço processa cada solicitação de agendamento, verificando a disponibilidade do horário solicitado.

3. Verificação de Conflitos:

* O serviço de processamento verifica no banco de dados (Cloud SQL) se o horário solicitado está disponível.
* Utilização de transações no Cloud SQL para garantir a atomicidade da operação de agendamento, prevenindo conflitos de concorrência.

4. Confirmação de Agendamento:

* Se o horário estiver disponível, o serviço registra a consulta no banco de dados.
* Envia uma mensagem de confirmação ao usuário.

## Monitoramento e Escalabilidade

1. Autoescalonamento:

* Configure o Cloud Run para autoescalonamento baseado na carga de trabalho.
* Utilize métricas de monitoramento (Cloud Monitoring) para ajustar os parâmetros de escalonamento conforme necessário.

2. Rate Limiting:

* Implemente controle de taxa (rate limiting) no API Gateway para proteger o sistema contra sobrecargas.

3. Cache:

* Utilize caching (por exemplo, Memorystore) para reduzir a carga no banco de dados, armazenando informações de leitura frequente.

## Fluxo de Dados
1. Login e Autenticação

* O usuário faz login através de uma interface que chama uma Cloud Function.
* A Cloud Function valida as credenciais e utiliza IAM para verificar permissões.
* As senhas dos usuários são armazenadas de forma segura no Secret Manager.

2. CRUD de Médicos, Pacientes e Horários

* Após a autenticação, o usuário interage com o sistema através do API Gateway.
* O API Gateway roteia as requisições para os serviços apropriados no Cloud Run.
* As APIs de CRUD no Cloud Run realizam operações no Cloud SQL para dados relacionais.
* Operações relacionadas ao histórico do paciente são realizadas no Firestore/Datastore.

3. Armazenamento de Arquivos

* Laudos e resultados de exames são carregados e recuperados do Cloud Storage através das APIs de CRUD no Cloud Run.

4. Balanceamento de Carga

* O Cloud Load Balancing distribui as requisições do usuário para o API Gateway, garantindo alta disponibilidade e escalabilidade.

5. Considerações de Segurança
* Secret Manager: Armazenamento seguro de senhas e outros segredos.
* IAM: Gerenciamento granular de permissões de acesso.
* API Gateway: Implementação de políticas de segurança e controle de acesso aos endpoints.
* Cloud Armor: Para proteção contra ataques DDoS e outras ameaças de segurança (opcional).