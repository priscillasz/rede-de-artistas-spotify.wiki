## Diagrama de CDUs
![Diagrama de CDUs](https://github.com/priscillasz/rede-de-artistas-spotify/blob/master/cdus/DiagramaFinalCDU.PNG "Diagrama de CDUs")

## Descrição dos CDU

### CDU 01 - Buscar artista

<b id="docs-internal-guid-1973a75b-7fff-bb04-f965-b265946a8340" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-weight: normal;"><div dir="ltr" align="left" style="margin-left: 0pt;">

Nome | Buscar artista
-- | --
Objetivo | O ator escolhe o nome do artista que vai buscar no sistema.
Atores | Usuário, API.
Pré-condições | N/A
Trigger | Ator entra no Sistema.
Fluxo Principal | 1. O Sistema exibe a página principal e solicita que o ator insira o artista que deseja buscar. <br/> 2. O ator insere o nome do artista escolhido. <br/> 3. A API realiza a busca do artista de acordo com o nome inserido. <br/> 4. O sistema exibe opções de nomes de artistas iguais ou similares a que o ator enviou de acordo com a busca da API e solicita que o usuário escolha uma. [A1]<br/> 5. O ator seleciona a opção de nome que deseja.
Fluxo Alternativo | [A1] - A API não encontra opções para o nome inserido <br/> 1. O Sistema não exibe nenhum nome na lista de "Selecione o artista". <br/> 2. Retorna ao passo 2 do Fluxo Principal.
Extensões | N/A
Pós-Condições | O Sistema envia o input do usuário para a API (CDU 2 - Listar informações da rede do artista). <br/> O ator está apto a solicitar a geração de informações da rede.

</div></b>


### CDU 2 - Listar informações da rede do artista
<html>
<body>
<b id="docs-internal-guid-1973a75b-7fff-bb04-f965-b265946a8340" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-weight: normal;"><div dir="ltr" align="left" style="margin-left: 0pt;">

Nome | Listar informações da rede do artista
-- | --
Objetivo | Gerar o grafo do artista selecionado e exibir as estatísticas da rede criada.
Atores | API.
Pré-condições | Usuário no sistema; <br/> Usuário escreve o nome do artista.
Trigger | O usuário seleciona a opção "Gerar informações da Rede".
Fluxo Principal | 1. O sistema recebe o nome enviado e envia para a API. <br/> 2. A API retorna os nomes de artistas que se conectam ao artista enviado ao código. <br/> 3. O sistema organiza os artistas conectados em forma de grafo, gera informações dele e exibe-as.
Fluxo Alternativo | N/A
Extensões | N/A
Pós-Condições | Busca realizada: O resultado da busca é exibido ao usuário.

</div></b><!--EndFragment-->
</body>
</html>