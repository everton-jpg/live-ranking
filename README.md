<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>LIVE RANKING</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 12px;
  background: #10101c;
  color: white;
  font-family: Arial, sans-serif;
}

header {
  text-align: center;
  padding: 15px;
}

h1 {
  color: #ffcf40;
  margin: 5px;
}

h2 {
  color: #ffcf40;
  font-size: 19px;
}

.painel {
  background: #1c1c2e;
  border: 1px solid #383854;
  border-radius: 12px;
  padding: 15px;
  margin-bottom: 15px;
}

.grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

.item {
  background: #292940;
  padding: 12px;
  border-radius: 10px;
  text-align: center;
}

.numero {
  font-size: 25px;
  font-weight: bold;
  color: #ffcf40;
}

button {
  border: none;
  padding: 10px;
  margin: 4px;
  border-radius: 8px;
  background: #ffcf40;
  color: #171727;
  font-weight: bold;
  cursor: pointer;
}

input {
  width: 100%;
  padding: 11px;
  margin: 5px 0;
  border-radius: 7px;
  border: none;
}

.participante {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #292940;
  padding: 12px;
  margin: 7px 0;
  border-radius: 9px;
}

.posicao {
  color: #ffcf40;
  font-weight: bold;
  margin-right: 8px;
}

.admin {
  border: 1px solid #ffcf40;
}

.oculto {
  display: none;
}

.sacola {
  text-align: center;
  font-size: 35px;
}
</style>
</head>

<body>

<header>
<h1>🏆 LIVE RANKING</h1>
<p>Ranking oficial da LIVE</p>
</header>

<div class="painel">
<h2>🎒 SACOLAS</h2>
<div class="sacola">🎁</div>
<p style="text-align:center">
Sacolas disponíveis para participantes com HeartMe ativo.
</p>
</div>

<div class="grid">

<div class="painel">
<h2>❤️ CURTIDAS</h2>
<div class="numero" id="totalCurtidas">0</div>
</div>

<div class="painel">
<h2>🪙 MOEDAS</h2>
<div class="numero" id="totalMoedas">0</div>
</div>

</div>

<div class="painel">
<h2>🥇 RANKING DE CURTIDAS</h2>
<div id="rankingCurtidas"></div>
</div>

<div class="painel">
<h2>💰 RANKING DE MOEDAS</h2>
<div id="rankingMoedas"></div>
</div>

<div class="painel">
<h2>🏆 PÓDIO SEMANAL</h2>
<div id="podio"></div>
</div>

<div class="painel admin">
<h2>🔐 PAINEL ADMINISTRATIVO</h2>

<input id="nome" placeholder="Nome do participante">

<input id="foto" placeholder="Link da foto (opcional)">

<button onclick="adicionarParticipante()">
ADICIONAR PARTICIPANTE
</button>

<hr>

<h3>Adicionar curtidas</h3>

<input id="quantidadeCurtidas" type="number" value="1">

<h3>Adicionar moedas</h3>

<input id="quantidadeMoedas" type="number" value="1">

<div id="controles"></div>

<button onclick="reiniciar()">
🔄 REINICIAR LIVE
</button>

</div>

<script>

let participantes = [];

function adicionarParticipante() {

  let nome = document.getElementById("nome").value.trim();
  let foto = document.getElementById("foto").value.trim();

  if (!nome) {
    alert("Digite o nome do participante");
    return;
  }

  participantes.push({
    id: Date.now(),
    nome: nome,
    foto: foto,
    curtidas: 0,
    moedas: 0
  });

  document.getElementById("nome").value = "";
  document.getElementById("foto").value = "";

  atualizar();
}

function adicionarCurtidas(id) {

  let quantidade = Number(
    document.getElementById("quantidadeCurtidas").value
  );

  if (quantidade <= 0) return;

  let p = participantes.find(x => x.id === id);

  if (p) {
    p.curtidas += quantidade;
  }

  atualizar();
}

function adicionarMoedas(id) {

  let quantidade = Number(
    document.getElementById("quantidadeMoedas").value
  );

  if (quantidade <= 0) return;

  let p = participantes.find(x => x.id === id);

  if (p) {
    p.moedas += quantidade;
  }

  atualizar();
}

function atualizar() {

  let totalCurtidas = participantes.reduce(
    (s, p) => s + p.curtidas, 0
  );

  let totalMoedas = participantes.reduce(
    (s, p) => s + p.moedas, 0
  );

  document.getElementById("totalCurtidas").textContent =
    totalCurtidas.toLocaleString("pt-BR");

  document.getElementById("totalMoedas").textContent =
    totalMoedas.toLocaleString("pt-BR");

  let rankingC = [...participantes].sort(
    (a, b) => b.curtidas - a.curtidas
  );

  let rankingM = [...participantes].sort(
    (a, b) => b.moedas - a.moedas
  );

  document.getElementById("rankingCurtidas").innerHTML =
    rankingC.map((p, i) => `
      <div class="participante">
        <span>
          <span class="posicao">${i + 1}º</span>
          ${p.nome}
        </span>
        <strong>${p.curtidas.toLocaleString("pt-BR")} ❤️</strong>
      </div>
    `).join("");

  document.getElementById("rankingMoedas").innerHTML =
    rankingM.map((p, i) => `
      <div class="participante">
        <span>
          <span class="posicao">${i + 1}º</span>
          ${p.nome}
        </span>
        <strong>${p.moedas.toLocaleString("pt-BR")} 🪙</strong>
      </div>
    `).join("");

  document.getElementById("podio").innerHTML =
    rankingM.slice(0, 3).map((p, i) => `
      <div class="participante">
        <span>${["🥇","🥈","🥉"][i]} ${p.nome}</span>
        <strong>${p.moedas} moedas</strong>
      </div>
    `).join("");

  document.getElementById("controles").innerHTML =
    participantes.map(p => `
      <div class="participante">
        <strong>${p.nome}</strong>
        <div>
          <button onclick="adicionarCurtidas(${p.id})">❤️ +</button>
          <button onclick="adicionarMoedas(${p.id})">🪙 +</button>
        </div>
      </div>
    `).join("");

}

function reiniciar() {

  if (!confirm("Deseja zerar os pontos desta LIVE?")) return;

  participantes.forEach(p => {
    p.curtidas = 0;
    p.moedas = 0;
  });

  atualizar();
}

atualizar();

</script>

</body>
</html>
