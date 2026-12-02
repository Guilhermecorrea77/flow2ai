# GEMINI.md / CLAUDE.md — Arquitetura Baseada em Fluxograma

## 1. Visão Geral e Contexto Pedagógico
Este projeto nasce de um **fluxograma visual** criado pelo aluno (estilo Flowgorithm).
Ao gerar ou alterar qualquer código neste projeto:
1. Siga **estritamente** a ordem lógica dos blocos definidos abaixo.
2. Mantenha o código limpo, em um único arquivo `index.html` autocontido (HTML + Tailwind CSS + JS puro) para facilitar o teste imediato em aula.
3. Comente cada bloco principal do JavaScript referenciando o bloco do fluxograma correspondente (`// [BLOCO 1: VARIÁVEL]`, `// [BLOCO 2: SAÍDA]`, `// [BLOCO 3: LAÇO ENQUANTO]`, `// [BLOCO 4: DECISÃO SE/SENÃO]`).

## 2. Fluxograma Padrão: Jogo "Quente ou Frio" (Adivinhe de 1 a 100)
1. **[VARIÁVEL]** `secreto = aleatorio(1, 100), tentativas = 0, palpite = 0` — *Sorteia o número secreto (1 a 100) e prepara os controles iniciais.*
2. **[SAÍDA]** `Mostrar "Adivinhe o número de 1 a 100"` — *Convite inicial na tela.*
3. **[LAÇO ENQUANTO]** `palpite != secreto` *(na web: repetido a cada envio de palpite)* — *Enquanto não acertar, o jogo continua recebendo palpites.*
   - ↳ **[ENTRADA]** `Ler palpite` *(validando entre 1 e 100)* e somar `tentativas = tentativas + 1` — *Lê o número do jogador e conta a tentativa.*
   - ↳ **[VARIÁVEL]** `diferenca = distancia(secreto, palpite)` — *Calcula o quão perto o palpite está (`Math.abs`).*
   - ↳ **[DECISÃO SE / SENÃO SE / SENÃO]** — *Dá a dica de temperatura sem disparar dica falsa quando o jogador acerta:*
     - **Se `diferenca == 0`:** encerra o laço e vai para o Passo 7.
     - **Senão se `diferenca <= 5`:** `Mostrar "🔥 Muito Quente!"`
     - **Senão se `diferenca <= 15`:** `Mostrar "☀️ Quente!"`
     - **Senão se `diferenca <= 30`:** `Mostrar "❄️ Frio!"`
     - **Senão:** `Mostrar "🥶 Muito Frio!"`
4. **[SAÍDA]** `Mostrar "🎉 Você Acertou!"` e o total de tentativas — *Tela de vitória (com botão de jogar novamente reiniciando o Passo 1).*

## 3. Diretrizes de Interface (`DESIGN.md`)
- Ocultar sempre as setas nativas pequenas do `input[type="number"]`.
- **Computador e Celular:** Campo numérico limpo (sem botões de incremento).
- **iPad / Tablet (`768px` a `1024px`):** Mostrar botões táteis grandes (`48x48px`) de `-` e `+` que cabem o dedo ao clicar.
