# Gold Hunter World

[Português](README.md) | **English**

A treasure hunt on the real world map. You read the clue, find the place on the map and dig. Miss, and the game says "cold", "warm" or "hot". Get it right, and the chest opens.

**[Play now](https://goldhunter-fub.pages.dev)** (free, in your phone or computer browser)

![The game's street, with the shop, the Bank, the guild, the Arena and a girl playing with her dog](imagens/en-rua-larga.jpg)

## The story

An explorer left home and never came back. His nephew, Nilo, only wanted to sign a paper and leave. In the living room he found a crooked globe, a cat with no owner and a notebook with fifteen deliveries his uncle never finished.

<table>
<tr>
<td width="33%" align="center"><b>Sign</b><br><br><img src="imagens/en-historia-assinar.jpg" width="250" alt="Old registry paper signed with a finger"><br><br>Three papers, signed with your finger.</td>
<td width="33%" align="center"><b>Open the door</b><br><br><img src="imagens/en-historia-porta.jpg" width="250" alt="Green door half open in a stone wall, with a globe inside"><br><br>Each side of the door opens with a tap. The globe can be lifted, the book pulled out.</td>
<td width="33%" align="center"><b>Read the notebook</b><br><br><img src="imagens/pt-historia-caderno.jpg" width="250" alt="Handwritten note pinned to the first page of the notebook, in Portuguese"><br><br>Every page is a delivery. Some are still waiting.</td>
</tr>
</table>

There are 16 episodes to play, in 5 campaigns, plus 8 short deliveries. In each one you read and hear the letters, find the places on the map and decide how the story ends. The characters have their own voices. The beginning is in Portuguese, English and Spanish; the campaigns are only in Portuguese for now.

## A hunt

<table>
<tr>
<td width="33%" align="center"><b>1. Use your items</b><br><br><img src="imagens/pt-caca-radar.jpg" width="250" alt="Map of Brazil with two blue lines around a flag and the radar showing 934 km"><br><br>The Radar measures distance: the treasure is between the two lines.</td>
<td width="33%" align="center"><b>2. Dig</b><br><br><img src="imagens/pt-caca-quente.jpg" width="250" alt="Hills of Rio de Janeiro in 3D relief, with a red X where the player dug"><br><br>Missed by 457 meters. The screen warms up when you are close.</td>
<td width="33%" align="center"><b>3. Open the chest</b><br><br><img src="imagens/pt-caca-bau.jpg" width="250" alt="Open chest full of gold coins and gems"><br><br>It was Christ the Redeemer. Screens from the practice hunt, in Portuguese.</td>
</tr>
</table>

## The village

The villagers have routines: they shop, chat, walk their dogs and go back home.

<table>
<tr>
<td width="33%" align="center"><b>The hunter's desk</b><br><br><img src="imagens/en-mesa.jpg" width="250" alt="Desk with a globe, a backpack, a passport and a black cat on a cushion"><br><br>Spin the globe to start a hunt. The cat lives here, when he feels like it.</td>
<td width="33%" align="center"><b>The guild</b><br><br><img src="imagens/en-guilda.jpg" width="250" alt="Guild hall with a lit fireplace, a safe and an expedition table"><br><br>Chat, a shared vault and group expeditions.</td>
<td width="33%" align="center"><b>The Arena</b><br><br><img src="imagens/en-arena.jpg" width="250" alt="Arena at night, with full stands and a golden gong"><br><br>10 hunters, 3 rounds, 1 champion.</td>
</tr>
</table>

<table>
<tr>
<td width="33%" align="center"><b>The shop</b><br><br><img src="imagens/en-loja.jpg" width="250" alt="Shop shelf with shovel, radar, compass, key and chests"><br><br>Radar, compass and other items, paid for with Golds, the in-game currency.</td>
<td width="33%" align="center"><b>The Bank</b><br><br><img src="imagens/en-banco.jpg" width="250" alt="Bank with a round vault door open and three counters"><br><br>Savings that earn interest, and a counter to sell spare relics.</td>
<td width="33%" align="center"><b>The street in the rain</b><br><br><img src="imagens/en-rua-chuva.jpg" width="250" alt="The same street at night, with rain and wet stone"><br><br>The street follows the time and weather where the player is.</td>
</tr>
</table>

There is also a daily challenge with 5 places in 2 minutes, 45 relics to collect, games with friends and 7 languages: Portuguese, English, Spanish, French, German, Japanese and Chinese.

### The map

The map covers the whole world, with streets, buildings and terrain in 3D. This is where you dig.

![Downtown São Paulo in 3D on the game's map, with the day's three shovels at the top](imagens/mapa-3d.jpg)

## The road here

The idea is more than a year old. The logo and the screen below are from the beginning, between September and October 2025. I started on my own, building the game in Base44, and then kept going with help from Gemini. It took several versions before I knew how a hunt should work, what deserved a prize and what the game should look like.

<table>
<tr>
<td width="36%" align="center"><img src="imagens/antes-logo.jpg" width="260" alt="Old logo: a golden X inside a blue and pink compass"><br><br>The logo back then</td>
<td width="64%" align="center"><img src="imagens/antes-primeira-tela.jpg" width="500" alt="One of the first screens of the game, with level and points cards and two hunts"><br><br>One of the first screens, October 1, 2025</td>
</tr>
</table>

In December 2026 I started working with Claude and the project sped up. With the rules already thought through, the current version was built from scratch in one week and went live.

<table>
<tr>
<td width="25%" align="center"><b>Shop, before</b><br><br><img src="imagens/antes-loja.jpg" width="190" alt="Old shop, a list of cards with photos"></td>
<td width="25%" align="center"><b>Shop, today</b><br><br><img src="imagens/en-loja.jpg" width="190" alt="Current shop, a wooden shelf with the items"></td>
<td width="25%" align="center"><b>Guild, before</b><br><br><img src="imagens/antes-guilda.jpg" width="190" alt="Old guild, a screen with buttons"></td>
<td width="25%" align="center"><b>Guild, today</b><br><br><img src="imagens/en-guilda.jpg" width="190" alt="Current guild, a hall with a fireplace and a safe"></td>
</tr>
</table>

The earlier screens are from the version made in Base44.

## How it was made

I am not a programmer. I created the game, wrote the rules, chose the look, tested every screen on my phone and sent back whatever didn't convince me. The programming and the 3D art of the current version were done by artificial intelligence (Claude, by Anthropic), which I directed in conversation.

| Part | Technology |
|---|---|
| Screens | React and Vite |
| Map | MapLibre, with OpenStreetMap data served by OpenFreeMap |
| Server and database | Supabase (PostgreSQL) |
| 3D scenes and objects | Blender, modelled with Python code |
| Light, rain and fire | WebGL |
| Voices | Kokoro, ElevenLabs and Muse |
| Music | Composed with code, using recordings of real instruments (VSCO 2 CE) |
| Hosting | Cloudflare Pages |

Three design decisions:

- **The treasure stays on the server.** The app never receives the answer, and the database checks each guess. The same goes for Golds.
- **No server cost.** The game, the database and the site run on free plans. Only some of the voices came from a paid plan, for one dollar.
- **Basic phones can play too.** The game notices when a device is struggling and swaps the effects for light versions.

## The code

The code is in a private repository, because it holds the anti-cheat rules. This page shows the result.

## Credits

Textures, objects and skies: [Poly Haven](https://polyhaven.com) (CC0). Instruments: VSCO 2 Community Edition (CC0). Voices: Kokoro, ElevenLabs and Muse, computer-generated. Map: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, [OpenMapTiles](https://openmaptiles.org) and [OpenFreeMap](https://openfreemap.org). Terrain: [Mapterhorn](https://mapterhorn.com).

Creation and direction: [Flávio Chacon](https://github.com/fjschacon)
