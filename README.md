<!DOCTYPE html>
<html lang="nl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Portugees Pro - Directe Vertaling</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
    <style>
        :root { --primary: #000; --success: #22c55e; --danger: #ef4444; }
        body { font-family: 'Inter', sans-serif; background: #f8fafc; color: #000; user-select: none; -webkit-tap-highlight-color: transparent; }
        .neo-brutal { background: white; border: 3px solid #000; box-shadow: 4px 4px 0px #000; border-radius: 12px; transition: all 0.1s; }
        .neo-brutal:active:not(.locked) { transform: translate(2px, 2px); box-shadow: 1px 1px 0px #000; }
        .locked { opacity: 0.4; filter: grayscale(1); cursor: not-allowed !important; }
        .option-btn { width: 100%; text-align: left; padding: 1.1rem; margin-bottom: 0.75rem; font-weight: 800; font-size: 1rem; }
        .correct { background: var(--success) !important; color: white !important; border-color: #14532d !important; }
        .wrong { background: var(--danger) !important; color: white !important; border-color: #7f1d1d !important; }
        .progress-bar { height: 10px; background: #e2e8f0; border-radius: 5px; overflow: hidden; border: 2px solid #000; }
        .progress-fill { height: 100%; background: #2563eb; transition: width 0.4s ease-out; }
        .pin-dot { width: 10px; height: 10px; border-radius: 50%; border: 2px solid black; }
        .pin-dot.active { background: black; transform: scale(1.2); }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        @keyframes popIn { 0% { transform: scale(0.9); opacity: 0; } 100% { transform: scale(1); opacity: 1; } }
        .celebration-popup { animation: popIn 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275); }
    </style>
</head>
<body class="p-0 m-0">

<div id="app">
    <!-- Dashboard -->
    <div id="dashboard" class="max-w-md mx-auto p-4 pb-32">
        <header class="flex justify-between items-center mb-8 mt-6">
            <div>
                <h1 class="text-3xl font-black italic uppercase tracking-tighter leading-none">Portugees <span class="text-blue-600">Pro</span></h1>
                <p class="text-[9px] font-bold text-slate-500 mt-1 uppercase tracking-widest">Focus: Directe Woordkoppeling</p>
            </div>
            <div class="neo-brutal px-4 py-2 bg-yellow-300 font-black text-sm">XP: <span id="xp-val">0</span></div>
        </header>

        <div class="flex gap-2 overflow-x-auto mb-8 pb-2 no-scrollbar">
            <button onclick="switchCat('A1')" id="tab-A1" class="neo-brutal px-6 py-2 font-black shrink-0 text-sm">A1</button>
            <button onclick="switchCat('A2')" id="tab-A2" class="neo-brutal px-6 py-2 font-black shrink-0 text-sm">A2</button>
            <button onclick="switchCat('B1')" id="tab-B1" class="neo-brutal px-6 py-2 font-black shrink-0 text-sm">B1</button>
            <button onclick="switchCat('B2')" id="tab-B2" class="neo-brutal px-6 py-2 font-black shrink-0 text-sm">B2</button>
            <button onclick="switchCat('C1')" id="tab-C1" class="neo-brutal px-6 py-2 font-black shrink-0 text-sm bg-purple-50">C1</button>
            <button onclick="switchCat('C2')" id="tab-C2" class="neo-brutal px-6 py-2 font-black shrink-0 text-sm bg-purple-50">C2</button>
        </div>

        <div id="level-container" class="space-y-3"></div>

        <!-- Admin -->
        <div class="mt-12 p-6 neo-brutal bg-white border-dashed opacity-50 hover:opacity-100 transition-opacity">
            <h3 class="font-black uppercase text-[9px] mb-4 text-center tracking-widest">Systeem Toegang</h3>
            <div id="debug-lock" class="flex flex-col items-center">
                <div class="flex gap-2 mb-4">
                    <div class="pin-dot"></div><div class="pin-dot"></div><div class="pin-dot"></div>
                    <div class="pin-dot"></div><div class="pin-dot"></div><div class="pin-dot"></div>
                </div>
                <div class="grid grid-cols-3 gap-2 w-full max-w-[180px]">
                    <button onclick="pressPin(1)" class="neo-brutal py-2 font-black">1</button>
                    <button onclick="pressPin(2)" class="neo-brutal py-2 font-black">2</button>
                    <button onclick="pressPin(3)" class="neo-brutal py-2 font-black">3</button>
                    <button onclick="pressPin(4)" class="neo-brutal py-2 font-black">4</button>
                    <button onclick="pressPin(5)" class="neo-brutal py-2 font-black">5</button>
                    <button onclick="pressPin(6)" class="neo-brutal py-2 font-black">6</button>
                    <button onclick="pressPin(7)" class="neo-brutal py-2 font-black">7</button>
                    <button onclick="pressPin(8)" class="neo-brutal py-2 font-black">8</button>
                    <button onclick="pressPin(9)" class="neo-brutal py-2 font-black">9</button>
                    <button onclick="resetPin()" class="neo-brutal py-2 font-black bg-red-50 text-xs">C</button>
                    <button onclick="pressPin(0)" class="neo-brutal py-2 font-black">0</button>
                    <button onclick="backspacePin()" class="neo-brutal py-2 font-black text-xs">←</button>
                </div>
            </div>
            <div id="debug-controls" class="hidden space-y-2">
                <button onclick="debugUnlockAll()" class="w-full neo-brutal bg-indigo-600 text-white p-3 font-black uppercase italic text-xs">Master Unlock</button>
                <button onclick="debugReset()" class="w-full neo-brutal bg-rose-600 text-white p-3 font-black uppercase italic text-xs">Systeem Wipe</button>
            </div>
        </div>
    </div>

    <!-- Celebration Popup -->
    <div id="chapter-complete" class="hidden fixed inset-0 bg-black/90 backdrop-blur-sm z-[100] flex items-center justify-center p-6">
        <div class="neo-brutal bg-white p-8 w-full max-w-sm text-center celebration-popup">
            <div class="text-6xl mb-4">👑</div>
            <h2 class="text-2xl font-black mb-1 uppercase italic">HOOFDSTUK KLAAR!</h2>
            <p id="chapter-complete-msg" class="text-slate-500 font-bold mb-6 uppercase tracking-widest text-[10px]"></p>
            <button onclick="closeChapterComplete()" class="neo-brutal w-full p-4 bg-blue-600 text-white font-black uppercase italic tracking-widest text-sm">Naar de volgende uitdaging</button>
        </div>
    </div>

    <!-- Quiz Screen -->
    <div id="quiz-screen" class="hidden fixed inset-0 bg-white z-50 flex flex-col">
        <div class="p-6 border-b-4 border-black bg-white">
            <div class="flex justify-between items-center mb-4">
                <button onclick="exitQuiz()" class="font-black text-xl">✕</button>
                <div class="font-black text-[10px] uppercase tracking-widest">Vraag <span id="curr-q">1</span>/40</div>
                <div class="w-6"></div>
            </div>
            <div class="progress-bar"><div id="progress-fill" class="progress-fill" style="width: 0%"></div></div>
        </div>
        <div class="flex-1 flex flex-col items-center justify-center p-6 text-center">
            <div id="theme-tag" class="bg-purple-100 text-purple-700 text-[8px] font-black px-3 py-1 rounded-full uppercase tracking-widest mb-4 border border-purple-300">Thema</div>
            <h2 id="question-text" class="text-4xl font-black mb-10 px-2 leading-tight italic tracking-tight"></h2>
            <div id="options-grid" class="w-full max-w-md space-y-2"></div>
        </div>
    </div>

    <!-- Result Screen -->
    <div id="result-screen" class="hidden fixed inset-0 bg-white z-[60] flex flex-col items-center justify-center p-10 text-center">
        <div class="text-7xl mb-4">🎯</div>
        <h2 class="text-3xl font-black mb-1 uppercase italic">Level Voltooid</h2>
        <div class="neo-brutal p-8 w-full max-w-xs bg-yellow-300 mb-8">
            <div id="result-score" class="text-6xl font-black tracking-tighter">0%</div>
            <div class="text-[10px] font-black uppercase mt-1 opacity-60 italic">Nauwkeurigheid</div>
        </div>
        <button onclick="exitQuiz()" class="neo-brutal w-full max-w-xs p-4 bg-black text-white font-black uppercase italic tracking-widest">Doorgaan</button>
    </div>
</div>

<script>
    const STORAGE_KEY = 'port_pro_master_v3';
    const PIN = "115639";

    // Dataset inclusief C1 & C2
    const THEMES = {
        'A1': [
            { name: "Begroetingen", items: [["Olá", "Hallo"], ["Bom dia", "Goedemorgen"], ["Obrigado", "Bedankt"], ["Sim", "Ja"], ["Não", "Nee"]] },
            { name: "Eten & Drinken", items: [["Água", "Water"], ["Pão", "Brood"], ["Maçã", "Appel"], ["Café", "Koffie"], ["Leite", "Melk"]] },
            { name: "Getallen", items: [["Um", "Eén"], ["Dois", "Twee"], ["Três", "Drie"], ["Quatro", "Vier"], ["Cinco", "Vijf"]] },
            { name: "Familie", items: [["Pai", "Vader"], ["Mãe", "Moeder"], ["Filho", "Zoon"], ["Irmão", "Broer"], ["Irmã", "Zus"]] },
            { name: "Huis", items: [["Casa", "Huis"], ["Mesa", "Tafel"], ["Cama", "Bed"], ["Porta", "Deur"], ["Janela", "Raam"]] },
            { name: "Kleuren", items: [["Azul", "Blauw"], ["Vermelho", "Rood"], ["Verde", "Groen"], ["Branco", "Wit"], ["Preto", "Zwart"]] },
            { name: "Dieren", items: [["Cão", "Hond"], ["Gato", "Kat"], ["Leão", "Leeuw"], ["Urso", "Beer"], ["Pássaro", "Vogel"]] },
            { name: "Lichaam", items: [["Mão", "Hand"], ["Pé", "Voet"], ["Cabeça", "Hoofd"], ["Olhos", "Ogen"], ["Boca", "Mond"]] },
            { name: "Basis Werkwoorden", items: [["Falar", "Spreken"], ["Comer", "Eten"], ["Beber", "Drinken"], ["Dormir", "Slapen"], ["Ver", "Zien"]] },
            { name: "Tijd", items: [["Hoje", "Vandaag"], ["Ontem", "Gisteren"], ["Agora", "Nu"], ["Dia", "Dag"], ["Noite", "Nacht"]] }
        ],
        'A2': [
            { name: "Reizen", items: [["Viagem", "Reis"], ["Bilhete", "Ticket"], ["Avião", "Vliegtuig"], ["Mala", "Koffer"], ["Praia", "Strand"]] },
            { name: "Winkelen", items: [["Loja", "Winkel"], ["Comprar", "Kopen"], ["Dinheiro", "Geld"], ["Preço", "Prijs"], ["Recibo", "Bonnetje"]] },
            { name: "Gezondheid", items: [["Saúde", "Gezondheid"], ["Médico", "Dokter"], ["Doente", "Ziek"], ["Hospital", "Ziekenhuis"], ["Dor", "Pijn"]] },
            { name: "Vrije Tijd", items: [["Música", "Muziek"], ["Cinema", "Bioscoop"], ["Livro", "Boek"], ["Futebol", "Voetbal"], ["Dançar", "Dansen"]] },
            { name: "Weer", items: [["Sol", "Zon"], ["Chuva", "Regen"], ["Vento", "Wind"], ["Neve", "Sneeuw"], ["Nuvem", "Wolk"]] },
            { name: "Beroepen", items: [["Professor", "Leraar"], ["Cozinheiro", "Kok"], ["Pintor", "Schilder"], ["Chefe", "Baas"], ["Emprego", "Baan"]] },
            { name: "Kleding", items: [["Camisa", "Overhemd"], ["Calças", "Broek"], ["Sapatos", "Schoenen"], ["Vestido", "Jurk"], ["Casaco", "Jas"]] },
            { name: "De Stad", items: [["Rua", "Straat"], ["Praça", "Plein"], ["Banco", "Bank"], ["Escola", "School"], ["Igreja", "Kerk"]] },
            { name: "Verkeer", items: [["Carro", "Auto"], ["Bicicleta", "Fiets"], ["Semáforo", "Stoplicht"], ["Conduzir", "Rijden"], ["Estrada", "Weg"]] },
            { name: "Kwaliteiten", items: [["Forte", "Sterk"], ["Rápido", "Snel"], ["Lento", "Langzaam"], ["Bonito", "Mooi"], ["Pobre", "Arm"]] }
        ],
        'B1': [
            { name: "Communicatie", items: [["Mensagem", "Bericht"], ["Chamada", "Gesprek"], ["Redes sociais", "Sociale media"], ["Opinião", "Mening"], ["Internet", "Internet"]] },
            { name: "Emoties", items: [["Saudades", "Gemis"], ["Esperança", "Hoop"], ["Orgulho", "Trots"], ["Medo", "Angst"], ["Zanga", "Boosheid"]] },
            { name: "Milieu", items: [["Poluição", "Vervuiling"], ["Reciclagem", "Recycling"], ["Clima", "Klimaat"], ["Energia", "Energie"], ["Natureza", "Natuur"]] },
            { name: "Maatschappij", items: [["Governo", "Regering"], ["Cidadão", "Burger"], ["Lei", "Wet"], ["Voto", "Stem"], ["Justiça", "Gerechtigheid"]] },
            { name: "Onderwijs", items: [["Universidade", "Universiteit"], ["Diploma", "Diploma"], ["Estudo", "Studie"], ["Ciência", "Wetenschap"], ["Cultura", "Cultuur"]] },
            { name: "Connectoren", items: [["Embora", "Hoewel"], ["Contudo", "Echter"], ["Portanto", "Daarom"], ["Infelizmente", "Helaas"], ["Além disso", "Bovendien"]] },
            { name: "Werk", items: [["Reunião", "Vergadering"], ["Sucesso", "Succes"], ["Fracasso", "Falen"], ["Salário", "Salaris"], ["Objetivo", "Doel"]] },
            { name: "Technologie", items: [["Inovação", "Innovatie"], ["Software", "Software"], ["Desenvolvimento", "Ontwikkeling"], ["Segurança", "Beveiliging"], ["Dados", "Gegevens"]] },
            { name: "Abstract", items: [["Liberdade", "Vrijheid"], ["Paz", "Vrede"], ["Unidade", "Eenheid"], ["Realidade", "Realiteit"], ["Sonho", "Droom"]] },
            { name: "Hulpwerkwoorden", items: [["Dever", "Moeten"], ["Poder", "Kunnen"], ["Querer", "Willen"], ["Saber", "Weten"], ["Precisar", "Nodig hebben"]] }
        ],
        'B2': [
            { name: "Economie", items: [["Investimento", "Investering"], ["Mercado", "Markt"], ["Inflação", "Inflatie"], ["Lucro", "Winst"], ["Prejuízo", "Verlies"]] },
            { name: "Diplomatie", items: [["Soberania", "Soevereiniteit"], ["Tratado", "Verdrag"], ["Fronteira", "Grens"], ["Conflito", "Conflict"], ["Aliado", "Bondgenoot"]] },
            { name: "Wetenschap", items: [["Hipótese", "Hypothese"], ["Evidência", "Bewijs"], ["Teoria", "Theorie"], ["Análise", "Analyse"], ["Conclusão", "Conclusie"]] },
            { name: "Recht", items: [["Tribunal", "Rechtbank"], ["Advogado", "Advocaat"], ["Culpado", "Schuldig"], ["Inocente", "Onschuldig"], ["Crime", "Misdaad"]] },
            { name: "Filosofie", items: [["Ética", "Ethiek"], ["Moral", "Moraal"], ["Existência", "Bestaan"], ["Consciência", "Bewustzijn"], ["Perspetiva", "Perspectief"]] },
            { name: "Ecologie", items: [["Biodiversidade", "Biodiversiteit"], ["Ecossistema", "Ecosysteem"], ["Catástrofe", "Catastrofe"], ["Impacto", "Impact"], ["Escassez", "Schaarste"]] },
            { name: "Psychologie", items: [["Comportamento", "Gedrag"], ["Personalidade", "Persoonlijkheid"], ["Trauma", "Trauma"], ["Memória", "Geheugen"], ["Empatia", "Empatie"]] },
            { name: "Media", items: [["Censura", "Censuur"], ["Divulgação", "Publicatie"], ["Influência", "Invloed"], ["Fonte", "Bron"], ["Audiência", "Publiek"]] },
            { name: "Redevoering", items: [["Consequentemente", "Bijgevolg"], ["Deste modo", "Zodoende"], ["Simultaneamente", "Gelijktijdig"], ["Efetivamente", "Effectief"], ["Tendo em conta", "Rekening houdend met"]] },
            { name: "Sociologie", items: [["Igualdade", "Gelijkheid"], ["Diversidade", "Diversiteit"], ["Preconceito", "Vooroordeel"], ["Valores", "Waarden"], ["Identidade", "Identiteit"]] }
        ],
        'C1': [
            { name: "Epistemologie", items: [["Empírico", "Empirisch"], ["Metafísica", "Metafysica"], ["Fenomenologia", "Fenomenologie"], ["Ontologia", "Ontologie"], ["Paradigma", "Paradigma"]] },
            { name: "Neurobiologie", items: [["Sinapse", "Synaps"], ["Cognição", "Cognitie"], ["Neuroplasticidade", "Neuroplasticiteit"], ["Córtex", "Cortex"], ["Neurónio", "Neuron"]] },
            { name: "Macro-Financiën", items: [["Liquidez", "Liquiditeit"], ["Alavancagem", "Hefboomwerking"], ["Ativos", "Activa"], ["Passivos", "Passiva"], ["Volatilidade", "Volatiliteit"]] },
            { name: "Literaire Analyse", items: [["Alegoria", "Allegorie"], ["Enredo", "Plot"], ["Metáfora", "Metafoor"], ["Simbolismo", "Symbolisme"], ["Narrativa", "Narratief"]] },
            { name: "Taalwetenschap", items: [["Sintaxe", "Syntaxis"], ["Morfologia", "Morfologie"], ["Pragmática", "Pragmatiek"], ["Fonética", "Fonetiek"], ["Semântica", "Semantiek"]] },
            { name: "Geopolitiek", items: [["Hegemonia", "Hegemonie"], ["Sanção", "Sanctie"], ["Multilateralismo", "Multilateralisme"], ["Deterreência", "Afschrikking"], ["Soberania", "Soevereiniteit"]] },
            { name: "Stedenbouw", items: [["Urbanismo", "Stedenbouw"], ["Estrutural", "Structureel"], ["Fachada", "Gevel"], ["Sustentabilidade", "Duurzaamheid"], ["Estética", "Esthetiek"]] },
            { name: "Jurisprudentie", items: [["Acórdão", "Arrest"], ["Recurso", "Beroep"], ["Cláusula", "Clausule"], ["Litígio", "Geschil"], ["Diligência", "Diligence"]] },
            { name: "Expert Idiomen", items: [["A seu bel-prazer", "Naar eigen goeddunken"], ["Dar o braço a torcer", "Je ongelijk toegeven"], ["Fazer vista grossa", "Een oogje dichtknijpen"], ["Pôr as barbas de molho", "Op je hoede zijn"], ["Tirar o cavalinho da chuva", "De hoop opgeven"]] },
            { name: "Systeemtheorie", items: [["Sintetizar", "Synthetiseren"], ["Premissa", "Premisse"], ["Correlação", "Correlatie"], ["Variável", "Variabele"], ["Metodologia", "Methodiek"]] }
        ],
        'C2': [
            { name: "Quantummechanica", items: [["Entrosamento", "Verstrengeling"], ["Partícula", "Deeltje"], ["Vácuo", "Vacuüm"], ["Relatividade", "Relativiteit"], ["Quântico", "Quantum"]] },
            { name: "Archaïsmen", items: [["Vossa Mercê", "Uledelgestrenge"], ["Outrora", "Welleer"], ["Dantes", "Vroeger"], ["Quão", "Hoezeer"], ["Eis", "Ziehier"]] },
            { name: "Bio-ethiek", items: [["Genoma", "Genoom"], ["Clonagem", "Klonen"], ["Transgénico", "Transgeen"], ["Ética médica", "Medische ethiek"], ["Consentimento", "Toestemming"]] },
            { name: "Astrofysica", items: [["Nebulosa", "Nevel"], ["Buraco negro", "Zwart gat"], ["Supernova", "Supernova"], ["Galáxia", "Melkweg"], ["Gravidade", "Zwaartekracht"]] },
            { name: "Dogmatiek", items: [["Liturgia", "Liturgie"], ["Transcendência", "Transcendentie"], ["Profecia", "Profetie"], ["Divindade", "Godheid"], ["Sacramento", "Sacrament"]] },
            { name: "Web3 & Crypto", items: [["Criptografia", "Cryptografie"], ["Descentralizado", "Decentraal"], ["Protocolo", "Protocol"], ["Blockchain", "Blockchain"], ["Consenso", "Consensus"]] },
            { name: "Politieke Filosofie", items: [["Estratificação", "Stratificatie"], ["Globalismo", "Globalisme"], ["Estruturalismo", "Structuralisme"], ["Marxismo", "Marxisme"], ["Liberalismo", "Liberalisme"]] },
            { name: "Evolutionisme", items: [["Adaptação", "Adaptatie"], ["Seleção natural", "Natuurlijke selectie"], ["Espécie", "Soort"], ["Ancestralidade", "Afstamming"], ["Mutação", "Mutatie"]] },
            { name: "Diplomatiek Korps", items: [["Núncio", "Nuntius"], ["Embaixada", "Ambassade"], ["Consulado", "Consulaat"], ["Imunidade", "Immuniteit"], ["Tratado de Paz", "Vredesverdrag"]] },
            { name: "Meta-analyse", items: [["Epifania", "Epifanie"], ["Quintessência", "Quintessens"], ["Zenite", "Zenit"], ["Paradigma", "Paradigma"], ["Inexorável", "Onverbiddelijk"]] }
        ]
    };

    let state = JSON.parse(localStorage.getItem(STORAGE_KEY)) || { xp: 0, scores: {}, cat: 'A1', completedChapters: [] };
    let quiz = { l: 0, idx: 0, correct: 0, qs: [] };
    let pinIn = "";

    function generatePool(cat, level) {
        const theme = THEMES[cat][level - 1];
        const items = theme.items;
        let pool = [];

        // 8 vragen per woord = 40 vragen totaal per level
        items.forEach(([pt, nl]) => {
            // We tonen nu direct het woord als vraag, afgewisseld tussen PT en NL
            for(let i=0; i<4; i++) {
                pool.push({ q: pt, a: nl, toPt: false });
                pool.push({ q: nl, a: pt, toPt: true });
            }
        });

        return shuffle(pool).map(item => {
            const dist = getDistractors(item.a, item.toPt, cat);
            return { ...item, o: shuffle([item.a, ...dist]) };
        });
    }

    function getDistractors(correct, toPt, cat) {
        let all = [];
        THEMES[cat].forEach(t => t.items.forEach(i => all.push(toPt ? i[0] : i[1])));
        let others = [...new Set(all)].filter(x => x !== correct);
        return shuffle(others).slice(0, 3);
    }

    function shuffle(arr) { return arr.sort(() => Math.random() - 0.5); }

    function startLevel(l) {
        const prevId = `${state.cat}-${l-1}`;
        if (l > 1 && (state.scores[prevId] || 0) < 80) return;
        
        quiz = { cat: state.cat, l: l, idx: 0, correct: 0, qs: generatePool(state.cat, l) };
        document.getElementById('theme-tag').innerText = THEMES[state.cat][l-1].name;
        document.getElementById('dashboard').classList.add('hidden');
        document.getElementById('quiz-screen').classList.remove('hidden');
        showQ();
    }

    function showQ() {
        const q = quiz.qs[quiz.idx];
        document.getElementById('curr-q').innerText = quiz.idx + 1;
        document.getElementById('progress-fill').style.width = `${(quiz.idx / 40) * 100}%`;
        document.getElementById('question-text').innerText = q.q;
        
        const grid = document.getElementById('options-grid');
        grid.innerHTML = '';
        
        q.o.forEach(opt => {
            const btn = document.createElement('button');
            btn.className = 'neo-brutal option-btn';
            btn.innerText = opt;
            btn.onclick = () => {
                if(btn.disabled) return;
                const btns = grid.querySelectorAll('button');
                btns.forEach(b => b.disabled = true);
                if(opt === q.a) { 
                    btn.classList.add('correct'); 
                    quiz.correct++; 
                } else { 
                    btn.classList.add('wrong'); 
                    btns.forEach(b => { if(b.innerText === q.a) b.classList.add('correct'); }); 
                }
                setTimeout(() => {
                    quiz.idx++;
                    if(quiz.idx < 40) showQ();
                    else finish();
                }, 350);
            };
            grid.appendChild(btn);
        });
    }

    function finish() {
        const score = Math.round((quiz.correct / 40) * 100);
        const id = `${state.cat}-${quiz.l}`;
        if(score > (state.scores[id] || 0)) {
            state.scores[id] = score;
            state.xp += (quiz.correct * (state.cat.startsWith('C') ? 50 : 20));
        }
        save();
        document.getElementById('quiz-screen').classList.add('hidden');
        document.getElementById('result-screen').classList.remove('hidden');
        document.getElementById('result-score').innerText = score + "%";
        checkChapterComplete();
    }

    function checkChapterComplete() {
        const catLevels = Array.from({length: 10}, (_, i) => `${state.cat}-${i+1}`);
        const allDone = catLevels.every(id => (state.scores[id] || 0) >= 80);
        if (allDone && !state.completedChapters.includes(state.cat)) {
            state.completedChapters.push(state.cat);
            save();
            setTimeout(showCelebration, 600);
        }
    }

    function showCelebration() {
        document.getElementById('chapter-complete-msg').innerText = `Gefeliciteerd! Je hebt niveau ${state.cat} volledig voltooid.`;
        document.getElementById('chapter-complete').classList.remove('hidden');
        confetti({ particleCount: 200, spread: 80, origin: { y: 0.6 }, colors: ['#2563eb', '#fbbf24', '#22c55e'] });
    }

    function closeChapterComplete() { document.getElementById('chapter-complete').classList.add('hidden'); exitQuiz(); }
    function exitQuiz() {
        document.getElementById('quiz-screen').classList.add('hidden');
        document.getElementById('result-screen').classList.add('hidden');
        document.getElementById('dashboard').classList.remove('hidden');
        render();
    }

    function save() { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); document.getElementById('xp-val').innerText = state.xp; }
    function switchCat(c) { state.cat = c; render(); }

    function render() {
        const container = document.getElementById('level-container');
        container.innerHTML = '';
        ['A1', 'A2', 'B1', 'B2', 'C1', 'C2'].forEach(c => {
            const btn = document.getElementById(`tab-${c}`);
            btn.classList.toggle('bg-black', state.cat === c);
            btn.classList.toggle('text-white', state.cat === c);
        });

        for(let i=1; i<=10; i++) {
            const id = `${state.cat}-${i}`;
            const sc = state.scores[id] || 0;
            const open = i === 1 || (state.scores[`${state.cat}-${i-1}`] >= 80);
            const theme = THEMES[state.cat][i-1];
            
            const div = document.createElement('div');
            div.className = `neo-brutal p-4 flex justify-between items-center cursor-pointer ${!open ? 'locked' : ''}`;
            div.onclick = () => startLevel(i);
            div.innerHTML = `
                <div>
                    <span class="font-black italic text-sm uppercase">Level ${i}</span>
                    <p class="text-[9px] font-bold text-blue-600 uppercase mt-0.5">${theme.name}</p>
                </div>
                <div class="flex items-center gap-2">
                    <span class="bg-slate-50 px-2 py-0.5 rounded-full text-[9px] font-black">${sc}%</span>
                    ${sc >= 80 ? '<span>✅</span>' : (open ? '<span>🎯</span>' : '<span>🔒</span>')}
                </div>
            `;
            container.appendChild(div);
        }
    }

    // PIN Management
    function pressPin(n) {
        pinIn += n; updatePin();
        if(pinIn === PIN) { 
            document.getElementById('debug-lock').classList.add('hidden'); 
            document.getElementById('debug-controls').classList.remove('hidden'); 
        } else if(pinIn.length >= 6) { setTimeout(() => { pinIn = ""; updatePin(); }, 200); }
    }
    function updatePin() { document.querySelectorAll('.pin-dot').forEach((d, i) => d.classList.toggle('active', i < pinIn.length)); }
    function resetPin() { pinIn = ""; updatePin(); }
    function backspacePin() { pinIn = pinIn.slice(0, -1); updatePin(); }
    function debugUnlockAll() { 
        ['A1', 'A2', 'B1', 'B2', 'C1', 'C2'].forEach(c => { for(let i=1; i<=10; i++) state.scores[`${c}-${i}`] = 100; }); 
        save(); render(); 
    }
    function debugReset() { localStorage.clear(); location.reload(); }

    window.onload = () => { document.getElementById('xp-val').innerText = state.xp; render(); };
</script>
</body>
</html>

