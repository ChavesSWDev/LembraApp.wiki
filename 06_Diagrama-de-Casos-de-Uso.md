# [Requisitos Funcionais de Usuário](#requisitos-funcionais-de-usuário)

As funcionalidades que o usuário poderá executar no sistema serão descritas nesta seção. Na figura abaixo, será exibido um diagrama de casos de uso do sistema desenvolvido, mostrando todas as possibilidades de utilização que o usuário poderá exercer.<br><br><br><br>

![Diagrama de Casos de Uso](![](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=xml.drawio#RzVfbcpswEP0aHpMBxMV5tDFNZ9pMM%2BNe4qeOjBTQjECMEDbu11cy4iJI26StE%2FvB1h6tFu3ZPRK2QJQ3txyW2R1DmFqujRoLrC3XdTzgyR%2BFHFskBKAFUk5QC9kDsCE%2FsF7ZoTVBuNJYCwnGqCClCSasKHAiDAxyzg6m2yOjyABKmOIZsEkgnaPfCBJZiy7ccMDfY5Jm3ZOd4KadyWHnrDOpMojYYQSB2AIRZ0y0o7yJMFXkmby8%2B8VsvzGOC%2FGcBQ9XC%2Fb5eww%2FPcbb5i6K0q8fvCu92T2ktU74S1VbEbCWDidMb1wcOzZkDqUa1jldJoJxC6z2mAsi%2BfoId5jes4oIwgrpsmNCsHzksKQkVROClRLNRE6l4cghqwUlBY76CtoSnGenE1bhcDOCdLa3mOVY8KN00bNe10O69cCNtg9DIYGGslENA41B3TppH3lgVw40wS8gu9vPiO1lyXElU4RcNWddnKgP1ffKl23vBjBXbBW7quxJGdVDPlQKQRqrQ0YE3pQwUTMHqUWT4%2F9ApxNO6fRndDr2E3z6Z%2BPTmfE5Z6hAS3UMSCuhsKpIYhLDWV0gjHTXSXb48UFPnYytmrn2O3PdjD3Xxz91qyxsisUzegIj4xyaV2HEsv8bkjmmUJC9eXo9xbx%2Bwj0jcsuDZmyzyJ47KV7Fap5gvWp82kwD%2BZNA9iRQy8ws0KkR%2BrT%2FoTfArDciiGAl%2BElqca6EB99UUCD0DYr6w%2BjtBOWdTVAjDW3H%2BnqpoC5FJ653HQTmebj4W6mcYtn9x520xTTuuZUTzJogRqS9obSE5i8Gr6kbP7i4iyg8n25e7SIKLktg0%2Fvj8i4iaQ5v76378B8IxD8B))<br><br><br><br>

Requisitos Funcionais de Usuário

O Usuário é o ator responsável por todas as operações no sistema. A seguir, são descritos os requisitos funcionais de usuário.

## Requisito RF01 - Cadastrar Empresa

O sistema permite que o usuário possa cadastrar uma empresa no sistema, para permitir os agendamentos.<br><br>

## Requisito RF02 - Adicionar Agendamento

O sistema permite ao usuário selecionar a empresa cadastrada e realizar agendamentos para aquela empresa específica.<br><br>

## Requisito RF03 - Deletar agendamento

O sistema permite ao usuário deletar os agendamentos selecionados, posteriormente sendo possível deletar permanentemente do sistema ou recuperá-lo.<br><br>

## Requisito RF04 - Editar Agendamento

O sistema permite ao usuário editar o agendamento posteriormente.<br><br>

# [Requisitos Não Funcionais de Usuário](#requisitos-não-funcionais-de-usuário)

## Requisito RNFU01 - Segurança

O sistema deve ser seguro e proteger as informações do usuário, com protocolos de segurança para proteger as informações dos usuários, como por exemplo criptografia, com as comunicações entre o usuário e o servidor.

## Requisito RNFU03 - Desempenho

O sistema deve funcionar, sendo rápido e responsivo, possuindo uma arquitetura de alto desempenho para garantir sua fluidez, como por exemplo:

### Componentização Eficiente

Divida a interface do usuário em componentes pequenos e reutilizáveis;
Evitar componentes muito grandes e complexos, pois eles podem diminuir o desempenho;
Utilizar o conceito de "lazy loading" para carregar componentes apenas quando necessário;
Uso Inteligente do Estado.

## Requisito RNFU04 - Usabilidade

O sistema deve ser intuitivo e de fácil utilização, permitindo que os usuários, mesmo sem experiência prévia, consigam realizar as principais tarefas do LembraAi de forma simples e sem complicações. Isso inclui uma interface amigável, instruções claras e um fluxo de interação natural.

Tais requisitos podem ser alcançados com:
### Organização Lógica; <br>
### Design Limpo e Simples; <br>
### Funcionalidade Intuitiva com botões descritivos, óbvios e estratégicos; <br>
### Feedback Visual com efeito de pressionamento ao tocar botões; <br>
### Notificações; <br>
### Navegação Intuitiva permitindo o usuário facilmente se localizar; <br>
### Ajuda de Tutoriais. <br>