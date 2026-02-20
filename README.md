<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Avelar VIP - Particle Edition</title>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=Rajdhani:wght@300;500;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    
    <style>
        :root {
            --neon-blue: #00d2ff;
            --neon-glow: 0 0 15px rgba(0, 210, 255, 0.7);
            --bg-dark: #020205;
            --glass: rgba(10, 10, 20, 0.95);
        }

        body, html {
            margin: 0; padding: 0; width: 100%; height: 100%;
            background-color: var(--bg-dark);
            font-family: 'Rajdhani', sans-serif;
            color: white; display: flex; justify-content: center; align-items: center;
            overflow: hidden;
        }

        /* --- BACKGROUND DE PARTÍCULAS --- */
        #particles-js {
            position: fixed;
            top: 0; left: 0;
            width: 100vw; height: 100vh;
            z-index: 1; /* Atrás de tudo */
            pointer-events: none;
        }

        /* Garante que o conteúdo fique acima das partículas */
        #login-screen, #main-panel {
            position: relative;
            z-index: 10;
        }

        /* --- TELA DE LOGIN --- */
        #login-screen { text-align: center; }
        .login-box {
            background: var(--glass); padding: 40px; border-radius: 25px;
            border: 1px solid var(--neon-blue); box-shadow: var(--neon-glow); width: 320px;
            backdrop-filter: blur(10px);
        }
        .login-box h2 { font-family: 'Orbitron'; color: var(--neon-blue); text-shadow: var(--neon-glow); margin-bottom: 10px; }
        .login-box input {
            width: 90%; padding: 12px; margin: 20px 0;
            background: rgba(255,255,255,0.05); border: 1px solid #333;
            border-radius: 10px; color: white; text-align: center; outline: none;
        }
        .login-footer {
            margin-top: 20px; font-family: 'Orbitron'; color: var(--neon-blue);
            text-shadow: var(--neon-glow); font-size: 14px; font-weight: bold; letter-spacing: 2px;
        }

        /* --- PAINEL PRINCIPAL --- */
        #main-panel {
            display: none; width: 420px; height: 620px;
            background: var(--glass); border-radius: 30px;
            border: 1px solid var(--neon-blue); box-shadow: var(--neon-glow);
            flex-direction: row; overflow: hidden; backdrop-filter: blur(15px);
        }

        .sidebar {
            width: 75px; background: rgba(0,0,0,0.5);
            display: flex; flex-direction: column; align-items: center;
            padding-top: 20px; border-right: 1px solid rgba(0, 210, 255, 0.1);
        }
        .side-item {
            width: 50px; height: 50px; margin-bottom: 15px;
            display: flex; justify-content: center; align-items: center;
            border-radius: 12px; cursor: pointer; transition: 0.3s; color: #444; font-size: 20px;
        }
        .side-item.active { background: var(--neon-blue); color: #000; box-shadow: var(--neon-glow); }

        .content { flex: 1; padding: 25px; position: relative; overflow-y: auto; }
        .tab-content { display: none; animation: fadeIn 0.4s ease; }
        .tab-content.active { display: block; }
        @keyframes fadeIn { from {opacity: 0; transform: translateY(10px);} to {opacity: 1; transform: translateY(0);} }

        .header-tab { display: flex; align-items: center; gap: 15px; margin-bottom: 20px; }
        .tab-icon { 
            width: 45px; height: 45px; border: 1px solid var(--neon-blue);
            border-radius: 12px; display: flex; justify-content: center; align-items: center;
            font-size: 20px; color: var(--neon-blue);
        }

        .option-card {
            background: rgba(255,255,255,0.03); padding: 12px;
            border-radius: 12px; border: 1px solid rgba(255,255,255,0.05);
            display: flex; justify-content: space-between; align-items: center;
            margin-bottom: 8px; font-size: 14px;
        }

        .btn-action {
            width: 100%; padding: 12px; background: var(--neon-blue); border: none;
            border-radius: 10px; color: #000; font-weight: bold; cursor: pointer;
            font-family: 'Orbitron'; margin-top: 10px; transition: 0.3s;
        }

        .log-screen {
            width: 95%; height: 110px; background: #000; border: 1px solid #222;
            border-radius: 10px; margin-top: 15px; padding: 10px;
            font-family: 'Courier New', monospace; font-size: 11px; color: var(--neon-blue);
            overflow-y: auto; white-space: pre-wrap;
        }

        .progress-container { width: 100%; background: #111; border-radius: 10px; height: 8px; margin: 10px 0; display: none; overflow: hidden; }
        .progress-bar { width: 0%; height: 100%; background: var(--neon-blue); box-shadow: var(--neon-glow); transition: width 0.1s; }

        .footer-fixed { position: absolute; bottom: 15px; left: 0; width: 100%; text-align: center; }
        .dev-neon { font-family: 'Orbitron'; font-size: 12px; color: var(--neon-blue); text-shadow: var(--neon-glow); font-weight: bold; }

        .switch { position: relative; width: 40px; height: 20px; }
        .switch input { display: none; }
        .slider { position: absolute; cursor: pointer; top: 0; left: 0; right: 0; bottom: 0; background: #333; border-radius: 20px; transition: .4s; }
        .slider:before { position: absolute; content: ""; height: 14px; width: 14px; left: 3px; bottom: 3px; background: white; border-radius: 50%; transition: .4s; }
        input:checked + .slider { background: var(--neon-blue); }
        input:checked + .slider:before { transform: translateX(20px); }
    </style>
</head>
<body>

    <canvas id="particles-js"></canvas>

    <div id="login-screen">
        <div class="login-box">
            <h2>AVELAR LOGIN</h2>
            <input type="password" id="key-input" placeholder="SUA CHAVE VIP">
            <button class="btn-action" onclick="verifyKey()">ENTRAR</button>
            <div class="login-footer">DESENVOLVIDO POR @AVELAR</div>
        </div>
    </div>

    <div id="main-panel">
        <div class="sidebar">
            <div class="side-item active" onclick="openTab(event, 'aim-tab')"><i class="fa-solid fa-crosshairs"></i></div>
            <div class="side-item" onclick="openTab(event, 'weapon-tab')"><i class="fa-solid fa-gun"></i></div>
            <div class="side-item" onclick="openTab(event, 'opt-tab')"><i class="fa-solid fa-gauge-high"></i></div>
            <div class="side-item" onclick="openTab(event, 'inject-tab')"><i class="fa-solid fa-wand-magic-sparkles"></i></div>
        </div>

        <div class="content">
            <div id="aim-tab" class="tab-content active">
                <div class="header-tab">
                    <div class="tab-icon"><i class="fa-solid fa-crosshairs"></i></div>
                    <div class="tab-info"><h2>AIMBOT</h2><p>Auxílio de Mira</p></div>
                </div>
                <div class="option-card"><span>Auxílio Aimbot</span><label class="switch"><input type="checkbox" onchange="addLog('Aimbot', this.checked)"><span class="slider"></span></label></div>
                <div class="option-card"><span>Aimbot Cabeça</span><label class="switch"><input type="checkbox" onchange="addLog('Mira Cabeça', this.checked)"><span class="slider"></span></label></div>
                <div class="option-card"><span>Melhor Mira (Auto)</span><label class="switch"><input type="checkbox" onchange="addLog('Auto Mira', this.checked)"><span class="slider"></span></label></div>
            </div>

            <div id="weapon-tab" class="tab-content">
                <div class="header-tab">
                    <div class="tab-icon"><i class="fa-solid fa-gun"></i></div>
                    <div class="tab-info"><h2>ARMA</h2><p>Ajustes de Tiro</p></div>
                </div>
                <div class="option-card"><span>No Recoil</span><label class="switch"><input type="checkbox" onchange="addLog('Sem Recuo', this.checked)"><span class="slider"></span></label></div>
                <div class="option-card"><span>Aumentar Precisão</span><label class="switch"><input type="checkbox" onchange="addLog('Precisão', this.checked)"><span class="slider"></span></label></div>
            </div>

            <div id="opt-tab" class="tab-content">
                <div class="header-tab">
                    <div class="tab-icon"><i class="fa-solid fa-gauge-high"></i></div>
                    <div class="tab-info"><h2>OTIMIZAÇÃO</h2><p>Performance</p></div>
                </div>
                <div class="option-card"><span>120 FPS</span><label class="switch"><input type="checkbox" onchange="addLog('120 FPS', this.checked)"><span class="slider"></span></label></div>
                <div class="option-card"><span>120 HZ</span><label class="switch"><input type="checkbox" onchange="addLog('120 HZ', this.checked)"><span class="slider"></span></label></div>
                <div class="option-card"><span>Eliminar Pixels Mortos</span><label class="switch"><input type="checkbox" onchange="addLog('Fix Pixels', this.checked)"><span class="slider"></span></label></div>
                <div class="option-card"><span>Tela Calibrada</span><label class="switch"><input type="checkbox" onchange="addLog('Calibração', this.checked)"><span class="slider"></span></label></div>
                <button class="btn-action" id="btn-opt" onclick="runOpt()">INJETAR OTIMIZAÇÃO</button>
                <div class="progress-container" id="p-cont"><div class="progress-bar" id="p-bar"></div></div>
                <p id="opt-msg" style="display:none; color:#00ff88; text-align:center; font-size:12px; margin-top:5px;">OTIMIZAÇÃO INJETADA!</p>
            </div>

            <div id="inject-tab" class="tab-content">
                <div class="header-tab">
                    <div class="tab-icon"><i class="fa-solid fa-wand-magic-sparkles"></i></div>
                    <div class="tab-info"><h2>INJEÇÃO</h2><p>Status do Sistema</p></div>
                </div>
                <button class="btn-action" onclick="abrirJogo('normal')">INJETAR FF NORMAL</button>
                <button class="btn-action" style="background:#111; color:white; border:1px solid var(--neon-blue)" onclick="abrirJogo('max')">INJETAR FF MAX</button>
                <div class="log-screen" id="log-box">> Aguardando comandos...</div>
            </div>

            <div class="footer-fixed">
                <div class="dev-neon">DESENVOLVIDO POR @AVELAR</div>
            </div>
        </div>
    </div>

    <script>
        /* --- SISTEMA DE PARTÍCULAS (CORRIGIDO) --- */
        const canvas = document.getElementById('particles-js');
        const ctx = canvas.getContext('2d');
        let particlesArray = [];

        function resizeCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
            init();
        }

        window.addEventListener('resize', resizeCanvas);

        class Particle {
            constructor() {
                this.x = Math.random() * canvas.width;
                this.y = Math.random() * canvas.height;
                this.size = Math.random() * 3 + 1;
                this.speedX = Math.random() * 1 - 0.5;
                this.speedY = Math.random() * 1 - 0.5;
            }
            update() {
                this.x += this.speedX;
                this.y += this.speedY;
                if (this.x > canvas.width) this.x = 0;
                else if (this.x < 0) this.x = canvas.width;
                if (this.y > canvas.height) this.y = 0;
                else if (this.y < 0) this.y = canvas.height;
            }
            draw() {
                ctx.fillStyle = '#00d2ff';
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
                ctx.fill();
            }
        }

        function init() {
            particlesArray = [];
            for (let i = 0; i < 100; i++) {
                particlesArray.push(new Particle());
            }
        }

        function animate() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            for (let i = 0; i < particlesArray.length; i++) {
                particlesArray[i].update();
                particlesArray[i].draw();
            }
            requestAnimationFrame(animate);
        }

        // Inicia o canvas
        resizeCanvas();
        animate();

        /* --- LÓGICA DO PAINEL --- */
        function verifyKey() {
            if(document.getElementById('key-input').value === "Avelar-Vip00100") {
                document.getElementById('login-screen').style.display = 'none';
                document.getElementById('main-panel').style.display = 'flex';
            }
        }

        function openTab(evt, tabName) {
            let i, content, items;
            content = document.getElementsByClassName("tab-content");
            for (i = 0; i < content.length; i++) content[i].style.display = "none";
            items = document.getElementsByClassName("side-item");
            for (i = 0; i < items.length; i++) items[i].classList.remove("active");
            document.getElementById(tabName).style.display = "block";
            evt.currentTarget.classList.add("active");
        }

        function addLog(msg, active) {
            const box = document.getElementById('log-box');
            const time = new Date().toLocaleTimeString();
            let status = active ? "ATIVADO" : "DESATIVADO";
            box.innerHTML += `\n[${time}] ${msg}: ${status}`;
            box.scrollTop = box.scrollHeight;
        }

        function runOpt() {
            const btn = document.getElementById('btn-opt');
            const cont = document.getElementById('p-cont');
            const bar = document.getElementById('p-bar');
            btn.style.display = 'none';
            cont.style.display = 'block';
            let w = 0;
            let timer = setInterval(() => {
                if(w >= 100) {
                    clearInterval(timer);
                    document.getElementById('opt-msg').style.display = 'block';
                    addLog('Otimização Completa', true);
                } else {
                    w++; bar.style.width = w + '%';
                }
            }, 25);
        }

        function abrirJogo(tipo) {
            addLog(`Injetando no FF ${tipo.toUpperCase()}...`, true);
            setTimeout(() => {
                addLog("Abrindo Jogo...", true);
                let uri = tipo === 'normal' ? "freefireth://" : "freefiremax://";
                window.location.href = uri;
                
                setTimeout(() => {
                    let packageID = tipo === 'normal' ? "com.dts.freefireth" : "com.dts.freefiremax";
                    window.location.href = `intent://#Intent;package=${packageID};scheme=android-app;end`;
                }, 1000);
            }, 1000);
        }
    </script>
</body>
</html>

