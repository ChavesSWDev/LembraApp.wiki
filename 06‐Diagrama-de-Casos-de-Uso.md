# [Diagrama de caso de uso](#Diagrama-de-caso-de-uso)

As funcionalidades que o usuário poderá executar no sistema serão descritas nesta seção. Na figura abaixo, será exibido um diagrama de casos de uso do sistema desenvolvido, mostrando todas as possibilidades de utilização que o usuário poderá exercer.<br><br>

![Diagrama de Casos de Uso](https://github.com/ChavesSWDev/LembraApp/blob/master/assets/Imagens/incremento02-03.drawio.png)<br><br>

# Requisitos Funcionais

## Requisito RF01 - Apresentar funções
Condições | RF01 |
| ------------- | ------------- |
| Função  | Apresentar funções do sistema.  |
| Descrição| Apresentação das funcionalidades do sistema em geral, de maneira interativa.|
| Entradas | Nenhuma |
| Origem| Tela inicial de Boas-vindas. |
| Destino  | Será redirecionado para a tela de cadastro requisito RF02. |
| Ação| Ao iniciar a ação após a abertura da aplicação será exibido a apresentação de primeiro acesso a aplicação, contendo a opção de assistir o tutorial ou cadastrar-se no sistema, caso o usuário opte por assistir o tutorial contendo a prévia da aplicação brevemente. Caso o usuário opte por pular o tutorial e selecionar a opção de cadastro ele será redirecionado para  tela de cadastro requisito RF02. |
| Pré-Condição | O usuário deve abrir a aplicação.  | 
| Pós-Condição | Será reservado no banco de dados na tabela "TBEstabelecimentos", evitando a repetição do tela de apresentação.   |
| Efeitos colaterais | Nenhuma |

<br>

## Requisito RF02 - Cadastrar Empresa
Condições | RF02 |
| ------------- | ------------- |
| Função  | Cadastrar uma empresa no sistema.  |
| Descrição| Inserção dos dados fornecidos pelo usuário de acordo com as especificações de cada campo do sistema|
| Entradas |Nome do estabelecimento variável: String(obrigatório); CNPJ:String(opcional); Logotipo: img(opcional); Ramo de atividade: String(obrigatório).  |
| Origem| Tela de cadastro inicial de cadastro.|
| Destino  | Tela inicial da aplicação contendo interface inicial da aplicação.  |
| Ação| Ao iniciar a ação será feita a definição de cadastro onde o usuário consegue adicionar o nome do estabelecimento (String 50 caracteres), CNPJ (int com 14 caracteres), adição de logotipo (formatos PNG e JPG) que ficará armazenado no (async storage), ramo de atividade (String com 255 caracteres), após clicar no botão azul “CADASTRAR” será redirecionado para a tela de menu inicial da aplicação. Após salvar o cadastro, os dados devem ser salvos no do banco de dados na tabela “TBCadastro”.|
| Pré-Condição | Não estar cadastrado no banco de dados.  |
| Pós-Condição | O sistema deverá exibir uma mensagem se o cadastro obteve êxito ou falha, caso a empresa não tenha cadastro será redirecionado para tela de cadastro.   |
| Efeitos colaterais | Nenhum  |

<br>

## Requisito RF03 - Editar Cadastro
Condições | RF03 |
| ------------- | ------------- |
| Função  | Editar os campos de dados da empresa já preenchido pelo usuário.  |
| Descrição| Edição do cadastro da empresa preenchido pelo usuário.|
| Entradas | Nome(String), CNPJ(String), Texto(String) Logotipo(img), Importar atividades comuns de outros ramos de atividade.(String).|
| Origem| Após entrar no menu inicial, contendo um botão para fazer a edição do cadastro. |
| Destino  | Será redirecionado para a tela do menu inicial. |
| Ação| Ao iniciar a ação o usuário pode fazer modificações em seu cadastro podendo modificar os campos nome(String), importação de atividades de outros ramos(String), porém podendo excluir somente os campos CNPJ e logotipo permanentemente. Para salvar as modificações clicar no botão em caixa alta na cor azul "SALVAR", após salvar, os dados do cadastro serão atualizados e mostrado pra o usuário. Após salvar os dados, deveram ser armazenados no banco de dados na tabela "TBEstabelecimentos". |
| Pré-Condição | O usuário deve abrir a aplicação e ter seu cadastro já feito.  | 
| Pós-Condição | Será armazenado no banco de dados na tabela "Estabelecimentos".|
| Efeitos colaterais |  - |

## Requisito RF04 - Criar serviço
Condições | RF04 |
| ------------- | ------------- |
| Função  | Permite que o usuário faça a criação de serviços.  |
| Descrição| Após efetuado o cadastro o usuário pode fazer a criação do serviço desejado.|
| Entradas | Nome(String),Ramo(string), tipo de serviço(String).|
| Origem| Após entrar no menu inicial, contendo um botão para criar o cadastro de serviço. |
| Destino  | Será redirecionado para a tela do menu inicial. |
| Ação| Ao iniciar a ação pela primeira vez, deve-se ter já cadastrado no sistema uma empresa de algum ramo, como pode ver no RF02, a partir desse ponto ao clicar no botão "NOVO SERVIÇO" abrirá um campo de <txt> com limite de (50 caracteres) para inserir um nome(String), Ramo(String)com limite de (50 caracteres), Tipo de serviço(String)com limite de (50 caracteres). Após clicar no botão na cor azul "SALVAR", após salvo deve mostrar uma mensagem "Serviço salvo com sucesso!". Caso não seja a primeira vez que está sendo executado, o usuário pode visualizar em um <select> os serviços já criados. Sendo possível criar o serviço independente do ramo de atividade selecionado. Após salvar o serviço, os dados devem ser salvos no banco de dados, na tabela "TBServicos". |
| Pré-Condição | O usuário deve ter ao menos uma empresa cadastrada.  | 
| Pós-Condição | Todos os dados devem ser salvos no banco de dados na tabela de "TBServicos".|
| Efeitos colaterais | - |

## Requisito RF05 - Importar serviço
Condições | RF05 |
| ------------- | ------------- |
| Função  | Permite que o usuário importe serviços de qualquer ramo de atividade pretendido.  |
| Descrição| Possibilita o usuário importar, serviços de qualquer ramo de atividade desejado.|
| Entradas | Serviço já cadastrado no base de dados. |
| Origem| Feita a escolha do serviço selecionado no menu iniciar. |
| Destino  | Será redirecionado para a tela do menu iniciar. |
| Ação| Ao iniciar a ação o usuário deve selecionar a criação do serviço no requisito RF04 pode ser feita a importação de serviço para uma ramo distinto, clicando na botão importar serviços os dados do serviço importado será salvo no banco de dados, na tabela "TBServiçosImpotados". |
| Pré-Condição | O usuário deve abrir a aplicação e ter o cadastro do serviço já cadastrado no sistema.  | 
| Pós-Condição | Será armazenado no banco de dados na tabela "TBServicosImportados".|
| Efeitos colaterais | Nenhuma |

## Requisito RF06 - Editar serviço
Condições | RF06 |
| ------------- | ------------- |
| Função  | Editar os campos de dados de serviços já preenchido pelo usuário.  |
| Descrição| Edição de serviços preenchido pelo usuário.|
| Entradas | Nome(String), Ramo(String), Tipo de serviço(String).|
| Origem| Após entrar no menu inicial, contendo um botão para fazer a edição do cadastro. |
| Destino  | Será redirecionado para a tela do menu inicial. |
| Ação| Ao clicar neste botão, o usuário terá a capacidade de modificar e atualizar informações relacionadas a um determinado serviço. Isso inclui a possibilidade de modificar o Nome(String), Ramo(String), Tipo de serviço(String). Ao utilizar essa funcionalidade, certifique-se de revisar cuidadosamente as alterações antes de confirmar, pois as modificações feitas serão aplicadas imediatamente. O recurso de edição de serviço é uma ferramenta poderosa para manter suas informações atualizadas e precisas, garantindo que os clientes obtenham as informações mais recentes e precisas sobre os serviços que você oferece. Certifique-se de salvar as alterações feitas antes de sair da página para garantir que as atualizações sejam aplicadas corretamente.|
| Pré-Condição | O usuário deve abrir a aplicação e ter seu cadastro já feito.  | 
| Pós-Condição | Será armazenado no banco de dados na tabela "Estabelecimentos".|
| Efeitos colaterais | -  |

## Requisito RF07 - Favoritar serviço
Condições | RF07 |
| ------------- | ------------- |
| Função  | Editar os campos de dados da empresa já preenchido pelo usuário.  |
| Descrição| Edição do cadastro da empresa preenchido pelo usuário.|
| Entradas | Nome(String), CNPJ(String), Texto(String) Logotipo(img), Importar atividades comuns de outros ramos de atividade.(String).|
| Origem| Após entrar no menu inicial, contendo um botão para fazer a edição do cadastro. |
| Destino  | Será redirecionado para a tela do menu inicial. |
| Ação| O usuário pode fazer modificações em seu cadastro podendo editar os campos nome(String), importação de atividades de outros ramos(String), porém podendo excluir somente os campos CNPJ e logotipo permanentemente, os dados do cadastro estão salvos em "Estabelecimentos" dentro do banco de dados .|
| Pré-Condição | O usuário deve abrir a aplicação e ter seu cadastro já feito.  | 
| Pós-Condição | Será armazenado no banco de dados na tabela "Estabelecimentos".|
| Efeitos colaterais | -  |

## Requisito RF08 - Excluir serviço
Condições | RF08 |
| ------------- | ------------- |
| Função  | Editar os campos de dados da empresa já preenchido pelo usuário.  |
| Descrição| Edição do cadastro da empresa preenchido pelo usuário.|
| Entradas | Nome(String), CNPJ(String), Texto(String) Logotipo(img), Importar atividades comuns de outros ramos de atividade.(String).|
| Origem| Após entrar no menu inicial, contendo um botão para fazer a edição do cadastro. |
| Destino  | Será redirecionado para a tela do menu inicial. |
| Ação| O usuário pode fazer modificações em seu cadastro podendo editar os campos nome(String), importação de atividades de outros ramos(String), porém podendo excluir somente os campos CNPJ e logotipo permanentemente, os dados do cadastro estão salvos em "Estabelecimentos" dentro do banco de dados .|
| Pré-Condição | O usuário deve abrir a aplicação e ter seu cadastro já feito.  | 
| Pós-Condição | Será armazenado no banco de dados na tabela "Estabelecimentos".|
| Efeitos colaterais | -  |

## Requisito RF09 - Criar agendamento
Condições | RF09 |
| ------------- | ------------- |
| Função  | Editar os campos de dados da empresa já preenchido pelo usuário.  |
| Descrição| Edição do cadastro da empresa preenchido pelo usuário.|
| Entradas | Nome(String), CNPJ(String), Texto(String) Logotipo(img), Importar atividades comuns de outros ramos de atividade.(String).|
| Origem| Após entrar no menu inicial, contendo um botão para fazer a edição do cadastro. |
| Destino  | Será redirecionado para a tela do menu inicial. |
| Ação| O usuário pode fazer modificações em seu cadastro podendo editar os campos nome(String), importação de atividades de outros ramos(String), porém podendo excluir somente os campos CNPJ e logotipo permanentemente, os dados do cadastro estão salvos em "Estabelecimentos" dentro do banco de dados .|
| Pré-Condição | O usuário deve abrir a aplicação e ter seu cadastro já feito.  | 
| Pós-Condição | Será armazenado no banco de dados na tabela "Estabelecimentos".|
| Efeitos colaterais | -  |

## Requisito RF010 - Editar agendamento
Condições | RF011 |
| ------------- | ------------- |
| Função  | Editar os campos de dados da empresa já preenchido pelo usuário.  |
| Descrição| Edição do cadastro da empresa preenchido pelo usuário.|
| Entradas | Nome(String), CNPJ(String), Texto(String) Logotipo(img), Importar atividades comuns de outros ramos de atividade.(String).|
| Origem| Após entrar no menu inicial, contendo um botão para fazer a edição do cadastro. |
| Destino  | Será redirecionado para a tela do menu inicial. |
| Ação| O usuário pode fazer modificações em seu cadastro podendo editar os campos nome(String), importação de atividades de outros ramos(String), porém podendo excluir somente os campos CNPJ e logotipo permanentemente, os dados do cadastro estão salvos em "Estabelecimentos" dentro do banco de dados .|
| Pré-Condição | O usuário deve abrir a aplicação e ter seu cadastro já feito.  | 
| Pós-Condição | Será armazenado no banco de dados na tabela "Estabelecimentos".|
| Efeitos colaterais | -  |

## Requisito RF12 - Alterar tema
Condições | RF12 |
| ------------- | ------------- |
| Função  | Editar os campos de dados da empresa já preenchido pelo usuário.  |
| Descrição| Edição do cadastro da empresa preenchido pelo usuário.|
| Entradas | Nome(String), CNPJ(String), Texto(String) Logotipo(img), Importar atividades comuns de outros ramos de atividade.(String).|
| Origem| Após entrar no menu inicial, contendo um botão para fazer a edição do cadastro. |
| Destino  | Será redirecionado para a tela do menu inicial. |
| Ação| O usuário pode fazer modificações em seu cadastro podendo editar os campos nome(String), importação de atividades de outros ramos(String), porém podendo excluir somente os campos CNPJ e logotipo permanentemente, os dados do cadastro estão salvos em "Estabelecimentos" dentro do banco de dados .|
| Pré-Condição | O usuário deve abrir a aplicação e ter seu cadastro já feito.  | 
| Pós-Condição | Será armazenado no banco de dados na tabela "Estabelecimentos".|
| Efeitos colaterais | -  |



# [Requisitos Não Funcionais de Usuário](#requisitos-não-funcionais-de-usuário)

## Requisito RNF01 - Segurança
O sistema deve ser seguro e proteger as informações do usuário, com protocolos de segurança para proteger as informações dos usuários, como por exemplo criptografia, com as comunicações entre o usuário e o servidor.<br>


## Requisito RNF02 - Compatibilidade 
O sistema deve ser compatível com varias plataformas como web garantindo uma experiência consistente para todos os usuários.<br>


## Requisito RNF03 - Disponibilidade 
Deve estar disponível 24 horas por dia, 7 dias na semana, com um tempo de inatividade mínimo planejado para manutenção.<br>


