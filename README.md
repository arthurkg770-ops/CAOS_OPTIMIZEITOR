<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CAOS OPTIMIZER</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}

body {
  height: 100vh;
  background: black;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden;
  color: white;
}

/* fundo vermelho animado */
.background {
  position: absolute;
  width: 100%;
  height: 100%;
  background: radial-gradient(circle at top, rgba(255,0,0,0.25), transparent 60%),
              radial-gradient(circle at bottom, rgba(120,0,0,0.25), transparent 60%);
  animation: pulse 5s infinite alternate;
}

@keyframes pulse {
  from { transform: scale(1); filter: brightness(1); }
  to { transform: scale(1.15); filter: brightness(1.3); }
}

/* brilho vermelho */
.glow {
  position: absolute;
  width: 450px;
  height: 450px;
  background: red;
  filter: blur(220px);
  opacity: 0.2;
}

/* card principal */
.card {
  position: relative;
  text-align: center;
  padding: 55px;
  border-radius: 20px;
  background: rgba(255,0,0,0.05);
  backdrop-filter: blur(14px);
  box-shadow: 0 0 50px rgba(255,0,0,0.4);
  animation: fadeIn 1s ease;
  border: 1px solid rgba(255,0,0,0.2);
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(40px); }
  to { opacity: 1; transform: translateY(0); }
}

h1 {
  font-size: 3.2rem;
  color: #ff1a1a;
  text-shadow: 0 0 25px red, 0 0 60px darkred;
  letter-spacing: 2px;
}

p {
  margin-top: 12px;
  color: #ffb3b3;
}

button {
  margin-top: 30px;
  padding: 16px 45px;
  border: none;
  border-radius: 12px;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
  color: white;
  background: linear-gradient(90deg, #ff0000, #8b0000);
  transition: 0.3s;
  text-transform: uppercase;
  letter-spacing: 1px;
}

button:hover {
  transform: scale(1.15);
  box-shadow: 0 0 30px red;
}

small {
  display: block;
  margin-top: 20px;
  color: #ff6666;
}

.scanline {
  position: absolute;
  width: 100%;
  height: 2px;
  background: rgba(255,0,0,0.3);
  animation: scan 3s linear infinite;
}

@keyframes scan {
  from { top: 0; }
  to { top: 100%; }
}
</style>
</head>

<body>

<div class="background"></div>
<div class="glow"></div>
<div class="scanline"></div>

<div class="card">
  <h1>CAOS OPTIMIZER</h1>
  <p>Sistema extremo de performance para PC</p>

  <a href="CAOS_OPTIMIZEITOR.zip" download>
    <button>BAIXAR AGORA</button>
  </a>

  <small>Modo extremo ativado • Red Boost</small>
</div>

</body>
</html>
