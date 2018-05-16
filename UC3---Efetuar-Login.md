# **Especificação de caso de Uso - Efetuar Login**

##  ***CaCelu***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
12/04/2018| 1.0 | Criação do documento | Hugo Martins
13/04/2018| 2.0 | Preenchimento do documento | Hugo Martins

#### 1. Caso de Uso: UC3 - Efetuar Login

##### 1.1 Breve Descrição
Caso de Uso que permite o usuário efetuar login e acessar o sistema.
##### 1.2 Escopo
Sistema CaCelu
##### 1.3 Nível
Objetivo do usuário.
##### 1.4 Ator Principal
Usuário.
#### 2. Pré-Condições
Não se aplica.
#### 3. Pós-Condições
EStá logado no sistema.

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
1 - Preenche os campos do email e senha na tela inicial do sistema.|-
-| 2 - Verifica os dados.
-|3 - Efetua o login.
##### 4.2 Fluxos Alternativos
Não se aplica.
##### 4.3 Fluxo de Exceção
Ator | Sistema
-----|----
1 - Preenche os campos do email ou senha não cadastrados na tela inicial do sistema.|-
-| 2 - Verifica os dados.
-|3 - Informa que os campos não foram preenchidos corretamente.
-|4 - Volta pra tela de login.

