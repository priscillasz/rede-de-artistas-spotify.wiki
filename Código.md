O código será feito em Python (para o back-end) e para a visualização (front-end) será utilizado o Javascript a partir do framework ReactJS.

# Bibliotecas
> Back-end: As bibliotecas do Python que serão utilizadas são:
* **numpy:** _oferece funções matemáticas abrangentes, geradores de números aleatórios, rotinas de álgebra linear, etc.;_
* **matplotlib (pyplot):** _criação de gráficos e visualizações de dados em geral;_
* **networkx:** _biblioteca para estudo (construção e visualização) de grafos e redes;_
* **spotipy:** _biblioteca para a API do Spotify Web;_
* **IPython:** _interpretador interativo para várias linguagens de programação, mas especialmente focado em Python._

> Front-end: As bibliotecas do React que serão utilizadas são:
* **MaterialUI:** _oferece componentes estilizados ao design Material;_
* **nivo:** _criação de gráficos e visualizações de dados em geral;_

# Algoritmo
 O grafo se origina a partir de um artista que é escolhido pelo usuário. Dele, consegue-se recuperar 20 artistas relacionados através de um método específico da biblioteca _spotipy_. O grafo, então, vai crescendo, já que para cada artista relacionado são adicionados os seus respectivos artistas relacionados até que o grafo tenha 1000 nós. O fator decisivo para um artista relacionado ser inserido no grafo é a sua popularidade. Ou seja, podemos filtrar para que apenas artistas relacionados com popularidade acima de um determinado valor possam ser adicionados à rede. Vale ressaltar que esse filtro poderia ser feito por outros atributos, como o _'artist_first_genre'_, mas para o escopo desse projeto optamos pelo atributo _'artist_popularity'_ como decisor. Abaixo, alguns pontos importantes:
* Não há repetição de elementos neste grafo. Ou seja, se um artista já foi inserido em um nó como artista relacionado, ele não será inserido novamente. No entanto, um artista pode estar conectado a vários artistas - ele pode estar relacionado a vários;
* A menor quantidade de artistas relacionados que um artista pode ter de acordo com a filtragem de popularidade do grafo é zero;
* Um artista pode ser popular (popularidade acima de um valor n) e ainda assim seus artistas relacionados podem possuir popularidade menor;
* Um artista pode ser um artista relacionado de uma infinidade de outros artistas existentes na base de dados do Spotify.
Dessa forma, compreende-se que o fator que liga dois nós (dois artistas) neste grafo é justamente o fato deles serem relacionados.
> _[Como o Spotify relaciona artistas:](https://artists.spotify.com/blog/how-fans-also-like-works):
Existem dois fatores importantes na população dos artistas relacionados a um artista específico. O primeiro deles é a quantidade de fãs em comuns - sendo esse um fator que é mais comum entre artistas menores. Por exemplo, quanto mais fãs dois artistas possuem em comum, e quanto maior essa quantidade de fãs for em relação ao total de fãs que cada artista possui, mais similares eles serão entre si. 
Ou seja, se um artista possui 10.000 ouvintes e 6.000 deles também ouvem outro artista que possui 10.000 ouvintes, eles serão considerados similares. No entanto, se compararmos um artista que possui 10.000 ouvintes, sendo 1.000 deles também ouvintes de outro artista que tenha milhões de fãs, a relação estabelecida por esses 1.000 não é tão forte, não determinando que esses dois artistas sejam relacionados.
O segundo fator envolve descrições compartilhadas. O conteúdo utilizado não é somente do Spotify, mas também de blogs e outros espaços em que música é discutida. Quanto mais específica forem as descrições de artistas, maior será a probabilidade de que exista um "match" entre os artistas que compartilham essas características. Dessa forma, entende-se que não é tão interessante quando dois artistas são descritos como 'rock'. Mas, se são constantemente descritos como um gênero mais inusuais como 'math rock', isso demonstra que esses dois artistas possam estar relacionados. 
Por fim, entende-se que, na maioria dos casos, a quantidade de ouvintes em comum ainda carrega mais peso. Mas, novos artistas ganham vantagem do fator das descrições compartilhadas._
