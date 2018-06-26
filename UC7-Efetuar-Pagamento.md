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
Usuário | Pagseguro

Estando na página de pagamento, o usuário preenche os dados do cartão de crédito (número, nome do proprietário, código de segurança e data de vencimento), clica em efetuar pagamento, e logo em seguida em confirmar  

##### 4.2 Fluxos Alternativos
Não se aplica
##### 4.3 Fluxo de Exceção
1_Estando na página de pagamento, o usuário preenche os dados do cartão de crédito (número, nome do proprietário, código de segurança e data de vencimento), clica em efetuar pagamento, e é apresentado que o saldo é insuficiente. 

2_API da pagSeguro estar indisponível