# **Plano de Gerenciamento de Configuração**

##  ***CaCelu***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
11/04/2018|1.0|Criação do documento|Hugo Martins

#### 1.                  Introdução
Esse documento apresenta o planejamento do gerenciamento da configuração do aplicativo CaCelu.

##### 1.1               Finalidade
A finalidade deste documento é apresentar como será realizado o gerenciamento da configuração no projeto, para que todos os responsáveis possam conhecer como um item de configuração deve ser criado e mantido.

##### 1.2               Escopo
Para este plano foram considerados os seguintes aspectos:
* Processo de desenvolvimento utilizado: Processo Unificado Ágil (AUP);
* Definições gerais de projeto;

##### 1.3               Visão Geral
Esse documento apresenta a ferramenta utilizada como repositório e seu processo de utilização.

#### 2.                 Ferramentas
O repositório utilizado será o GitHub como ferramenta de apoio para a gerência de configuração do projeto, como controle de armazenamento e de versão.

#### 3.                 Processo de utilização do repositório
##### 3.1               Política de branches       
Serão mantidas duas _branches_ fixas no repositório, as _branches_ _master_ e _dev_. A _branch_ master armazenará o código revisado e estável da aplicação, enquanto a _branch_ _dev_ armazenará o código produzido pela equipe que ainda necessita de revisão. Após a aprovação do código da _branch dev_ pela equipe de desenvolvimento do projeto, a _branch master_ será atualizada com o novo código.

Para cada caso de uso a ser resolvido, deve-se criar uma _branch_, dentro da _branch_ _dev_.

Após a mesclagem da _branch_ do caso de uso desenvolvido com a _branch dev_, a _branch_ do caso de uso deve ser apagada do repositório.

![git](https://i.imgur.com/ZODPzme.png)
