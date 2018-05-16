# **Especificação de caso de Uso - Resgatar Senha**

##  ***CaCelu***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
07/04/2018| 1.0 | Criação do documento | Hugo Martins
15/05/2018| 2.0 | Preenchendo as especificações | Kleber Brito

#### 1. Caso de Uso: UC6 - Resgatar Senha

##### 1.1 Breve Descrição
Funcionalidade que permitirá o usuário recuperar a sua senha de acesso no aplicativo via email
##### 1.2 Escopo
Sistema CaCelu
##### 1.3 Nível
Importante
##### 1.4 Ator Principal
Usuário
#### 2. Pré-Condições
.Estar na tela de login do aplicativo
#### 3. Pós-Condições
.Retornar a tela de login do aplicativo

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
Usuário | Android

Estando na página de login do aplicativo, clica-se em esqueci minha senha. Preenche com o mesmo email cadastrado previamento, clica no botão chamado enviar e logo em seguida aperta sim na tela de confirmação. Um email com o login e senha é obtido no email do usuário

##### 4.2 Fluxos Alternativos
Estando na página de login do aplicativo, clica-se em esqueci minha senha. Preenche com um email inexistente no banco de dados do aplicativo e clica em enviar. Uma mensagem chamada email incorreto é exibida para o usuário
##### 4.3 Fluxo de Exceção
Não se aplica

