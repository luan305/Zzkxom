<!-- 
    X-SPLOIT MOBILE OVERLAY V4.0
    TARGET: com.dts.freefireth
    TYPE: INJECTOR ++ (ROOT/NON-ROOT)
-->
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>X-PAINEL ZZKXOM</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Rajdhani:wght@600&display=swap');
        
        * { box-sizing: border-box; user-select: none; }
        
        body { 
            background: transparent; 
            margin: 0; 
            overflow: hidden; 
            font-family: 'Rajdhani', sans-serif;
        }

        .floating-icon {
            position: fixed;
            top: 20px;
            left: 50%;
            transform: translateX(-50%);
            width: 45px;
            height: 45px;
            background: rgba(0,0,0,0.9);
            border: 2px solid #ff0000;
            border-radius: 12px;
            z-index: 9999;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #ff0000;
            box-shadow: 0 0 15px rgba(255, 0, 0, 0.5);
            cursor: pointer;
            animation: pulse 2s infinite;
        }
        
        @keyframes pulse {
            0% { box-shadow: 0 0 0 0 rgba(255, 0, 0, 0.5); }
            70% { box-shadow: 0 0 0 10px rgba(0,0,0,0); }
            100% { box-shadow: 0 0 0 0 rgba(0,0,0,0); }
        }

        .panel {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%) scale(0.9);
            width: 340px;
            background: rgba(15, 15, 15, 0.98);
            border: 1px solid #ff0000;
            box-shadow: 0 0 30px rgba(255, 0, 0, 0.5);
            color: white;
            padding: 0;
            border-radius: 16px;
            backdrop-filter: blur(15px);
            opacity: 0;
            visibility: hidden;
            transition: 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }

        .panel.open {
            opacity: 1;
            visibility: visible;
            transform: translate(-50%, -50%) scale(1);
        }

        .header {
            background: linear-gradient(90deg, rgba(0,0,0,0) 0%, #ff000022 50%, rgba(0,0,0,0) 100%);
            padding: 15px;
            border-bottom: 1px solid rgba(255,255,255,0.1);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .title { 
            font-weight: 900; 
            color: #ff0000; 
            letter-spacing: 3px;
            text-shadow: 0 0 10px rgba(255, 0, 0, 0.5);
            font-size: 18px;
        }

        .content {
            padding: 20px;
            max-height: 400px;
            overflow-y: auto;
        }

        .feature-group {
            margin-bottom: 20px;
        }

        .group-title {
            font-size: 11px;
            color: #ff0000;
            margin-bottom: 8px;
            font-weight: bold;
            text-transform: uppercase;
            letter-spacing: 1px;
            border-left: 3px solid #ff0000;
            padding-left: 8px;
        }

        .feature { 
            display: flex; 
            justify-content: space-between; 
            align-items: center;
            margin: 10px 0; 
            font-size: 15px;
            background: rgba(255,255,255,0.03);
            padding: 10px 12px;
            border-radius: 8px;
            border: 1px solid transparent;
            transition: 0.3s;
        }
        
        .feature:hover {
            border-color: #ff000044;
            background: rgba(255,255,255,0.05);
        }

        /* Custom Toggle Switch */
        .switch {
            position: relative;
            display: inline-block;
            width: 40px;
            height: 20px;
        }
        .switch input { opacity: 0; width: 0; height: 0; }
        .slider {
            position: absolute;
            cursor: pointer;
            top: 0; left: 0; right: 0; bottom: 0;
            background-color: #222;
            transition: .4s;
            border-radius: 20px;
            border: 1px solid #444;
        }
        .slider:before {
            position: absolute;
            content: "";
            height: 14px;
            width: 14px;
            left: 2px;
            bottom: 2px;
            background-color: #888;
            transition: .4s;
            border-radius: 50%;
        }
        input:checked + .slider { 
            background-color: #ff000022; 
            border-color: #ff0000;
        }
        input:checked + .slider:before { 
            transform: translateX(20px); 
            background-color: #ff0000;
            box-shadow: 0 0 10px #ff0000;
        }

        .btn-inject {
            width: 100%;
            background: linear-gradient(45deg, #ff0000aa, #ff0000);
            color: black;
            border: none;
            padding: 14px;
            font-weight: bold;
            font-family: inherit;
            margin-top: 15px;
            border-radius: 8px;
            text-transform: uppercase;
            cursor: pointer;
            box-shadow: 0 5px 20px rgba(255, 0, 0, 0.5)44;
            position: relative;
            overflow: hidden;
        }
        
        .btn-inject:after {
            content: '';
            position: absolute;
            top: 0; left: -100%;
            width: 100%; height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.4), transparent);
            animation: shimmer 3s infinite;
        }
        
        @keyframes shimmer {
            0% { left: -100%; }
            20% { left: 100%; }
            100% { left: 100%; }
        }
        
        .watermark {
            text-align: center;
            font-size: 9px;
            color: #444;
            margin-top: 15px;
            letter-spacing: 1px;
        }
    </style>
</head>
<body>
    <!-- Floating Toggle Icon -->
    <div class="floating-icon" onclick="toggleMenu()">
        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"></circle><path d="M12 8l4 4-4 4M8 12h8"></path></svg>
    </div>

    <div class="panel" id="panel">
        <div class="header">
            <span class="title">X-SPLOIT V4</span>
            <span style="font-size: 16px; color: #666; cursor: pointer;" onclick="toggleMenu()">✕</span>
        </div>
        
        <div class="content">
            <div class="feature-group">
                <div class="group-title">Combat</div>
                <div class="feature">
                    <span>Aimbot (Head)</span>
                    <label class="switch">
                        <input type="checkbox" checked>
                        <span class="slider"></span>
                    </label>
                </div>
                <div class="feature">
                    <span>Headshot 100%</span>
                     <label class="switch">
                        <input type="checkbox" checked>
                        <span class="slider"></span>
                    </label>
                </div>
                <div class="feature">
                    <span>Magic Bullet</span>
                     <label class="switch">
                        <input type="checkbox" checked>
                        <span class="slider"></span>
                    </label>
                </div>
                <div class="feature">
                    <span>Enemy Lag (Net)</span>
                     <label class="switch">
                        <input type="checkbox" checked>
                        <span class="slider"></span>
                    </label>
                </div>
            </div>

            <div class="feature-group">
                <div class="group-title">Visuals & Fun</div>
                <div class="feature">
                    <span>ESP Line</span>
                     <label class="switch">
                        <input type="checkbox" checked>
                        <span class="slider"></span>
                    </label>
                </div>
                <div class="feature">
                    <span>Ghost Mode</span>
                     <label class="switch">
                        <input type="checkbox" checked>
                        <span class="slider"></span>
                    </label>
                </div>
                <div class="feature">
                    <span>Teleport Car</span>
                     <label class="switch">
                        <input type="checkbox" checked>
                        <span class="slider"></span>
                    </label>
                </div>
                <div class="feature">
                    <span>Night Mode</span>
                     <label class="switch">
                        <input type="checkbox" checked>
                        <span class="slider"></span>
                    </label>
                </div>
            </div>

            <button class="btn-inject" onclick="inject()">INJECT MODULES</button>
            <div class="watermark">UID: 471529 | SECURITY: ACTIVE</div>
        </div>
    </div>

    <script>
        function toggleMenu() {
            document.getElementById('panel').classList.toggle('open');
        }

        function inject() {
            const btn = document.querySelector('.btn-inject');
            const originalText = btn.innerText;
            
            btn.innerText = "PROCESSING...";
            btn.style.opacity = "0.8";
            
            setTimeout(() => {
                btn.innerText = "INJECTED SUCCESSFULLY";
                btn.style.background = "#fff";
                btn.style.color = "black";
                
                // Simulate toast
                const toast = document.createElement('div');
                toast.style.position = 'fixed';
                toast.style.bottom = '30px';
                toast.style.left = '50%';
                toast.style.transform = 'translateX(-50%)';
                toast.style.background = 'rgba(0,0,0,0.9)';
                toast.style.color = '#ff0000';
                toast.style.padding = '12px 24px';
                toast.style.borderRadius = '30px';
                toast.style.border = '1px solid #ff0000';
                toast.style.boxShadow = '0 0 20px rgba(255, 0, 0, 0.5)';
                toast.innerText = 'X-SPLOIT: Cheats Activated!';
                toast.style.zIndex = '10000';
                toast.style.fontFamily = 'sans-serif';
                document.body.appendChild(toast);
                
                setTimeout(() => toast.remove(), 3000);
            }, 2000);
        }
    </script>
</body>
</html>
