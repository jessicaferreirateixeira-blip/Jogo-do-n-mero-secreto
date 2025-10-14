# 🚀 Jogo do Número Secreto

Um jogo clássico de adivinhação desenvolvido com HTML, CSS e JavaScript. O objetivo é descobrir o número secreto (entre 1 e 10) no menor número de tentativas possível. O jogo fornece dicas e garante que cada número seja sorteado apenas uma vez por ciclo completo.

## ✨ Destaques do Projeto

* **Lógica Antirrepetição:** Utiliza uma lista (`listaDeNumerosSorteados`) para garantir que o número secreto não se repita até que todos os números no limite (1 a 10) tenham sido sorteados.
* **Contador de Tentativas:** Registra o desempenho do jogador (mostra "tentativa" ou "tentativas" corretamente).
* **Dicas Dinâmicas:** Orienta o jogador informando se o número secreto é "maior" ou "menor" que o chute.
* **Acessibilidade de Voz:** Inclui a biblioteca `responsiveVoice.js` para ler as mensagens e interações do jogo em Português Brasileiro.
* **Design Responsivo:** A interface se adapta para diferentes tamanhos de tela.

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Função |
| :--- | :--- |
| **HTML5** | Estrutura semântica do jogo. |
| **CSS3** | Estilização, layout e responsividade. |
| **JavaScript (ES6+)** | Lógica central do jogo (sorteio, verificação, contagem). |
| **ResponsiveVoice.js** | Síntese de fala. |

## 🔗 Como Usar (Instalação e Execução)

Este projeto é totalmente *front-end* e não requer instalação de servidor ou pacotes externos (além da biblioteca de voz, que é carregada via CDN).

1.  **Baixe os Arquivos:** Certifique-se de que os seguintes arquivos estão na mesma pasta:
    * `index.html` (ou seu arquivo HTML)
    * `app.js` (com a lógica do JavaScript)
    * `style.css` (com o CSS de estilização)
    * A pasta `img/` com os assets (`ia.png`, `code.png`, etc.).
2.  **Execute:** Abra o arquivo **`index.html`** diretamente no seu navegador de preferência (Chrome, Edge, Firefox).

## 🕹️ Instruções de Jogo

1.  **Início:** O jogo começa com o número secreto sorteado e o contador de tentativas em 1.
2.  **Chute:** Digite seu palpite no campo de texto e clique no botão **"Chutar"**.
3.  **Resultado:**
    * **Acerto:** O jogo parabeniza o jogador e exibe o total de tentativas. O botão **"Novo jogo"** é habilitado.
    * **Erro:** O jogo indica se o número secreto é **maior** ou **menor**, incrementa o contador e limpa o campo de chute.
4.  **Recomeçar:** Clique no botão **"Novo jogo"** para resetar o contador, sortear um novo número e desativar o botão de reinício.

## 📜 Trecho da Lógica (Sorteio)

A função abaixo garante que, ao sortear um novo número, ele não esteja na lista de números já escolhidos na rodada atual:

```javascript
function gerarNumeroAleatorio() {
    let numeroEscolhido = parseInt(Math.random() * numeroLimite + 1);
    let quantidadeDeElementosNaLista = listaDeNumerosSorteados.length;

    if (quantidadeDeElementosNaLista == numeroLimite) {
        listaDeNumerosSorteados = [];
    }

    if (listaDeNumerosSorteados.includes(numeroEscolhido)) {
        // Se o número já foi sorteado, tenta novamente
        return gerarNumeroAleatorio(); 
    } else {
        // Se for novo, adiciona à lista e retorna
        listaDeNumerosSorteados.push(numeroEscolhido);
        return numeroEscolhido;
    }
}
