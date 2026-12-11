# Cotas para Embalagens - em teste

Gerador de cotas para embalagens flexíveis, para uso no CorelDRAW e no Adobe Illustrator.

## Modelos

- Bobina normal
- Bobina com área de laterais
- Saco só frente
- Saco frente e verso (editar só a frente, o verso espelha)
- Embalagem de pão de forma (frente do pão e sanfona de fundo)

## Como usar

Abra o `index.html` no navegador. Preencha as medidas, crie divisões clicando no desenho ou informando o deslocamento, escolha a unidade em mm ou cm e exporte o SVG em tamanho real para importar no CorelDRAW ou no Illustrator.

Na bobina, defina medida total, centro, solda lateral, solda da boca e solda do fundo. Na bobina com laterais, há também o campo de laterais.

A fonte das cotas segue a regra: embalagem maior que 40 cm² usa fonte maior que 30 pt; embalagem menor usa fonte de 15 pt.

Valores são exibidos com arredondamento inteligente, sem zeros desnecessários no fim (ex.: 0,300 vira 0,3).

## DP Studio

Ferramenta da DP Studio para pré-impressão de embalagens flexíveis.
