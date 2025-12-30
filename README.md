<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mountain & Nature Vocab</title>
    <style>
        :root {
            --primary-color: #2c3e50;
            --secondary-color: #2980b9;
            --accent-color: #c0392b;
            --light-bg: #f4f7f6;
            --success-color: #27ae60;
            --warning-color: #f1c40f; 
            --error-color: #e74c3c;
        }

        body { font-family: 'Segoe UI', Tahoma, sans-serif; background: var(--light-bg); margin: 0; padding-bottom: 50px; }
        header { background: var(--primary-color); color: white; padding: 25px; text-align: center; position: relative; }
        .score-display { position: absolute; top: 25px; right: 25px; background: rgba(255,255,255,0.1); padding: 5px 15px; border-radius: 20px; font-weight: bold; border: 1px solid white; }
        .container { max-width: 950px; margin: 30px auto; padding: 0 20px; }
        
        .nav-buttons { display: flex; gap: 10px; margin-bottom: 25px; }
        .nav-button { flex: 1; padding: 12px; border: none; border-radius: 8px; background: #dfe6e9; cursor: pointer; font-weight: bold; }
        .nav-button.active { background: var(--secondary-color); color: white; }

        .exercise-section { background: white; padding: 30px; border-radius: 12px; box-shadow: 0 10px 30px rgba(0,0,0,0.05); }
        .word-bank { display: flex; flex-wrap: wrap; gap: 12px; background: #f1f4f8; padding: 20px; border-radius: 10px; margin-bottom: 20px; border: 2px dashed #bdc3c7; }
        .word-bank-item { background: white; padding: 8px 15px; border-radius: 6px; font-weight: bold; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }

        .gap-sentence { margin: 20px 0; font-size: 1.1em; line-height: 1.6; padding: 15px; background: #fff; border-radius: 8px; border: 1px solid #f0f0f0; }
        .gap-input { border: none; border-bottom: 2px solid var(--secondary-color); width: 150px; text-align: center; font-size: inherit; outline: none; background: transparent; color: var(--accent-color); font-weight: bold; }
        
        .status-green { color: var(--success-color); font-weight: bold; }
        .status-yellow { color: #b7950b; font-weight: bold; }
        .status-red { color: var(--error-color); font-weight: bold; }
        .correction-note { font-size: 0.85em; display: block; margin-top: 5px; color: #666; font-style: italic; }

        .speaker-btn, .mic-btn { background: #f1f4f8; border: none; border-radius: 50%; width: 40px; height: 40px; cursor: pointer; display: inline-flex; align-items: center; justify-content: center; font-size: 1.2em; }
        .action-btn { background: var(--primary-color); color: white; border: none; padding: 12px 30px; border-radius: 8px; cursor: pointer; font-weight: bold; margin-top: 20px; }
        
        .vocab-item { display: flex; align-items: center; gap: 20px; padding: 15px 0; border-bottom: 1px solid #eee; }
        .word-cell { flex: 0 0 180px; font-weight: bold; color: var(--secondary-color); }
    </style>
</head>
<body>

<header>
    <h1>Nature & Adventure Lab</h1>
    <div class="score-display">Score: <span id="score-val">0</span></div>
</header>

<div class="container">
    <div class="nav-buttons">
        <button class="nav-button active" onclick="switchTab(0)">1. Study (US Voice)</button>
        <button class="nav-button" onclick="switchTab(1)">2. Writing</button>
        <button class="nav-button" onclick="switchTab(2)">3. Speaking</button>
    </div>

    <div id="tab-0" class="exercise-section">
        <h2>📚 American Accent Study List</h2>
        <div id="vocab-list"></div>
    </div>

    <div id="tab-1" class="exercise-section" style="display:none">
        <h2>✍️ Writing (Shuffled Sentences)</h2>
        <div id="writing-bank" class="word-bank"></div>
        <div id="writing-content"></div>
        <button class="action-btn" onclick="checkWriting()">Check Answers</button>
    </div>

    <div id="tab-3" class="exercise-section" style="display:none">
        <h2>🗣️ Pronunciation Challenge</h2>
        <div id="pron-bank" class="word-bank"></div>
        <div id="pron-content"></div>
    </div>
</div>

<script>
    const data = [
        { word: "native speaker", def: "A person who has spoken a language from earliest childhood.", sents: ["I want to sound like a ___.", "She is a ___ of English."] },
        { word: "fifth", def: "Ordinal number for 5.", sents: ["This is my ___ trip to the mountains.", "He finished in ___ place."] },
        { word: "an hour more", def: "Sixty additional minutes (e.g., of daylight).", sents: ["In summer, we get ___ of sun.", "I need ___ to finish this."] },
        { word: "I move", def: "Changing position or residence.", sents: ["Every time ___ , I feel tired.", "If ___ my arm, it hurts."] },
        { word: "ski resorts", def: "Places with lodging and hills for skiing.", sents: ["The ___ are very crowded in January.", "We stayed at one of the best ___."] },
        { word: "height", def: "The measurement from base to top.", sents: ["What is the ___ of that mountain?", "He is afraid of ___."] },
        { word: "under", def: "In a lower position than something.", sents: ["The village is ___ the mountain.", "I hid my boots ___ the bed."] },
        { word: "peaks", def: "The pointed tops of mountains.", sents: ["The snowy ___ are beautiful.", "We reached the ___ at noon."] },
        { word: "while", def: "During the time that; at the same time.", sents: ["I listened to music ___ I hiked.", "Please wait here ___ I check."] },
        { word: "without", def: "Not having; in the absence of.", sents: ["Don't go ___ a jacket.", "I can't see ___ my glasses."] },
        { word: "harness", def: "Safety equipment worn around the waist and legs.", sents: ["Tighten your ___ before climbing.", "The ___ felt heavy."] },
        { word: "rope", def: "Thick, strong cord used for climbing.", sents: ["The ___ is fifty meters long.", "Hold onto the ___ tightly."] },
        { word: "fall", def: "To drop down from a higher level.", sents: ["Be careful not to ___.", "The leaves ___ in autumn."] },
        { word: "view", def: "What can be seen from a specific place.", sents: ["The ___ from the top is amazing.", "I love the ocean ___."] },
        { word: "full", def: "Containing as much as possible; no space left.", sents: ["The hotel is completely ___.", "My stomach is ___."] }
    ];

    let totalScore = 0;
    function shuffle(array) { return array.sort(() => Math.random() - 0.5); }

    function getDist(a, b) {
        a = a.toLowerCase().replace(/[-\s]/g, ''); b = b.toLowerCase().replace(/[-\s]/g, '');
        const matrix = Array.from({ length: b.length + 1 }, (_, i) => [i]);
        for (let j = 0; j <= a.length; j++) matrix[0][j] = j;
        for (let i = 1; i <= b.length; i++) {
            for (let j = 1; j <= a.length; j++) {
                matrix[i][j] = b[i - 1] === a[j - 1] ? matrix[i - 1][j - 1] : Math.min(matrix[i - 1][j - 1] + 1, matrix[i][j - 1] + 1, matrix[i - 1][j] + 1);
            }
        }
        return matrix[b.length][a.length];
    }

    function speakUS(text) {
        const synth = window.speechSynthesis;
        const utter = new SpeechSynthesisUtterance(text);
        const voices = synth.getVoices();
        utter.voice = voices.find(v => v.lang === 'en-US' && v.name.includes('Google')) || voices.find(v => v.lang === 'en-US') || voices[0];
        utter.rate = 0.9;
        synth.speak(utter);
    }

    function switchTab(idx) {
        document.querySelectorAll('.exercise-section').forEach((s, i) => s.style.display = i === idx ? 'block' : 'none');
        document.querySelectorAll('.nav-button').forEach((b, i) => b.classList.toggle('active', i === idx));
    }

    function init() {
        const words = data.map(d => d.word);
        document.getElementById('vocab-list').innerHTML = data.map(i => `<div class="vocab-item"><div class="word-cell">${i.word}</div><button class="speaker-btn" onclick="speakUS('${i.word}')">🔊</button><div>${i.def}</div></div>`).join('');

        // Writing Shuffle
        document.getElementById('writing-bank').innerHTML = shuffle([...words]).map(w => `<div class="word-bank-item">${w}</div>`).join('');
        let wPool = [];
        data.forEach(d => wPool.push({t: d.sents[0], a: d.word}));
        shuffle(wPool);
        document.getElementById('writing-content').innerHTML = wPool.map((s, i) => `<div class="gap-sentence">${s.t.replace(s.a, `<input type="text" class="gap-input" data-ans="${s.a}" id="w-${i}">`)}<div id="fb-w-${i}"></div></div>`).join('');

        // Pronunciation Shuffle
        document.getElementById('pron-bank').innerHTML = shuffle([...words]).map(w => `<div class="word-bank-item">${w}</div>`).join('');
        let pPool = [];
        data.forEach(d => pPool.push({t: d.sents[1], a: d.word}));
        shuffle(pPool);
        document.getElementById('pron-content').innerHTML = pPool.map((s, i) => `<div class="gap-sentence">${s.t.replace(s.a, '_________')} <button class="mic-btn" onclick="testSpeech('${s.a}', 'p-fb-${i}')">🎤</button><div id="p-fb-${i}" style="font-size: 0.8em; color:#888; margin-top:5px;">Guess & speak!</div></div>`).join('');
    }

    function checkWriting() {
        document.querySelectorAll('.gap-input').forEach(input => {
            const fb = document.getElementById(`fb-${input.id}`);
            const val = input.value.trim().toLowerCase();
            const target = input.dataset.ans.toLowerCase();
            const dist = getDist(val, target);
            if (val === target) { fb.innerHTML = `<span class="status-green">✅ Correct!</span>`; totalScore += 1; }
            else if (dist <= 2) { fb.innerHTML = `<span class="status-yellow">⚠️ Typo!</span> <span class="correction-note">Correct: "${input.dataset.ans}"</span>`; totalScore += 0.5; }
            else { fb.innerHTML = `<span class="status-red">❌ Correct: "${input.dataset.ans}"</span>`; }
        });
        document.getElementById('score-val').innerText = Math.floor(totalScore);
    }

    function testSpeech(word, fbId) {
        const rec = new (window.SpeechRecognition || window.webkitSpeechRecognition)();
        rec.lang = 'en-US'; rec.start();
        document.getElementById(fbId).innerText = "Listening (US English)...";
        rec.onresult = (e) => {
            const heard = e.results[0][0].transcript.toLowerCase();
            const target = word.toLowerCase();
            const dist = getDist(heard, target);
            const fb = document.getElementById(fbId);
            if (heard.includes(target)) { fb.innerHTML = `<span class="status-green">✅ Perfect!</span>`; totalScore += 1; }
            else if (dist <= 3) { fb.innerHTML = `<span class="status-yellow">⚠️ Close (heard "${heard}")</span> <span class="correction-note">Target: "${word}"</span>`; totalScore += 0.5; }
            else { fb.innerHTML = `<span class="status-red">❌ Heard "${heard}". Word: "${word}"</span>`; }
            document.getElementById('score-val').innerText = Math.floor(totalScore);
        };
    }

    window.onload = () => {
        if ('speechSynthesis' in window) {
            window.speechSynthesis.onvoiceschanged = init;
            if (window.speechSynthesis.getVoices().length > 0) init();
        } else { init(); }
    };
</script>
</body>
</html>
