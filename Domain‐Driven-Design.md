# DDD
## Domínios
### Domínio
> Controle de consultas
### Subdomínio Principal
> Acompanhamento de consultas agendadas
### Subdomínio Genérico
> Pagamento
### Subdomínio de Suporte
> CRUD de médicos e pacientes

## Linguagem Ubíqua
#### Paciente / Patient
Um indivíduo que está buscando cuidados médicos e se cadastra no sistema para agendar e gerenciar suas consultas. O paciente pode ter informações pessoais, como nome, data de nascimento, endereço e histórico médico.
#### Médico / Doctor
Um profissional de saúde registrado no sistema que oferece consultas e tratamento. O médico possui informações como nome, especialidade, horários disponíveis e credenciais.
#### Consulta / Appointment
Um evento agendado onde um paciente se encontra com um médico para receber atendimento médico. A consulta pode incluir detalhes como data, hora, duração, motivo da consulta e notas do médico.
#### CRM
O número de registro profissional do médico. Esse número é utilizado para identificar e validar o médico em sistemas de saúde, garantindo que ele esteja devidamente registrado e autorizado a oferecer serviços médicos.
#### Agenda / Schedule
Um calendário que exibe os horários disponíveis e os compromissos agendados dos médicos. A agenda ajuda a gerenciar e coordenar as consultas, evitando conflitos de horário e permitindo a organização eficiente dos atendimentos.
#### Status
É o estado atual da consulta. O status de uma consulta pode ser: Aguardando Confirmação, Agendada, Cancelada, Finalizada.
#### Pagamento / Payment
O pagamento de uma consulta é a transação monetária em troca dos serviços do estabelecimento.
#### Número de Identificação / ID
"ID" será usado para se referir a um identificador único atribuído a um objeto, registro ou elemento de dados. Por exemplo, em bancos de dados, cada registro pode ter um "ID" único que facilita a recuperação e organização dos dados.
#### Documento de Identificação / CPF
O CPF é uma sigla que representa o "Cadastro de Pessoas Físicas". No Brasil, o CPF é um número único e exclusivo atribuído a cada cidadão brasileiro, bem como a residentes estrangeiros que estejam legalmente no país. O CPF é emitido e administrado pela Receita Federal do Brasil.
## Storytelling

### Cadastro de médicos
![image](https://github.com/user-attachments/assets/9fcfd3d3-2c5f-4fe0-ad6a-15815a042929)

### Cadastro de pacientes
![image](https://github.com/user-attachments/assets/96a52024-aaf0-4ae2-ac47-c281b090d22e)

### Agendar consulta
![image](https://github.com/user-attachments/assets/1bddcf0b-4e47-47be-8825-35ab52d130ec)

### Cancelar consulta (médico)
![image](https://github.com/user-attachments/assets/0fe8fd5b-8c81-4163-8597-22d3d64a7c09)

### Cancelar consulta (paciente)
![image](https://github.com/user-attachments/assets/8cc65084-28be-4b93-b5f0-c6a231349a99)

