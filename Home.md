# Rede de Artistas Relacionados - Spotify
[Estrutura de Dados II - 2022.2 - BSI - UNIRIO](https://github.com/priscillasz/rede-de-artistas-spotify)

_**Grupo 4:**_ _[Clara Maciel](https://github.com/Clarathms), [Daniel Pareschi](https://github.com/DanielPFM01), [Eduardo Santos](https://github.com/edusantosgoncalves), [Luca Darly](https://github.com/lucadarly) e [Priscilla Souza](https://github.com/priscillasz)_

### O que é?
> Rede que mostra artistas similares a um artista específico, famosos ou não.  

### Objetivo do trabalho
> Demonstrar através do uso de grafos, uma rede que recebe o input de um usuário sobre um artista específico e retorna a visualização de uma rede de artistas similares ao artista em questão.

### Necessidade
> Uma recomendação desse porte, apoiada em uma rede de grafos, se mostra necessária para demonstrar que o estudo de grafos está intrinsecamente ligado a sistemas e aplicações cotidianas. Além disso, com essa aplicação, o usuário poderá renovar seu repertório musical com cantores de estilos similares ao de sua preferência pessoal e ainda permitir que o trabalho de outros cantores, não tão famosos, seja reconhecido.

### Banco de Dados
> Os dados utilizados neste projeto serão coletados a partir da API do próprio Spotify. 
> Para ter acesso a essa API, importamos a biblioteca spotipy (do Python), e em seguida informamos o Client_Id e Client_Secret que foram gerados a partir de um cadastro no site do Spotify, assim, a biblioteca consegue se conectar com a API do Spotify e liberar o acesso aos dados que serão utilizados ao longo do projeto.

### Linguagens do Projeto
> Python e JavaScript (ReactJS)

### Público-alvo
> Pessoas que gostam de ouvir música e querem recomendações de cantores novos com base nos de sua preferência.

#### Quem irá validar o projeto? Como medir o sucesso?
> Através de uma pesquisa com o público-alvo do qual o projeto será destinado. A partir dessa pesquisa, uniremos as notas e feedbacks de todos para saber se a aplicação cumpriu seu objetivo.

### Escopo 
> Será utilizado um programa em Python que se conecta à API do Spotify e seu banco através da importação das bibliotecas. Além disso, no front-end terá uma interface em ReactJS, com o qual o usuário irá interagir para fazer suas pesquisas. 

#### Versão atual
> Na versão atual, é possível gerar as características do grafo, como assortatividade, diâmetro, raio, arestas e quantidade de nós, além de mostrar quais nós fazem parte do centro e periferia do grafo. É exibido também os gêneros e artistas mais e menos comuns do grafo.

#### Sobre o algoritmo
> O grafo se origina a partir de um artista que é escolhido pelo usuário. Dele, consegue-se recuperar 20 artistas relacionados através de um método específico da biblioteca _spotipy_. O grafo, então, vai crescendo, já que para cada artista relacionado são adicionados os seus respectivos artistas relacionados até que o grafo tenha 1000 nós. O fator decisivo para um artista relacionado ser inserido no grafo é a sua popularidade. Ou seja, podemos filtrar para que apenas artistas relacionados com popularidade acima de um determinado valor possam ser adicionados à rede. Vale ressaltar que esse filtro poderia ser feito por outros atributos, como o _'artist_first_genre'_, mas para o escopo desse projeto optamos pelo atributo _'artist_popularity'_ como decisor.
> _Veja mais sobre o algoritmo [aqui](https://github.com/priscillasz/rede-de-artistas-spotify/wiki/Código#algoritmo)._
