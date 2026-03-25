# Jake the Dog 🐕

Projeto em **D3.js** que recria o Jake na cena de abertura de **Hora de Aventura** (_Adventure Time_).

## Sobre

Uma animação interativa feita com D3.js que apresenta o icônico Jake the Dog, inspirada na abertura da série Hora de Aventura.

## Atividade Ponderada 2 - Visualizações Interativas com D3.js

### Objetivo

Criar uma visualização de dados interativa utilizando D3.js que explore os conceitos trabalhados em aula.

### Tema: B - Desenhos Interativos

Este projeto implementa um desenho interativo do Jake the Dog com foco em:
- **Beleza**: Design artístico com cores vibrantes
- **Criatividade**: Animações fluidas e partículas dinâmicas
- **Diversão**: Múltiplas formas de interação

### Requisitos Implementados

#### 1. **Animações com `.transition()`**
- Transições suaves das partículas ao redor do Jake
- Animação de piscar com duração controlada (40ms, 400ms, 440ms)
- Efeito de sombra animada ao clicar
- Duração das transições: 3000ms para movimento fluido

#### 2. **Interação com o Usuário**
- **Drag (`drag()`)**: Arraste o Jake pela tela
- **Clique**: Trigger da animação de piscar
- Feedback visual com mudança de cursor (grab ↔ grabbing)

#### 3. **Zoom e Pan com `d3.zoom()`**
- Scroll do mouse para zoom in/out
- Pan automático mantendo proporções
- Contador de escala em tempo real (canto inferior direito)

#### 4. **Dataset de Partículas**
- 40 partículas geradas dinamicamente
- Movimento contínuo em órbita ao redor do Jake
- Cores: Branco (#FFFFFF), Ouro (#FFD700), Laranja (#FFA500), Vermelho (#FF6347), Verde (#32CD32)
- Partículas posicionadas acima do Jake com z-index correto
- Transições suaves com `d3.easeLinear`

### 🎮 Como Usar

1. Abra o arquivo `index.html` no navegador
2. **Arrastar**: Clique e arraste para mover o Jake
3. **Zoom**: Use a roda do mouse para aumentar/diminuir
4. **Piscar**: Clique no Jake para vê-lo piscar

### Estrutura Técnica

```
SVG Principal
├── Jake Layer (grupo com o Jake)
└── Particles Layer (grupo com as 40 partículas)
```

#### Componentes:

**Jake the Dog**
- 3 frames de animação
- Rosto amarelo com olhos brancos
- Expressões diferentes em cada frame

**Partículas**
- Órbita circular ao redor do Jake
- Raio dinâmico: 150-250px
- Tamanho: 4-10px
- Opacidade: 50-100%
- Movimento contínuo com recalculação de posições-alvo

### 🛠️ Tecnologias Utilizadas

- **D3.js v7** - Manipulação de dados e SVG
- **HTML5** - Estrutura
- **CSS3** - Estilos
- **JavaScript** - Lógica de interação

### Funcionalidades de Interação

| Ação | Efeito |
|------|--------|
| Scroll do mouse | Zoom in/out |
| Arrastar | Mover Jake e partículas |
| Clique | Animar piscar + efeito de sombra |
| Redimensionar janela | Canvas se adapta automaticamente |

### Z-Index (Stacking Order)

1. Jake Layer (atrás)
2. Particles Layer (frente)
3. Instruções + Contador (overlay)

### Paleta de Cores

- Fundo: Azul ciano (#1BE8ED)
- Jake: Amarelo (#E5C219)
- Partículas: Multicoloridas (branco, ouro, laranja, vermelho, verde)

## Como usar

Abra o arquivo `index.html` no navegador e interaja com a visualização:
- Arrastar para mover
- Scroll para zoom
- Clique para piscar

## Galeria

Trabalho desenvolvido para a **Galeria de Ciência da Computação 2026** do Inteli - **Atividade Ponderada 2**.
