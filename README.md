<div align="center">
  <img src="assets/bleach_banner.png" alt="Main2Packet — banner" width="100%" />
</div>

<div align="center">

**Dev por trás do SANCTUM.** Game dev, low-level e reverse engineering — coisa que abre, desmonta e remonta.

<img src="https://img.shields.io/badge/Godot-4.8-ff7a18?style=for-the-badge&logo=godotengine&logoColor=white&labelColor=0b0b0f" alt="Godot 4.8" />
<img src="https://img.shields.io/badge/GDScript-ff7a18?style=for-the-badge&logo=godotengine&logoColor=white&labelColor=0b0b0f" alt="GDScript" />
<img src="https://img.shields.io/badge/C%2B%2B-ff7a18?style=for-the-badge&logo=cplusplus&logoColor=white&labelColor=0b0b0f" alt="C++" />
<img src="https://img.shields.io/badge/Python-ff7a18?style=for-the-badge&logo=python&logoColor=white&labelColor=0b0b0f" alt="Python" />
<img src="https://img.shields.io/badge/Windows-ff7a18?style=for-the-badge&logo=windows11&logoColor=white&labelColor=0b0b0f" alt="Windows" />
<img src="https://img.shields.io/badge/Git-ff7a18?style=for-the-badge&logo=git&logoColor=white&labelColor=0b0b0f" alt="Git" />

</div>

---

## Sobre

Desenvolvedor. Gosto de entender como as coisas funcionam por baixo — engines, binários, memória, rede — e usar isso pra construir coisas que dão medo (no bom sentido).

Hoje quase toda a energia vai pra **[SANCTUM](https://github.com/Main2PacketORG/SANCTUM)**, um jogo de terror co-op em primeira pessoa feito em **Godot 4.8** com **GDScript** — criado em 1 dia, sem dependência externa além do próprio engine. Fora do editor: anime, Bleach e madrugadas de debug.

---

## Projetos

### [SANCTUM](https://github.com/Main2PacketORG/SANCTUM) — Backrooms co-op horror

<div align="center">
  <img src="assets/sanctum_menu.png" alt="SANCTUM — menu principal" width="100%" />
</div>

<div align="center">
  <img src="assets/sanctum_screenshot.png" alt="SANCTUM — gerador no Galpão Oeste iluminado pela lanterna" width="49%" />
  <img src="assets/sanctum_corredor.png" alt="SANCTUM — corredor leste" width="49%" />
</div>

> Um jogo de terror em primeira pessoa ambientado no Nível 0 das Backrooms. Você acorda no corredor leste com uma lanterna na mão e uma única missão: **restaurar a energia, abrir o portão e sair do Nível 0** — antes que o que anda pelos corredores encontre você.

**Godot 4.8 (Forward+) · GDScript tipado · Windows** — código e build jogável em **[Main2PacketORG/SANCTUM](https://github.com/Main2PacketORG/SANCTUM/releases/latest)**.

**Destaques**

- **Co-op online** — solo ou até 4 jogadores via ENet, host autoritativo com snapshots e ações sincronizadas.
- **Inimigo com IA própria** — a *Creeping Shadow* usa FSM (`Patrol → Investigate → Chase → Search → Attack`), A* sobre um grafo de navegação do mapa, visão por cone + raycast e audição de passos e ataques.
- **Missão em cadeia** — Chave do Cadeado → cadeado do armário → painel de energia → Fusível → gerador → Chave do Portão → portão leste → fuga.
- **Terror em primeira pessoa** — lanterna com bateria, sombra dinâmica e viewmodel GLB; HUD de objetivo, bateria e stamina; batimento cardíaco por proximidade; armários pra se esconder; jumpscare em tela cheia.
- **Mapa com editor de layout** — `map_editor.tscn` guarda o mapa, 66 props e os marcadores de itens e gameplay; o runtime lê a posição real dos objetos direto do editor.
- **Iluminação e pós-processo** — 31 lâmpadas de emergência vermelhas piscando, luzes principais que só ligam com a energia restaurada, vinheta, grão de filme, aberração cromática e pulso de perigo.
- **Performance** — presets de qualidade baixa / média / alta aplicados ao vivo (render scale, MSAA/FXAA, SSAO, glow, atlas de sombras, distância e sombra da lanterna), LODs e culling por distância, orçamento de luzes e sombras, static mesh merger (617 → 125 meshes), MultiMesh pros decalques de sangue e benchmark reproduzível (`perf_bench`).
- **Testes** — suíte headless em Godot com 6 casos: layout, missão completa até a vitória, captura, armários, navegação e stamina.

---

## Stack

- **Game dev** — Godot 4.8 (Forward+), GDScript tipado, GDShader, pipeline de assets 3D
- **Low-level / RE** — C++, análise de binários, debugging, automação
- **Scripts** — Python, PowerShell
- **Ambiente** — Windows, Git

---

## Agora

- Construindo e polindo **SANCTUM**: mapa, IA, co-op, otimização e apresentação.
- Afinando o gerador, a iluminação e o medo de andar pelos corredores.

Fora do código: **Bleach**, trilhas sonoras de terror e qualquer coisa que dê pra desmontar pra ver o que tem dentro.

<div align="center">
  <sub><code>dark night, bright lite.</code></sub>
</div>
