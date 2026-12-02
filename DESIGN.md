# DESIGN.md — Guia de Interface Limpa e Responsiva

## 1. Filosofia Visual
- **Inspiração:** Clareza visual do **Flowgorithm** combinada com interfaces modernas, táteis e sem distrações.
- **Regra de Ouro:** Zero poluição visual e evitar barras de rolagem desnecessárias. Uma ação principal clara por vez na tela.

## 2. Cores Semânticas dos Blocos
- **Processo / Variável:** Amarelo Suave (`#F7F7D4`, borda `#8C8C5A`)
- **Entrada (`Ler`):** Azul Suave (`#D4EAF7`, borda `#5A7A8C`)
- **Saída (`Mostrar`):** Verde Suave (`#D8F8D8`, borda `#5A8C5A`)
- **Repetição (`Enquanto`):** Laranja Suave (`#F5E1B8`, borda `#8C734B`)
- **Decisão (`Se / Senão`):** Rosa Suave (`#F5D8D8`, borda `#8C5A5A`)

## 3. Regra de Ergonomia para Campos Numéricos
- **Ocultar sempre as setinhas nativas do navegador (`input[type="number"]`):** Evita botões minúsculos e desalinhados com fundo branco (`-webkit-appearance: none; -moz-appearance: textfield; appearance: textfield;`).
- **Computador (`> 1024px`):** Mostrar apenas o campo limpo, sem botões de `+` ou `-` (digitação no teclado).
- **Celular (`< 768px`):** Mostrar apenas o campo limpo com `inputmode="numeric"`, sem botões de `+` ou `-` (teclado numérico nativo).
- **iPad / Tablet (`768px` até `1024px`):** Exibir botões **`-` e `+` grandes e táteis (`48x48px`)** ao lado do campo, dimensionados para o toque do dedo.

## 4. Feedback Visual do Jogo "Quente ou Frio"
- **🔥 Muito Quente (diferença <= 5):** Destaque em Vermelho/Laranja vibrante.
- **☀️ Quente (diferença <= 15):** Destaque em Âmbar dourado.
- **❄️ Frio (diferença <= 30):** Destaque em Azul claro.
- **🥶 Muito Frio (diferença > 30):** Destaque em Índigo profundo.
- **🎉 Você Acertou:** Destaque em Verde Esmeralda com resumo de tentativas.
