# Gold Hunter World

**Português** | [English](README.en.md)

Caça ao tesouro no mapa do mundo de verdade. Você lê a pista, acha o lugar no mapa e cava. Quem erra ouve "frio", "morno" ou "quente". Quem acerta abre o baú.

**[Jogar agora](https://goldhunter-fub.pages.dev)** (grátis, no navegador do celular ou do computador)

![A rua do jogo, com a loja, o Banco, a guilda e a Arena](imagens/pt-rua-larga.jpg)

## O jogo

<table>
<tr>
<td width="33%" align="center"><b>A mesa do caçador</b><br><br><img src="imagens/pt-mesa.jpg" width="250" alt="Mesa com globo, mochila, passaporte e um gato preto numa almofada"><br><br>Girar o globo abre a caçada. O gato mora aqui, quando quer.</td>
<td width="33%" align="center"><b>A guilda</b><br><br><img src="imagens/pt-guilda.jpg" width="250" alt="Sala da guilda com lareira acesa, cofre e mesa de expedição"><br><br>Conversa, cofre em comum e expedições em grupo.</td>
<td width="33%" align="center"><b>A Arena</b><br><br><img src="imagens/pt-arena.jpg" width="250" alt="Arena à noite, com arquibancada cheia e um gongo dourado"><br><br>10 caçadores, 3 fases, 1 campeão.</td>
</tr>
</table>

<table>
<tr>
<td width="33%" align="center"><b>A loja</b><br><br><img src="imagens/pt-loja.jpg" width="250" alt="Prateleira da loja com pá, radar, bússola, chave e baús"><br><br>Radar, bússola e outros itens, pagos com Golds, a moeda do jogo.</td>
<td width="33%" align="center"><b>O Banco</b><br><br><img src="imagens/pt-banco.jpg" width="250" alt="Banco com cofre redondo aberto e três guichês"><br><br>Poupança que rende e venda de relíquias repetidas.</td>
<td width="33%" align="center"><b>A rua na chuva</b><br><br><img src="imagens/pt-rua-chuva.jpg" width="250" alt="A mesma rua à noite, com chuva e chão molhado"><br><br>A rua acompanha a hora e o tempo de onde a pessoa está.</td>
</tr>
</table>

Tem também um desafio diário de 5 lugares em 2 minutos, 45 relíquias para colecionar, partidas com amigos e 7 línguas: português, inglês, espanhol, francês, alemão, japonês e chinês.

### O mapa

O mapa é do mundo inteiro, com ruas, prédios e relevo em 3D. É nele que se cava.

![Centro de São Paulo em 3D no mapa do jogo, com as três pás do dia no alto](imagens/mapa-3d.jpg)

## A trajetória

A ideia tem mais de um ano. Comecei por conta própria, montando o jogo no Base44, e depois segui com a ajuda do Gemini. Foram várias versões até eu saber como a caçada devia funcionar, o que valia prêmio e que cara o jogo teria.

Em dezembro de 2026 passei a trabalhar com o Claude e o projeto acelerou. Com as regras já pensadas, a versão atual foi construída do zero em uma semana e entrou no ar.

<table>
<tr>
<td width="25%" align="center"><b>Loja, antes</b><br><br><img src="imagens/antes-loja.jpg" width="190" alt="Loja antiga, uma lista de cartões com fotos"></td>
<td width="25%" align="center"><b>Loja, hoje</b><br><br><img src="imagens/pt-loja.jpg" width="190" alt="Loja atual, uma prateleira de madeira com os itens"></td>
<td width="25%" align="center"><b>Guilda, antes</b><br><br><img src="imagens/antes-guilda.jpg" width="190" alt="Guilda antiga, uma tela com botões"></td>
<td width="25%" align="center"><b>Guilda, hoje</b><br><br><img src="imagens/pt-guilda.jpg" width="190" alt="Guilda atual, uma sala com lareira e cofre"></td>
</tr>
</table>

As telas de antes são da versão feita no Base44.

## Como foi feito

Eu não sou programador. Criei o jogo, escrevi as regras, escolhi o visual, testei cada tela no meu celular e mandei refazer o que não convencia. A programação e a arte 3D da versão atual foram feitas por inteligência artificial (Claude, da Anthropic), dirigida por mim em conversa.

| Parte | Tecnologia |
|---|---|
| Telas | React e Vite |
| Mapa | MapLibre, com dados do OpenStreetMap pelo OpenFreeMap |
| Servidor e banco de dados | Supabase (PostgreSQL) |
| Cenários e objetos 3D | Blender, modelados por código em Python |
| Luz, chuva e fogo | WebGL |
| Hospedagem | Cloudflare Pages |

Três decisões do projeto:

- **O tesouro fica no servidor.** O aplicativo nunca recebe a resposta, e quem confere o palpite é o banco de dados. O mesmo vale para os Golds.
- **Custo zero.** Tudo roda em planos gratuitos.
- **Celular simples também joga.** O jogo percebe quando o aparelho está pesado e troca os efeitos por versões leves.

## O código

O código fica num repositório privado, porque nele estão as regras contra trapaça. Esta página mostra o resultado.

## Créditos

Texturas, objetos e céus: [Poly Haven](https://polyhaven.com) (CC0). Mapa: © colaboradores do [OpenStreetMap](https://www.openstreetmap.org/copyright), [OpenMapTiles](https://openmaptiles.org) e [OpenFreeMap](https://openfreemap.org). Relevo: [Mapterhorn](https://mapterhorn.com).

Criação e direção: [Flávio Chacon](https://github.com/fjschacon)
