<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>إعتراف حب لوالدتي</title>
    <!-- Load Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Load Inter font -->
    <link href="https://fonts.googleapis.com/css2?family=Almarai:wght@400;700&display=swap" rel="stylesheet">
    <style>
        /* Custom styles for the app */
        body {
            font-family: 'Almarai', sans-serif;
            margin: 0;
            overflow: hidden;
        }
        #background-container {
            /* Beautiful mountain background image */
            background-image: url('[https://placehold.co/1920x1080/0F2027/ffffff/png?text=Serene+Mountain+View](https://www.youm7.com/story/2019/12/30/%D9%85%D9%86-%D9%82%D9%85%D9%85-%D8%A7%D9%84%D8%AC%D8%A8%D8%A7%D9%84-%D9%84%D8%A3%D8%B3%D9%81%D9%84-%D8%A7%D9%84%D9%85%D9%8A%D8%A7%D9%87-7-%D9%81%D9%86%D8%A7%D8%AF%D9%82-%D8%B2%D8%AC%D8%A7%D8%AC%D9%8A%D8%A9-%D8%AA%D9%88%D9%81%D8%B1-%D9%85%D9%86%D8%A7%D8%B8%D8%B1/4566491)');
            background-size: cover;
            background-position: center;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        #fog-canvas {
            position: absolute;
            top: 0;
            left: 0;
            cursor: crosshair;
            touch-action: none; /* Prevents default browser actions like scrolling */
        }

        #message-overlay {
            position: absolute;
            text-align: center;
            color: white;
            opacity: 0;
            transition: opacity 1.5s ease-in-out;
            pointer-events: none; /* Allows clicks/touches to pass through */
            z-index: 10;
            /* Styling for the hidden message */
            text-shadow: 0 0 10px rgba(0,0,0,0.8);
            transform: scale(0.95);
            line-height: 1.2;
            padding: 1rem;
            max-width: 90%;
        }

        .show-message {
            opacity: 1 !important;
            transform: scale(1) !important;
            pointer-events: auto !important; /* Enable interaction after reveal */
        }

        /* Styling for the inspiration quote */
        #inspiration-quote {
            min-height: 4rem; /* Reserve space */
            transition: opacity 0.5s ease-in-out;
        }

        /* Tailwind Button Styling for better aesthetics */
        .action-button {
            @apply px-4 py-2 mt-4 mx-2 text-white font-bold rounded-full shadow-lg transition-all duration-300;
            @apply bg-pink-600 hover:bg-pink-700 active:ring-4 active:ring-pink-300 active:scale-95;
            display: inline-flex;
            align-items: center;
            justify-content: center;
        }
    </style>
</head>
<body>

    <div id="background-container">
        <!-- The hidden message revealed after wiping -->
        <div id="message-overlay" class="p-4 rounded-xl">
            <h1 id="main-confession" class="text-6xl font-extrabold md:text-8xl">أحبك ماما</h1>
            <p class="mt-4 text-2xl font-semibold">(I love you, Mom)</p>

            <!-- Action buttons visible after reveal -->
            <div id="action-buttons" class="mt-8 space-x-4 flex justify-center flex-wrap" style="opacity: 0; pointer-events: none; transition: opacity 1s;">
                <button id="tts-button" class="action-button">
                    <span class="mr-2">🗣️</span> تشغيل رسالة الحب
                </button>
                <button id="inspiration-button" class="action-button">
                    <span class="mr-2">✨</span> رسالة إلهام خاصة
                </button>
            </div>

            <!-- Space for the generated quote -->
            <div id="inspiration-quote" class="mt-8 text-xl font-medium italic text-yellow-300"></div>

        </div>
        
        <!-- The canvas layer for the interactive fog -->
        <canvas id="fog-canvas"></canvas>
    </div>

    <script>
        const canvas = document.getElementById('fog-canvas');
        const ctx = canvas.getContext('2d');
        const messageOverlay = document.getElementById('message-overlay');
        const actionButtons = document.getElementById('action-buttons');
        const inspirationQuoteDiv = document.getElementById('inspiration-quote');
        const ttsButton = document.getElementById('tts-button');
        const inspirationButton = document.getElementById('inspiration-button');
        
        let isWiping = false;
        const wipeRadius = 35; // Size of the 'finger/hand'
        let pixelsCleared = 0;
        let totalPixels = 0;
        const revealThreshold = 0.08; // 8% of the canvas needs to be cleared
        
        // --- Gemini API Configuration ---
        const API_KEY = ""; // Key is provided by Canvas runtime
        const TEXT_MODEL = "gemini-2.5-flash-preview-09-2025";
        const TTS_MODEL = "gemini-2.5-flash-preview-tts";

        // --- Utility Functions ---

        /**
         * @param {number} ms - The number of milliseconds to wait.
         * @returns {Promise<void>}
         */
        const sleep = (ms) => new Promise(resolve => setTimeout(resolve, ms));
        
        /**
         * Retries a fetch request with exponential backoff.
         * @param {string} url - The URL to fetch.
         * @param {object} options - Fetch options (method, headers, body).
         * @param {number} maxRetries - Maximum number of retries.
         * @returns {Promise<Response>}
         */
        async function fetchWithRetry(url, options, maxRetries = 3) {
            for (let i = 0; i < maxRetries; i++) {
                try {
                    const response = await fetch(url, options);
                    if (response.status !== 429) return response; // Success or non-rate-limit error
                } catch (error) {
                    console.error('Fetch attempt failed:', error);
                }
                const delay = Math.pow(2, i) * 1000 + Math.random() * 1000;
                await sleep(delay);
            }
            throw new Error("Failed to fetch data after multiple retries.");
        }

        // Function to handle canvas resizing (critical for responsiveness)
        function resizeCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
            
            // Redraw the initial fog layer
            drawFog();
            
            // Recalculate total pixels
            totalPixels = canvas.width * canvas.height;
            // Reset cleared pixels count
            pixelsCleared = 0; 
        }

        // Draws the initial semi-transparent fog layer
        function drawFog() {
            // Fill the canvas with a light, slightly bluish-white fog
            ctx.fillStyle = 'rgba(230, 240, 255, 0.9)'; 
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            
            // Set the composite operation to 'destination-out'. 
            // This means anything we draw now will erase the existing content on the canvas.
            ctx.globalCompositeOperation = 'destination-out';
        }
        
        // Checks the percentage of cleared pixels
        function checkRevealStatus() {
            // Get the image data from the canvas
            const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
            const data = imageData.data;
            let opaquePixels = 0;

            // Loop through the pixel data (4 bytes per pixel: R, G, B, A)
            // We only need to check the Alpha channel (index 3, 7, 11, ...)
            for (let i = 3; i < data.length; i += 4) {
                if (data[i] > 0) { // Check if the alpha channel is greater than 0 (i.e., still foggy)
                    opaquePixels++;
                }
            }

            pixelsCleared = totalPixels - opaquePixels;
            const percentageCleared = pixelsCleared / totalPixels;

            if (percentageCleared > revealThreshold) {
                // Time to reveal the message!
                revealMessage();
            }
        }

        function revealMessage() {
            // Stop tracking movements
            canvas.removeEventListener('mousedown', startWiping);
            canvas.removeEventListener('mousemove', wipeFog);
            canvas.removeEventListener('mouseup', stopWiping);
            canvas.removeEventListener('touchstart', startWiping);
            canvas.removeEventListener('touchmove', wipeFog);
            canvas.removeEventListener('touchend', stopWiping);
            canvas.removeEventListener('touchcancel', stopWiping);
            
            // Fade out the canvas fog completely
            canvas.style.opacity = '0';
            
            // Show the message overlay
            messageOverlay.classList.add('show-message');

            // Show action buttons
            actionButtons.style.opacity = '1';
            actionButtons.style.pointerEvents = 'auto';
            
            // Optional: Hide canvas elements after a delay
            setTimeout(() => {
                if(canvas.parentNode) canvas.remove();
            }, 1000);
        }

        // --- Event Handlers (Mouse & Touch) ---

        function startWiping(e) {
            e.preventDefault();
            isWiping = true;
            // Draw a single wipe spot immediately on mousedown/touchstart
            wipeFog(e);
        }

        function stopWiping() {
            isWiping = false;
            // Check if the threshold has been reached after wiping stops
            if (!messageOverlay.classList.contains('show-message')) {
                checkRevealStatus();
            }
        }

        function wipeFog(e) {
            if (!isWiping) return;

            // Normalize coordinates for mouse and touch events
            const x = e.clientX || (e.touches ? e.touches[0].clientX : 0);
            const y = e.clientY || (e.touches ? e.touches[0].clientY : 0);

            // Draw a circle to erase the fog (using 'destination-out')
            ctx.beginPath();
            ctx.arc(x, y, wipeRadius, 0, Math.PI * 2);
            ctx.fill();
        }

        // --- Gemini API Implementations ---

        async function generateInspirationQuote() {
            inspirationButton.disabled = true;
            inspirationQuoteDiv.innerHTML = 'جاري توليد رسالة الإلهام... (Loading...)';
            inspirationQuoteDiv.classList.remove('text-yellow-300');
            inspirationQuoteDiv.classList.add('text-gray-300');

            const userQuery = "اكتب عبارة إلهامية أو حكمة قصيرة ومؤثرة جداً ومخصصة للأمهات بلغة عربية فصحى.";
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/${TEXT_MODEL}:generateContent?key=${API_KEY}`;

            const payload = {
                contents: [{ parts: [{ text: userQuery }] }],
                systemInstruction: {
                    parts: [{ text: "أنت كاتب محترف متخصص في العبارات الراقية والمؤثرة عن الأمومة." }]
                },
                config: {
                    temperature: 0.8,
                    maxOutputTokens: 100,
                }
            };

            try {
                const response = await fetchWithRetry(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });

                const result = await response.json();
                const text = result.candidates?.[0]?.content?.parts?.[0]?.text;

                if (text) {
                    inspirationQuoteDiv.innerHTML = `&ldquo;${text}&rdquo;`;
                    inspirationQuoteDiv.classList.remove('text-gray-300');
                    inspirationQuoteDiv.classList.add('text-yellow-300');
                } else {
                    inspirationQuoteDiv.innerHTML = 'تعذر توليد رسالة الإلهام. يرجى المحاولة مرة أخرى.';
                    inspirationQuoteDiv.classList.remove('text-yellow-300');
                    inspirationQuoteDiv.classList.add('text-red-500');
                }
            } catch (error) {
                console.error("Gemini API Error:", error);
                inspirationQuoteDiv.innerHTML = 'حدث خطأ أثناء الاتصال بالخادم.';
                inspirationQuoteDiv.classList.remove('text-yellow-300');
                inspirationQuoteDiv.classList.add('text-red-500');
            } finally {
                inspirationButton.disabled = false;
            }
        }

        /**
         * Converts base64 audio data (PCM) to a playable WAV Blob.
         * @param {ArrayBuffer} pcm16Data - The raw PCM data (Int16Array).
         * @param {number} sampleRate - The sample rate.
         * @returns {Blob} - A WAV audio blob.
         */
        function pcmToWav(pcm16Data, sampleRate) {
            const buffer = new ArrayBuffer(44 + pcm16Data.length * 2);
            const view = new DataView(buffer);
            let offset = 0;

            function writeString(str) {
                for (let i = 0; i < str.length; i++) {
                    view.setUint8(offset++, str.charCodeAt(i));
                }
            }

            function writeUint32(val) { view.setUint32(offset, val, true); offset += 4; }
            function writeUint16(val) { view.setUint16(offset, val, true); offset += 2; }

            // RIFF header
            writeString('RIFF');
            writeUint32(36 + pcm16Data.length * 2);
            writeString('WAVE');

            // FMT sub-chunk
            writeString('fmt ');
            writeUint32(16); // Sub-chunk size
            writeUint16(1); // Audio format (1 for PCM)
            writeUint16(1); // Num channels
            writeUint32(sampleRate); // Sample rate
            writeUint32(sampleRate * 2); // Byte rate (SampleRate * NumChannels * 2 bytes/sample)
            writeUint16(2); // Block align (NumChannels * 2 bytes/sample)
            writeUint16(16); // Bits per sample

            // DATA sub-chunk
            writeString('data');
            writeUint32(pcm16Data.length * 2);

            // Write PCM data
            for (let i = 0; i < pcm16Data.length; i++) {
                view.setInt16(offset, pcm16Data[i], true); // Write Int16
                offset += 2;
            }

            return new Blob([view], { type: 'audio/wav' });
        }

        /**
         * Converts base64 string to ArrayBuffer.
         * @param {string} base64 - The base64 string.
         * @returns {ArrayBuffer}
         */
        function base64ToArrayBuffer(base64) {
            const binaryString = atob(base64);
            const len = binaryString.length;
            const bytes = new Uint8Array(len);
            for (let i = 0; i < len; i++) {
                bytes[i] = binaryString.charCodeAt(i);
            }
            return bytes.buffer;
        }

        async function playConfessionAudio() {
            ttsButton.disabled = true;
            ttsButton.innerHTML = '<span class="mr-2">🎧</span> جاري التحويل إلى صوت...';

            const textToSpeak = document.getElementById('main-confession').textContent + "، أنا أحبك!";
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/${TTS_MODEL}:generateContent?key=${API_KEY}`;
            
            // TTS payload
            const payload = {
                contents: [{
                    parts: [{ text: `Say this phrase in a warm, loving, and clear tone: "${textToSpeak}"` }]
                }],
                generationConfig: {
                    responseModalities: ["AUDIO"],
                    speechConfig: {
                        voiceConfig: {
                            prebuiltVoiceConfig: { voiceName: "Kore" } // Using a firm, clear voice
                        }
                    }
                },
            };

            try {
                const response = await fetchWithRetry(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });
                
                const result = await response.json();
                const part = result?.candidates?.[0]?.content?.parts?.[0];
                const audioData = part?.inlineData?.data;
                const mimeType = part?.inlineData?.mimeType;

                if (audioData && mimeType && mimeType.startsWith("audio/L16")) {
                    // Extract sample rate from mimeType (e.g., audio/L16;rate=24000)
                    const rateMatch = mimeType.match(/rate=(\d+)/);
                    const sampleRate = rateMatch ? parseInt(rateMatch[1], 10) : 24000;
                    
                    const pcmDataBuffer = base64ToArrayBuffer(audioData);
                    const pcm16 = new Int16Array(pcmDataBuffer);
                    
                    // Convert raw PCM to WAV format
                    const wavBlob = pcmToWav(pcm16, sampleRate);
                    const audioUrl = URL.createObjectURL(wavBlob);

                    // Play the audio
                    const audio = new Audio(audioUrl);
                    audio.play();
                    
                    audio.onended = () => {
                        ttsButton.innerHTML = '<span class="mr-2">🗣️</span> تشغيل رسالة الحب';
                        ttsButton.disabled = false;
                    };
                    
                    ttsButton.innerHTML = '<span class="mr-2">🔊</span> قيد التشغيل...';

                } else {
                    console.error("TTS API Response Error:", result);
                    ttsButton.innerHTML = '<span class="mr-2">❌</span> خطأ في الصوت';
                }
            } catch (error) {
                console.error("TTS Fetch Error:", error);
                ttsButton.innerHTML = '<span class="mr-2">❌</span> خطأ في الاتصال';
            }
        }

        // --- Initialization and Event Binding ---
        
        function initApp() {
            // Set up initial size and draw fog
            resizeCanvas(); 
            window.addEventListener('resize', resizeCanvas);

            // Mouse events
            canvas.addEventListener('mousedown', startWiping);
            canvas.addEventListener('mousemove', wipeFog);
            canvas.addEventListener('mouseup', stopWiping);
            
            // Touch events (for mobile/touch screens)
            canvas.addEventListener('touchstart', startWiping);
            canvas.addEventListener('touchmove', wipeFog);
            canvas.addEventListener('touchend', stopWiping);
            canvas.addEventListener('touchcancel', stopWiping);

            // Bind Gemini features after the app is ready
            inspirationButton.addEventListener('click', generateInspirationQuote);
            ttsButton.addEventListener('click', playConfessionAudio);
        }

        // Start the application setup
        window.onload = initApp;

    </script>
</body>
</html>
