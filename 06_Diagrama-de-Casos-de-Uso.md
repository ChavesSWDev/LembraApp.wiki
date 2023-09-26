# [Requisitos Funcionais de Usuário](#requisitos-funcionais-de-usuário)

As funcionalidades que o usuário poderá executar no sistema serão descritas nesta seção. Na figura abaixo, será exibido um diagrama de casos de uso do sistema desenvolvido, mostrando todas as possibilidades de utilização que o usuário poderá exercer.<br><br>

![Diagrama de Casos de Uso](https://github.com/ChavesSWDev/LembraApp/blob/master/assets/Imagens/DRF01.drawio.png)<br><br>

O Usuário é o ator responsável por todas as operações no sistema. A seguir, são descritos os requisitos funcionais de usuário.

## Requisito RF01 - Apresentar funções

Condições | RF01 |
| ------------- | ------------- |
| Função  | Apresentar funções do sistema.  |
| Descrição| Apresentação das funcionalidades do sistema em geral, de maneira interativa.|
| Entradas | Tela de boas vindas com imagens tipo(img)  |
| Origem| Tela de cadastro inicial de cadastro.|
| Destino  | Tela inicial da aplicação contendo interface inicial da aplicação.  |
| Ação| Será feita a definição de cadastro onde o usuário consegue adicionar o nome do estabelecimento (String 50 caracteres), CNPJ (int com 14 caracteres), adição de logotipo (formatos PNG e JPG), ramo de atividade (String com 255 caracteres), após clicar no botão azul “CADASTRAR” será redirecionado para a tela inicial da aplicação, sendo salvos os dados na tabela do banco de dados “TBEmpresa”.|
| Pré-Condição | Não estar cadastrado no banco de dados.  |
| Pós-Condição | O sistema deverá exibir uma mensagem se o cadastro obteve êxito ou falha, caso a empresa não tenha cadastro será redirecionado para tela de cadastro.   |

<br>

## Requisito RF02 - Cadastrar Empresa
Condições | RF02 |
| ------------- | ------------- |
| Função  | Cadastrar uma empresa no sistema.  |
| Descrição| Inserção dos dados fornecidos pelo usuário de acordo com as especificações de cada campo do sistema|
| Entradas |Nome do estabelecimento variável: String(obrigatório); CNPJ:String(opcional); Logotipo: img(opcional); Ramo de atividade: String(obrigatório).  |
| Origem| Tela de cadastro inicial de cadastro.|
| Destino  | Tela inicial da aplicação contendo interface inicial da aplicação.  |
| Ação| Será feita a definição de cadastro onde o usuário consegue adicionar o nome do estabelecimento (String 50 caracteres), CNPJ (int com 14 caracteres), adição de logotipo (formatos PNG e JPG), ramo de atividade (String com 255 caracteres), após clicar no botão azul “CADASTRAR” será redirecionado para a tela inicial da aplicação, sendo salvos os dados na tabela do banco de dados “TBEmpresa”.|
| Pré-Condição | Não estar cadastrado no banco de dados.  |
| Pós-Condição | O sistema deverá exibir uma mensagem se o cadastro obteve êxito ou falha, caso a empresa não tenha cadastro será redirecionado para tela de cadastro.   |


## Requisito RF03 - Editar Cadastro
O sistema permite ao usuário editar o cadastro, posteriormente sendo possível modificar campos já salvos no sistema.<br>

# [Requisitos Não Funcionais de Usuário](#requisitos-não-funcionais-de-usuário)

## Requisito RNF01 - Segurança
O sistema deve ser seguro e proteger as informações do usuário, com protocolos de segurança para proteger as informações dos usuários, como por exemplo criptografia, com as comunicações entre o usuário e o servidor.<br>


## Requisito RNF02 - Compatibilidade 
O sistema deve ser compatível com varias plataformas como web garantindo uma experiência consistente para todos os usuários.<br>


## Requisito RNF03 - Disponibilidade 
Deve estar disponível 24 horas por dia, 7 dias na semana, com um tempo de inatividade mínimo planejado para manutenção.<br>

## Formulario
