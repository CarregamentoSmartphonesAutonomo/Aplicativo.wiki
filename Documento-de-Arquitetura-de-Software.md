##  ***CaCelu (Carregamento de Celular)***

### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
09/05/2018|1.0|Criação do documento|Kleber Brito

#### 1.                  Introdução
Esse documento apresenta uma visão acerca da arquitetura de software utilizada para o desenvolvimento do CaCelu.
##### 1.1               Finalidade
A finalidade do documento de arquitetura é apresentar uma visão acerca da arquitetura a ser utilizada de modo a estabelecer um padrão de projeto e possibilitar uma melhor modularização e manutenabilidade para o CaCelu.
##### 1.2               Escopo
Esse documento trata de elementos arquiteturais e leva em consideração as especificações do casos de uso e o diagrama de classes.

##### 1.3               Referências
![Casos de Uso](https://github.com/CarregamentoSmartphonesAutonomo/Aplicativo/blob/master/casos%20de%20uso.png)

![Diagrama de Classe](https://github.com/CarregamentoSmartphonesAutonomo/Aplicativo/blob/master/Diagrama%20de%20Classe%20CaCelu.png)


##### 1.4               Visão Geral

Nesse documento é apresentada a representação da arquitetura, suas metas e restrições, as diferentes visões, como: caso de uso, lógica, de implantação, de implementação e de dados.

#### 2.                  Representação da Arquitetura

Para o CaCelu é proposta uma arquitetura de três camadas, sendo elas: Model, View e Controller.

A camada Model é responsável por estabelecer o domínio da aplicação na solução proposta, contendo as regras de negócio inerentes ao contexto. Ela se comunica diretamente apenas com a camada Controller.

A camada Controller é responsável por processar as informações provenientes da View, ou seja, informações solicitadas pelo usuário, controlando o fluxo da aplicação e utilizando ou alterando dados da Model.

Na imagem abaixo pode ser vista a estrutura de comunicação estabelecida entre as camadas.

![Arquitetura](https://github.com/CarregamentoSmartphonesAutonomo/Aplicativo/blob/master/Arquitetura.png)

#### 3.                  Metas, Restrições e Decisões Arquiteturais

A arquitetura escolhida permite ao sistema uma maior modularização, facilitando a manutenção do software e a integração com futuros módulos previstos.

O sistema deve ser implementado utilizando a linguagem Java para android e como banco de dados a API Firebase.


#### 4.                  Visão de Casos de Uso

Os casos de uso foram definidos conforme imagem mostrada abaixo:

![Casos de Uso](https://github.com/CarregamentoSmartphonesAutonomo/Aplicativo/blob/master/casos%20de%20uso.png)

[UC01-Cadastrar Usuário](UC01---Cadastrar-curso)

[UC02-Efetuar Login](UC05---Cadastrar-pacote)

[UC03-Editar Usuário](UC09---Matricular-aluno)

[UC04-Excluir Usuário](UC18---Abrir-turma)

[UC05-Resgatar Senha](UC21---Matricular-alunos-na-turma)


#### 5.                  Visão Lógica

O usuário estabelece comunicação com a View, a qual requisita algum tipo de ação do sistema, assim a View solicita para a Controller a ação requerida. A Controller processa as informações
através da comunicação com a Model, esta que se comunica com o banco de dados, e retorna o resultado para a View apresentando para o usuário.

##### 5.1               Responsabilidades por camada

A camada View deve conter apenas as classes responsáveis pelos componentes gráficos e visuais de interação com o usuário. As classes desta camada só se comunicam com as classes da camada Controller, enviando requisições.

A camada Controller contém as classes responsáveis por receber as requisições das classes da _View_ e para se comunicar com as classes da camada Model. Esta camada pode se comunicar com todas as classes das outras camadas, de modo estabelecer o fluxo da aplicação.

A camada Model contém as classes que representam o domínio da aplicação, contendo as regras de negócio implementadas. As classes desta camada podem se comunicar com as classes da camada Controller e com os dados presentes no Firebase que serão incorporados nos modelos.

##### 5.2               Visão Geral

A imagem abaixo exemplifica as comunicações entre as camadas elucidadas acima.

![Arquitetura](https://github.com/CarregamentoSmartphonesAutonomo/Aplicativo/blob/master/Arquitetura.png)

#### 6.    Visão de dados

Na visão de dados é apresentado o MER, modelo que representam as entidades e relacionamentos no banco de dados.

![MER](https://github.com/CarregamentoSmartphonesAutonomo/Aplicativo/blob/master/MER%20CaCelu.png)


#### 7.   Visão de Implantação

A aplicação será executada em um computador pessoal operando o Sistema Operacional Windows XP _Service Pack_ 3. Como aplicação Java, será utilizado a _Java Virtual Machine_ (JVM) 1.7 como ambiente de execução da aplicação, onde será gerado um arquivo _.jar_  contendo a aplicação.

Para executar o arquivo _.jar_ no Windows, deve ser criado um arquivo _.bat_ contendo o código que iniciará a aplicação Java. Para o acesso do usuário à aplicação, um atalho do Windows para o arquivo _.bat_ deve ser criado contendo o ícone da logomarca da empresa.

Para a utilização do banco de dados pela aplicação, deve ser instalado no Windows o Banco de Dados MySQL 5.5.44 e executado o _script_ para a criação do banco de dados utilizado pela aplicação.

A Figura abaixo mostra a visão de implantação descrita:

![implantacao](http://i.imgur.com/pSsI2rf.png)