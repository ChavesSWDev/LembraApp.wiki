# [Diagrama de caso de uso](#Diagrama-de-caso-de-uso)

As funcionalidades que o usuário poderá executar no sistema serão descritas nesta seção. Na figura abaixo, será exibido um diagrama de casos de uso do sistema desenvolvido, mostrando todas as possibilidades de utilização que o usuário poderá exercer.<br><br>

![Diagrama de Casos de Uso](https://github.com/ChavesSWDev/LembraApp/blob/master/assets/Imagens/C%C3%B3pia%20do%20incremento-02.drawio.png)<br><br>

# Requisitos Funcionais

## Requisito RF01 - Apresentar funções

Condições | RF01 |
| ------------- | ------------- |
| Função  | Apresentar funções do sistema.  |
| Descrição| Apresentação das funcionalidades do sistema em geral, de maneira interativa.|
| Entradas | - |
| Origem| Tela inicial de Boas-vindas. |
| Destino  | Será redirecionado para a tela de cadastro requisito RF02. |
| Ação| Após a abertura da aplicação será exibido a apresentação de primeiro acesso a aplicação, contendo a opção de assistir o tutorial ou cadastrar-se no sistema, caso o usuário opte por assistir o tutorial contendo a prévia da aplicação brevemente. Caso o usuário opte por pular o tutorial e selecionar a opção de cadastro ele será redirecionado para  tela de cadastro.|
| Pré-Condição | O usuário deve abrir a aplicação.  | 
| Pós-Condição | Será reservado no banco de dados na tabela "Estabelecimentos" no banco de dados, evitando a repetição do tela de apresentação.   |
| Efeitos colaterais |  - |

<br>

## Requisito RF02 - Cadastrar Empresa
Condições | RF02 |
| ------------- | ------------- |
| Função  | Cadastrar uma empresa no sistema.  |
| Descrição| Inserção dos dados fornecidos pelo usuário de acordo com as especificações de cada campo do sistema|
| Entradas |Nome do estabelecimento variável: String(obrigatório); CNPJ:String(opcional); Logotipo: img(opcional); Ramo de atividade: String(obrigatório).  |
| Origem| Tela de cadastro inicial de cadastro.|
| Destino  | Tela inicial da aplicação contendo interface inicial da aplicação.  |
| Ação| Será feita a definição de cadastro onde o usuário consegue adicionar o nome do estabelecimento (String 50 caracteres), CNPJ (int com 14 caracteres), adição de logotipo (formatos PNG e JPG), ramo de atividade (String com 255 caracteres), após clicar no botão azul “CADASTRAR” será redirecionado para a tela inicial da aplicação, sendo salvos os dados na tabela do banco de dados “Estabelecimento”.|
| Pré-Condição | Não estar cadastrado no banco de dados.  |
| Pós-Condição | O sistema deverá exibir uma mensagem se o cadastro obteve êxito ou falha, caso a empresa não tenha cadastro será redirecionado para tela de cadastro.   |
| Efeitos colaterais | -  |

<br>

## Requisito RF03 - Editar Cadastro
Condições | RF03 |
| ------------- | ------------- |
| Função  | Editar os campos de dados da empresa já preenchido pelo usuário.  |
| Descrição| Edição do cadastro da empresa preenchido pelo usuário.|
| Entradas | Nome(String), CNPJ(String), Texto(String) Logotipo(img), Importar atividades comuns de outros ramos de atividade.(String).|
| Origem| Após entrar no menu inicial, contendo um botão para fazer a edição do cadastro. |
| Destino  | Será redirecionado para a tela do menu inicial. |
| Ação| O usuário pode fazer modificações em seu cadastro podendo editar os campos nome(String), importação de atividades de outros ramos(String), porém podendo excluir somente os campos CNPJ e logotipo permanentemente, os dados do cadastro estão salvos em "Estabelecimentos" dentro do banco de dados .|
| Pré-Condição | O usuário deve abrir a aplicação e ter seu cadastro já feito.  | 
| Pós-Condição | Será armazenado no banco de dados na tabela "Estabelecimentos".|
| Efeitos colaterais |  - |

## Requisito RF04 - Importar serviço
Condições | RF04 |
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

## Requisito RF05 - Importar serviço
Condições | RF05 |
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

## Requisito RF06 - Importar serviço
Condições | RF06 |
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

## Requisito RF07 - Importar serviço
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

## Requisito RF08 - Importar serviço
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

## Requisito RF09 - Importar serviço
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

## Requisito RF010 - Importar serviço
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

## Requisito RF12 - Importar serviço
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

## Requisito RF13 - Importar serviço
Condições | RF13 |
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

## Requisito RF14 - Importar serviço
Condições | RF14 |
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

## Requisito RF15 - Importar serviço
Condições | RF15 |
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






<br>

# [Requisitos Não Funcionais de Usuário](#requisitos-não-funcionais-de-usuário)

## Requisito RNF01 - Segurança
O sistema deve ser seguro e proteger as informações do usuário, com protocolos de segurança para proteger as informações dos usuários, como por exemplo criptografia, com as comunicações entre o usuário e o servidor.<br>


## Requisito RNF02 - Compatibilidade 
O sistema deve ser compatível com varias plataformas como web garantindo uma experiência consistente para todos os usuários.<br>


## Requisito RNF03 - Disponibilidade 
Deve estar disponível 24 horas por dia, 7 dias na semana, com um tempo de inatividade mínimo planejado para manutenção.<br>


