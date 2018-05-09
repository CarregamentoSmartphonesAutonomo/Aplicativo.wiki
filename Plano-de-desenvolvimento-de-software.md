# **Plano de Desenvolvimento de Software**

##  ***CaCelu***
   
### **Versão 3.1**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
11/04/2018|1.0|Criação do documento|Hugo Martins

#### 1.                  Introdução
Esse documento apresenta uma visão geral acerca do projeto de desenvolvimento do aplicativo CaCelu.

##### 1.1               Finalidade
A finalidade deste documento é definir os aspectos do projeto de desenvolvimento do aplicativo CaCelu, para que os _stakeholders_ tenham conhecimento desses aspectos em uma visão unificada.

##### 1.2               Escopo
Para este plano foram considerados os seguintes aspectos:
* Processo de desenvolvimento utilizado: Processo Unificado Ágil (AUP);
* Definições gerais de projeto;
* Visão do Sistema.

##### 1.3               Definições, Acrônimos e Abreviações

[AUP - _Agile Unified Process_](http://www.ambysoft.com/unifiedprocess/agileUP.html): Processo de desenvolvimento de software baseado em princípios ágeis e voltado a construção de sistemas orientados a objetos.

[_Agile modeler_](http://www.ambysoft.com/unifiedprocess/aup11/html/roles.html): Papel do AUP responsável por elaborar modelos.

##### 1.4               Referências
[Documento de Visão]()

##### 1.5               Visão Geral
Os aspectos, presentes nesse documento, definidos para o projeto são:
* Visão geral do projeto;
* Organização do projeto;
* Processo de gerenciamento;
* Controle e monitoramento do projeto.

#### 2.                  Visão Geral do Projeto
##### 2.1               Finalidade, Escopo e Objetivos do Projeto
O projeto tem como desenvolver o aplicativo para a interação entre o usuário e a Central de Carregamento de _Smartphones_ Autônoma. Esse aplicativo terá uma interface que cuidará do registro de usuários, da
autenticação dos dados dos mesmos e da disponibilidade para efetuar o pagamento relativo ao uso da Central.

##### 2.2               Suposições e Restrições
* Restrição de prazo: tem uma data final determinada;

##### 2.3               Produtos Liberados do Projeto
Como entregáveis do projeto estão os seguintes artefatos:
* Documento de Visão;
* Especificações de caso de uso;
* Planos de Iterações;
* Documento de Arquitetura;
* Diagrama de Classes;
* Incremento de software; 

##### 2.4               Evolução do Plano de Desenvolvimento de Software
Esse plano será revisado e refinado, quando necessário, ao final de cada iteração.

#### 3.                  Organização do Projeto
##### 3.1               Papéis e Responsabilidades
Pessoa|Papéis no AUP
------------ | -------------|
Hugo Martins|Agile Modeler, Gerente de Configuração, Escritor técnico, Desenvolvedor e Testador
Kléber Brito|Agile Modeler, Gerente de Configuração, Escritor técnico, Desenvolvedor e Testador
Lucas Rufino|Agile Modeler, Gerente de Configuração, Escritor técnico, Desenvolvedor e Testador
Rhander Viana|Interessado
Alex Reis|Interessado
Sebastien Joseph|Interessado
Ricardo Chaim|Interessado
Guillermo Alvarez|Interessado

#### 4.                  Processo de Gerenciamento
Nessa seção estão descritos alguns tópicos em relação ao projeto, como estimativas do projeto, marcos e iterações e também os recursos utilizados.	
##### 4.1               Estimativas do Projeto
Prazo|63 dias
-----|------
Data inicial:|11/04
Data final:| 13/06

#### 4.2               Plano do Projeto
O projeto está dividido em iterações e cada iteração é divida em quatro fases de acordo com o processo utilizado. As fases são: Concepção, Elaboração, Construção e Transição. 

##### 4.2.1          Plano de Fase
Iteração|Casos de Uso|Data de início|Data de Fim
-------|---------------|---------|----------
01|UC01 - Cadastrar Usuário|11/04|24/04
01|UC02 - Listar Usuários|11/04|24/04
01|UC03 - Efetuar Login|11/04|24/04
02|UC04 - Editar Usuário|25/04|08/05
02|UC05 - Excluir Usuário|25/04|08/05
02|UC06 - Resgatar Senha|25/04|08/05
03|UC07 - Visualizar Saldo Devedor|09/05|22/05
03|UC08 - Efetuar Pagamento|09/05|22/05
04|UC09 - Realizar Reconhecimento Facial|23/05|13/06
04|UC10 - Liberar Cabine|23/05|13/06

##### 4.2.2          Recursos Humanos do Projeto
 Os recursos humanos do projeto consistem em uma equipe é formada por três integrantes:

*  Hugo Martins
*  Kléber Brito
*  Lucas Rufino
