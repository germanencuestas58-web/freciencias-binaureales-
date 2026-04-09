<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Generador Binaural Terrestre</title>
    <style>
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background: #0f172a; color: #f8fafc; display: flex; flex-direction: column; align-items: center; justify-content: center; min-height: 100vh; margin: 0; }
        .card { background: #1e293b; padding: 30px; border-radius: 20px; box-shadow: 0 10px 25px rgba(0,0,0,0.3); text-align: center; width: 320px; }
        h2 { color: #38bdf8; margin-bottom: 20px; }
        select { width: 100%; padding: 12px; border-radius: 8px; background: #334155; color: white; border: 1px solid #475569; margin-bottom: 20px; font-size: 16px; cursor: pointer; }
        .btn-group { display: flex; gap: 10px; }
        button { flex: 1; padding: 12px; border-radius: 8px; border: none; font-weight: bold; cursor: pointer; transition: 0.2s; }
        .start { background: #10b981; color: white; }
        .start:hover { background: #059669; }
        .stop { background: #ef4444; color: white; }
        .stop:hover { background: #dc2626; }
        .status { margin-top: 20px; font-size: 14px; color: #94a3b8; }
        .earth-tag { color: #fbbf24; font-weight: bold; }
    </style>
</head>
<body>

    <div class="card">
        <h2>Binaural Beats</h2>
        
        <label style="display:block; margin-bottom: 10px; font-size: 14px;">Selecciona la frecuencia:</label>
        <select id="frequencySelect">
            <option value="40">Gamma (40Hz) - Enfoque Máximo</option>
            <option value="20">Beta (20Hz) - Actividad Mental</option>
            <option value="10">Alpha (10Hz) - Relajación Ligera</option>
            <option value="7.83">✨ Schumann (7.83Hz) - Tierra</option>
            <option value="6">Theta (6Hz) - Meditación Profunda</option>
            <option value="2">Delta (2Hz) - Sueño Reparador</option>
        </select>

        <div class="btn-group">
            <button class="start" onclick="startAudio()">Iniciar</button>
            <button class="stop" onclick="stopAudio()">Detener</button>
        </div>

        <div class="status" id="statusText">Sistema listo</div>
    </div>

    <script>
        let audioCtx;
        let leftOsc, rightOsc;
        let gainNode;

        function startAudio() {
            // Limpiar audio previo si existe
            if (audioCtx) {
                stopAudio();
            }

            audioCtx = new (window.AudioContext || window.webkitAudioContext)();
            const baseFreq = 200; // Una frecuencia base más baja para estados profundos
            const beat = parseFloat(document.getElementById('frequencySelect').value);

            // Crear Nodos
            leftOsc = audioCtx.createOscillator();
            rightOsc = audioCtx.createOscillator();
            const leftPanner = audioCtx.createStereoPanner();
            const rightPanner = audioCtx.createStereoPanner();
            gainNode = audioCtx.createGain();

            // Configuración Frecuencias
            leftOsc.frequency.setValueAtTime(baseFreq, audioCtx.currentTime);
            rightOsc.frequency.setValueAtTime(baseFreq + beat, audioCtx.currentTime);

            // Paneado Stereo
            leftPanner.pan.setValueAtTime(-1, audioCtx.currentTime);
            rightPanner.pan.setValueAtTime(1, audioCtx.currentTime);

            // Volumen suave para no lastimar
            gainNode.gain.setValueAtTime(0.15, audioCtx.currentTime);

            // Conexiones
            leftOsc.connect(leftPanner).connect(gainNode);
            rightOsc.connect(rightPanner).connect(gainNode);
            gainNode.connect(audioCtx.destination);

            leftOsc.start();
            rightOsc.start();

            let label = beat === 7.83 ? "Resonancia de Schumann (7.83Hz)" : `${beat}Hz`;
            document.getElementById('statusText').innerHTML = `Reproduciendo: <span class="earth-tag">${label}</span>`;
        }

        function stopAudio() {
            if (leftOsc) {
                leftOsc.stop();
                rightOsc.stop();
            }
            if (audioCtx) {
                audioCtx.close();
                audioCtx = null;
            }
            document.getElementById('statusText').innerText = "Sistema detenido";
        }
    </script>
</body>
</html>
