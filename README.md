<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>IA Avançada - Sinais Roleta Rio Rise</title>
<style>
  body {
    background: #121212;
    color: #eee;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    text-align: center;
    padding: 20px;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: flex-start;
  }
  h1 {
    color: #00ff99;
    margin-bottom: 10px;
  }
  .botoesCores {
    margin: 15px 0;
  }
  button.corBtn {
    padding: 14px 30px;
    margin: 0 10px;
    font-weight: bold;
    font-size: 20px;
    border: none;
    border-radius: 10px;
    cursor: pointer;
    transition: background-color 0.3s;
    color: #fff;
    min-width: 110px;
  }
  button.corBtn.red {
    background-color: #e53935;
  }
  button.corBtn.red:hover {
    background-color: #b32e2a;
  }
  button.corBtn.black {
    background-color: #1e1e1e;
  }
  button.corBtn.black:hover {
    background-color: #3a3a3a;
  }
  button.corBtn.green {
    background-color: #43a047;
  }
  button.corBtn.green:hover {
    background-color: #2d6b2f;
  }
  button#gerarBtn {
    background-color: #00cc66;
    color: #121212;
    padding: 14px 30px;
    margin: 25px 0;
    font-weight: bold;
    font-size: 20px;
    border: none;
    border-radius: 10px;
    cursor: pointer;
    transition: background-color 0.3s;
  }
  button#gerarBtn:hover {
    background-color: #009944;
  }
  #resultado {
    font-size: 28px;
    font-weight: 700;
    margin-top: 20px;
    color: #ffd700;
  }
  #confianca {
    font-size: 20px;
    margin-top: 5px;
    color: #bbb;
  }
  #historicoVisual {
    margin-top: 25px;
    max-width: 500px;
    margin-left: auto;
    margin-right: auto;
  }
  .corItem {
    display: inline-block;
    margin: 4px;
    padding: 10px 18px;
    border-radius: 8px;
    font-weight: 700;
    color: #fff;
    font-size: 18px;
    min-width: 60px;
  }
  .RED {
    background-color: #e53935;
  }
  .BLACK {
    background-color: #1e1e1e;
  }
  .GREEN {
    background-color: #43a047;
  }
  @media (max-width: 600px) {
    .corItem {
      min-width: 45px;
      font-size: 16px;
      padding: 8px 12px;
    }
    button.corBtn {
      font-size: 18px;
      padding: 12px 20px;
      min-width: 90px;
      margin: 0 5px;
    }
    button#gerarBtn {
      font-size: 18px;
      padding: 12px 20px;
    }
  }
</style>
</head>
<body>

  <h1>IA Avançada - Sinais Roleta Rio Rise</h1>
  <p>Clique nos botões para adicionar as cores da roleta ao histórico (até 20 cores):</p>

  <div class="botoesCores">
    <button class="corBtn red" onclick="adicionarCor('RED')">🔴 RED</button>
    <button class="corBtn black" onclick="adicionarCor('BLACK')">⚫ BLACK</button>
    <button class="corBtn green" onclick="adicionarCor('GREEN')">🟢 GREEN</button>
  </div>

  <button id="gerarBtn" onclick="gerarPrevisao()">Gerar Previsão</button>

  <div id="resultado">⏳ Aguardando cores...</div>
  <div id="confianca"></div>

  <div id="historicoVisual"></div>

<script>
  let historico = [];

  function adicionarCor(cor) {
    if (historico.length >= 20) {
      alert('Limite de 20 cores no histórico alcançado. Removendo a cor mais antiga.');
      historico.shift(); // Remove a mais antiga
    }
    historico.push(cor);
    mostrarHistorico();
    document.getElementById('resultado').textContent = '⏳ Pronto para gerar previsão';
    document.getElementById('confianca').textContent = '';
  }

  function mostrarHistorico() {
    const container = document.getElementById('historicoVisual');
    container.innerHTML = '<h3>🕓 Histórico Visual das Últimas Cores:</h3>';
    historico.forEach(cor => {
      let span = document.createElement('span');
      span.textContent = cor;
      span.className = `corItem ${cor}`;
      container.appendChild(span);
    });
  }

  function gerarPrevisao() {
    if (historico.length < 4) {
      alert('Por favor, adicione pelo menos 4 cores para análise precisa.');
      return;
    }
    const { palpite, confianca } = gerarPalpiteAvancado(historico);
    document.getElementById('resultado').textContent = `🔮 Aposte em: ${palpite}`;
    document.getElementById('confianca').textContent = `Confiança da previsão: ${confianca.toFixed(1)}%`;
  }

  function gerarPalpiteAvancado(historico) {
    // Contagem das cores
    let count = { RED: 0, BLACK: 0, GREEN: 0 };
    historico.forEach(c => count[c]++);

    const total = historico.length;
    let pGreen = count.GREEN / total;
    let pRed = count.RED / total;
    let pBlack = count.BLACK / total;

    // Verde raramente sai, se não saiu nas últimas 8, aumentar chance
    let verdeAusente = historico.slice(-8).every(c => c !== 'GREEN');
    if (verdeAusente) {
      return { palpite: 'GREEN', confianca: 80 };
    }

    // Padrão repetitivo para detectar tendência
    if (pRed > pBlack + 0.2) {
      return { palpite: 'BLACK', confianca: 75 + (pRed - pBlack) * 100 };
    }
    if (pBlack > pRed + 0.2) {
      return { palpite: 'RED', confianca: 75 + (pBlack - pRed) * 100 };
    }

    // Equilibrar aposta na cor que menos saiu
    if (pRed < pBlack) {
      return { palpite: 'RED', confianca: 65 };
    }
    if (pBlack < pRed) {
      return { palpite: 'BLACK', confianca: 65 };
    }

    // Default aposta RED com confiança média
    return { palpite: 'RED', confianca: 60 };
  }
</script>

</body>
</html>
