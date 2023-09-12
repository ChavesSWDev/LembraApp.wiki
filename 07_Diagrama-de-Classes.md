# [Diagrama de Classes do Projeto](#diagrama-de-classes-do-projeto)

| ![Imagem 1](https://github.com/ChavesSWDev/LembraApp/blob/master/assets/classe.drawio.png) | ![Imagem 2](https://github.com/ChavesSWDev/LembraApp/blob/master/assets/empresas.drawio.png) | 
| --- | --- |

<br><br>

### As classes

Essas imagens acima exemplificam a estrutura das classes que irão se comunicar entre si para criarem relação no sistema que será desenvolvido, com a interação mútua dessas classes, será possível que um usuário cadastre uma empresa no sistema, e consiga criar agendamentos para tal empresa.
<br><br>

### Classe Agendamentos

A classe Agendamentos será responsável por cadastrar os agendamentos no sistema para diversos tipos de empresas diferentes, cada empresa tem sua lista de agendamentos específica, podendo adicionar, excluir e editar os agendamentos cadastrados.
<br><br>

### Classe Empresas

A classe Empresas é responsável por cadastrar as empresas para posteriormente ser possível cadastrar agendamentos relacionados às empresas cadastradas, sendo possível adicionar ou remover as empresas.