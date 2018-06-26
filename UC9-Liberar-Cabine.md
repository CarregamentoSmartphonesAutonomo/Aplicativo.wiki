# **Especificação de caso de Uso - Liberar Cabine**

##  ***CaCelu***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
20/04/2018| 1.0 | Criação do documento | Hugo Martins
15/05/2018| 2.0 | Preenchendo as especificações | Kleber Brito

#### 1. Caso de Uso: UC9 - Liberar Cabine

##### 1.1 Breve Descrição
Funcionalidade responsável pelo mecanismo de segurança do celular que ao ser efetuado tudo corretamente, emitirá um sinal para o raspberry pi destravar a cabine  

##### 1.2 Escopo
Sistema CaCelu
##### 1.3 Nível
Importante
##### 1.4 Ator Principal
Raspberry
#### 2. Pré-Condições
.Pagamento realizado corretamente
#### 3. Pós-Condições
.Cabine liberada

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
_Raspberry Pi_ | _Android_

Realizando a autenticação, o reconhecimento facial e o pagamento via pagSeguro a cabine será destravada para a recuperação do celular pelo seu proprietário 

##### 4.2 Fluxos Alternativos
1_Usuário não conseguir logar-se no sistema

2_Usuário não realizar adequadamente o procedimento de reconhecimento facial

3_Usuário digitar incorretamente os dados referentes ao cartão de crédito

##### 4.3 Fluxo de Exceção
1_Sistema de reconhecimento facial não conseguir reconhecer adequadamente o individuo

2_API da pagSeguro estar indisponível

3_Cartão de crédito não ser aprovado
