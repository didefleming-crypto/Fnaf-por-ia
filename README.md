# Fnaf-por-ia<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FNAF: Terminal Security Edition</title>
    <style>
        body { background: #000; margin: 0; overflow: hidden; font-family: 'Courier New', monospace; color: #39ff14; }
        #game-container { width: 800px; height: 600px; margin: 20px auto; position: relative; border: 4px solid #1a1a1a; background: #050505; box-shadow: 0 0 20px rgba(57, 255, 20, 0.1); }

        /* ESCRITÓRIO */
        #office { width: 100%; height: 100%; background: radial-gradient(circle at center, #151515 0%, #000 100%); display: flex; align-items: center; justify-content: center; }
        #central-pc { width: 300px; height: 220px; background: #222; border: 6px solid #333; border-radius: 10px; position: relative; z-index: 5; display: flex; flex-direction: column; align-items: center; }
        #pc-screen { width: 260px; height: 130px; background: #011; border: 4px solid #000; margin-top: 15px; position: relative; overflow: hidden; display: flex; align-items: center; justify-content: center; text-align: center; }

        /* PORTAS */
        .door { position: absolute; top: 0; width: 130px; height: 100%; background: #000 repeating-linear-gradient(0deg, #000, #000 30px, #1a1a1a 32px); border: 4px solid #222; transition: 0.5s ease-in-out; z-index: 10; }
        #door-L { left: -140px; } #door-R { right: -140px; }
        #door-L.closed { left: 0; } #door-R.closed { right: 0; }

        /* LUZES */
        .wall-light { position: absolute; width: 180px; height: 100%; opacity: 0; transition: 0.1s; pointer-events: none; z-index: 2; }
        #light-L { left: 0; background: linear-gradient(to right, rgba(255,255,255,0.1), transparent); }
        #light-R { right: 0; background: linear-gradient(to left, rgba(255,255,255,0.1), transparent); }

        /* MONITOR */
        #monitor { position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: #000; display: none; z-index: 50; border: 15px solid #111; box-sizing: border-box; }
        #cam-view { width: 100%; height: 100%; background: #020202; position: relative; display: flex; flex-direction: column; align-items: center; padding-top: 20px; }
        #static-overlay { position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: url('https://media.giphy.com/media/oEI9uWU0W3nNe/giphy.gif'); opacity: 0.05; pointer-events: none; }
        #cam-grid { position: absolute; bottom: 20px; right: 20px; display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; background: rgba(0,0,0,0.9); padding: 12px; border: 1px solid #39ff14; }
        
        /* BOTÕES */
        .btn-ui { padding: 8px; background: #222; color: #39ff14; border: 1px solid #333; cursor: pointer; font-size: 10px; font-weight: bold; }
        .btn-ui:hover { background: #39ff14; color: #000; }
        #close-mon { position: absolute; bottom: 20px; left: 20px; padding: 15px; background: #600; color: #fff; border: 2px solid #900; cursor: pointer; font-weight: bold; z-index: 100; }

        /* JUMPSCARE */
        #jumpscare { position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: #000; z-index: 1000; display: none; flex-direction: column; justify-content: center; align-items: center; text-align: center; }
        #scare-emoji { font-size: 180px; animation: shake 0.1s infinite; }
        @keyframes shake { 0% { transform: translate(5px, 5px); } 50% { transform: translate(-5px, -5px); } 100% { transform: translate(5px, -5px); } }

        #hud { position: absolute; top: 15px; left: 15px; z-index: 100; font-size: 14px; background: rgba(0,0,0,0.5); padding: 5px; border-radius: 4px; }
    </style>
</head>
<body>

<div id="game-container">
    <div id="hud">🔋 ENERGIA: <span id="power">100</span>% | 🕒 <span id="clock">12</span> AM</div>

    <div id="jumpscare">
        <div id="scare-emoji">🐻</div>
        <h1 style="color:red; font-size:40px;">ERRO DE SISTEMA</h1>
        <p style="color:white;">Animatrônico detectado no escritório.</p>
        <button onclick="resetGame()" class="btn-ui" style="padding:15px; margin-top:10px;">REBOOT SYSTEM</button>
    </div>

    <div id="office">
        <div id="light-L" class="wall-light"></div>
        <div id="light-R" class="wall-light"></div>
        <div id="door-L" class="door"></div>
        <div id="door-R" class="door"></div>

        <div id="central-pc">
            <div id="pc-screen">
                <div id="pc-log">SCANNER ATIVO<br>AGUARDANDO...</div>
            </div>
            <p style="font-size:9px; color:#555; margin-top:5px;">Fazbear_OS v1.0</p>
        </div>

        <div style="position:absolute; left:140px; top:40%; display:flex; flex-direction:column; gap:10px;">
            <button class="btn-ui" onclick="toggleDoor('L')">PORTA E</button>
            <button class="btn-ui" onclick="useLight('L')">LUZ E</button>
        </div>
        <div style="position:absolute; right:140px; top:40%; display:flex; flex-direction:column; gap:10px;">
            <button class="btn-ui" onclick="toggleDoor('R')">PORTA D</button>
            <button class="btn-ui" onclick="useLight('R')">LUZ D</button>
        </div>
    </div>

    <div id="monitor">
        <div id="static-overlay"></div>
        <div id="cam-view">
            <h2 id="cam-name">CAM 1A - PALCO</h2>
            <div id="cam-status" style="color:#888; font-size:12px; margin-bottom:10px;">STATUS: SINAL OK</div>
            <div id="cam-content" style="font-size:100px;"></div>
            <div id="kitchen-audio" style="display:none; color:yellow; border:1px solid yellow; padding:10px; margin-top:10px;">[ ÁUDIO: PANELAS BATENDO ]</div>
        </div>

        <div id="cam-grid">
            <button class="btn-ui" onclick="setCam('1A','PALCO')">1A</button>
            <button class="btn-ui" onclick="setCam('1C','PIRATE COVE')">1C</button>
            <button class="btn-ui" onclick="setCam('5','BACKSTAGE')">5</button>
            <button class="btn-ui" onclick="setCam('6','COZINHA')">6</button>
            <button class="btn-ui" onclick="setCam('2A','CORREDOR E')">2A</button>
            <button class="btn-ui" onclick="setCam('4A','CORREDOR D')">4A</button>
        </div>

        <button id="close-mon" onclick="toggleMon()">VOLTAR AO PC</button>
    </div>

    <button onclick="toggleMon()" style="position:absolute; bottom:0; width:100%; height:40px; background:#111; color:#39ff14; border:none; border-top:2px solid #333; cursor:pointer; font-weight:bold; letter-spacing:5px;">SISTEMA DE CÂMERAS</button>
</div>

<script>
    let power, hour, monOpen, currentCam, gameActive, anims;

    function resetGame() {
        power = 100; hour = 0; monOpen = false; currentCam = '1A'; gameActive = true;
        anims = { 
            Bonnie: { pos: '1A' }, 
            Chica: { pos: '1A' }, 
            Freddy: { pos: '1A' }, 
            Foxy: { stage: 0 } 
        };
        document.getElementById('jumpscare').style.display = 'none';
        document.getElementById('monitor').style.display = 'none';
        document.getElementById('door-L').classList.remove('closed');
        document.getElementById('door-R').classList.remove('closed');
        document.getElementById('clock').innerText = "12";
        updateCams();
    }

    function toggleMon() {
        if(!gameActive) return;
        monOpen = !monOpen;
        document.getElementById('monitor').style.display = monOpen ? 'block' : 'none';
        updateCams();
    }

    function toggleDoor(s) { if(gameActive) document.getElementById('door-'+s).classList.toggle('closed'); }
    function useLight(s) {
        if(!gameActive) return;
        let l = document.getElementById('light-'+s);
        l.style.opacity = (l.style.opacity === "1") ? "0" : "1";
    }

    function setCam(id, name) {
        currentCam = id;
        document.getElementById('cam-name').innerText = "CAM " + id + " - " + name;
        updateCams();
    }

    function updateCams() {
        const content = document.getElementById('cam-content');
        const kitch = document.getElementById('kitchen-audio');
        const status = document.getElementById('cam-status');
        content.innerHTML = ""; kitch.style.display = "none";

        if(currentCam === '1A') {
            if(anims.Bonnie.pos === '1A') content.innerHTML += "🐰";
            if(anims.Chica.pos === '1A') content.innerHTML += "🐥";
            if(anims.Freddy.pos === '1A') content.innerHTML += "🐻";
        } else if(currentCam === '1C') {
            const stages = ["ESCONDIDO", "OBSERVANDO", "SAINDO", "CORRENDO!"];
            status.innerText = "FOXY: " + stages[anims.Foxy.stage];
            content.innerHTML = (anims.Foxy.stage < 3) ? "🦊" : "💨";
        } else if(currentCam === '6') {
            status.innerText = "SEM VÍDEO - SENSOR DE SOM";
            if(anims.Chica.pos === '6') kitch.style.display = "block";
        } else if(currentCam === '2A' && anims.Bonnie.pos === '2A') content.innerHTML = "🐰";
        else if(currentCam === '4A' && (anims.Chica.pos === '4A' || anims.Freddy.pos === '4A')) {
            if(anims.Chica.pos === '4A') content.innerHTML += "🐥";
            if(anims.Freddy.pos === '4A') content.innerHTML += "🐻";
        }
    }

    // IA DE MOVIMENTAÇÃO
    setInterval(() => {
        if(!gameActive) return;

        // Bonnie (Esquerda)
        if(Math.random() > 0.6) {
            if(anims.Bonnie.pos === '1A') anims.Bonnie.pos = '2A';
            else if(anims.Bonnie.pos === '2A') anims.Bonnie.pos = 'OFFICE';
        }
        // Chica (Direita)
        if(Math.random() > 0.6) {
            if(anims.Chica.pos === '1A') anims.Chica.pos = '6';
            else if(anims.Chica.pos === '6') anims.Chica.pos = '4A';
            else if(anims.Chica.pos === '4A') anims.Chica.pos = 'OFFICE';
        }
        // Freddy
        if(Math.random() > 0.8 && anims.Freddy.pos === '1A') anims.Freddy.pos = '4A';
        else if(Math.random() > 0.7 && anims.Freddy.pos === '4A') anims.Freddy.pos = 'OFFICE';

        // Foxy
        if(!monOpen || currentCam !== '1C') { if(Math.random() > 0.85) anims.Foxy.stage++; }

        checkStatus();
        if(monOpen) updateCams();
    }, 4500);

    function checkStatus() {
        if(anims.Bonnie.pos === 'OFFICE' && !document.getElementById('door-L').classList.contains('closed')) kill('🐰');
        if((anims.Chica.pos === 'OFFICE' || anims.Freddy.pos === 'OFFICE') && !document.getElementById('door-R').classList.contains('closed')) kill('🐻');
        if(anims.Foxy.stage > 3) {
            if(!document.getElementById('door-L').classList.contains('closed')) kill('🦊');
            else { anims.Foxy.stage = 0; power -= 6; }
        }

        const log = document.getElementById('pc-log');
        if(anims.Bonnie.pos === 'OFFICE' || anims.Chica.pos === 'OFFICE' || anims.Freddy.pos === 'OFFICE') {
            log.innerHTML = "<span style='color:red;'>ALERTA!<br>INTRUSO NA PORTA</span>";
        } else {
            log.innerHTML = "SCANNER ATIVO<br>AGUARDANDO...";
        }
    }

    function kill(e) {
        gameActive = false;
        document.getElementById('scare-emoji').innerText = e;
        document.getElementById('jumpscare').style.display = 'flex';
    }

    // LOOP DE ENERGIA E HORA
    setInterval(() => {
        if(!gameActive) return;
        let drain = 0.08;
        if(document.getElementById('door-L').classList.contains('closed')) drain += 0.2;
        if(document.getElementById('door-R').classList.contains('closed')) drain += 0.2;
        if(monOpen) drain += 0.1;
        power -= drain;
        document.getElementById('power').innerText = Math.max(0, Math.floor(power));
        if(power <= 0) kill('🐻');
    }, 1000);

    resetGame();
</script>
</body>
</html>
