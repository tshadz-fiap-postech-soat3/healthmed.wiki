# Introdução

## Fluxo de Dados
1. Login e Autenticação

* O usuário faz login através de uma interface que chama uma Cloud Function - Firebase.
* A Cloud Function valida as credenciais e utiliza IAM para verificar permissões.

2. CRUD de Médicos, Pacientes e Horários

* Após a autenticação, o usuário interage com o sistema através do Orquestrador que utiliza o API Gateway.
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
* Cloud Armor: Para proteção contra ataques DDoS e outras ameaças de segurança.

6. Monitoramento e Escalabilidade

* Autoescalonamento:
  * É possível configurar o Cloud Run para autoescalonamento baseado na carga de trabalho.
  * Utilizar métricas de monitoramento (Cloud Monitoring) para ajustar os parâmetros de escalonamento conforme necessário.

* Rate Limiting:
  * Implementar controle de taxa (rate limiting) no API Gateway para proteger o sistema contra sobrecargas.

* Cache:
  * Utilizar caching para reduzir a carga no banco de dados, armazenando informações de leitura frequente.

## Arquitetura Geral

![image](https://github.com/user-attachments/assets/be96794a-38ba-418e-b93b-bcedda7cda2a)

1. API Gateway:

* Ponto de entrada único para todas as requisições do cliente.
* Autenticação, autorização, rate limiting, roteamento e agregação de respostas.

2. Orquestrador:

* Gerencia a lógica de negócios e o fluxo de trabalho entre os diferentes serviços.
* Lida com transações distribuídas, consistência de dados e tratamento de falhas.

3. APIs de CRUD:

* APIs específicas para gerenciar dados de médicos, consultas e pacientes.
* Cada API é responsável por operações de Create, Read, Update e Delete para suas respectivas entidades.

4. Cloud CDN

* O Cloud CDN (Content Delivery Network) é um serviço oferecido pelo Google Cloud que melhora a performance e a disponibilidade de conteúdo da web. Ele faz isso armazenando (ou "cacheando") conteúdo estático em locais distribuídos ao redor do mundo, chamados de edge locations. Quando um usuário solicita conteúdo, o Cloud CDN entrega esse conteúdo do local mais próximo ao usuário, resultando em tempos de resposta mais rápidos e menor latência.

5. Cloud Load Balancing

* Serviço que distribui o tráfego de entrada entre múltiplos servidores para garantir alta disponibilidade e confiabilidade.

6. Cloud Armor

* Serviço de segurança que protege aplicativos e serviços contra ataques DDoS e outras ameaças.
* Regras de firewall e políticas de segurança.

7. Cloud Loggin

*  Serviço que coleta, armazena e analisa logs de aplicativos e sistemas.

8. Cloud Monitoring 

* Serviço que monitora a performance e a integridade de aplicativos e recursos no Google Cloud.
* Coleta e visualização de métricas.

9. Redis

* Banco de dados em memória de código aberto, usado como cache, message broker e banco de dados.
* Utilizado para caching, sessões de usuário, filas e publicação/assinatura de mensagens.

10. Secret Manager

* Serviço para armazenar, gerenciar e acessar segredos (como credenciais, chaves de API, certificados) de maneira segura.
* Controle de acesso granular com IAM.

11. Cloud IAM

* Serviço que gerencia o acesso aos recursos do Google Cloud, garantindo que as pessoas certas tenham o acesso correto aos recursos.
* Políticas que definem quem (usuário ou serviço) tem quais permissões sobre quais recursos.

12. Cloud Firestore

* Banco de dados NoSQL, flexível, escalável e em tempo real, oferecido pelo Google Cloud
* Armazena dados em documentos, que são agrupados em coleções.

13. Cloud Storage

* Serviço de armazenamento de objetos altamente durável e escalável do Google Cloud, ideal para armazenar e acessar grandes volumes de dados não estruturados.
* Armazena dados como objetos dentro de buckets, que podem conter qualquer tipo de dado (imagens, vídeos, documentos, backups, etc.).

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
