<p align="center">
  <img src=".github/assets/banner.svg" width="100%" alt="O título QUANTUM CORE em duas linhas, em letras de pixel creme com sombra preta, sobre fundo escuro com um brilho laranja e um chão quadriculado em perspectiva. Embaixo, por dentro do átomo, em caixa alta espaçada, e a frase: acorde o Max, uma partícula fundamental por vez. À esquerda, o núcleo laranja de anéis concêntricos do ícone do app; à direita, a tela do dispositivo com o rosto do Max.">
</p>

<p align="center">
  <b>Uma experiência 3D para explorar o átomo por dentro e trazer uma inteligência artificial de volta à vida.</b><br>
  <sub>App iOS e iPadOS · SwiftUI · RealityKit · Reality Composer Pro · Swift Student Challenge 2026</sub>
</p>

<p align="center">
  <a href="https://apps.apple.com/br/app/quantum-core-inside-the-atom/id6792081823?l=en-GB"><img src=".github/assets/badge-app-store-ptbr.svg" height="54" alt="Baixar na App Store"></a>
</p>

<p align="center">
  <a href="#sobre">o app</a> ·
  <a href="#telas">as telas</a> ·
  <a href="#particulas">as partículas</a> ·
  <a href="#o-que-eu-fiz">o que eu fiz</a> ·
  <a href="#arquitetura">a arquitetura</a> ·
  <a href="#contato">contato</a> ·
  <a href="https://marlonribasoficial.github.io/quantum-core-landingpage/">site</a>
</p>

<a id="sobre"></a>
<img src=".github/assets/div-01.svg" width="100%" alt="Divisor da seção 01">

## Sobre

O **Max** é a inteligência artificial de um dispositivo quântico, e ele está offline. Para trazê-lo de volta, você entra num átomo e procura as partículas que formam a matéria.

Cada partícula encontrada abre uma explicação curta, com nome, carga e o sistema do Max que ela restaura. O caminho passa pela eletrosfera, desce até o núcleo, entra no próton e volta. Quando tudo está no lugar, o Quantum Core fica online.

O Quantum Core está disponível em inglês na **App Store**, para iPhone e iPad. Funciona sem internet e não coleta nenhum dado.

<a id="telas"></a>
<img src=".github/assets/div-02.svg" width="100%" alt="Divisor da seção 02">

## As telas

<p align="center">
  <img src=".github/assets/tela-offline.svg" width="49%" alt="Tela do dispositivo com o texto QUANTUM CORE OFFLINE em cinza, em letras de pixel">
  <img src=".github/assets/tela-max.svg" width="49%" alt="O rosto do Max na tela do dispositivo, de olhos e boca laranja, dizendo: Oh... hello">
</p>
<p align="center">
  <img src=".github/assets/tela-eletron.svg" width="49%" alt="Painel do elétron: um bloco verde ao lado do nome Electron, carga -1 e sistema System Flow">
  <img src=".github/assets/tela-quarks.svg" width="49%" alt="Dentro do próton: três quarks roxos ligados por glúons trançados, sobre fundo claro">
</p>
<p align="center">
  <img src=".github/assets/tela-gluon.svg" width="49%" alt="Painel do glúon: nome Gluon, carga 0 e sistema Core Stability, com a fala: pull the quarks apart, and it only holds tighter">
  <img src=".github/assets/tela-online.svg" width="49%" alt="Tela do dispositivo com o texto QUANTUM CORE ONLINE em verde, em letras de pixel">
</p>

**Offline.** A experiência começa com o dispositivo apagado. O Max acorda, mas já não lembra de todas as partículas.

**O átomo.** Você gira e aproxima o átomo com gestos. Cada partícula aparece com o painel dela, e o Max comenta o que ela faz por ele.

**O próton.** Lá dentro, os quarks ficam presos pelos glúons. Um bóson W transforma um quark down em up.

**Online.** Com as seis partículas encontradas, o núcleo volta a funcionar e o Max também.

<a id="particulas"></a>
<img src=".github/assets/div-03.svg" width="100%" alt="Divisor da seção 03">

## As partículas

Cada partícula tem um modelo 3D e uma cor, sempre juntos, para ser reconhecida de longe:

<p align="center">
  <img src=".github/assets/particulas.svg" width="100%" alt="Seis cartões no estilo do painel do app, com nome, carga e sistema. Elétron: carga -1, System Flow. Fóton: sem carga, Visual Systems. Quarks: up +2/3 e down -1/3, Structural Core. Glúon: sem carga, Core Stability. Bóson W: +1 ou -1, Transformation Systems. Bóson Z: sem carga, System Balance.">
</p>

<a id="o-que-eu-fiz"></a>
<img src=".github/assets/div-04.svg" width="100%" alt="Divisor da seção 04">

## O que eu fiz

Fiz o Quantum Core sozinho, da ideia à publicação na App Store.

<p align="center">
  <img src=".github/assets/papel.svg" width="100%" alt="Quatro cartões. Roteiro: a história do Max e os diálogos de cada partícula. Modelos 3D: as partículas em low-poly, animadas no Reality Composer Pro. Código: SwiftUI e RealityKit, com a lógica num pacote Swift à parte. Interface: a tela do dispositivo, os painéis e o visual de terminal. Embaixo, uma faixa: e também a landing page e a publicação na App Store.">
</p>

<a id="arquitetura"></a>
<img src=".github/assets/div-05.svg" width="100%" alt="Divisor da seção 05">

## Arquitetura

As camadas do código e o caminho da experiência:

<p align="center">
  <img src=".github/assets/arquitetura.svg" width="100%" alt="Arquitetura do Quantum Core. Camadas: Core, um pacote Swift só com Foundation, com estados, diálogos e energia; ViewModels observáveis, com regras, diálogos e trocas de estado; e Views em SwiftUI e RealityKit, que desenham e repassam os gestos. A experiência: intro, com o Max offline; átomo, com eletrosfera, elétron e fóton; núcleo, com quarks, glúon e bóson W; de volta à eletrosfera, para o bóson Z; e fim, com o Quantum Core online. Cada partícula encontrada dá 17 de energia ao núcleo, até o limite de 100.">
</p>

Quatro decisões técnicas:

1. **Lógica fora da interface:** estados, diálogos e energia ficam no pacote `Core`, que não importa SwiftUI nem RealityKit.
2. **Entidades só nas Views:** as entidades do RealityKit ficam na View. Os ViewModels decidem o que acontece, mas nunca tocam numa `Entity`.
3. **Loop por código:** as animações são montadas em timelines no Reality Composer Pro e repetidas pelo app com `.repeat()`.
4. **Modelos leves:** as partículas são low-poly e brilham só pelo material emissivo, sem bloom nem shaders próprios.

A primeira versão foi um app playground feito para o Swift Student Challenge. Depois, reescrevi o projeto como app completo para publicar na App Store.

<img src=".github/assets/div-06.svg" width="100%" alt="Divisor da seção 06">

## Em números

| 6 partículas | 25 estados | 0 dados coletados |
|:---:|:---:|:---:|
| <sub>do elétron ao bóson Z</sub> | <sub>na máquina de estados da experiência</sub> | <sub>funciona sem internet</sub> |

<!-- TODO: se quiser, mencionar aqui o resultado do Swift Student Challenge 2026. -->

Criado para o **Swift Student Challenge 2026** e disponível na App Store desde agosto de 2026.

<details>
<summary><b>Stack completa</b></summary>
<br>

| Camada | Tecnologia |
|---|---|
| Interface | Swift · SwiftUI |
| 3D | RealityKit · Reality Composer Pro |
| Modelos | Low-poly, exportados em GLB e convertidos para USDZ |
| Lógica | Pacote Swift `Core`, só com Foundation |
| Estado | Observation (`@Observable`) |
| Fontes | Pixelify Sans · Press Start 2P · VT323 |
| Plataforma | iOS 18 · iPadOS 18 |

</details>

<a id="contato"></a>
<img src=".github/assets/div-07.svg" width="100%" alt="Divisor da seção 07">

## Contato

Quer conversar sobre o Quantum Core, sobre RealityKit ou sobre um projeto seu? Me encontre aqui:

<p>
  <a href="https://github.com/marlonribasoficial"><b>GitHub</b></a> ·
  <a href="https://www.linkedin.com/in/marlon-ribas/"><b>LinkedIn</b></a>
</p>

<sub>Apple e o logo da Apple são marcas comerciais da Apple Inc., registradas nos EUA e em outros países. App Store é uma marca de serviço da Apple Inc.</sub>
