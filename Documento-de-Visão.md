#CaCelu
##Documento de Visão
 
### Versão <1.0>
### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
27/03/2018|1.0|Criação do documento|Kléber Brito
27/03/2018|2.0|Escrita e revisão do documento|Hugo Martins
11/04/2018|3.0|Refinando documento|Hugo Martins
26/06/2018|4.0|Refinando documento|Hugo Martins

#### 1.                  Introdução
A criação deste documento tem como objetivo apresentar o sistema _CaCelu_ que
será construído para a interação entre o usuário e a Central de Carregamento de _Smartphones_
Autônoma. Esse sistema terá uma interface que cuidará do registro de usuários, da
autenticação dos dados dos mesmos e da disponibilidade para efetuar o pagamento relativo
ao uso da Central. Este documento específica em alto nível as funcionalidades e informações
técnicas referentes ao sistema, a motivação existente para a criação do mesmo,
observada através da necessidade dos usuários, assim como todos os seus _stakeholders_.


#### 2.                  Descrição dos envolvidos e dos usuários

Todos os envolvidos no projeto são denominados _stakeholders,_ ou seja, são todos
aqueles ao qual sofrem algum impacto pelo sistema, seja no desenvolvimento, na aquisição
ou no uso final da aplicação. A lista com os stakeholders identificados está descrita na
tabela abaixo.

Nome|Descrição|Responsabilidade
-----|------|---------
Hugo Martins|Membro do time de desenvolvimento|Desenvolver e manter o sistema.
Kléber Brito|Membro do time de desenvolvimento|Desenvolver e manter o sistema.
Lucas Rufino|Membro do time de desenvolvimento|Desenvolver e manter o sistema.
Mayara Barbosa|Membro do time de desenvolvimento|Integrar o microcontrolador com a interface do software.
Arnoldo Thiago|Membro do time de desenvolvimento|Integrar o microcontrolador com a interface do software.
Dário Descartes|Membro do time de desenvolvimento|Integrar o microcontrolador com a interface do software.
Demais membros da equipe|Integrantes para o desenvolvimento de outras partes do projeto|Acompanhar o desenvolvimento e validar a integração do software com os demais subprodutos.
Professores de PI 2|Professor da disciplina de PI2|Monitorar o andamento do projeto e avaliar o produto
Usuários da Central|Qualquer pessoa que tenha interesse ou necessidade de recarregar o celular|Utilizar a Central de Carregamento de _Smartphones_ para carregar seu aparelho celular.


#### 3.                  Visão geral da solução

Na tabela abaixo foi feito um resumo acerca do problema e da solução do sistema:

O problema|Falta de sistema para gerenciar pagamento e credenciar os usuários da central.
-----|------
Afeta| Usuários e desenvolvedores da central.
O seu impacto é | Falta de controle do uso da central, assim como da retirada do _smartphone_ da cabine.
Uma boa solução seria | Um sistema de pagamento e credenciamento das cabines da central.

#### 4.                  Principais necessidades dos usuários

A principal necessidade do usuário consiste no fato de muitas vezes o celular descarregar
e não ter nenhuma maneira próxima de recarrega-lo, transformando a situação
em crítica se for em algum caso de emergência. E o CaCelu (Carregador de Celular) é o
nome dado ao software que irá fazer a interface entre o usuário e o sistema de pagamento.

#### 5.                  Ambiente do usuário

O projeto será implantado em um parque, porém independentemente do local o
usuário final é destinado a todos aqueles que tenha a necessidade de ter carga de energia
no celular, mas não tenha condições de executá-lo no momento. O sistema será _mobile_ e a condição necessária é que se tenha acesso a internet para se cadastrar, fazer login no sistema e principalmente ter condições de efetuar o pagamento utilizando um cartão de crédito.

#### 6.                  Perspectiva e intenção do produto

Espera-se que o software se encaixe adequadamente com todas as outras partes
produzidas pelas demais engenharias e dessa forma, em conjunto com o _raspberry_, faça
corretamente o controle de abertura e fechamento da cabine, identifique corretamente o usuário e se conecte com o servidor para efetuar adequadamente a cobrança pelo tempo de recarga utilizado pelo usuário.

#### 7.                  Funcionalidades do produto

As funcionalidades são um conjunto de características e comportamentos que o
sistema deverá ter para atingir o seu resultado final, aquilo ao qual foi pensado e planejado,
tendo como intuito resolver os problemas e as necessidades dos clientes. O CaCelu terá
como funcionalidades:

1 - **Cadastrar usuário**: Efetuar o cadastro de um novo usuário, para dessa forma persistir
as informações dele no banco de dados, resgatando-as sempre que solicitadas;

2 - **Resgatar senha:** Recuperar senha do usuário, enviado as instruções recomendadas
com a nova senha para o email salvo no cadastro;

3 - **Realizar autenticação de usuário**: Entrar no perfil pessoal do usuário após
informar corretamente o e-mail e a senha para dessa forma ter acesso as funcionalidades
do CaCelu;

4 - **Realizar reconhecimento facial**: Mecanismo para reconhecer a aparência do
usuário, comparando com as imagens dos píxels salvas no banco de dados;

5 - **Visualizar saldo devedor**: O valor é exibido no monitor após solicitar a opção de
efetuar pagamento;

6 - **Efetuar pagamento**: A opção é disponibilizada para o usuário encerrar o tempo
e a recarga do celular, e dessa forma poder quitar as pendências para o celular ser
liberado;

7 - **Liberar cabine**: Após o pagamento, o sistema deve permitir o destravamento da
cabine através do mecanismo de reconhecimento facial.

#### 8.                  Requisitos não-funcionais do produto

Os requisitos não-funcionais não descrevem o que o software irá fazer, mas como ele
irá fazer. E geralmente está mais atrelado a questões de desempenho, suporte, qualidade,
segurança, usabilidade e confiabilidade. O CaCelu possui os seguintes requisitos não-funcionais:

1 - Apenas usuários devidamente autenticados poderão visualizar as opções no seu perfil
de carregar celular, efetuar pagamento, visualizar o tempo percorrido e o valor a ser
pago;

2 - Um novo usuário deverá ser capaz de fazer todas as etapas do sistema em um período
de até 30 minutos;

3 - O sistema será disponibilizado no idioma português.

#### 9.                  Restrições de _design_

1 - O sistema será desenvolvido na linguagem de programação _Android_ e fará comunicação via _Python_ com a _`raspberry Pi`_.

2 - O desenvolvimento do sistema utilizará as práticas agéis de entregas continuas, mas
especificamente a metodologia RUPAgil.

3 - O armazenamento, versionamento e distribuição do código será feito através do
_GitHub_.

#### 10.                  Glossário

1 - **CaCelu**: Nome dado ao site que funcionará como interface para interação com o
usuário. O CaCelu é derivado da junção do nome do principal objetivo do sistema
(Carregar Celular);

2 - **Raspberry**: Microcontrolador utilizado para o reconhecimento facial destravar a
cabine quando for solicitado.

3 - **Cabine**: Nome dado ao local onde será armazenado o celular para o carregamento.

4 - **Persistir**: No sentido empregado no texto, se trata de persistir no banco de dados.
Em outras palavras se trata de registrar as informações no banco de dados de forma
que possam ser resgatadas futuramente.

5 - **Pixel**: É o menor elemento em um dispositivo de exibição, ao qual é possível atribuir
cor. Um conjunto de pixels forma uma imagem.
