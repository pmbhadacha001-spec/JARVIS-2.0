<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JARVIS AI Interface</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background-color: #050811;
            color: #00f0ff;
            font-family: 'Courier New', Courier, monospace;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            overflow: hidden;
        }

        h1 {
            font-size: 2rem;
            margin-bottom: 10px;
            text-shadow: 0 0 10px #00f0ff;
            letter-spacing: 3px;
        }

        /* JARVIS નું એનિમેશન મોઢું / આંખ */
        .jarvis-face {
            position: relative;
            width: 250px;
            height: 250px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 30px;
        }

        .ring {
            position: absolute;
            border-radius: 50%;
            border: 3px solid transparent;
            border-top: 3px solid #00f0ff;
            border-bottom: 3px solid #00f0ff;
            animation: rotate 4s linear infinite;
        }

        .ring-1 { width: 240px; height: 240px; animation-duration: 3s; }
        .ring-2 { width: 190px; height: 190px; animation-duration: 5s; animation-direction: reverse; border-top-color: #0055ff; border-bottom-color: #0055ff; }
        .ring-3 { width: 140px; height: 140px; animation-duration: 2s; }

        /* વચગાળાનો લાઈવ ગ્લોઇંગ કોર (Core) જે બોલતી વખતે મોટો થશે */
        .core {
            width: 70px;
            height: 70px;
            background: radial-gradient(circle, #ffffff 10%, #00f0ff 60%, transparent 100%);
            border-radius: 50%;
            box-shadow: 0 0 30px #00f0ff;
            transition: all 0.2s ease;
        }

        /* જ્યારે જાર્વિસ બોલશે ત્યારે આ ક્લાસ એક્ટિવ થશે */
        .speaking {
            animation: pulse 0.4s infinite alternate;
        }

        /* કંટ્રોલ પેનલ */
        .controls {
            text-align: center;
            z-index: 10;
        }

        .btn {
            background: transparent;
            color: #00f0ff;
            border: 2px solid #00f0ff;
            padding: 12px 30px;
            font-size: 1.1rem;
            font-weight: bold;
            cursor: pointer;
            border-radius: 5px;
            box-shadow: 0 0 15px rgba(0, 240, 255, 0.3);
            transition: all 0.3s;
        }

        .btn:hover {
            background: #00f0ff;
            color: #050811;
            box-shadow: 0 0 25px #00f0ff;
        }

        #status {
            margin-top: 15px;
            font-size: 1rem;
            color: #88a8b8;
        }

        #chat-log {
            margin-top: 20px;
            max-width: 500px;
            text-align: center;
            font-style: italic;
            color: #ffffff;
        }

        /* Animations */
        @keyframes rotate {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        @keyframes pulse {
            0% { transform: scale(1); box-shadow: 0 0 30px #00f0ff; }
            100% { transform: scale(1.4); box-shadow: 0 0 60px #00f0ff, 0 0 100px #0055ff; }
        }
    </style>
</head>
<body>

    <h1>JARVIS ACTIVE</h1>

    <!-- જાર્વિસનું ગોળ ફરતું આયર્નમેન જેવું ફેસ એનિમેશન -->
    <div class="jarvis-face">
        <div class="ring ring-1"></div>
        <div class="ring ring-2"></div>
        <div class="ring ring-3"></div>
        <div class="core" id="jarvisCore"></div>
    </div>

    <div class="controls">
        <button class="btn" onclick="startJarvis()">TALK TO JARVIS</button>
        <p id="status">Status: Sleeping... Click button to wake up.</p>
        <div id="chat-log"></div>
    </div>

    <script>
        // સ્પીચ રેકગ્નિશન (સાંભળવા માટે)
        const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
        
        if (!SpeechRecognition) {
            alert("તમારું બ્રાઉઝર આ સિસ્ટમને સપોર્ટ નથી કરતું. કૃપા કરીને Google Chrome વાપરો!");
        }

        const recognition = new SpeechRecognition();
        recognition.lang = 'en-US'; // જાર્વિસ ઇંગ્લિશ બહુ સરસ સમજે છે

        const statusText = document.getElementById('status');
        const chatLog = document.getElementById('chat-log');
        const jarvisCore = document.getElementById('jarvisCore');

        // જાર્વિસ ચાલુ કરવાની ફંક્શન
        function startJarvis() {
            recognition.start();
            statusText.innerText = "Status: Listening... Speak now!";
            jarvisCore.style.boxShadow = "0 0 40px #ff0055"; // સાંભળતી વખતે કલર બદલાશે
        }

        // જ્યારે આપણે બોલી રહીએ ત્યારે
        recognition.onresult = function(event) {
            const resultIndex = event.resultIndex;
            const userText = event.results[resultIndex][0].transcript.toLowerCase();
            
            chatLog.innerHTML = `<b>You:</b> "${userText}"`;
            processCommand(userText);
        };

        // આપણી વાત સાંભળીને જાર્વિસ શું જવાબ આપશે તે નક્કી કરવું
        function processCommand(command) {
            statusText.innerText = "Status: Thinking...";
            let reply = "I am not sure I understand that, sir. But I am learning.";

            if (command.includes('hello') || command.includes('hey')) {
                reply = "Hello Sir! JARVIS here. How can I help you today?";
            } else if (command.includes('how are you')) {
                reply = "All systems are functioning perfectly, Sir. Thank you for asking.";
            } else if (command.includes('name')) {
                reply = "My name is JARVIS, your virtual artificial intelligence assistant.";
            } else if (command.includes('time')) {
                const now = new Date();
                reply = `The current time is ${now.getHours()} hours and ${now.getMinutes()} minutes, sir.`;
            } else if (command.includes('bye') || command.includes('sleep')) {
                reply = "Goodbye Sir. Going offline now.";
            }

            speak(reply);
        }

        // જાર્વિસને બોલાવવા માટે (Voice Output)
        function speak(text) {
            const utterance = new SpeechSynthesisUtterance(text);
            utterance.pitch = 0.9; // જાર્વિસ જેવો ભારે અવાજ કરવા માટે
            utterance.rate = 1.0;

            // જ્યારે જાર્વિસ બોલવાનું શરૂ કરે ત્યારે એનિમેશન મોટું-નાનું (Pulse) થશે
            utterance.onstart = function() {
                statusText.innerText = "Status: Speaking...";
                jarvisCore.classList.add('speaking');
            };

            // બોલવાનું પૂરું થાય એટલે એનિમેશન નોર્મલ થઈ જશે
            utterance.onend = function() {
                statusText.innerText = "Status: Ready.";
                jarvisCore.classList.remove('speaking');
                jarvisCore.style.boxShadow = "0 0 30px #00f0ff";
            };

            window.speechSynthesis.speak(utterance);
            chatLog.innerHTML += `<br><span style="color:#00ffcc"><b>JARVIS:</b> "${text}"</span>`;
        }
    </script>
</body>
</html>
