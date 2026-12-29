# Gerador de ruído

Ferramenta para desgastar um SVG com máscara vetorial: falhas de tinta, salpicos, grão, arranhões, veios de madeira, retícula e sujeira em volta, além de borda ondulada e roída. Também gera formas geométricas irregulares com o mesmo desgaste. Cada semente dá um resultado diferente, e o mesmo número repete o mesmo resultado.

## Como abrir

Abra `index.html` no navegador. Não precisa instalar nada. As fontes vêm do Google Fonts.

## Como usar

- "Escolher SVG" ou arrastar o arquivo para a prévia. Texto não ondula: converta em contorno antes de subir.
- As receitas (Toner gasto, Speckle, Riso tambor seco e outras) são pontos de partida. Cada grupo de efeito pode ser ligado, desligado, variado ou resetado.
- Exporta SVG, PNG 2× e 4×, e copia o SVG ou a receita.

## O que saber

- O SVG sai com o desgaste como máscara: abre editável no Inkscape e vira máscara de opacidade no Illustrator. O grão fotográfico é um filtro, aparece no PNG e o Illustrator ignora.
- As escolhas e o último SVG ficam salvos só no navegador onde a página foi aberta.
- Funciona inteira fora do Claude. Lá dentro o download passa pelo recurso de arquivos do Claude; fora, é o download normal do navegador.
- O arquivo é uma cópia do artifact "Gerador de ruído", feito no Claude.
