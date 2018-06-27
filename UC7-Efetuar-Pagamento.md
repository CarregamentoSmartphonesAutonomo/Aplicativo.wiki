# **Especificação de caso de Uso - Efetuar Pagamento**

##  ***CaCelu***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
10/05/2018| 1.0 | Criação do documento | Hugo Martins
15/05/2018| 2.0 | Preenchendo as especificações | Kleber Brito
 
#### 1. Caso de Uso: UC7 - Efetuar Pagamento

##### 1.1 Breve Descrição
Funcionalidade responsável por efetuar o pagamento pelo serviço de recargar de celular, através da API do PagSeguro
##### 1.2 Escopo
Sistema CaCelu
##### 1.3 Nível
Importante
##### 1.4 Ator Principal
Usuário
#### 2. Pré-Condições
.Realizar reconhecimento facial
#### 3. Pós-Condições
.Deslogado do sistema 

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
1 - Clica no botão chamado "Saldo de Pagamento".|- 
-|2 - Redireciona para uma nova página contendo o tempo decorrido, o valor a ser pago e uma opção para efetuar pagamento.
3 - preenche os dados do cartão de crédito e clica no botão "Efetuar pagamento".|- 
-|4 - Redireciona para a página do pagamento. 
5 - Clica no botão "Confirmar".|-
-|6 - Informa que o pagamento foi realizado com sucesso.
-|7 - Redireciona para a página inicial.
 
##### 4.2 Fluxos Alternativos
Não se aplica
##### 4.3 Fluxo de Exceção
Ator | Sistema
-----|----
3 - preenche os dados do cartão de crédito e clica no botão "Efetuar pagamento".|- 
-|3.1 - Informa que o saldo é insuficiente. 
-|3.2 - Redireciona para a página inicial.

Ator | Sistema
-----|----
3 - preenche os dados do cartão de crédito e clica no botão "Efetuar pagamento".|- 
-|3.1 - Informa que o sistema do pagSeguro está indisponível. 
-|3.2 - Redireciona para a página inicial. 
