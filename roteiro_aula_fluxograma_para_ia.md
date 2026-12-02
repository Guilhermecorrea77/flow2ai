# 🎯 Método de Aula Dinâmica: Do Fluxograma ao Aplicativo com IA

## Por que criar um arquivo `.md` (`DESIGN.md`, `CLAUDE.md`, `GEMINI.md`) em vez de só pedir no chat?

Essa é a primeira pergunta que os alunos fazem — e a resposta muda completamente a forma como eles usam IA:

1. **O chat esquece; o arquivo `.md` é memória permanente:** Em uma conversa longa, a IA começa a ignorar instruções antigas ou inventar coisas que ninguém pediu. Ferramentas modernas (Antigravity, Gemini, Claude Code, Cursor) leem automaticamente os arquivos `GEMINI.md`, `CLAUDE.md` e `DESIGN.md` **antes de cada resposta**.
2. **Separa a Lógica da Aparência:**
   - O **`GEMINI.md` / `CLAUDE.md`** guarda as **regras e o fluxograma** (como o sistema funciona por dentro).
   - O **`DESIGN.md`** guarda o **acabamento visual e usabilidade** (cores, estilo, tamanho de botões para toque, sem poluição visual).
3. **Evita retrabalho ("Prompt Infinito"):** Em vez de digitar um texto gigante toda vez que abrir um chat novo, basta copiar ou salvar o `.md` na pasta do projeto. Se uma regra mudar na aula, o aluno altera **uma linha** no fluxograma, atualiza o `.md` e a IA ajusta o projeto inteiro sem quebrar o resto.
4. **Prática real de mercado:** Hoje, equipes de desenvolvimento documentam regras de negócio e padrões visuais exatamente em arquivos Markdown versionados junto com o código.

> [!TIP]
> **Metáfora rápida para falar em sala:**
> Conversar solto no chat é como **passar instruções gritando de longe para o pedreiro**. Entregar o Fluxograma + `GEMINI.md` + `DESIGN.md` é como **entregar a planta baixa e o memorial de acabamento assinados na mão dele**.

---

## 1. As 5 Formas do Fluxograma + Metáforas Simples

| Forma no Fluxograma | Cor | Nome Simples | Jargão Técnico | Metáfora do Dia a Dia |
| :--- | :--- | :--- | :--- | :--- |
| **Pílula** | 🟣 Lilás | **Início / Fim** | `Entrypoint` | **A Porta da Loja:** Onde o aplicativo começa e onde encerra. |
| **Retângulo** | 🟡 Amarelo | **Variável / Cálculo** | `State` / `Atribuição` | **Gaveta Etiquetada:** Guarda na memória o número `secreto` e a `diferenca` (distância). |
| **Paralelogramo** | 🔵 Azul / 🟢 Verde | **Ler / Mostrar** | `Input` / `Output` | **Ouvido e Voz:** O azul lê o `palpite`; o verde mostra *"🔥 Muito Quente!"* ou *"🥶 Muito Frio!"*. |
| **Losango** | 🔴 Rosa | **Decisão (`Se / Senão`)** | `Condicional` | **Termômetro / Bifurcação:** Faz uma pergunta e escolhe o caminho **Verdadeiro** ou **Falso**. |
| **Hexágono** | 🟠 Laranja | **Laço (`Enquanto`)** | `Loop While` | **Esconde-Esconde:** **Enquanto** `palpite != secreto`, continua dando dicas até acertar! |

---

## 2. Catálogo de Exemplos Prontos para Dinâmicas em Aula

No [Estúdio Flow2AI](file:///C:/Users/guill/.gemini/antigravity/brain/c3af8c4f-dc66-45ed-b65e-5a834e16a603/flow_ai_studio.html), os alunos encontram **8 exemplos visíveis na barra superior** para explorar, clicar nos blocos, editar e exportar para `.md`:

1. **🔥 Quente ou Frio:** Sorteia de 1 a 100, calcula a distância e avisa *Muito Quente*, *Quente*, *Frio* ou *Muito Frio*.
2. **🛒 Cupom & Frete Grátis:** Calcula desconto VIP de 15% e isenta o frete acima de R$ 150.
3. **🤖 Triagem com IA:** Recebe o relato do cliente, analisa urgência e separa casos críticos da fila comum.
4. **🧠 Quiz de Estudos:** Percorre perguntas em um laço, soma pontos quando acerta e exibe explicação quando erra.
5. **💰 Simulador de Empréstimo:** Verifica se a parcela cabe em até 30% da renda mensal antes de aprovar.
6. **🔐 Login com Bloqueio:** Pede senha enquanto houver tentativas (máximo de 3 erros antes de bloquear acesso).
7. **🍅 Ciclo Pomodoro:** Controla contagem regressiva de foco e decide entre pausa curta (5 min) ou longa (15 min).
8. **💧 Meta Diária de Água:** Calcula a meta ideal pelo peso corporal e acompanha quantos copos faltam no dia.

---

## 3. Exemplo de Fluxograma: Jogo "Quente ou Frio"

```mermaid
flowchart TD
    Inicio(["Início"]) --> Var1["secreto = aleatorio(1, 100)<br/>tentativas = 0, palpite = 0"]
    Var1 --> Saida1[/"Mostrar 'Adivinhe o número de 1 a 100'"/]
    Saida1 --> Laco{{"palpite != secreto"}}
    Laco -- "Sim" --> Entrada[/"Ler palpite (1 a 100)<br/>tentativas = tentativas + 1"/]
    Entrada --> Calc["diferenca = distancia(secreto, palpite)"]
    Calc --> D0{"diferenca == 0"}
    D0 -- "Sim" --> Vitoria[/"Mostrar '🎉 Você Acertou!' e tentativas"/]
    D0 -- "Não" --> D1{"diferenca <= 5"}
    D1 -- "Sim" --> T1[/"🔥 Muito Quente!"/]
    D1 -- "Não" --> D2{"diferenca <= 15"}
    D2 -- "Sim" --> T2[/"☀️ Quente!"/]
    D2 -- "Não" --> D3{"diferenca <= 30"}
    D3 -- "Sim" --> T3[/"❄️ Frio!"/]
    D3 -- "Não" --> T4[/"🥶 Muito Frio!"/]
    T1 --> Laco
    T2 --> Laco
    T3 --> Laco
    T4 --> Laco
    Laco -- "Não" --> Vitoria
    Vitoria --> Fim(["Fim"])
```

---

## 4. Estudo de Caso de UX no `DESIGN.md`: O Campo Numérico por Dispositivo

Quando alguém pede um aplicativo para a IA sem um [DESIGN.md](file:///c:/Users/guill/Documentos/Intelig%C3%AAncias%20Artificiais%20Generativas%20Aplicada%20a%20Programa%C3%A7%C3%A3o%20-%20ChatGPT/DESIGN.md), o navegador renderiza aquelas setinhas brancas minúsculas (`▲/▼`) dentro do `<input type="number">`, quebrando o visual e dificultando o toque.

A regra ensinada no `DESIGN.md` resolve isso com inteligência para cada tela:

1. **Ocultar sempre as setas nativas do navegador:**
   ```css
   input[type="number"]::-webkit-inner-spin-button,
   input[type="number"]::-webkit-outer-spin-button {
     -webkit-appearance: none;
     margin: 0;
   }
   input[type="number"] {
     -moz-appearance: textfield;
     appearance: textfield;
   }
   ```
2. **💻 Computador (`> 1024px`):** Campo limpo, sem botões extras (digitação direta no teclado físico).
3. **📱 Celular (`< 768px`):** Campo limpo com `inputmode="numeric"` (abre o teclado numérico nativo sem apertar o layout).
4. **📱 iPad / Tablet (`768px` a `1024px`):** Botões **`−` e `+` grandes (`48x48px`)** ao lado do campo, confortáveis para o toque do dedo.
