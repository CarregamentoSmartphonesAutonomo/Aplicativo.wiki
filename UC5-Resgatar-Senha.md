# **Especificação de caso de Uso - Resgatar Senha**

##  ***CaCelu***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
07/04/2018| 1.0 | Criação do documento | Hugo Martins
08/04/2018| 2.0 | Preenchendo as especificações | Kleber Brito
08/04/2018| 3.0 | revisão do documento | Hugo Martins

#### 1. Caso de Uso: UC5 - Resgatar Senha

##### 1.1 Breve Descrição
Funcionalidade que permitirá o usuário recuperar a sua senha de acesso no aplicativo via email
##### 1.2 Escopo
Sistema CaCelu
##### 1.3 Nível
Objetivo do usuário.
##### 1.4 Ator Principal
Usuário
#### 2. Pré-Condições
Estar na tela de login do aplicativo
#### 3. Pós-Condições
Retornar a tela de login do aplicativo

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
1 - Clica na opção "Esqueci minha senha".|- 
-|2 - Exibe o formulário solicitando email cadastrado.
3 - Preenche email e clica no botão "enviar".|- 
-|4 - Verifica email. 
-|5 - Envia ao email do usuário a senha cadastrada.

##### 4.2 Fluxos Alternativos
Não se aplica.
##### 4.3 Fluxo de Exceção
Ator | Sistema
-----|----
3.1 - Preenche email não cadastrado no sistema e clica no botão "enviar".|- 
-|4 - Verifica email.
-|4.1 - Informa que o email não está cadastrado no sistema.
-|4.2 - Volta pra tela de login.

