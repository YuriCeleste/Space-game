# 🌌 Space Game — Simulação de Viagens Espaciais com Grafos

Jogo de navegação espacial em que **o universo é um grafo**: corpos celestes são vértices, rotas são arestas ponderadas (combustível e risco) e cada missão só se resolve aplicando um algoritmo de grafos. O foco do projeto é a **estrutura de grafos e os algoritmos implementados à mão**, sem nenhuma biblioteca de grafos.

> Projeto acadêmico · JavaScript, HTML e CSS puros · sem dependências

---

## Sumário

1. [Como executar](#-como-executar)
2. [Como jogar](#-como-jogar)
3. [Interface e áudio](#-interface-e-áudio)
4. [Estrutura do projeto](#-estrutura-do-projeto)
5. [O grafo do universo](#-o-grafo-do-universo)
6. [Algoritmos: o que são e onde foram usados](#-algoritmos-o-que-são-e-onde-foram-usados)
7. [Missões](#-missões)
8. [Naves, combustível e perigos](#-naves-combustível-e-perigos)
9. [Status dos requisitos](#-status-dos-requisitos)
10. [Decisões de projeto](#-decisões-de-projeto)
11. [Limitações e próximos passos](#-limitações-e-próximos-passos)
12. [Equipe](#-equipe)

---

## 🚀 Como executar

Não há instalação nem build. Os scripts são comuns (sem módulos ES6), então funciona abrindo o arquivo direto no navegador:

```text
Space-game/index.html   ← dê dois cliques
```

Se preferir um servidor local:

```bash
cd Space-game
python3 -m http.server 8000   # abra http://localhost:8000
```

**Imagens e sons** ficam em `assets/imagens` e `assets/sons`, e os caminhos são usados em `css/estilo.css` e `js/jogo.js`. Para trocar o wallpaper, substitua o arquivo em `assets/imagens` ou ajuste o caminho no CSS.

---

## 🎮 Como jogar

1. Na tela inicial (**SPACEGAME**), clique em **iniciar**.
2. Leia a história do jogo e clique em **começar**.
3. Escolha uma **missão** e uma **nave** e clique em **seguir missão**.
4. No mapa, a nave orbita o corpo onde está. As **linhas pontilhadas claras** mostram para onde ela pode ir, com uma etiqueta vermelha com o custo em combustível de cada rota.
5. **Clique em um corpo ligado por pontilhado** para viajar até ele.
6. O painel **inferior** mostra o corpo atual: imagem, tipo, riqueza científica, gravidade, perigos, recursos e os dados científicos coletados. O painel **direito** mostra a nave (combustível, carga, velocidade e itens entregues), o objetivo, o registro de eventos e os botões de ajuda.
7. Em **estações** aparece o botão para **reabastecer tudo**, no painel do corpo.
8. Ao concluir a missão, a tela final aparece com o botão **voltar para o início**.

### Botões do painel da nave

| Botão | O que faz | Algoritmo |
|---|---|---|
| **rota mais segura / mais curta / ótima (TSP) / de fuga** | Ilumina em amarelo o caminho ideal da missão atual | Dijkstra ou TSP |
| **regiões navegáveis** | Destaca a região conectada em que a nave está e informa quantas regiões existem | Componentes conexos (BFS) |
| **ciclos / rotas** | Destaca um ciclo por clique (possíveis rotas comerciais) | DFS |

---

## 🎨 Interface e áudio

- **Fluxo de telas:** início (**SPACEGAME**) → história → escolha de missão e nave → mapa → tela final.
- **Tela inicial** com o título pixel art **SPACEGAME** sobre um wallpaper de galáxia.
- **Mapa** com as imagens dos corpos celestes, rotas possíveis em pontilhado claro e etiquetas de custo.
- **Painel do corpo** na parte inferior e **painel da nave** à direita, com registro de eventos em estilo terminal (texto verde).
- **Áudio:** trilha sonora e efeitos em `assets/sons`.
- **Imagens das naves** são carregadas por URL (propriedade `imagem` de `NAVES`), então precisam de internet para aparecer.

### Créditos de mídia

| Arquivo | Origem / autor | Licença |
|---|---|---|
| `assets/imagens/espaco.png` | _preencher_ | _preencher_ |
| `assets/imagens/ospace.jpg` | _preencher_ | _preencher_ |
| `assets/sons/Abyssal Call.mp3` | _preencher_ | _preencher_ |
| `assets/sons/sfx_conduit_overcharge...mp3` | _preencher_ | _preencher_ |
| Imagem da nave OVNI (URL) | png.pngtree.com | _preencher_ |
| Imagem da nave Foguete Lumina (URL) | png.pngtree.com | _preencher_ |
| Imagem da nave Falcão Milenar (URL) | freepngimg.com | _preencher_ |

---

## 🗂 Estrutura do projeto

```text
Space-game/
├── index.html            # telas do jogo
├── .vscode/
│   └── launch.json       # configuração de execução no VS Code
├── assets/
│   ├── imagens/          # wallpapers (espaco.png, ospace.jpg)
│   └── sons/             # trilha sonora e efeitos
├── css/
│   └── estilo.css        # visual das telas, do mapa e das animações
├── docs/                 # prints usados neste README
└── js/
    ├── grafo.js          # estrutura de dados Grafo (lista de adjacência)
    ├── algoritmos.js     # Dijkstra, BFS, componentes, ciclos, TSP, min-heap
    ├── universo.js       # corpos celestes, rotas e geração das posições
    └── jogo.js           # telas, nave, missões, eventos e desenho em SVG
```

> Arquivos `*:Zone.Identifier` são metadados que o Windows cria em downloads. Não fazem parte do projeto e podem ir para o `.gitignore`.

A separação é intencional: `grafo.js` e `algoritmos.js` **não conhecem a interface**. Dá para testá-los no console ou no Node.

### Ordem de carregamento

`grafo.js` → `algoritmos.js` → `universo.js` → `jogo.js`, nessa ordem, porque cada arquivo usa os globais do anterior.

---

## 🪐 O grafo do universo

### Estrutura de dados (`grafo.js`)

O `Grafo` usa **lista de adjacência**:

```text
vertices : Map  id  → dados do corpo celeste
adj      : Map  id  → Map(idVizinho → aresta)
arestas  : Array de todas as arestas (para desenhar e varrer)
```

| Método | Descrição |
|---|---|
| `addVertice(id, dados)` | Cria um corpo celeste |
| `addAresta(a, b, dados, dirigida)` | Cria uma rota; se `dirigida`, só vale de `a` para `b` |
| `vizinhos(v)` | Destinos possíveis **respeitando a direção** (usado para viajar e no Dijkstra) |
| `vizinhosFracos(v)` | Vizinhos **ignorando a direção** (BFS, componentes e ciclos) |
| `removerVertice(id)` | Remove o corpo e todas as rotas ligadas a ele (colapso do setor) |

### Vértices (14 corpos)

| Tipo | Corpos |
|---|---|
| Planetas | Terra, Marte, Vênus, Júpiter, Kepler-22b |
| Satélite natural | Lua |
| Estrelas | Sol, Sirius |
| Cometa | Cometa Halley |
| Estações | Órion, Vega, Exílio |
| Nebulosa | Nebulosa Esmeralda |
| Buraco negro | Buraco Negro |

Cada corpo guarda nome, tipo, riqueza científica (1 a 5 ★), gravidade, perigo ambiental, recursos e imagem. Ao chegar, a nave coleta **dados científicos**: campo magnético, atmosfera, minerais, probabilidade de vida e anomalias.

### Arestas e pesos

Cada aresta tem dois pesos:

- **`combustivel`**: calculado pela distância entre os corpos no mapa (`distância / 16`, mínimo 4).
- **`risco`**: definido manualmente em `ROTAS` (0 a 2). Na hora do cálculo, o risco do corpo de destino também entra no custo.

Há uma **rota dirigida** (túnel de salto de Vênus para Sirius) e uma **região isolada** (Kepler-22b ↔ Estação Exílio).

### Mapa lógico

```mermaid
graph LR
  terra((Terra)) --- lua((Lua))
  terra --- marte((Marte))
  terra ---|risco 1| venus((Vênus))
  terra --- orion[Estação Órion]
  lua --- orion
  marte ---|1| jupiter((Júpiter))
  marte ---|1| halley{{Cometa Halley ☠}}
  venus ---|2| sol((Sol))
  orion ---|2| esmeralda([Nebulosa Esmeralda])
  orion ---|1| sirius((Sirius))
  sirius --- esmeralda
  halley ---|1| esmeralda
  jupiter --- vega[Estação Vega]
  sirius ---|1| vega
  halley ---|1| negro((Buraco Negro))
  sol ---|1| negro
  jupiter ---|2| negro
  venus -->|túnel, risco 1| sirius
  kepler((Kepler-22b)) --- exilio[Estação Exílio]
```

> As **posições no mapa são sorteadas a cada partida** (uma célula de uma grade 5×3 por corpo, com pequeno desvio). Os corpos e as ligações são sempre os mesmos, então as missões nunca quebram.

---

## 🧠 Algoritmos: o que são e onde foram usados

Todos estão em `js/algoritmos.js`, implementados à mão.

| Algoritmo | O que faz | Requisito atendido | Onde é usado |
|---|---|---|---|
| **Fila de prioridade (min-heap)** | Devolve sempre o vértice de menor custo | Base do Dijkstra | `dijkstra()` |
| **Dijkstra** | Menor custo de um vértice para todos os outros | *Menor caminho com restrições* | Missão 1 (ida por **risco**, volta por **combustível**), Missão 3 (fuga) e dentro do TSP |
| **BFS** (`bfsDistancias`) | Distância em saltos a partir de um vértice | Ordem de destruição do setor | Missão 3 (timer do buraco negro) e componentes conexos |
| **Componentes conexos** | Repete a BFS em cada vértice não visitado | *Identificar regiões conectadas* | Botão "regiões navegáveis" |
| **DFS para ciclos** | Aresta que volta a um vértice ainda na pilha indica ciclo | *Ciclos e rotas comerciais* | Botão "ciclos / rotas" |
| **TSP (força bruta com poda)** | Testa as ordens de visita e escolhe a de menor custo | *Caixeiro viajante simplificado* | Missão 2 |

### Detalhes que valem na apresentação

- **Um Dijkstra, vários critérios.** O algoritmo recebe a função de peso como parâmetro (`PESOS.combustivel` ou `PESOS.risco`). Trocar o critério não exige alterar o algoritmo.
- **O buraco negro nunca entra em rota.** As duas funções de peso devolvem `Infinity` para arestas que levam a ele, então as rotas ideais o evitam.
- **TSP sobre caminhos mínimos.** Nem todo par de planetas é vizinho, então o custo entre duas entregas é o resultado do Dijkstra entre elas. A rota final é remontada concatenando esses caminhos. A **poda** abandona uma ordem assim que seu custo parcial já supera o da melhor encontrada.
- **Direção das arestas.** O Dijkstra respeita a direção (o túnel só vale em um sentido). BFS, componentes e ciclos tratam o grafo como não dirigido, que é a definição usual de conectividade.

### Complexidade

| Algoritmo | Complexidade | Observação |
|---|---|---|
| Dijkstra | `O((V + E) log V)` | graças ao min-heap |
| BFS / componentes | `O(V · E)` nesta implementação | `vizinhosFracos` varre a lista de arestas; com 14 vértices é irrelevante |
| DFS de ciclos | `O(V · (V + E))` | a checagem `pilha.includes` custa `O(V)` |
| TSP | `O(k! · k)` + `k+1` Dijkstras | `k` = entregas restantes (no máximo 4 aqui) |

---

## 🧭 Missões

### Missão 1 — Viagem à Nebulosa Esmeralda
Ir à nebulosa pela **rota mais segura**, coletar os dados e **voltar à Terra pela rota mais curta**.
- Botão da ida: Dijkstra com peso de **risco**.
- Botão da volta: Dijkstra com peso de **combustível**.
- Conclui ao chegar à Terra com os dados da nebulosa.

### Missão 2 — Correio Intergaláctico
Entregar cargas na **Lua, Marte, Vênus e Júpiter** e voltar à Terra.
- Botão **rota ótima (TSP)**: calcula a melhor ordem a partir da posição atual, só com as entregas que faltam, terminando na Terra.
- Cada entrega gasta **1 de carga**. Reabasteça numa estação se acabar.

### Missão 3 — Setor Colapsando
O buraco negro devora o setor. A nave começa na Lua com **60% do combustível** e precisa chegar à **Estação Vega**.
- A cada **4 segundos** um corpo é removido do grafo, **do mais próximo ao mais distante** do buraco negro (ordem dada pela BFS). Vega nunca colapsa.
- Botão **rota de fuga**: roda o Dijkstra **no grafo atual**, já sem os setores perdidos. Se não houver caminho, o jogo avisa.

---

## 🛸 Naves, combustível e perigos

### Naves

Cada nave tem três atributos em níveis de 1 a 5, mostrados na tela de seleção:

| Nave | Nome | Combustível | Carga | Velocidade |
|---|---|---|---|---|
| A | OVNI | 3 | 3 | 3 |
| B | Foguete Lumina | 2 | 2 | 5 |
| C | Falcão Milenar | 5 | 5 | 2 |

- **Combustível** define o tamanho do tanque.
- **Carga** define quantos itens a nave leva.
- **Velocidade** define a duração da viagem e também o consumo: **nave rápida chega antes, mas gasta mais** por rota.

Os valores finais de tanque e carga são calculados a partir desses níveis em `js/jogo.js`.

### Perigos

| Perigo | Onde | Efeito |
|---|---|---|
| ☠️ Piratas (orbitam o corpo) | Cometa Halley | Perde 20% do tanque e 1 de carga |
| ⚡ Tempestade de radiação | Sol | Perde 8% do tanque |
| 🕳️ Buraco negro | Buraco Negro | **Game over** |

### Condições de game over

- Entrar no buraco negro.
- Combustível zerado **fora de uma estação** (em estação ainda dá para reabastecer).
- Combustível insuficiente para qualquer rota disponível, fora de estação.
- Missão 3: o corpo onde a nave está (ou o destino da viagem em curso) colapsa.

---

## ✅ Status dos requisitos

| Requisito | Situação |
|---|---|
| Vértices: planetas, estrelas, cometas, estações, nebulosas | ✅ |
| Arestas com peso (combustível, risco) | ✅ |
| Arestas dirigidas e não dirigidas | ✅ |
| Nave com combustível, carga, velocidade e localização | ✅ |
| Corpo com nome, tipo, riqueza, gravidade, perigos, recursos | ✅ |
| Necessidade de recarregar energia | ✅ |
| Exploração e coleta de dados científicos | ✅ |
| Perigos: piratas, tempestade de radiação | ✅ |
| Menor caminho com restrições (risco / combustível) | ✅ |
| Regiões conectadas | ✅ |
| Ciclos e rotas comerciais | ✅ |
| Missões 1, 2 e 3 | ✅ |
| Interface com imagens, painéis de status e áudio | ✅ |
| Peso de **tempo de viagem** | 🟡 só indireto (velocidade → animação e consumo) |
| Falhas mecânicas e interferências cósmicas | ❌ não implementado |
| Buracos negros **móveis** e anomalias temporais | ❌ o buraco negro é fixo |

---

## 🛠 Decisões de projeto

- **Sem bibliotecas.** O núcleo (grafo e algoritmos) é totalmente autoral, como pedido.
- **Scripts comuns em vez de módulos ES6.** Permite abrir o `index.html` sem servidor.
- **SVG para o mapa.** Cada corpo é um elemento clicável e as arestas podem ser estilizadas e animadas (rota ideal em amarelo, pontilhado claro para rotas possíveis).
- **Redesenho completo do SVG a cada mudança de estado.** É simples e rápido para 14 vértices. Durante a viagem, só a posição da nave é atualizada, para não reiniciar as animações.
- **Estado do jogo separado do grafo.** O objeto `E` em `jogo.js` guarda nave, missão e mensagens. O grafo só guarda o universo.
- **Colapso removendo vértices de verdade.** Em vez de só esconder os corpos, `removerVertice` os tira do grafo, então todos os algoritmos passam a enxergar o setor reduzido.

---

## 🔭 Limitações e próximos passos

- Implementar **falhas mecânicas** e **interferências cósmicas** como eventos aleatórios em arestas de risco alto.
- Fazer o **buraco negro se mover** entre os vértices.
- Adicionar **tempo de viagem** como peso e um modo "rota mais rápida".
- Conferir licenças e dar os créditos das imagens e sons usados.
- Otimizar `vizinhosFracos` mantendo uma adjacência não dirigida auxiliar (BFS cairia para `O(V + E)`).
- Guardar o progresso das missões em `localStorage`.
- Testes automatizados para os algoritmos (Jest), já que `grafo.js` e `algoritmos.js` não dependem do DOM.

---

## 👥 Equipe

| Nome | Responsabilidades |
|---|---|
| Dayvson | Todas as partes do desenvolvimento |
| Yuri | Todas as partes do desenvolvimento |
