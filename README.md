<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Calculadora de Macros + Prato</title>

<style>
body {
  font-family: Arial, sans-serif;
  background: #ffcbd3;
  padding: 15px;
}

.container {
  max-width: 420px;
  margin: auto;
  background: #fff;
  padding: 15px;
  border-radius: 10px;
}

h2 {
  text-align: center;
  color: green;
}

input, select, button {
  width: 100%;
  padding: 10px;
  margin-top: 8px;
  border-radius: 6px;
  border: 1px solid #ccc;
}

button {
  background: green;
  color: #fff;
  font-size: 16px;
  cursor: pointer;
}

.resultado {
  margin-top: 15px;
  background: #f5f5f5;
  padding: 10px;
  border-radius: 6px;
}
</style>
</head>

<body>

<div class="container">
  <h2>Macros para Ganho de Massa</h2>

  <label>Peso (kg)</label>
  <input type="number" id="peso">

  <label>Altura (cm)</label>
  <input type="number" id="altura">

  <label>Idade</label>
  <input type="number" id="idade">

  <label>Sexo</label>
  <select id="sexo">
    <option value="masculino">Masculino</option>
    <option value="feminino">Feminino</option>
  </select>

  <label>Nível de atividade</label>
  <select id="atividade">
    <option value="1.2">Sedentário</option>
    <option value="1.375">Leve</option>
    <option value="1.55">Moderado</option>
    <option value="1.725">Intenso</option>
  </select>

  <button onclick="calcular()">Calcular</button>

  <div class="resultado" id="resultado"></div>
</div>

<script>
function calcular() {
  let peso = Number(document.getElementById("peso").value);
  let altura = Number(document.getElementById("altura").value);
  let idade = Number(document.getElementById("idade").value);
  let sexo = document.getElementById("sexo").value;
  let atividade = Number(document.getElementById("atividade").value);

  if (!peso || !altura || !idade) {
    alert("Preencha todos os campos");
    return;
  }

  // TMB
  let tmb = sexo === "masculino"
    ? 10*peso + 6.25*altura - 5*idade + 5
    : 10*peso + 6.25*altura - 5*idade - 161;

  let calorias = tmb * atividade + 300;

  let proteina = peso * 2;
  let gordura = peso * 1;
  let carbo = (calorias - (proteina*4 + gordura*9)) / 4;

  // Alimentos base
  let frango = proteina * 5;      // 100g frango ≈ 20g proteína
  let arroz = carbo * 3;          // 100g arroz ≈ 28g carbo
  let azeite = gordura * 1;       // 1g gordura ≈ 1ml azeite

  document.getElementById("resultado").innerHTML = `
    <strong>🔥 Calorias:</strong> ${calorias.toFixed(0)} kcal<br><br>

    <strong>💪 Proteína:</strong> ${proteina.toFixed(0)} g<br>
    <strong>🍚 Carboidrato:</strong> ${carbo.toFixed(0)} g<br>
    <strong>🥑 Gordura:</strong> ${gordura.toFixed(0)} g<br><br>

    <strong>🍽️ Prato exemplo para bater os macros:</strong><br>
    • Frango grelhado: <b>${frango.toFixed(0)} g</b><br>
    • Arroz cozido: <b>${arroz.toFixed(0)} g</b><br>
    • Azeite de oliva: <b>${azeite.toFixed(0)} ml</b><br>
    • Salada à vontade 🥗
  `;
}
</script>

</body>
</html>
 # Newsite
