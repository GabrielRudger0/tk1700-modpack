# ⚔️ Totalen Krieg 1700 — Modpack

> Sobrevivência, comércio, exploração e guerra entre facções no **século XVIII**: mosquetes, canhões, navios, carroças, estações do ano, fome, sede, temperatura e um mundo de continentes separados por oceanos.

![Minecraft](https://img.shields.io/badge/Minecraft-1.20.1-62b47a?style=for-the-badge)
![Forge](https://img.shields.io/badge/Forge-47.4.29-e04e2b?style=for-the-badge)
![Java](https://img.shields.io/badge/Java-17-f89820?style=for-the-badge)
![Mods](https://img.shields.io/badge/Mods-56-blue?style=for-the-badge)
![RAM](https://img.shields.io/badge/RAM-4_GB-8a2be2?style=for-the-badge)

---

## 🚀 Como entrar

1. No launcher oficial, abra o **Minecraft 1.20.1** uma vez e feche.
2. Instale o **Forge**: abra `Auxiliares\forge-1.20.1-47.4.29-installer.jar`, marque **Install client** e confirme.
   Se o arquivo não abrir, instale antes o **Java 17** (no zip ele vem em `Auxiliares`; pelo GitHub, baixe o [Temurin 17](https://adoptium.net)).
3. Aperte `Windows + R`, digite `%appdata%\.minecraft` e abra.
4. Copie para dentro da `.minecraft` as pastas **`mods`**, **`config`** e **`resourcepacks`** deste pacote.
5. No launcher: *Instalações → perfil do Forge → Mais opções*. Em **Argumentos da JVM**, use `-Xmx4G` (`-Xmx3G` se o PC tiver 8 GB).
6. Envie seu **nick** para entrar na lista de acesso e peça o **endereço do servidor**.
7. Para ver os mods em português: no jogo, vá em *Opções → Idioma → Português (Brasil)* e em *Opções → Pacotes de recursos* ative o **TK1700 - Traducao pt-BR dos mods** (ele deve ficar acima dos outros).
8. Na primeira entrada, esteja com a **mão vazia**. 🖐️

> 🎨 Quer mais beleza visual (shaders, água, clima, sons)? Veja o pacote opcional
> [tk1700-modpack-complementares](https://github.com/GabrielRudger0/tk1700-modpack-complementares).

---

## 🔄 Atualizar o modpack

Não precisa copiar nada à mão nas próximas versões: use o **`AtualizadorModpack.exe`** (está aqui no repositório).

1. Feche o Minecraft.
2. Copie `AtualizadorModpack.exe` e `DESFAZER_ULTIMA_ATUALIZACAO.bat` para dentro da `.minecraft` (a pasta que tem `mods`).
3. Dê **dois cliques** no `AtualizadorModpack.exe` e responda **S** quando ele perguntar. Ele baixa só o que mudou e não mexe nos seus mundos.
4. Se algo der errado, dois cliques em `DESFAZER_ULTIMA_ATUALIZACAO.bat` volta tudo ao que era antes.

Mais detalhes em [`LEIA-ME_ATUALIZADOR.txt`](LEIA-ME_ATUALIZADOR.txt). O Windows pode avisar "protegeu o seu PC" (o programa não tem assinatura paga): *Mais informações → Executar assim mesmo*.

---

## 📦 O que tem no repositório

| Pasta / arquivo | Conteúdo |
|---|---|
| `mods/` | 56 mods (`.jar`) para Forge 1.20.1 |
| `resourcepacks/tk1700-ptbr.zip` | Tradução **pt-BR** de ~7 mil textos dos mods que não tinham (Recruits, Workers, Tough as Nails, Smallships, KG Weight, JEI, Xaero, etc.) e o livro de guia do DragN's. Só preenche o que falta; o que já era traduzido não muda |
| `config/inventory_lock-common.toml` | Configuração do **Inventory Lock** (começa com 18 slots liberados) |
| `config/supplementaries-client.toml` | Configuração do **Supplementaries** (esconde o aviso do Amendments ao abrir o jogo) |
| `Auxiliares/` | Instalador do **Forge 1.20.1-47.4.29** (e, no zip, o Java 17) |
| `AtualizadorModpack.exe` | Atualizador do modpack (dois cliques; baixa só o que mudou). Vem com `DESFAZER_ULTIMA_ATUALIZACAO.bat` e `LEIA-ME_ATUALIZADOR.txt` |
| `.gitattributes` / `.gitignore` | Tratam os `.jar` como binários e ignoram os `.msi` do Java |

---

## 🎮 Como é a experiência

- 🌍 **Mundo realista**: 3 continentes e várias ilhas separados por oceanos, com cordilheiras e picos nevados raros. Equador quente no centro do mapa e frio nos dois polos: selva, savana, deserto, florestas temperadas, taiga, tundra e neve, além de pântanos, mangues e praias com coqueiros. Cerca de 100 biomas por mundo, sem os biomas de fantasia.
- ❄️ **Sobrevivência de verdade**: estações do ano, temperatura corporal, sede, comida que estraga, peso do inventário e doenças.
- 🏴‍☠️ **Era das armas de pólvora**: mosquetes, pistolas e canhões.
- ⛵ **Mar e terra**: navios e carroças puxadas por cavalos (carroça coberta, de carga, de toras, de gado, cupê, trenó e arado).
- 🐄 **Pecuária**: animais com sexo, raças, genética e qualidade; criar rebanhos exige planejamento.
- 🏰 **Facções e guerra**: crie uma facção, compre um território protegido (claim) com esmeraldas, contrate recrutas e trabalhadores e conquiste terras inimigas em cerco (veja abaixo).
- 🍽️ **Culinária**: o ecossistema *Farmer's Delight* com milho, frutas e muito mais.

---

## 🏰 Facções, claims e guerra

Tudo é feito pelas telas dos mods **Villager Recruits** e **Villager Workers** e pago em **esmeraldas**.

| O quê | Como |
|---|---|
| **Facção** | Criar custa 10 esmeraldas; até 10 jogadores |
| **Território (claim)** | Área de 5x5 chunks por 64 esmeraldas, com 15 por chunk extra (até 50). Protegido contra quem não é da facção. Aparece no mapa próprio do Recruits |
| **Cerco** | 10 recrutas e 10 minutos para conquistar. Só começa com o dono do claim online |
| **Diplomacia** | Aliado, neutro, inimigo e embargo, pela tela da facção |
| **Recrutas** | Até 25 por jogador |
| **Workers** | Trabalhadores contratáveis, com área de trabalho só dentro de claim da própria facção |

---

## 🧩 Lista completa de mods

### 🌍 Geração de mundo

| Mod | Versão | Autor(es) | O que faz |
|---|---|---|---|
| **Continents** | 26.2 (v1.1.14) | Stardust Labs | Remodela o mundo em continentes separados por grandes oceanos e pequenas ilhas |
| **Terralith** | 2.5.4 | Stardust Labs | Quase 100 biomas novos, entre realistas e de fantasia leve, só com blocos vanilla e estruturas imersivas |
| **Temperature Bands** | 3.0.2 | CosmicDan | Distribui os biomas em faixas repetidas de temperatura; compatível com a maioria dos mods de geração |
| **Chunky** | 1.3.146 | pop4959 | Pré-gera chunks de forma rápida e segura (ótimo para o servidor) |
| **Ecologics** | 2.2.7 | SameButDifferent | Coqueiros (com cocos que caem e caranguejos) e conchas na praia, nogueiras e esquilos na planície, cacto de figo no deserto e pinguins na neve |

### 🏴‍☠️ Guerra, armas e época colonial

| Mod | Versão | Autor(es) | O que faz |
|---|---|---|---|
| **Musket Mod** | 1.5.4 | ewewukek | Mosquetes e pistolas craftáveis |
| **Colonial Cannons** | 1.0.2 | camdenscottc | Canhões coloniais |
| **Colonial Clothing** | 1.20.1 | camde, MCreator | Roupas de estilo colonial |
| **Banners** | 1.0.1 | talhanation | Estandartes com símbolos históricos, religiosos e culturais |
| **Immersive Paintings** | 0.6.13 | Luke100000 | Use suas próprias imagens como pinturas |

### 🏰 Facções, claims e servidor

| Mod | Versão | Autor(es) | O que faz |
|---|---|---|---|
| **Villager Recruits** | 1.15.2 | talhanation, messire, kaiserroman | Facções, diplomacia, claim de território com proteção, cerco, recrutas e mapa próprio |
| **Villager Workers** | 2.1.0 | talhanation | Trabalhadores contratáveis (fazenda, madeira, mineração, cozinha, mercado e mais), sobre o Recruits |
| **Simple Voice Chat** | 2.6.27 | Max Henkel | Chat de voz por proximidade |
| **InControl** | 9.5.1 | McJty | Controle total sobre os spawns de criaturas |

### ⛵ Transporte e carga

| Mod | Versão | Autor(es) | O que faz |
|---|---|---|---|
| **Small Ships** | 2.0.2 | talhanation, metroite | Navios amigáveis ao estilo vanilla |
| **Craftable Horse Armors** | 1.20.1 | J0T0S0 | Armaduras de cavalo craftáveis |
| **Craftable Saddles** | 1.0.0 | Cobra | Traz de volta a receita de sela |

### ❄️ Sobrevivência

| Mod | Versão | Autor(es) | O que faz |
|---|---|---|---|
| **Serene Seasons** | 9.1.0.3 | Adubbz, Forstride | Estações do ano com cores, temperatura e clima mudando |
| **Tough As Nails** | 9.2.0.171 | Adubbz, Forstride | Temperatura e sede: mais dificuldade e realismo na sobrevivência |
| **Spoiled** | 2.2.2 | Mrbysco, ShyNieke | A comida estraga com o tempo: fique de olho |
| **Salt** | 1.2.6 | mortuusars | Adiciona o sal ao jogo |
| **Spice of Life: Carrot Edition** | 1.15.1 | — | Recompensa quem come alimentos variados |
| **KG Weight** (KG重量) | 3.1.0 | Codex | Itens têm peso em kg e o total do inventário e da armadura reduz a velocidade de movimento |
| **Inventory Lock** | 1.0.2 | — | Limita os slots de inventário no início (configurado para 18) e permite expandi-los por atributo |
| **Naturalist** | 4.0.3 | Starfish Studios | Nova fauna com comportamentos únicos |
| **DragN's Livestock Overhaul** | 3.9.4 | DragN0007 | Substitui os animais de fazenda e cavalos por versões com sexo, raças, genética, qualidade e rebanhos. Traz também as carroças, o arado e a roçadeira do pack |
| **Illness, Medicine & Disease** | 11 | Minecraft65798 | Doenças geradas aleatoriamente em cada mundo, com contágio, pesquisa e curas com ervas medicinais |

### 🍽️ Culinária (família Farmer's Delight)

| Mod | Versão | Autor(es) | O que faz |
|---|---|---|---|
| **Farmer's Delight** | 1.3.4 | vectorwing | Expansão aconchegante de agricultura e culinária |
| **Delightful** | 3.8.1 | brnbrd | Addon com compatibilidades e comidas novas |
| **Expanded Delight** | 0.3.2 | ianm1647 (port Forge: Dheightsan) | Muitas plantações e funcionalidades extras |
| **Fruits Delight** | 1.1.4 | lcy0x1 | Árvores e arbustos frutíferos |
| **Corn Delight** | 1.2.11 | MCMOD Modding Group | Milho no Farmer's Delight |
| **Craftable Slime Balls** | 1.0.0 | Itamio | Bolas de slime craftáveis |

### 🧰 Utilidades e interface

| Mod | Versão | Autor(es) | O que faz |
|---|---|---|---|
| **Just Enough Items (JEI)** | 15.75.0.244 | mezz | Visualização de itens e receitas |
| **Xaero's Minimap** | 26.6.0 | xaero96 | Minimapa com visual vanilla |
| **Xaero's World Map** | 1.47.0 | xaero96 | Mapa em tela cheia que se desenha sozinho; complementa o minimapa |
| **Supplementaries** | 3.1.45 | MehVahdJukaar, Plantkillable | Muitos blocos funcionais e úteis no estilo vanilla+ |
| **Emotecraft** | 2.2.7 | KosmX | Emotes com roda de escolha rápida e emotes personalizados |
| **Wakes** | 1.4.1 | Leclowndu93150 | Ondulações e rastros na água quando barcos, jogadores e entidades passam. MIT |

### ⚡ Desempenho

| Mod | Versão | Autor(es) | O que faz |
|---|---|---|---|
| **Embeddium** | 0.3.31 | embeddedt | Fork do Rubidium/Sodium para Forge: mais FPS e menos travadas |
| **ModernFix** | 5.28.9 | embeddedt | Melhorias de desempenho e de tempo de carregamento |
| **Ferrite Core** | 6.0.1 | malte0811 | Reduz o uso de memória |

### 📚 Bibliotecas (dependências)

| Mod | Versão | Para quê |
|---|---|---|
| **Architectury** | 9.2.14 | API intermediária para mods multiplataforma |
| **GeckoLib 4** | 4.8.6 | Motor de animações 3D |
| **Kotlin for Forge** | 4.13.0 | Suporte a mods escritos em Kotlin |
| **KubeJS** | 2001.6.5 | Personalização do pacote com JavaScript |
| **Rhino** | 2001.2.3 | Motor JavaScript usado pelo KubeJS |
| **Moonlight Library** | 2.16.39 | Biblioteca do autor do Supplementaries |
| **Player Animator** | 1.0.2 | Animações de jogador (usada pelo Emotecraft) |
| **GlitchCore** | 0.0.1.1 | Biblioteca dos mods de Adubbz (Serene Seasons, Tough As Nails) |
| **Lithostitched** | 1.4.12 | Compatibilidade e configuração de worldgen |
| **MoreDensityFunctions** | 2.2.1 | Funções de densidade extras para datapacks de worldgen |
| **Fzzy Config** | 0.7.7 | Motor de configuração com GUI automática |
| **MezzConfig** | 0.7.1 | Suporte leve a configuração cliente/servidor |
| **Mysterious Mountain Lib** | 1.7.0 | Biblioteca dos mods de Syameimaru Zheng |
| **Patchouli** | 1.20.1-85 | Livros-guia dentro do jogo (usado pelo DragN's Livestock Overhaul) |

---

## ⚙️ Configuração incluída

### `inventory_lock-common.toml`
```toml
[general]
	# Slots liberados no início (0 a 36). Padrão do mod: 9 (só a hotbar).
	initial_unlocked_slots = 18
```
Os jogadores começam com **18 slots** (hotbar + uma fileira) e os demais ficam bloqueados até serem liberados.

---

## ❓ Problemas comuns

- **O instalador do Forge não abre** → instale o Java 17.
- **O jogo fecha ao abrir** → confira se está usando o **perfil do Forge 47.4.29** e se a pasta `mods` não tem `.jar` duplicado.
- **Travando / pouca memória** → ajuste `-Xmx4G` (ou `-Xmx3G` em PC de 8 GB) nos argumentos da JVM.
- **Os mods continuam em inglês** → confira se o idioma é *Português (Brasil)* e se o pacote de recursos *TK1700 - Traducao pt-BR dos mods* está ativo. Textos escritos direto no código de alguns mods não dá para traduzir assim.
- **Não consigo entrar no servidor** → seu nick precisa estar na lista de acesso.

---

## 📜 Créditos e licenças

Cada mod pertence aos seus autores e segue a própria licença (a maioria MIT/LGPL; vários são *All Rights Reserved* e só devem ser distribuídos conforme permitido). Este repositório apenas reúne os arquivos para uso no servidor **Totalen Krieg 1700**.

---

<p align="center">⚔️ <b>Totalen Krieg 1700</b> — que comecem as campanhas! 🏴‍☠️</p>
