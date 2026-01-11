<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>SYSTEM COMPROMISED - CRITICAL BREACH</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-user-select: none;
            -moz-user-select: none;
            -ms-user-select: none;
            user-select: none;
            -webkit-touch-callout: none;
            -webkit-tap-highlight-color: transparent;
        }

        html, body {
            width: 100%;
            height: 100%;
            overflow: hidden;
            background: #000;
            font-family: 'Courier New', monospace;
            position: fixed;
            touch-action: none;
        }

        .device-frame {
            width: 100vw;
            height: 100vh;
            background: #0a0a0a;
            position: relative;
            border: 15px solid #000;
            border-radius: 50px;
            box-shadow: 
                0 0 50px #f00,
                inset 0 0 100px rgba(255, 0, 0, 0.1);
            overflow: hidden;
        }

        .status-bar {
            height: 45px;
            background: linear-gradient(to bottom, #111, #000);
            border-bottom: 2px solid #f00;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 25px;
            color: #f00;
            font-size: 13px;
            letter-spacing: 2px;
            text-shadow: 0 0 10px #f00;
        }

        .time-display {
            font-weight: bold;
            animation: timeFlicker 3s infinite;
        }

        @keyframes timeFlicker {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.3; }
        }

        .signal-indicator {
            display: flex;
            align-items: center;
            gap: 4px;
        }

        .signal-bar {
            width: 4px;
            background: #f00;
            border-radius: 2px;
            animation: signalPulse 1s infinite;
        }

        .signal-bar:nth-child(1) { height: 6px; animation-delay: 0.1s; }
        .signal-bar:nth-child(2) { height: 10px; animation-delay: 0.2s; }
        .signal-bar:nth-child(3) { height: 14px; animation-delay: 0.3s; }
        .signal-bar:nth-child(4) { height: 18px; animation-delay: 0.4s; }

        @keyframes signalPulse {
            0%, 100% { opacity: 0.3; }
            50% { opacity: 1; }
        }

        .main-content {
            height: calc(100% - 45px);
            position: relative;
        }

        /* HACK OVERLAY */
        .hack-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: repeating-linear-gradient(
                0deg,
                rgba(255, 0, 0, 0.1) 0px,
                rgba(255, 0, 0, 0.1) 2px,
                transparent 2px,
                transparent 4px
            );
            z-index: 1000;
            pointer-events: none;
            animation: scan 3s linear infinite;
        }

        @keyframes scan {
            0% { background-position: 0 0; }
            100% { background-position: 0 40px; }
        }

        /* MATRIX RAIN */
        .matrix-rain {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            opacity: 0.4;
            z-index: 1;
        }

        /* TERMINAL */
        .terminal {
            position: absolute;
            top: 60px;
            left: 30px;
            right: 30px;
            bottom: 120px;
            background: rgba(10, 0, 0, 0.9);
            border: 3px solid #f00;
            border-radius: 15px;
            padding: 25px;
            overflow-y: auto;
            font-family: 'Courier New', monospace;
            color: #0f0;
            font-size: 15px;
            line-height: 1.6;
            box-shadow: 
                0 0 50px rgba(255, 0, 0, 0.3),
                inset 0 0 50px rgba(0, 255, 0, 0.1);
            text-shadow: 0 0 8px #0f0;
            z-index: 100;
        }

        .terminal-line {
            margin-bottom: 8px;
            animation: type 0.05s steps(40, end);
        }

        @keyframes type {
            from { width: 0; }
            to { width: 100%; }
        }

        .prompt { color: #0f0; font-weight: bold; }
        .command { color: #0ff; }
        .output { color: #f0f; }
        .error { color: #f00; animation: blink 0.5s infinite; }

        @keyframes blink {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.2; }
        }

        /* WARNING MESSAGE */
        .warning-message {
            position: absolute;
            bottom: 60px;
            left: 30px;
            right: 30px;
            background: rgba(255, 0, 0, 0.3);
            border: 3px solid #f00;
            border-radius: 15px;
            padding: 20px;
            text-align: center;
            color: #f00;
            font-weight: bold;
            font-size: 18px;
            animation: warningPulse 1s infinite;
            z-index: 1001;
            backdrop-filter: blur(5px);
        }

        @keyframes warningPulse {
            0% { 
                box-shadow: 0 0 20px rgba(255, 0, 0, 0.7);
                transform: scale(1);
            }
            50% { 
                box-shadow: 0 0 40px rgba(255, 0, 0, 1);
                transform: scale(1.02);
            }
            100% { 
                box-shadow: 0 0 20px rgba(255, 0, 0, 0.7);
                transform: scale(1);
            }
        }

        /* LOCK SCREEN */
        .lock-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.98);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 2000;
        }

        .lock-icon {
            width: 120px;
            height: 120px;
            background: radial-gradient(circle, #f00, #800);
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            margin-bottom: 40px;
            animation: lockShake 0.3s infinite;
            box-shadow: 0 0 80px rgba(255, 0, 0, 0.8);
        }

        @keyframes lockShake {
            0%, 100% { transform: rotate(0deg); }
            25% { transform: rotate(-5deg); }
            75% { transform: rotate(5deg); }
        }

        .lock-text {
            color: #f00;
            font-size: 32px;
            font-weight: bold;
            text-align: center;
            margin-bottom: 20px;
            text-shadow: 0 0 20px #f00;
            animation: textGlitch 2s infinite;
        }

        @keyframes textGlitch {
            0%, 100% { 
                text-shadow: 2px 2px 0 #0f0, -2px -2px 0 #00f;
            }
            50% { 
                text-shadow: -2px -2px 0 #0f0, 2px 2px 0 #00f;
            }
        }

        /* HACKER FACE */
        .hacker-face {
            position: absolute;
            width: 250px;
            height: 250px;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: rgba(0, 0, 0, 0.9);
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 1500;
            opacity: 0;
            transition: opacity 0.5s;
            border: 5px solid #f00;
            box-shadow: 0 0 100px rgba(255, 0, 0, 0.8);
        }

        .face-text {
            color: #0f0;
            font-size: 22px;
            text-align: center;
            padding: 30px;
            text-shadow: 0 0 10px #0f0;
        }

        /* SOUND INDICATOR */
        .sound-indicator {
            position: absolute;
            top: 15px;
            left: 15px;
            z-index: 3000;
            background: rgba(255, 0, 0, 0.8);
            padding: 8px 15px;
            border-radius: 10px;
            color: white;
            font-size: 14px;
            display: flex;
            align-items: center;
            gap: 8px;
            animation: soundPulse 2s infinite;
            border: 2px solid #fff;
        }

        @keyframes soundPulse {
            0%, 100% { 
                background: rgba(255, 0, 0, 0.8);
                transform: scale(1);
            }
            50% { 
                background: rgba(255, 100, 100, 1);
                transform: scale(1.05);
            }
        }

        /* SOUND WAVE VISUALIZER */
        .sound-wave {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 150px;
            pointer-events: none;
            z-index: 500;
            opacity: 0.5;
            background: linear-gradient(to top, 
                rgba(255, 0, 0, 0.4),
                rgba(255, 100, 0, 0.3),
                rgba(255, 200, 0, 0.2),
                transparent
            );
        }

        .wave-bar {
            position: absolute;
            bottom: 0;
            width: 10px;
            background: linear-gradient(to top, #f00, #ff0);
            border-radius: 5px 5px 0 0;
            animation: waveMove 1s ease-in-out infinite alternate;
        }

        @keyframes waveMove {
            from { height: 10px; }
            to { height: 150px; }
        }

        /* BLOOD DRIP EFFECT */
        .blood-drip {
            position: absolute;
            top: -50px;
            width: 3px;
            background: linear-gradient(to bottom, #f00, transparent);
            animation: drip 3s linear infinite;
            z-index: 50;
        }

        @keyframes drip {
            0% {
                top: -50px;
                opacity: 1;
            }
            90% {
                opacity: 1;
            }
            100% {
                top: 100vh;
                opacity: 0;
            }
        }

        /* EMERGENCY FLASHER */
        .emergency-flasher {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: #f00;
            z-index: 10;
            opacity: 0;
            pointer-events: none;
        }

        /* BUTTONS (DISABLED) */
        .fake-buttons {
            position: absolute;
            bottom: 25px;
            left: 0;
            right: 0;
            display: flex;
            justify-content: center;
            gap: 15px;
            z-index: 1002;
        }

        .fake-button {
            padding: 15px 30px;
            background: linear-gradient(to bottom, #333, #111);
            border: 3px solid #666;
            border-radius: 25px;
            color: #888;
            font-weight: bold;
            font-size: 16px;
            cursor: not-allowed;
            opacity: 0.7;
            text-shadow: 0 0 5px #000;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.5);
        }

        /* SKULL ANIMATION */
        .skull-animation {
            position: absolute;
            width: 100px;
            height: 100px;
            z-index: 800;
            opacity: 0;
            animation: skullFloat 10s linear infinite;
        }

        @keyframes skullFloat {
            0% {
                transform: translateY(100vh) rotate(0deg);
                opacity: 0;
            }
            10% {
                opacity: 0.7;
            }
            90% {
                opacity: 0.7;
            }
            100% {
                transform: translateY(-100px) rotate(360deg);
                opacity: 0;
            }
        }

        /* CAMERA INDICATOR */
        .camera-active {
            position: absolute;
            top: 20px;
            right: 20px;
            width: 25px;
            height: 25px;
            background: #f00;
            border-radius: 50%;
            animation: cameraActive 1s infinite;
            z-index: 2001;
            box-shadow: 0 0 20px #f00;
        }

        @keyframes cameraActive {
            0%, 100% { 
                box-shadow: 0 0 20px #f00;
                transform: scale(1);
            }
            50% { 
                box-shadow: 0 0 40px #f00;
                transform: scale(1.2);
            }
        }
    </style>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
</head>
<body>
    <div class="device-frame">
        <div class="status-bar">
            <div class="time-display" id="currentTime">00:00</div>
            <div class="signal-indicator">
                <div class="signal-bar"></div>
                <div class="signal-bar"></div>
                <div class="signal-bar"></div>
                <div class="signal-bar"></div>
                <span style="margin-left: 10px; color: #f00;">COMPROMISED</span>
            </div>
        </div>

        <div class="main-content">
            <div class="hack-overlay"></div>
            <div class="matrix-rain" id="matrixRain"></div>
            <div class="emergency-flasher" id="flasher"></div>
            
            <div class="sound-indicator" id="soundIndicator">
                <i class="fas fa-volume-up"></i>
                <span>AUDIO LEVEL: CRITICAL</span>
            </div>

            <div class="sound-wave" id="soundWave"></div>

            <div class="terminal" id="terminal">
                <div class="terminal-line">
                    <span class="prompt">root@device:~#</span> 
                    <span class="command">system_status --full</span>
                </div>
                <div class="terminal-line output">[!] SYSTEM INTEGRITY: 0%</div>
                <div class="terminal-line output">[!] SECURITY BREACH: CRITICAL</div>
                <div class="terminal-line output">[!] REMOTE ACCESS: ACTIVE</div>
                
                <div class="terminal-line">
                    <span class="prompt">root@device:~#</span> 
                    <span class="command">extract_data --all --encrypted</span>
                </div>
                <div class="terminal-line output">[EXTRACTING] Banking credentials... ✓</div>
                <div class="terminal-line output">[EXTRACTING] Private photos... ✓</div>
                <div class="terminal-line output">[EXTRACTING] Location history... ✓</div>
                <div class="terminal-line output">[EXTRACTING] Call logs... ✓</div>
                <div class="terminal-line output">[EXTRACTING] Messages... ✓</div>
                
                <div class="terminal-line">
                    <span class="prompt">root@device:~#</span> 
                    <span class="command">activate_surveillance --full</span>
                </div>
                <div class="terminal-line output">[ACTIVATED] Front camera: STREAMING</div>
                <div class="terminal-line output">[ACTIVATED] Microphone: LISTENING</div>
                <div class="terminal-line output">[ACTIVATED] GPS tracker: ACTIVE</div>
                
                <div class="terminal-line">
                    <span class="prompt">root@device:~#</span> 
                    <span class="command">initiate_lockdown --permanent</span>
                </div>
                <div class="terminal-line error">[CRITICAL] DEVICE LOCKED PERMANENTLY</div>
                <div class="terminal-line error">[WARNING] FACTORY RESET INITIATED</div>
                <div class="terminal-line error">[ALERT] ALL DATA WILL BE ERASED</div>
                
                <div class="terminal-line">
                    <span class="prompt">root@device:~#</span> 
                    <span class="command">play_audio --distress --loop</span>
                </div>
                <div class="terminal-line output">[AUDIO] Playing psychological distress sequence...</div>
            </div>

            <div class="warning-message">
                ⚠️ CRITICAL SYSTEM BREACH DETECTED ⚠️<br>
                <span style="font-size: 14px;">All controls disabled • Data extraction in progress • Surveillance active</span>
            </div>

            <div class="fake-buttons">
                <button class="fake-button">HOME</button>
                <button class="fake-button">BACK</button>
                <button class="fake-button">POWER</button>
                <button class="fake-button">VOLUME</button>
            </div>

            <div class="lock-overlay" id="lockScreen">
                <div class="lock-icon">
                    <i class="fas fa-skull-crossbones" style="font-size: 60px; color: white;"></i>
                </div>
                <div class="lock-text">SYSTEM COMPROMISED</div>
                <div style="color: #888; text-align: center; max-width: 80%; font-size: 16px;">
                    Device has been seized by external entity<br>
                    All data is being extracted and uploaded<br>
                    Surveillance systems are active<br>
                    Escape attempt: IMPOSSIBLE<br><br>
                    <span style="color: #f00;">Initializing self-destruct sequence...</span>
                </div>
            </div>

            <div class="hacker-face" id="hackerFace">
                <div class="face-text">
                    WE SEE EVERYTHING<br>
                    WE HEAR EVERYTHING<br>
