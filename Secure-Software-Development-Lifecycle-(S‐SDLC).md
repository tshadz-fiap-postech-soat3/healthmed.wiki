# Requirements / Risk Assessment

1. **Vazamento de Dados do Cliente**: O sistema coleta informações pessoais, como nomes, endereços, números de telefone e detalhes de pagamento. Um vazamento de dados pode ocorrer se essas informações caírem nas mãos erradas, resultando em roubo de identidade ou fraudes.

2. **Ataques de Injeção de SQL**: Os invasores podem tentar injetar comandos SQL maliciosos nos campos de entrada do aplicativo para acessar ou manipular o banco de dados. Isso pode permitir que eles acessem informações confidenciais ou danifiquem os dados.

3. **Ataques de Cross-Site Scripting (XSS)**: Os ataques XSS ocorrem quando os invasores inserem código malicioso (geralmente JavaScript) em campos de entrada do aplicativo, que é então executado nos navegadores dos usuários finais. Isso pode levar ao roubo de cookies de sessão, redirecionamento para sites maliciosos e outros problemas de segurança.

4. **Roubo de Credenciais de Usuário**: Os invasores podem tentar obter credenciais de usuário, como senhas e nomes de usuário, por meio de técnicas de phishing, engenharia social ou ataques de força bruta.

5. **Ataques de Negação de Serviço (DoS/DDoS)**: Ataques DoS ou DDoS podem sobrecarregar os servidores do sistema de pedidos, tornando-o inacessível para os clientes legítimos.

6. **Falhas de Autenticação e Autorização**: Erros na implementação de sistemas de autenticação e autorização podem permitir que pessoas não autorizadas acessem áreas restritas do sistema ou executem ações não permitidas.

7. **Falhas de Segurança na API**: Se o sistema se integra com serviços de terceiros ou aplicativos móveis por meio de APIs (interfaces de programação de aplicativos), essas APIs podem ser pontos de vulnerabilidade se não forem adequadamente protegidas.

8. **Falhas de Atualização e Manutenção**: Não manter o sistema e seus componentes atualizados com as últimas correções de segurança pode torná-lo vulnerável a ataques conhecidos.

9. **Falta de Conformidade com Regulamentações**: Os sistemas de pedidos de fast-food podem estar sujeitos a regulamentações de privacidade de dados e segurança alimentar. Não cumprir essas regulamentações pode resultar em penalidades legais e danos à reputação.

10. **Ataques Internos**: Funcionários desonestos ou terceirizados podem representar uma ameaça à segurança, acessando informações confidenciais ou realizando ações maliciosas.

# Design / Threat Modeling

O modelo STRIDE é uma ferramenta útil para identificar as principais ameaças de segurança em um sistema de software. Ele se concentra em seis categorias principais de ameaças:

1. **Spoofing (Falsificação)**:
   - Ameaça: Um atacante pode tentar falsificar a identidade de um usuário legítimo ou sistema para obter acesso não autorizado ao sistema de cadastro de pedidos de fast-food.
   - Exemplo: Atacante falsificando a identidade de um cliente para fazer pedidos em nome de outra pessoa.

2. **Tampering (Alteração)**:
   - Ameaça: Os dados transmitidos entre o cliente e o servidor, ou armazenados no sistema, podem ser alterados por um atacante para manipular informações ou prejudicar a integridade dos dados.
   - Exemplo: Um atacante alterando os detalhes de um pedido no meio da transmissão para pagar menos ou obter itens adicionais.

3. **Repudiation (Repúdio)**:
   - Ameaça: Um usuário mal-intencionado pode negar suas ações ou transações no sistema, tornando difícil rastrear atividades suspeitas.
   - Exemplo: Um cliente negando ter feito um pedido após receber os produtos, mesmo que tenha sido registrado no sistema.

4. **Information Disclosure (Revelação de Informações)**:
   - Ameaça: Dados confidenciais, como informações de clientes ou detalhes de pagamento, podem ser divulgados a pessoas não autorizadas.
   - Exemplo: Um ataque que resulta na exposição de dados pessoais de clientes.

5. **Denial of Service (Negação de Serviço)**:
   - Ameaça: Um atacante pode sobrecarregar os recursos do sistema de cadastro de pedidos, tornando-o inacessível para usuários legítimos.
   - Exemplo: Um ataque DDoS que impede que os clientes façam pedidos online.

6. **Elevation of Privilege (Elevação de Privilégio)**:
   - Ameaça: Um invasor pode tentar elevar seus privilégios para obter acesso não autorizado a recursos ou funcionalidades do sistema.
   - Exemplo: Um ataque bem-sucedido que permite a um cliente acesso à administração do sistema, permitindo-lhes fazer alterações não autorizadas.

Para mitigar essas ameaças, é importante implementar medidas de segurança apropriadas, como autenticação robusta, autorização adequada, criptografia de dados, monitoramento de atividades suspeitas e testes de segurança regulares. Além disso, a conscientização sobre segurança e treinamento dos usuários e da equipe de desenvolvimento são essenciais para proteger o sistema de cadastro de pedidos de fast-food contra essas ameaças.

# Develop / SAST-DAST-SCA

## SAST
* Semgrep
* Sonarcloud
## DAST
* Owasp Zap
## SCA
* Trivy
