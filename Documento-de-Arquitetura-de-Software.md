##  ***CaCelu (Carregamento de Celular)***

### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
09/05/2018|1.0|Criação do documento|Kleber Brito
26/06/2018|2.0|Revisão do documento|Hugo Martins

#### 1.                  Introdução
Esse documento apresenta uma visão acerca da arquitetura de software utilizada para o desenvolvimento do CaCelu.
##### 1.1               Finalidade
A finalidade do documento de arquitetura é apresentar uma visão acerca da arquitetura a ser utilizada de modo a estabelecer um padrão de projeto e possibilitar uma melhor modularização e manutenabilidade para o CaCelu.
##### 1.2               Escopo
Esse documento trata de elementos arquiteturais e leva em consideração as especificações do casos de uso e o diagrama de classes.

##### 1.3               Referências
![Casos de Uso](https://github.com/CarregamentoSmartphonesAutonomo/Aplicativo/blob/master/casos%20de%20uso.png)
[Clique aqui para ampliar](https://imgur.com/LX1HHhF)

![Diagrama de Classe](https://github.com/CarregamentoSmartphonesAutonomo/Aplicativo/blob/master/Diagrama%20de%20Classe%20CaCelu.png)
[Clique aqui para ampliar](https://i.imgur.com/oWcXXyw.jpg)

##### 1.4               Visão Geral

Nesse documento é apresentada a representação da arquitetura, suas metas e restrições, as diferentes visões, como: caso de uso, lógica, de implantação, de implementação e de dados.

#### 2.                  Representação da Arquitetura

Para o CaCelu é proposta uma arquitetura de três camadas, sendo elas: Model, View e Controller.

A camada Model é responsável por estabelecer o domínio da aplicação na solução proposta, contendo as regras de negócio inerentes ao contexto. Ela se comunica diretamente apenas com a camada Controller.

A camada Controller é responsável por processar as informações provenientes da View, ou seja, informações solicitadas pelo usuário, controlando o fluxo da aplicação e utilizando ou alterando dados da Model.

Na imagem abaixo pode ser vista a estrutura de comunicação estabelecida entre as camadas.

![Arquitetura](https://github.com/CarregamentoSmartphonesAutonomo/Aplicativo/blob/master/Arquitetura.png)

[Clique aqui para ampliar](https://imgur.com/a/ODmb6kh)

#### 3.                  Metas, Restrições e Decisões Arquiteturais

A arquitetura escolhida permite ao sistema uma maior modularização, facilitando a manutenção do software e a integração com futuros módulos previstos.

O sistema deve ser implementado utilizando a linguagem Java para android e como banco de dados a API Firebase.


#### 4.                  Visão de Casos de Uso

Os casos de uso foram definidos conforme imagem mostrada abaixo:

![Casos de Uso](https://github.com/CarregamentoSmartphonesAutonomo/Aplicativo/blob/master/casos%20de%20uso.png)
[Clique aqui para ampliar](https://imgur.com/LX1HHhF)

[UC1 Cadastrar Usuário](https://github.com/CarregamentoSmartphonesAutonomo/Aplicativo/wiki/UC01---Cadastrar-Usu%C3%A1rio)

[UC2 Listar Usuários](https://github.com/CarregamentoSmartphonesAutonomo/Aplicativo/wiki/UC2---Listar-Usu%C3%A1rios)

[UC3 Efetuar Login](https://github.com/CarregamentoSmartphonesAutonomo/Aplicativo/wiki/UC3---Efetuar-Login)

[UC4 Editar Usuário](https://github.com/CarregamentoSmartphonesAutonomo/Aplicativo/wiki/UC4---Editar-Usu%C3%A1rio)

[UC5 Excluir Usuário](https://github.com/CarregamentoSmartphonesAutonomo/Aplicativo/wiki/UC5-Excluir-Usu%C3%A1rio)

[UC6 Resgatar Senha](https://github.com/CarregamentoSmartphonesAutonomo/Aplicativo/wiki/UC6-Resgatar-Senha)

[UC7 Visualizar Saldo Devedor](https://github.com/CarregamentoSmartphonesAutonomo/Aplicativo/wiki/UC7-Visualizar-Saldo-Devedor)

[UC8 Efetuar Pagamento](https://github.com/CarregamentoSmartphonesAutonomo/Aplicativo/wiki/UC8-Efetuar-Pagamento)

[UC9 Liberar Cabine](https://github.com/CarregamentoSmartphonesAutonomo/Aplicativo/wiki/UC9-Liberar-Cabine)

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

[Clique aqui para ampliar](https://imgur.com/a/ODmb6kh)

#### 6.    Visão de dados

Na visão de dados é apresentado o MER, modelo que representam as entidades e relacionamentos no banco de dados.

![MER](https://github.com/CarregamentoSmartphonesAutonomo/Aplicativo/blob/master/MER%20CaCelu.png)
[Clique aqui para ampliar](https://imgur.com/a/kbH4kGX)