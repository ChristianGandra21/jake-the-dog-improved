# Jake the Dog 🐕

Projeto em **D3.js** que recria o Jake na abertura de **Hora de Aventura** (_Adventure Time_) com foco em interação e animação.

## Integrantes

*Caroline Moraes Paz*
*Christian Vinicius Gandra dos Santos*

## Sobre

Visualização interativa desenvolvida para a **Atividade Ponderada 2**, usando SVG + D3.js para animar o personagem e permitir interação direta do usuário.

## Atividade Ponderada 2 - Visualizações Interativas com D3.js

### Objetivo

Criar uma visualização de dados interativa com D3.js explorando os conceitos trabalhados em aula.

### Tema: B - Desenhos Interativos

Este projeto implementa um desenho interativo do Jake the Dog com foco em:

- **Beleza**: visual inspirado em Hora de Aventura
- **Criatividade**: animações de frame e feedback visual no clique
- **Diversão**: interações com arrasto, clique e zoom

## Requisitos Implementados

### 1. Conectada a um conjunto de dados

O personagem é renderizado com data binding do D3:

- `const jakeData = [{ id: "jake", frame: 1 }]`
- uso de `.data(jakeData).join("g")` para o layer do Jake

### 2. Pelo menos uma animação com `.transition()`

- Clique no canvas dispara animação de pulse no Jake com `.transition()`
- Animação de piscar entre frames continua ativa

### 3. Interação com o usuário (`quadtree()`, `drag()` ou `brush()`)

- Implementado com **`d3.drag()`**
- Arrasto do Jake com cursor `grab`/`grabbing`

### 4. Zoom ou pan com `d3.zoom()`

- Implementado com **`d3.zoom()`**
- Zoom in/out pelo scroll
- Escala exibida em tempo real no canto inferior direito

## Como Usar

1. Abra o arquivo `index.html` no navegador
2. **Arrastar:** clique e arraste para mover o Jake
3. **Zoom:** use o scroll para aproximar/afastar
4. **Clique:** anima o piscar e o pulse

## Estrutura Técnica

```text
SVG Principal
└── Jake Layer (grupo renderizado via dataset do D3)
```

### Componentes

**Jake the Dog**

- 3 frames SVG para o piscar
- Troca de frame controlada por JavaScript
- Layer único com transformações de zoom e drag

## Tecnologias Utilizadas

- **D3.js v7** - Dados, interações e transições
- **HTML5** - Estrutura da página
- **CSS3** - Estilo da interface
- **JavaScript** - Lógica da animação e eventos

## Funcionalidades de Interação

| Ação | Efeito |
|------|--------|
| Scroll do mouse | Zoom in/out |
| Arrastar | Mover Jake |
| Clique | Piscar + pulse com `.transition()` |
| Redimensionar janela | Canvas se adapta automaticamente |

## Paleta de Cores

- Fundo: azul ciano (`#1BE8ED`)
- Jake: amarelo (`#E5C219`)
- Interface: cartões claros para instruções e escala

## Galeria

Trabalho desenvolvido para a **Galeria de Ciência da Computação 2026** do Inteli - **Atividade Ponderada 2**.
