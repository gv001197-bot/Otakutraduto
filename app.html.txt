<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>OtakuTradutor Web - Traduza Agora</title>
    <link href="https://fonts.googleapis.com/css2?family=Bangers&family=Noto+Sans+JP:wght@400;700;900&family=Comic+Neue:wght@400;700&display=swap" rel="stylesheet">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        :root { --manga-black: #1a1a1a; --manga-white: #ffffff; --manga-red: #e63946; --manga-blue: #457b9d; --manga-purple: #9d00ff; --manga-yellow: #ffee00; }
        body { font-family: 'Comic Neue', cursive; background: var(--manga-white); color: var(--manga-black); overflow-x: hidden; position: relative; }
        body::before { content: ''; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background-image: radial-gradient(circle at 20% 50%, rgba(0,0,0,0.03) 0%, transparent 50%), radial-gradient(circle at 80% 80%, rgba(0,0,0,0.03) 0%, transparent 50%); pointer-events: none; z-index: -1; }
        
        header { background: var(--manga-black); color: var(--manga-white); padding: 1rem 2rem; position: sticky; top: 0; z-index: 1000; border-bottom: 4px solid var(--manga-red); display: flex; justify-content: space-between; align-items: center; }
        header::before { content: ''; position: absolute; top: -50%; right: -10%; width: 300px; height: 300px; background: var(--manga-red); transform: rotate(45deg); opacity: 0.8; animation: pulse 3s ease-in-out infinite; }
        @keyframes pulse { 0%, 100% { transform: rotate(45deg) scale(1); } 50% { transform: rotate(45deg) scale(1.1); } }
        .logo { display: flex; align-items: center; gap: 1rem; text-decoration: none; color: white; position: relative; z-index: 1; }
        .logo-icon { font-size: 2rem; animation: bounce 2s infinite; }
        @keyframes bounce { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-10px); } }
        h1 { font-family: 'Bangers', cursive; font-size: 2rem; letter-spacing: 2px; text-transform: uppercase; text-shadow: 3px 3px 0 var(--manga-red); transform: skew(-5deg); }
        .back-btn { background: transparent; color: white; border: 2px solid white; padding: 0.5rem 1rem; font-family: 'Bangers', cursive; cursor: pointer; text-decoration: none; position: relative; z-index: 1; transition: all 0.3s; }
        .back-btn:hover { background: var(--manga-red); border-color: var(--manga-red); transform: scale(1.05); }
        
        .container { max-width: 1200px; margin: 0 auto; padding: 2rem 1rem; }
        .tabs-container { display: flex; gap: 0.5rem; margin-bottom: 2rem; flex-wrap: wrap; position: relative; }
        .tab { background: var(--manga-white); border: 3px solid var(--manga-black); padding: 1rem 2rem; font-family: 'Bangers', cursive; font-size: 1.2rem; cursor: pointer; transition: all 0.3s; position: relative; transform: skew(-5deg); text-transform: uppercase; box-shadow: 4px 4px 0 var(--manga-black); }
        .tab:hover { transform: skew(-5deg) translate(-2px, -2px); box-shadow: 6px 6px 0 var(--manga-black); }
        .tab.active { background: var(--manga-red); color: var(--manga-white); transform: skew(-5deg) scale(1.05); }
        .tab::after { content: ''; position: absolute; bottom: -10px; left: 50%; transform: translateX(-50%); width: 0; height: 0; border-left: 10px solid transparent; border-right: 10px solid transparent; border-top: 10px solid var(--manga-red); opacity: 0; transition: opacity 0.3s; }
        .tab.active::after { opacity: 1; }
        
        .content-area { background: var(--manga-white); border: 4px solid var(--manga-black); padding: 2rem; position: relative; box-shadow: 8px 8px 0 rgba(0,0,0,0.1); min-height: 500px; }
        .content-area::before { content: ''; position: absolute; top: 10px; right: 10px; width: 50px; height: 50px; background: repeating-linear-gradient(90deg, transparent, transparent 2px, rgba(0,0,0,0.1) 2px, rgba(0,0,0,0.1) 4px); opacity: 0.3; }
        .tab-content { display: none; animation: slideIn 0.5s ease-out; }
        .tab-content.active { display: block; }
        @keyframes slideIn { from { opacity: 0; transform: translateX(-20px); } to { opacity: 1; transform: translateX(0); } }
        
        .lang-selector { display: flex; gap: 1rem; margin-bottom: 2rem; align-items: center; flex-wrap: wrap; background: #f0f0f0; padding: 1rem; border: 3px solid var(--manga-black); position: relative; }
        .lang-selector::before { content: '◆'; position: absolute; left: -15px; top: 50%; transform: translateY(-50%); color: var(--manga-red); font-size: 1.5rem; animation: blink 1s infinite; }
        @keyframes blink { 0%, 50% { opacity: 1; } 51%, 100% { opacity: 0; } }
        select { padding: 0.8rem; border: 3px solid var(--manga-black); font-family: 'Comic Neue', cursive; font-size: 1rem; background: var(--manga-white); cursor: pointer; box-shadow: 3px 3px 0 var(--manga-black); transition: all 0.2s; }
        select:hover { transform: translate(-2px, -2px); box-shadow: 5px 5px 0 var(--manga-black); }
        .swap-btn { background: var(--manga-blue); color: white; border: 3px solid var(--manga-black); padding: 0.8rem 1.5rem; font-family: 'Bangers', cursive; font-size: 1.2rem; cursor: pointer; box-shadow: 3px 3px 0 var(--manga-black); transition: all 0.2s; }
        .swap-btn:hover { transform: rotate(180deg) scale(1.1); background: var(--manga-red); }
        
        .input-group { margin-bottom: 2rem; }
        label { display: block; font-family: 'Bangers', cursive; font-size: 1.3rem; margin-bottom: 0.5rem; color: var(--manga-black); text-transform: uppercase; letter-spacing: 1px; }
        textarea { width: 100%; min-height: 150px; padding: 1rem; border: 3px solid var(--manga-black); font-family: 'Noto Sans JP', sans-serif; font-size: 1.1rem; resize: vertical; background: #fafafa; box-shadow: inset 4px 4px 0 rgba(0,0,0,0.1); }
        textarea:focus { outline: none; background: var(--manga-white); box-shadow: inset 4px 4px 0 var(--manga-red); }
        
        .translate-btn { width: 100%; padding: 1.5rem; background: var(--manga-red); color: var(--manga-white); border: 4px solid var(--manga-black); font-family: 'Bangers', cursive; font-size: 2rem; text-transform: uppercase; letter-spacing: 3px; cursor: pointer; position: relative; overflow: hidden; box-shadow: 6px 6px 0 var(--manga-black); transition: all 0.2s; margin-top: 1rem; }
        .translate-btn::before { content: ''; position: absolute; top: 0; left: -100%; width: 100%; height: 100%; background: linear-gradient(90deg, transparent, rgba(255,255,255,0.4), transparent); transition: left 0.5s; }
        .translate-btn:hover::before { left: 100%; }
        .translate-btn:hover { transform: translate(-3px, -3px); box-shadow: 9px 9px 0 var(--manga-black); background: #ff1744; }
        .translate-btn:active { transform: translate(3px, 3px); box-shadow: 3px 3px 0 var(--manga-black); }
        
        .result-area { margin-top: 2rem; padding: 2rem; background: #f8f8f8; border: 3px dashed var(--manga-black); position: relative; display: none; }
        .result-area.show { display: block; animation: popIn 0.5s cubic-bezier(0.68, -0.55, 0.265, 1.55); }
        @keyframes popIn { 0% { transform: scale(0.8); opacity: 0; } 100% { transform: scale(1); opacity: 1; } }
        .result-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 1rem; border-bottom: 2px solid var(--manga-black); padding-bottom: 0.5rem; }
        .result-text { font-family: 'Noto Sans JP', sans-serif; font-size: 1.2rem; line-height: 1.8; background: var(--manga-white); padding: 1.5rem; border: 2px solid var(--manga-black); box-shadow: 4px 4px 0 rgba(0,0,0,0.1); }
        .copy-btn { background: var(--manga-black); color: white; border: 2px solid var(--manga-black); padding: 0.5rem 1rem; font-family: 'Bangers', cursive; cursor: pointer; transition: all 0.2s; }
        .copy-btn:hover { background: var(--manga-red); transform: scale(1.05); }
        
        .upload-zone { border: 4px dashed var(--manga-black); padding: 3rem; text-align: center; background: #fafafa; position: relative; overflow: hidden; cursor: pointer; transition: all 0.3s; }
        .upload-zone:hover { background: #f0f0f0; border-color: var(--manga-red); transform: scale(1.02); }
        .upload-zone.dragover { background: var(--manga-red); color: white; border-color: var(--manga-black); }
        .upload-icon { font-size: 4rem; margin-bottom: 1rem; animation: float 3s ease-in-out infinite; }
        @keyframes float { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-20px); } }
        .upload-text { font-family: 'Bangers', cursive; font-size: 1.5rem; margin-bottom: 0.5rem; }
        .upload-hint { font-size: 0.9rem; opacity: 0.7; }
        input[type="file"] { display: none; }
        
        .image-preview { max-width: 100%; margin-top: 1rem; border: 3px solid var(--manga-black); box-shadow: 6px 6px 0 rgba(0,0,0,0.2); display: none; }
        .image-preview.show { display: block; animation: fadeIn 0.5s; }
        
        .progress-container { display: none; margin: 2rem 0; position: relative; }
        .progress-container.show { display: block; }
        .progress-label { font-family: 'Bangers', cursive; font-size: 1.2rem; margin-bottom: 0.5rem; text-align: center; }
        .progress-bar { width: 100%; height: 30px; background: #e0e0e0; border: 3px solid var(--manga-black); position: relative; overflow: hidden; box-shadow: inset 2px 2px 0 rgba(0,0,0,0.2); }
        .progress-fill { height: 100%; background: repeating-linear-gradient(45deg, var(--manga-red), var(--manga-red) 10px, #ff1744 10px, #ff1744 20px); width: 0%; transition: width 0.3s; position: relative; }
        .progress-fill::after { content: ''; position: absolute; top: 0; left: 0; right: 0; bottom: 0; background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent); animation: shimmer 1s infinite; }
        @keyframes shimmer { 0% { transform: translateX(-100%); } 100% { transform: translateX(100%); } }
        
        .url-input { display: flex; gap: 1rem; margin-bottom: 2rem; }
        .url-input input { flex: 1; padding: 1rem; border: 3px solid var(--manga-black); font-family: 'Comic Neue', cursive; font-size: 1.1rem; box-shadow: inset 3px 3px 0 rgba(0,0,0,0.1); }
        .url-input input:focus { outline: none; box-shadow: inset 3px 3px 0 var(--manga-red); }
        
        .onomatopoeia { position: fixed; font-family: 'Bangers', cursive; font-size: 3rem; color: var(--manga-red); text-shadow: 3px 3px 0 var(--manga-black); pointer-events: none; z-index: 1000; animation: popOut 1s forwards; }
        @keyframes popOut { 0% { transform: scale(0) rotate(0deg); opacity: 0; } 50% { transform: scale(1.5) rotate(10deg); opacity: 1; } 100% { transform: scale(1) rotate(0deg) translateY(-50px); opacity: 0; } }
        
        @media (max-width: 768px) {
            h1 { font-size: 1.5rem; }
            .tab { padding: 0.8rem 1.2rem; font-size: 1rem; }
            .content-area { padding: 1rem; }
        }
    </style>
</head>
<body>
    <header>
        <a href="index.html" class="logo">
            <div class="logo-icon">📱</div>
            <h1>OTAKUTRADUTOR WEB</h1>
        </a>
        <a href="index.html" class="back-btn">← VOLTAR</a>
    </header>

    <div class="container">
        <div class="tabs-container">
            <button class="tab active" onclick="switchTab('text')">📝 Texto</button>
            <button class="tab" onclick="switchTab('image')">🖼️ Imagens</button>
            <button class="tab" onclick="switchTab('pdf')">📄 PDF</button>
            <button class="tab" onclick="switchTab('website')">🌐 Sites</button>
        </div>

        <div class="content-area" id="contentArea">
            <!-- Aba de Texto -->
            <div id="text-tab" class="tab-content active">
                <div class="lang-selector">
                    <select id="sourceLang">
                        <option value="auto">Detectar Idioma</option>
                        <option value="pt">Português</option>
                        <option value="en">Inglês</option>
                        <option value="ja">Japonês</option>
                        <option value="es">Espanhol</option>
                        <option value="fr">Francês</option>
                        <option value="ko">Coreano</option>
                        <option value="zh">Chinês</option>
                    </select>
                    
                    <button class="swap-btn" onclick="swapLanguages()">⇄</button>
                    
                    <select id="targetLang">
                        <option value="pt">Português</option>
                        <option value="en" selected>Inglês</option>
                        <option value="ja">Japonês</option>
                        <option value="es">Espanhol</option>
                        <option value="fr">Francês</option>
                        <option value="ko">Coreano</option>
                        <option value="zh">Chinês</option>
                    </select>
                </div>

                <div class="input-group">
                    <label>Texto Original:</label>
                    <textarea id="inputText" placeholder="Cole seu texto aqui... (ex: こんにちは、世界！)"></textarea>
                </div>

                <button class="translate-btn" onclick="translateText()">
                    TRADUZIR! ⚡
                </button>

                <div class="progress-container" id="textProgress">
                    <div class="progress-label">TRADUZINDO...</div>
                    <div class="progress-bar">
                        <div class="progress-fill" id="textProgressBar"></div>
                    </div>
                </div>

                <div class="result-area" id="textResult">
                    <div class="result-header">
                        <label>Tradução:</label>
                        <button class="copy-btn" onclick="copyResult('translatedText')">📋 Copiar</button>
                    </div>
                    <div class="result-text" id="translatedText"></div>
                </div>
            </div>

            <!-- Aba de Imagens -->
            <div id="image-tab" class="tab-content">
                <div class="lang-selector">
                    <label style="margin: 0;">Idioma de Destino:</label>
                    <select id="imageTargetLang">
                        <option value="pt" selected>Português</option>
                        <option value="en">Inglês</option>
                        <option value="ja">Japonês</option>
                        <option value="es">Espanhol</option>
                    </select>
                </div>

                <div class="upload-zone" onclick="document.getElementById('imageInput').click()" 
                     ondrop="dropHandler(event, 'image')" 
                     ondragover="dragOverHandler(event)" 
                     ondragleave="dragLeaveHandler(event)">
                    <div class="upload-icon">🎨</div>
                    <div class="upload-text">ARRASTE IMAGEM AQUI!</div>
                    <div class="upload-hint">ou clique para selecionar (PNG, JPG, WEBP)</div>
                    <input type="file" id="imageInput" accept="image/*" onchange="handleImageUpload(event)">
                </div>

                <img id="imagePreview" class="image-preview" alt="Preview">

                <div class="progress-container" id="imageProgress">
                    <div class="progress-label">ANALISANDO IMAGEM...</div>
                    <div class="progress-bar">
                        <div class="progress-fill" id="imageProgressBar"></div>
                    </div>
                </div>

                <button class="translate-btn" onclick="translateImage()" id="translateImageBtn" style="display: none;">
                    TRADUZIR IMAGEM! 🎯
                </button>

                <div class="result-area" id="imageResult">
                    <div class="result-header">
                        <label>Texto Detectado e Traduzido:</label>
                        <button class="copy-btn" onclick="copyResult('imageTranslatedText')">📋 Copiar</button>
                    </div>
                    <div class="result-text" id="imageTranslatedText"></div>
                </div>
            </div>

            <!-- Aba de PDF -->
            <div id="pdf-tab" class="tab-content">
                <div class="lang-selector">
                    <label style="margin: 0;">Idioma de Destino:</label>
                    <select id="pdfTargetLang">
                        <option value="pt" selected>Português</option>
                        <option value="en">Inglês</option>
                        <option value="ja">Japonês</option>
                        <option value="es">Espanhol</option>
                    </select>
                </div>

                <div class="upload-zone" onclick="document.getElementById('pdfInput').click()"
                     ondrop="dropHandler(event, 'pdf')" 
                     ondragover="dragOverHandler(event)" 
                     ondragleave="dragLeaveHandler(event)">
                    <div class="upload-icon">📚</div>
                    <div class="upload-text">SOLTE SEU PDF AQUI!</div>
                    <div class="upload-hint">ou clique para selecionar (máx. 10MB)</div>
                    <input type="file" id="pdfInput" accept=".pdf" onchange="handlePdfUpload(event)">
                </div>

                <div id="pdfInfo" style="margin-top: 1rem; padding: 1rem; background: #f0f0f0; border: 2px solid var(--manga-black); display: none;">
                    <strong>Arquivo:</strong> <span id="pdfFileName"></span><br>
                    <strong>Tamanho:</strong> <span id="pdfFileSize"></span>
                </div>

                <div class="progress-container" id="pdfProgress">
                    <div class="progress-label">PROCESSANDO PDF...</div>
                    <div class="progress-bar">
                        <div class="progress-fill" id="pdfProgressBar"></div>
                    </div>
                </div>

                <button class="translate-btn" onclick="translatePdf()" id="translatePdfBtn" style="display: none;">
                    TRADUZIR PDF! 📖
                </button>

                <div class="result-area" id="pdfResult">
                    <div class="result-header">
                        <label>Tradução do Documento:</label>
                        <button class="copy-btn" onclick="copyResult('pdfTranslatedText')">📋 Copiar</button>
                    </div>
                    <div class="result-text" id="pdfTranslatedText" style="max-height: 400px; overflow-y: auto;"></div>
                </div>
            </div>

            <!-- Aba de Websites -->
            <div id="website-tab" class="tab-content">
                <div class="lang-selector">
                    <label style="margin: 0;">Idioma de Destino:</label>
                    <select id="websiteTargetLang">
                        <option value="pt" selected>Português</option>
                        <option value="en">Inglês</option>
                        <option value="ja">Japonês</option>
                        <option value="es">Espanhol</option>
                    </select>
                </div>

                <div class="input-group">
                    <label>URL do Site:</label>
                    <div class="url-input">
                        <input type="url" id="websiteUrl" placeholder="https://exemplo-manga.jp/capitulo-1">
                        <button class="translate-btn" onclick="translateWebsite()" style="width: auto; margin: 0; padding: 1rem 2rem;">
                            IR! 🚀
                        </button>
                    </div>
                </div>

                <div class="progress-container" id="websiteProgress">
                    <div class="progress-label">CARREGANDO SITE...</div>
                    <div class="progress-bar">
                        <div class="progress-fill" id="websiteProgressBar"></div>
                    </div>
                </div>

                <div class="result-area" id="websiteResult" style="min-height: 400px;">
                    <div class="result-header">
                        <label>Site Traduzido:</label>
                        <button class="copy-btn" onclick="copyResult('websiteTranslatedContent')">📋 Copiar Texto</button>
                    </div>
                    <div id="websiteFrame" style="width: 100%; height: 500px; border: 3px solid var(--manga-black); background: white; overflow: auto; padding: 1rem;">
                        <div id="websiteTranslatedContent"></div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        function switchTab(tabName) {
            document.querySelectorAll('.tab-content').forEach(content => {
                content.classList.remove('active');
            });
            document.querySelectorAll('.tab').forEach(tab => {
                tab.classList.remove('active');
            });
            document.getElementById(tabName + '-tab').classList.add('active');
            event.target.classList.add('active');
            createOnomatopoeia(event.pageX, event.pageY, 'PA!');
        }

        function swapLanguages() {
            const source = document.getElementById('sourceLang');
            const target = document.getElementById('targetLang');
            if (source.value !== 'auto') {
                const temp = source.value;
                source.value = target.value;
                target.value = temp;
                createOnomatopoeia(event.pageX, event.pageY, 'SWAP!');
            }
        }

        function createOnomatopoeia(x, y, text) {
            const elem = document.createElement('div');
            elem.className = 'onomatopoeia';
            elem.textContent = text;
            elem.style.left = x + 'px';
            elem.style.top = y + 'px';
            document.body.appendChild(elem);
            setTimeout(() => elem.remove(), 1000);
        }

        function translateText() {
            const input = document.getElementById('inputText').value;
            const targetLang = document.getElementById('targetLang').value;
            if (!input.trim()) { alert('Por favor, digite algum texto!'); return; }

            const progressContainer = document.getElementById('textProgress');
            const progressBar = document.getElementById('textProgressBar');
            const resultArea = document.getElementById('textResult');
            
            progressContainer.classList.add('show');
            resultArea.classList.remove('show');
            
            let progress = 0;
            const interval = setInterval(() => {
                progress += Math.random() * 15;
                if (progress > 100) progress = 100;
                progressBar.style.width = progress + '%';
                if (progress === 100) {
                    clearInterval(interval);
                    setTimeout(() => {
                        const translated = simulateTranslation(input, targetLang);
                        document.getElementById('translatedText').textContent = translated;
                        resultArea.classList.add('show');
                        progressContainer.classList.remove('show');
                        progressBar.style.width = '0%';
                        createOnomatopoeia(window.innerWidth/2, window.innerHeight/2, 'DONE!');
                    }, 500);
                }
            }, 200);
        }

        function simulateTranslation(text, targetLang) {
            if (targetLang === 'ja') {
                return text.split('').map(char => {
                    const code = char.charCodeAt(0);
                    return String.fromCharCode(0x30A0 + Math.random() * 96);
                }).join('');
            } else if (targetLang === 'pt') {
                return `[TRADUÇÃO PT] ${text}\n\n(Este é um exemplo de tradução simulada. Em uma implementação real, isso seria integrado com uma API de tradução.)`;
            } else {
                return `[TRANSLATION ${targetLang.toUpperCase()}] ${text}\n\n(This is a simulated translation example. In a real implementation, this would be integrated with a translation API.)`;
            }
        }

        function handleImageUpload(event) {
            const file = event.target.files[0];
            if (file) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    const preview = document.getElementById('imagePreview');
                    preview.src = e.target.result;
                    preview.classList.add('show');
                    document.getElementById('translateImageBtn').style.display = 'block';
                };
                reader.readAsDataURL(file);
            }
        }

        function translateImage() {
            const progressContainer = document.getElementById('imageProgress');
            const progressBar = document.getElementById('imageProgressBar');
            const resultArea = document.getElementById('imageResult');
            
            progressContainer.classList.add('show');
            resultArea.classList.remove('show');
            
            let progress = 0;
            const interval = setInterval(() => {
                progress += Math.random() * 10;
                if (progress > 100) progress = 100;
                progressBar.style.width = progress + '%';
                if (progress === 100) {
                    clearInterval(interval);
                    setTimeout(() => {
                        const targetLang = document.getElementById('imageTargetLang').value;
                        const mockTexts = {
                            'pt': 'Texto detectado na imagem:\n"Capítulo 1: O Início da Jornada"\n\nTradução: Capítulo 1: O Início da Jornada\n\nNota: OCR + Tradução simulada.',
                            'en': 'Text detected in image:\n"第1章：旅の始まり"\n\nTranslation: Chapter 1: The Beginning of the Journey',
                            'ja': '画像から検出されたテキスト：\n"Chapter 1: The Beginning"\n\n翻訳：第1章：始まり'
                        };
                        document.getElementById('imageTranslatedText').textContent = mockTexts[targetLang];
                        resultArea.classList.add('show');
                        progressContainer.classList.remove('show');
                        progressBar.style.width = '0%';
                        createOnomatopoeia(window.innerWidth/2, window.innerHeight/2, 'ZOOM!');
                    }, 500);
                }
            }, 300);
        }

        function handlePdfUpload(event) {
            const file = event.target.files[0];
            if (file) {
                document.getElementById('pdfFileName').textContent = file.name;
                document.getElementById('pdfFileSize').textContent = (file.size / 1024 / 1024).toFixed(2) + ' MB';
                document.getElementById('pdfInfo').style.display = 'block';
                document.getElementById('translatePdfBtn').style.display = 'block';
            }
        }

        function translatePdf() {
            const progressContainer = document.getElementById('pdfProgress');
            const progressBar = document.getElementById('pdfProgressBar');
            const resultArea = document.getElementById('pdfResult');
            
            progressContainer.classList.add('show');
            resultArea.classList.remove('show');
            
            let progress = 0;
            const interval = setInterval(() => {
                progress += Math.random() * 8;
                if (progress > 100) progress = 100;
                progressBar.style.width = progress + '%';
                if (progress === 100) {
                    clearInterval(interval);
                    setTimeout(() => {
                        const targetLang = document.getElementById('pdfTargetLang').value;
                        const mockPdfContent = targetLang === 'pt' 
                            ? `Página 1:\nTradução de Mangá - Capítulo 1\n\nSimulação de tradução de PDF.\n\nPágina 2:\n[Imagem de mangá detectada]\nTexto: "Vamos começar nossa aventura!"`
                            : `Page 1:\nManga Translation - Chapter 1\n\nPDF translation simulation.`;
                        document.getElementById('pdfTranslatedText').textContent = mockPdfContent;
                        resultArea.classList.add('show');
                        progressContainer.classList.remove('show');
                        progressBar.style.width = '0%';
                        createOnomatopoeia(window.innerWidth/2, window.innerHeight/2, 'BANG!');
                    }, 500);
                }
            }, 400);
        }

        function translateWebsite() {
            const url = document.getElementById('websiteUrl').value;
            if (!url) { alert('Por favor, insira uma URL!'); return; }

            const progressContainer = document.getElementById('websiteProgress');
            const progressBar = document.getElementById('websiteProgressBar');
            const resultArea = document.getElementById('websiteResult');
            
            progressContainer.classList.add('show');
            resultArea.classList.remove('show');
            
            let progress = 0;
            const interval = setInterval(() => {
                progress += Math.random() * 12;
                if (progress > 100) progress = 100;
                progressBar.style.width = progress + '%';
                if (progress === 100) {
                    clearInterval(interval);
                    setTimeout(() => {
                        const targetLang = document.getElementById('websiteTargetLang').value;
                        const mockWebsite = targetLang === 'pt' 
                            ? `<div style="font-family: sans-serif;"><h1 style="color: #e63946;">Site Traduzido</h1><p>URL: ${url}</p><div style="border: 2px solid #000; padding: 10px; margin: 10px 0;"><strong>Capítulo 1:</strong> O Herói Desperta</div></div>`
                            : `<div style="font-family: sans-serif;"><h1 style="color: #e63946;">Translated Site</h1><p>URL: ${url}</p><div style="border: 2px solid #000; padding: 10px; margin: 10px 0;"><strong>Chapter 1:</strong> The Hero Awakens</div></div>`;
                        document.getElementById('websiteTranslatedContent').innerHTML = mockWebsite;
                        resultArea.classList.add('show');
                        progressContainer.classList.remove('show');
                        progressBar.style.width = '0%';
                        createOnomatopoeia(window.innerWidth/2, window.innerHeight/2, 'WHOOSH!');
                    }, 500);
                }
            }, 250);
        }

        function dropHandler(ev, type) {
            ev.preventDefault();
            ev.currentTarget.classList.remove('dragover');
            if (ev.dataTransfer.items) {
                for (let i = 0; i < ev.dataTransfer.items.length; i++) {
                    if (ev.dataTransfer.items[i].kind === 'file') {
                        const file = ev.dataTransfer.items[i].getAsFile();
                        if (type === 'image' && file.type.startsWith('image/')) {
                            const mockEvent = { target: { files: [file] } };
                            handleImageUpload(mockEvent);
                        } else if (type === 'pdf' && file.type === 'application/pdf') {
                            const mockEvent = { target: { files: [file] } };
                            handlePdfUpload(mockEvent);
                        }
                    }
                }
            }
        }

        function dragOverHandler(ev) {
            ev.preventDefault();
            ev.currentTarget.classList.add('dragover');
        }

        function dragLeaveHandler(ev) {
            ev.currentTarget.classList.remove('dragover');
        }

        function copyResult(elementId) {
            const text = document.getElementById(elementId).textContent;
            navigator.clipboard.writeText(text).then(() => {
                createOnomatopoeia(event.pageX, event.pageY, 'COPY!');
            });
        }

        document.addEventListener('click', function(e) {
            if (e.target.tagName === 'BUTTON' || e.target.classList.contains('upload-zone')) {
                const sounds = ['TAP!', 'CLICK!', 'POP!', 'ZIP!'];
                const randomSound = sounds[Math.floor(Math.random() * sounds.length)];
                if (Math.random() > 0.7) {
                    createOnomatopoeia(e.pageX, e.pageY, randomSound);
                }
            }
        });
    </script>
</body>
</html>