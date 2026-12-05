# Minha listinha para o Natal 2026

Lista de desejos para quem me tirou no amigo secreto, em formato de site interativo.

**Acesse:** `https://andreaortega10.github.io/presentes-natal/`

## Funcionalidades

- Vitrine rotativa com os produtos na abertura
- Esteira de miniaturas clicáveis
- Produtos que aparecem conforme a rolagem
- Paralaxe e inclinação 3D nas fotos
- Barra de progresso de leitura
- Filtro por categoria
- Sorteio de uma sugestão de presente
- Botões para copiar o nome do produto e buscá-lo nas lojas

## Tecnologias

- HTML5, CSS3 e JavaScript puro, sem frameworks nem etapa de build
- Fonte [Tinos](https://fonts.google.com/specimen/Tinos), do Google Fonts
- Imagens em WebP embutidas no HTML como data URI
- GitHub Pages para hospedagem

## Arquitetura

O site é estático e fica em um único arquivo, `index.html`.

```
produtos[] (dados) → card() (template) → DOM
                                          ├─ IntersectionObserver (entrada dos cards)
                                          ├─ requestAnimationFrame (paralaxe)
                                          └─ eventos (filtro, sorteio, cópia, inclinação)
```

| Decisão | Motivo | Custo |
|---|---|---|
| Conteúdo em um array | Separa os dados da apresentação | Editar a lista exige alterar o código |
| `IntersectionObserver` | Anima o card quando ele entra na tela | Um elemento observado por produto |
| Paralaxe com `requestAnimationFrame` | No máximo uma atualização por quadro | O(n) por quadro durante a rolagem |
| Imagens em data URI | Tudo em um arquivo | Cerca de 33% a mais por imagem e sem cache separado |

## Acessibilidade

- Com a opção "reduzir movimento" ativada, as animações automáticas e os efeitos de rolagem são desligados ou suavizados
- Controles feitos com botões e links, com foco visível pelo teclado
- Layout responsivo para celular e computador

## Como executar

Baixe o repositório e abra o `index.html` no navegador. A internet é necessária para carregar a fonte e abrir as buscas.

## Como adicionar um produto

Inclua um objeto no array `produtos`:

```js
{
  cat: 'Maquiagem',
  marca: 'Nome da marca',
  nome: 'Nome do produto',
  desc: 'Descrição curta.',
  foto: 'img/produto.webp',
  sabores: ['Opção 1', 'Opção 2'] // opcional
}
```

Para usar um arquivo em `img/`, envie a pasta junto para o repositório. O nome de cada produto deve ser único.

## Possíveis melhorias

- Mover dados, estilos e scripts para arquivos separados
- Servir as imagens como arquivos, com carregamento sob demanda
- Filtrar por faixa de preço

## Créditos

Projeto de **Andréa Ortega (Dea)**, estudante de Engenharia de Software, desenvolvido com apoio de IA.

As marcas e fotos dos produtos pertencem aos respectivos donos. Projeto pessoal, sem fins comerciais.
