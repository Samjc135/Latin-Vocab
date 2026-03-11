# Latin-Vocab
De Romanis Vocab Tester







<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DR Vocabulary Tester</title>
    <style>
        :root {
            --primary: #2c3e50;
            --accent: #3498db;
            --success: #27ae60;
            --error: #e74c3c;
            --bg: #f4f7f6;
            --surface: #ffffff;
            --border: #dcdde1;
            --text-main: #2d3436;
            --text-light: #636e72;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg);
            color: var(--text-main);
            margin: 0;
            display: flex;
            flex-direction: column;
            min-height: 100vh;
        }

        .app-header {
            background: var(--primary);
            color: white;
            padding: 15px 0;
            text-align: center;
        }

        h1 { margin: 0; font-size: 22px; letter-spacing: 2px; font-weight: 400; }

        .progress-container { width: 100%; height: 6px; background: rgba(255,255,255,0.1); }
        #progressBar { height: 100%; background: var(--accent); width: 0%; transition: 0.3s; }

        .container {
            width: 95%;
            max-width: 900px;
            margin: 20px auto;
            flex-grow: 1;
        }

        .card {
            background: var(--surface);
            border-radius: 8px;
            padding: 30px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
            border: 1px solid var(--border);
            margin-bottom: 20px;
        }

        .leaderboard-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 10px;
        }
        .leaderboard-table td, .leaderboard-table th { padding: 12px; border-bottom: 1px solid #eee; text-align: left; }
        .rank-badge { background: var(--primary); color: white; padding: 2px 8px; border-radius: 4px; font-weight: bold; }

        .study-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 15px;
            font-size: 14px;
        }
        .study-table td { padding: 8px; border-bottom: 1px solid #eee; }

        .section-label { font-size: 11px; font-weight: 700; color: var(--text-light); text-transform: uppercase; display: block; margin-bottom: 10px; letter-spacing: 1px; }
        .flex-row { display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 20px; align-items: center; }

        .btn {
            padding: 10px 18px;
            border: 1px solid var(--border);
            background: white;
            border-radius: 4px;
            cursor: pointer;
            font-size: 13px;
            font-weight: 600;
        }
        .btn.active { background: var(--primary); color: white; border-color: var(--primary); }
        .btn-start { background: var(--success); color: white; border: none; padding: 15px 40px; font-size: 16px; width: 100%; margin-top: 20px; cursor: pointer; border-radius: 6px; font-weight: bold; }

        .quiz-box { text-align: center; min-height: 400px; display: flex; flex-direction: column; justify-content: center; }
        .word-display { font-size: 50px; font-weight: 700; color: var(--primary); margin-bottom: 40px; }
        .options-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; }
        
        .option-button { 
            padding: 20px; 
            background: white; 
            border: 1px solid var(--border); 
            border-radius: 6px; 
            cursor: pointer; 
            font-size: 18px;
        }
        
        .option-button.correct { background-color: var(--success) !important; color: white !important; }
        .option-button.wrong { background-color: var(--error) !important; color: white !important; animation: shake 0.4s; }
        
        @keyframes shake { 0%, 100% { transform: translateX(0); } 25% { transform: translateX(-8px); } 75% { transform: translateX(8px); } }

        .review-box { background: #e3f2fd; border: 2px solid var(--accent); padding: 20px; border-radius: 8px; margin: 20px 0; text-align: center; }
        .hidden { display: none !important; }
    </style>
</head>
<body>

<div class="app-header">
    <h1>DR VOCABULARY TESTER</h1>
    <div class="progress-container"><div id="progressBar"></div></div>
</div>

<div class="container">
    <div id="view-setup">
        <div class="card">
            <span class="section-label">Mode Select</span>
            <div class="flex-row">
                <button class="btn active" id="modeMC" onclick="setMode('MC')">Multiple Choice</button>
                <button class="btn" id="modeType" onclick="setMode('Type')">Direct Recall</button>
                <button class="btn" id="speedBtn" onclick="toggleSpeed()">Speed Mode: Off</button>
            </div>
            <span class="section-label">Select Chapters</span>
            <div class="flex-row" id="chapterPool"></div>
            <span class="section-label">Questions</span>
            <div class="flex-row" id="limitButtons">
                <button class="btn active" onclick="setLimit(this, 10)">10</button>
                <button class="btn" onclick="setLimit(this, 25)">25</button>
                <button class="btn" onclick="setLimit(this, 50)">50</button>
                <button class="btn" onclick="setLimit(this, 999)">All Selected</button>
            </div>
        </div>

        <div class="card">
            <span class="section-label">Study Guide (Selected Chapters)</span>
            <div style="max-height: 250px; overflow-y: auto; border: 1px solid #eee; border-radius: 4px; background: #fff;">
                <table class="study-table"><tbody id="studyTableBody"></tbody></table>
            </div>
            <button class="btn-start" onclick="startTest(false)">START ASSESSMENT</button>
        </div>
    </div>

    <div id="view-test" class="hidden">
        <div class="card quiz-box">
            <div id="timerDisplay" class="hidden" style="color: var(--error); font-weight: 800; font-size: 28px; margin-bottom: 10px;">60</div>
            <div class="word-display" id="activeLatin">---</div>
            <div id="mcBox" class="options-grid"></div>
            <div id="typeBox" class="hidden">
                <input type="text" id="typeInput" placeholder="Type meaning..." autocomplete="off" style="width: 100%; padding: 18px; font-size: 22px; text-align: center; border: 2px solid var(--border); border-radius: 6px;">
            </div>
            <div id="feedback" style="margin-top: 30px; font-weight: 700; font-size: 20px;"></div>
        </div>
    </div>

    <div id="view-results" class="hidden">
        <div class="card" style="text-align: center;">
            <div id="scoreStats" style="font-size: 24px; font-weight: bold; margin-bottom: 20px;"></div>
            
            <div id="nameEntrySection">
                <span class="section-label">Submit to Leaderboard</span>
                <div class="flex-row" style="justify-content: center;">
                    <input type="text" id="userName" placeholder="Your Name" style="padding: 10px; border: 1px solid var(--border); border-radius: 4px;">
                    <button class="btn active" onclick="submitScore()">Submit</button>
                </div>
            </div>

            <div id="mistakePrompt" class="review-box hidden">
                <p>You missed <strong id="mistakeCount">0</strong> words.</p>
                <button class="btn-start" onclick="startTest(true)">PRACTICE MISTAKES ONLY</button>
            </div>

            <h3 style="margin-top: 40px;">TOP 8 RANKINGS</h3>
            <table class="leaderboard-table">
                <thead><tr><th>RANK</th><th>NAME</th><th>SCORE</th><th>ACC%</th></tr></thead>
                <tbody id="leaderboardBody"></tbody>
            </table>

            <button class="btn-start" style="background: var(--primary); margin-top: 30px;" onclick="location.reload()">BACK TO SETUP</button>
        </div>
    </div>
</div>

<script>
    const DICT = [
        // CH 1
        {l:"amo", e:"love, like", ch:1}, {l:"dea", e:"goddess", ch:1}, {l:"deus", e:"god", ch:1}, {l:"et", e:"and, even", ch:1}, {l:"etiam", e:"also, even", ch:1}, {l:"femina", e:"woman", ch:1}, {l:"filia", e:"daughter", ch:1}, {l:"filius", e:"son", ch:1}, {l:"homo", e:"man, human being", ch:1}, {l:"iratus", e:"angry", ch:1}, {l:"lacrimo", e:"weep, cry", ch:1}, {l:"laetus", e:"happy", ch:1}, {l:"laudo", e:"praise", ch:1}, {l:"liberi", e:"children", ch:1}, {l:"mater", e:"mother", ch:1}, {l:"multus", e:"much, many", ch:1}, {l:"pater", e:"father", ch:1}, {l:"pulcher", e:"beautiful, handsome", ch:1}, {l:"punio", e:"punish", ch:1}, {l:"regina", e:"queen", ch:1}, {l:"rego", e:"rule", ch:1}, {l:"rex", e:"king", ch:1}, {l:"Romanus", e:"Roman", ch:1}, {l:"saepe", e:"often", ch:1}, {l:"saevus", e:"savage, cruel", ch:1}, {l:"sed", e:"but", ch:1}, {l:"sum", e:"be", ch:1}, {l:"terreō", e:"frighten, terrify", ch:1}, {l:"tum", e:"then", ch:1}, {l:"uxor", e:"wife", ch:1},
        // CH 2
        {l:"ad", e:"to, towards, at", ch:2}, {l:"arma", e:"arms, weapons", ch:2}, {l:"audax", e:"bold, daring", ch:2}, {l:"bellum", e:"war", ch:2}, {l:"capio", e:"take, catch, capture", ch:2}, {l:"contra", e:"against", ch:2}, {l:"corpus", e:"body", ch:2}, {l:"curro", e:"run", ch:2}, {l:"eo", e:"go", ch:2}, {l:"flumen", e:"river", ch:2}, {l:"fortis", e:"brave, strong", ch:2}, {l:"fortiter", e:"bravely", ch:2}, {l:"gladius", e:"sword", ch:2}, {l:"Graecus", e:"Greek", ch:2}, {l:"hasta", e:"spear", ch:2}, {l:"iacio", e:"throw", ch:2}, {l:"in (acc)", e:"into, onto", ch:2}, {l:"ingens", e:"huge", ch:2}, {l:"inquit", e:"says, said", ch:2}, {l:"interficio", e:"kill", ch:2}, {l:"maneo", e:"remain, stay", ch:2}, {l:"non", e:"not", ch:2}, {l:"per", e:"through, along", ch:2}, {l:"periculum", e:"danger", ch:2}, {l:"prope", e:"near", ch:2}, {l:"sagitta", e:"arrow", ch:2}, {l:"silva", e:"wood", ch:2}, {l:"timeo", e:"fear, be afraid", ch:2}, {l:"trans", e:"across", ch:2}, {l:"vinco", e:"conquer, win", ch:2},
        // CH 3
        {l:"a, ab", e:"from, away from, by", ch:3}, {l:"ascendo", e:"climb", ch:3}, {l:"audio", e:"hear, listen to", ch:3}, {l:"auxilium", e:"help", ch:3}, {l:"bonus", e:"good", ch:3}, {l:"caelum", e:"sky, heaven", ch:3}, {l:"celeriter", e:"quickly", ch:3}, {l:"conspicio", e:"catch sight of", ch:3}, {l:"cum", e:"with", ch:3}, {l:"de", e:"from, down from, about", ch:3}, {l:"descendo", e:"go down, come down", ch:3}, {l:"difficilis", e:"difficult", ch:3}, {l:"diu", e:"for a long time", ch:3}, {l:"e, ex", e:"from, out of", ch:3}, {l:"equus", e:"horse", ch:3}, {l:"facilis", e:"easy", ch:3}, {l:"felix", e:"fortunate, happy", ch:3}, {l:"in (abl)", e:"in, on", ch:3}, {l:"iubeo", e:"order", ch:3}, {l:"magnus", e:"big, large, great", ch:3}, {l:"malus", e:"evil, bad", ch:3}, {l:"mare", e:"sea", ch:3}, {l:"mons", e:"mountain", ch:3}, {l:"olim", e:"once, some time ago", ch:3}, {l:"peto", e:"make for, seek, ask", ch:3}, {l:"possum", e:"can, be able", ch:3}, {l:"pugno", e:"fight", ch:3}, {l:"subito", e:"suddenly", ch:3}, {l:"tandem", e:"at last, finally", ch:3}, {l:"terra", e:"ground, land", ch:3},
        // CH 4
        {l:"-ne", e:"introduces question", ch:4}, {l:"aedifico", e:"build", ch:4}, {l:"ager", e:"field", ch:4}, {l:"aurum", e:"gold", ch:4}, {l:"credo", e:"believe, trust", ch:4}, {l:"crudelis", e:"cruel", ch:4}, {l:"cur?", e:"why?", ch:4}, {l:"do", e:"give", ch:4}, {l:"donum", e:"gift, present", ch:4}, {l:"facio", e:"make, do", ch:4}, {l:"fero", e:"bring, carry, bear", ch:4}, {l:"habeo", e:"have, hold", ch:4}, {l:"ira", e:"anger", ch:4}, {l:"miser", e:"miserable, wretched", ch:4}, {l:"nolo", e:"not want, refuse", ch:4}, {l:"nomen", e:"name", ch:4}, {l:"nonne", e:"surely", ch:4}, {l:"num", e:"surely not", ch:4}, {l:"pecunia", e:"money", ch:4}, {l:"persuadeo", e:"persuade", ch:4}, {l:"perterritus", e:"terrified", ch:4}, {l:"pono", e:"put, place", ch:4}, {l:"quando?", e:"when?", ch:4}, {l:"quod", e:"because", ch:4}, {l:"semper", e:"always", ch:4}, {l:"tamen", e:"however", ch:4}, {l:"templum", e:"temple", ch:4}, {l:"tristis", e:"sad", ch:4}, {l:"ubi?", e:"where?", ch:4}, {l:"volo", e:"want, wish", ch:4},
        // CH 5
        {l:"absum", e:"be absent, be away", ch:5}, {l:"adsum", e:"be here, be present", ch:5}, {l:"agricola", e:"farmer", ch:5}, {l:"ancilla", e:"slave-girl", ch:5}, {l:"aqua", e:"water", ch:5}, {l:"bibo", e:"drink", ch:5}, {l:"cena", e:"dinner, meal", ch:5}, {l:"ceteri", e:"the rest, the others", ch:5}, {l:"cibus", e:"food", ch:5}, {l:"clamo", e:"shout", ch:5}, {l:"consumo", e:"eat", ch:5}, {l:"fessus", e:"tired", ch:5}, {l:"festino", e:"hurry", ch:5}, {l:"iterum", e:"again", ch:5}, {l:"ludus", e:"school, game", ch:5}, {l:"magnopere", e:"greatly", ch:5}, {l:"mortuus", e:"dead", ch:5}, {l:"mox", e:"soon", ch:5}, {l:"nunc", e:"now", ch:5}, {l:"pararo", e:"prepare, provide", ch:5}, {l:"rideo", e:"laugh, smile", ch:5}, {l:"sacer", e:"sacred", ch:5}, {l:"servus", e:"slave", ch:5}, {l:"specto", e:"look at, watch", ch:5}, {l:"taberna", e:"shop, inn", ch:5}, {l:"urbs", e:"city", ch:5}, {l:"venio", e:"come", ch:5}, {l:"villa", e:"house, country villa", ch:5}, {l:"vinum", e:"wine", ch:5}, {l:"voco", e:"call", ch:5},
        // CH 6
        {l:"altus", e:"high, deep", ch:6}, {l:"amicus", e:"friend", ch:6}, {l:"annus", e:"year", ch:6}, {l:"dormio", e:"sleep", ch:6}, {l:"emo", e:"buy", ch:6}, {l:"hic (adv)", e:"here", ch:6}, {l:"hora", e:"hour", ch:6}, {l:"iam", e:"now, already", ch:6}, {l:"ibi", e:"there", ch:6}, {l:"itaque", e:"and so, therefore", ch:6}, {l:"iuvenis", e:"young man", ch:6}, {l:"locus", e:"place", ch:6}, {l:"meus", e:"my", ch:6}, {l:"moneo", e:"warn, advise", ch:6}, {l:"noli", e:"don't", ch:6}, {l:"noster", e:"our", ch:6}, {l:"novus", e:"new", ch:6}, {l:"numquam", e:"never", ch:6}, {l:"o", e:"O", ch:6}, {l:"ostendo", e:"show", ch:6}, {l:"parvus", e:"small", ch:6}, {l:"puella", e:"girl", ch:6}, {l:"puer", e:"boy", ch:6}, {l:"respondeo", e:"reply", ch:6}, {l:"rogo", e:"ask", ch:6}, {l:"sic", e:"thus, in this way", ch:6}, {l:"suus", e:"his, her, its, their", ch:6}, {l:"tuus", e:"your (sg)", ch:6}, {l:"verbum", e:"word", ch:6}, {l:"vester", e:"your (pl)", ch:6}, {l:"video", e:"see", ch:6},
        // CH 6 - NUMBERS
        {l:"unus", e:"1", ch:6}, {l:"duo", e:"2", ch:6}, {l:"tres", e:"3", ch:6}, {l:"quattuor", e:"4", ch:6}, {l:"quinque", e:"5", ch:6}, {l:"sex", e:"6", ch:6}, {l:"septem", e:"7", ch:6}, {l:"octo", e:"8", ch:6}, {l:"novem", e:"9", ch:6}, {l:"decem", e:"10", ch:6}, {l:"centum", e:"100", ch:6}, {l:"mille", e:"1000", ch:6}, {l:"primus", e:"first", ch:6}, {l:"secundus", e:"second", ch:6}, {l:"tertius", e:"third", ch:6},
        // CH 7
        {l:"ambulo", e:"walk", ch:7}, {l:"antequam", e:"before", ch:7}, {l:"civis", e:"citizen", ch:7}, {l:"clarus", e:"famous, clear", ch:7}, {l:"dico", e:"say, speak", ch:7}, {l:"domina", e:"mistress", ch:7}, {l:"dominus", e:"master", ch:7}, {l:"et...et", e:"both...and", ch:7}, {l:"forum", e:"forum, marketplace", ch:7}, {l:"habito", e:"live", ch:7}, {l:"hic (pron)", e:"this, these", ch:7}, {l:"hortus", e:"garden", ch:7}, {l:"ille", e:"that, those", ch:7}, {l:"is, ea, id", e:"he, she, it, that", ch:7}, {l:"libero", e:"set free", ch:7}, {l:"libertus", e:"freedman", ch:7}, {l:"murus", e:"wall", ch:7}, {l:"nuntius", e:"messenger", ch:7}, {l:"omnis", e:"all, every", ch:7}, {l:"pauci", e:"few, a few", ch:7}, {l:"postquam", e:"after, when", ch:7}, {l:"quamquam", e:"although", ch:7}, {l:"qui", e:"who, which", ch:7}, {l:"quis?", e:"who? what?", ch:7}, {l:"quoque", e:"also, too", ch:7}, {l:"Roma", e:"Rome", ch:7}, {l:"saluto", e:"greet", ch:7}, {l:"senator", e:"senator", ch:7}, {l:"ubi", e:"when, where", ch:7}, {l:"via", e:"street, road", ch:7},
        // CH 8
        {l:"abeo", e:"go away", ch:8}, {l:"adeo", e:"go to, approach", ch:8}, {l:"appropinquo", e:"approach", ch:8}, {l:"clamor", e:"shout, noise", ch:8}, {l:"convenio", e:"gather, meet", ch:8}, {l:"cupio", e:"want, desire", ch:8}, {l:"ego", e:"I, me", ch:8}, {l:"enim", e:"for", ch:8}, {l:"epistula", e:"letter", ch:8}, {l:"exeo", e:"go out", ch:8}, {l:"ferox", e:"fierce", ch:8}, {l:"frustra", e:"in vain", ch:8}, {l:"ineo", e:"enter", ch:8}, {l:"laboro", e:"work, toil", ch:8}, {l:"lego", e:"read, choose", ch:8}, {l:"liber (noun)", e:"book", ch:8}, {l:"longus", e:"long", ch:8}, {l:"magis", e:"more", ch:8}, {l:"magister", e:"teacher", ch:8}, {l:"maior", e:"bigger, larger", ch:8}, {l:"maxime", e:"very greatly", ch:8}, {l:"maximus", e:"greatest, largest", ch:8}, {l:"medius", e:"middle", ch:8}, {l:"melior", e:"better", ch:8}, {l:"minimus", e:"smallest, least", ch:8}, {l:"minor", e:"smaller, less", ch:8}, {l:"nobilis", e:"noble", ch:8}, {l:"nos", e:"we, us", ch:8}, {l:"notus", e:"famous, well-known", ch:8}, {l:"optimus", e:"best", ch:8}, {l:"peior", e:"worse", ch:8}, {l:"pereo", e:"die, perish", ch:8}, {l:"pessimus", e:"worst", ch:8}, {l:"plures", e:"more", ch:8}, {l:"plurimus", e:"most, very many", ch:8}, {l:"plus", e:"more", ch:8}, {l:"quam", e:"than, how", ch:8}, {l:"redeo", e:"return", ch:8}, {l:"scribo", e:"write", ch:8}, {l:"se", e:"himself, herself, themselves", ch:8}, {l:"senex", e:"old man", ch:8}, {l:"stultus", e:"stupid, foolish", ch:8}, {l:"transeo", e:"cross", ch:8}, {l:"tu", e:"you (sg)", ch:8}, {l:"vir", e:"man, husband", ch:8}, {l:"vos", e:"you (pl)", ch:8},
        // CH 9
        {l:"bene", e:"well", ch:9}, {l:"comes", e:"comrade, companion", ch:9}, {l:"copiae", e:"forces, troops", ch:9}, {l:"custodio", e:"guard", ch:9}, {l:"defendo", e:"defend", ch:9}, {l:"deinde", e:"then", ch:9}, {l:"deleo", e:"destroy", ch:9}, {l:"duco", e:"lead, take", ch:9}, {l:"dux", e:"leader", ch:9}, {l:"gero", e:"wear, wage (war)", ch:9}, {l:"hostis", e:"enemy", ch:9}, {l:"incendo", e:"burn, set on fire", ch:9}, {l:"incola", e:"inhabitant", ch:9}, {l:"invito", e:"invite", ch:9}, {l:"miles", e:"soldier", ch:9}, {l:"mitto", e:"send", ch:9}, {l:"mors", e:"death", ch:9}, {l:"moveo", e:"move", ch:9}, {l:"neco", e:"kill", ch:9}, {l:"occido", e:"kill", ch:9}, {l:"occupo", e:"occupy", ch:9}, {l:"oppidum", e:"town", ch:9}, {l:"oppugno", e:"attack", ch:9}, {l:"patria", e:"country, homeland", ch:9}, {l:"proelium", e:"battle", ch:9}, {l:"rapio", e:"seize, grab", ch:9}, {l:"scutum", e:"shield", ch:9}, {l:"supero", e:"overcome, overpower", ch:9}, {l:"trado", e:"hand over", ch:9}, {l:"vulnero", e:"wound, injure", ch:9},
        // CH 10
        {l:"-que", e:"and", ch:10}, {l:"alii...alii", e:"some...others", ch:10}, {l:"alius", e:"other, another", ch:10}, {l:"amor", e:"love", ch:10}, {l:"circum", e:"around", ch:10}, {l:"coniunx", e:"husband, wife", ch:10}, {l:"doceo", e:"teach", ch:10}, {l:"doctus", e:"educated", ch:10}, {l:"exspecto", e:"wait for", ch:10}, {l:"forte", e:"by chance", ch:10}, {l:"fugio", e:"run away, flee", ch:10}, {l:"inter", e:"among, between", ch:10}, {l:"invenio", e:"find", ch:10}, {l:"iter", e:"journey", ch:10}, {l:"lux", e:"light, daylight", ch:10}, {l:"maritus", e:"husband", ch:10}, {l:"mirabilis", e:"wonderful", ch:10}, {l:"mulier", e:"woman, wife", ch:10}, {l:"nauta", e:"sailor", ch:10}, {l:"navigo", e:"sail", ch:10}, {l:"navis", e:"ship", ch:10}, {l:"necesse", e:"necessary", ch:10}, {l:"nihil", e:"nothing", ch:10}, {l:"parens", e:"parent", ch:10}, {l:"pars", e:"part", ch:10}, {l:"post", e:"after, behind", ch:10}, {l:"quaero", e:"search for, ask", ch:10}, {l:"satis", e:"enough", ch:10}, {l:"statim", e:"at once, immediately", ch:10}, {l:"teneo", e:"hold", ch:10}, {l:"turba", e:"crowd", ch:10}, {l:"tutus", e:"safe", ch:10},
        // CH 11
        {l:"accipio", e:"receive, accept", ch:11}, {l:"advenio", e:"arrive", ch:11}, {l:"autem", e:"but, however", ch:11}, {l:"carus", e:"dear, beloved", ch:11}, {l:"consilium", e:"plan, idea", ch:11}, {l:"debeo", e:"owe, ought, must", ch:11}, {l:"discedo", e:"depart, leave", ch:11}, {l:"ecce!", e:"look!", ch:11}, {l:"intellego", e:"understand, realise", ch:11}, {l:"intro", e:"enter", ch:11}, {l:"neque, nec", e:"and not, nor", ch:11}, {l:"nuntio", e:"announce, report", ch:11}, {l:"pax", e:"peace", ch:11}, {l:"poeta", e:"poet", ch:11}, {l:"porta", e:"gate", ch:11}, {l:"postea", e:"afterwards", ch:11}, {l:"pro", e:"in front of, for", ch:11}, {l:"propter", e:"on account of", ch:11}, {l:"puto", e:"think", ch:11}, {l:"quo?", e:"to where?", ch:11}, {l:"reduco", e:"lead back", ch:11}, {l:"relinquo", e:"leave behind", ch:11}, {l:"servo", e:"save, protect", ch:11}, {l:"socius", e:"ally", ch:11}, {l:"sto", e:"stand", ch:11}, {l:"taceo", e:"be silent", ch:11}, {l:"tempus", e:"time", ch:11}, {l:"unda", e:"wave", ch:11}, {l:"unde?", e:"from where?", ch:11}, {l:"validus", e:"strong", ch:11},
        // CH 12
        {l:"cado", e:"fall", ch:12}, {l:"caput", e:"head", ch:12}, {l:"celer", e:"quick, fast", ch:12}, {l:"colligo", e:"gather, collect", ch:12}, {l:"constituo", e:"decide", ch:12}, {l:"contendo", e:"hasten, march", ch:12}, {l:"cras", e:"tomorrow", ch:12}, {l:"despero", e:"despair", ch:12}, {l:"effugio", e:"escape", ch:12}, {l:"erro", e:"stray, make a mistake", ch:12}, {l:"fortasse", e:"perhaps", ch:12}, {l:"frater", e:"brother", ch:12}, {l:"gens", e:"family, tribe", ch:12}, {l:"gravis", e:"heavy, serious", ch:12}, {l:"heri", e:"yesterday", ch:12}, {l:"hodie", e:"today", ch:12}, {l:"igitur", e:"therefore", ch:12}, {l:"insula", e:"island", ch:12}, {l:"nam", e:"for", ch:12}, {l:"narro", e:"tell, relate", ch:12}, {l:"nemo", e:"no one, nobody", ch:12}, {l:"nox", e:"night", ch:12}, {l:"nullus", e:"no", ch:12}, {l:"porto", e:"carry, take", ch:12}, {l:"regnum", e:"kingdom", ch:12}, {l:"sedeo", e:"sit", ch:12}, {l:"soror", e:"sister", ch:12}, {l:"traho", e:"drag", ch:12}, {l:"vendo", e:"sell", ch:12}, {l:"ventus", e:"wind", ch:12}
    ];

    let selectedChapters = [1], mode = 'MC', limit = 10, speed = false;
    let pool = [], currentIdx = 0, mistakes = [], timer = 60, timerId = null;
    let finalScore = 0, finalAccuracy = 0;

    function init() {
        const wrap = document.getElementById('chapterPool');
        for(let i=1; i<=12; i++) {
            const b = document.createElement('button');
            b.className = `btn ${selectedChapters.includes(i) ? 'active' : ''}`;
            b.innerText = `CH ${i < 10 ? '0'+i : i}`;
            b.onclick = () => {
                if(selectedChapters.includes(i)) { if(selectedChapters.length > 1) selectedChapters = selectedChapters.filter(x=>x!==i); }
                else selectedChapters.push(i);
                b.classList.toggle('active');
                updateStudyList();
            };
            wrap.appendChild(b);
        }
        updateStudyList();
        updateLeaderboardDisplay();
    }

    function setMode(m) {
        mode = m;
        document.getElementById('modeMC').classList.toggle('active', m==='MC');
        document.getElementById('modeType').classList.toggle('active', m==='Type');
    }

    function toggleSpeed() {
        speed = !speed;
        const b = document.getElementById('speedBtn');
        b.classList.toggle('active', speed);
        b.innerText = `Speed Mode: ${speed ? 'On' : 'Off'}`;
    }

    function setLimit(btn, l) {
        limit = l;
        document.querySelectorAll('#limitButtons .btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
    }

    function updateStudyList() {
        const body = document.getElementById('studyTableBody');
        const list = DICT.filter(v => selectedChapters.includes(v.ch));
        body.innerHTML = list.map(v => `<tr><td><strong>${v.l}</strong></td><td>${v.e}</td></tr>`).join('');
    }

    function startTest(isReview) {
        clearInterval(timerId);
        if (isReview) {
            pool = [...mistakes].sort(() => Math.random() - 0.5);
            document.getElementById('nameEntrySection').classList.add('hidden');
        } else {
            pool = DICT.filter(v => selectedChapters.includes(v.ch)).sort(() => Math.random() - 0.5).slice(0, limit);
            document.getElementById('nameEntrySection').classList.remove('hidden');
        }
        
        if (pool.length === 0) return;
        currentIdx = 0; mistakes = [];
        document.getElementById('view-setup').classList.add('hidden');
        document.getElementById('view-results').classList.add('hidden');
        document.getElementById('view-test').classList.remove('hidden');
        
        if(speed) {
            timer = 60; document.getElementById('timerDisplay').classList.remove('hidden');
            timerId = setInterval(() => { timer--; document.getElementById('timerDisplay').innerText = timer; if(timer<=0) endTest(); }, 1000);
        }
        loadWord();
    }

    function loadWord() {
        if(currentIdx >= pool.length) { endTest(); return; }
        const word = pool[currentIdx];
        document.getElementById('activeLatin').innerText = word.l;
        document.getElementById('progressBar').style.width = (currentIdx / pool.length * 100) + "%";
        document.getElementById('feedback').innerText = "";
        
        if(mode === 'MC') {
            document.getElementById('mcBox').classList.remove('hidden');
            document.getElementById('typeBox').classList.add('hidden');
            renderMC(word);
        } else {
            document.getElementById('mcBox').classList.add('hidden');
            document.getElementById('typeBox').classList.remove('hidden');
            const inp = document.getElementById('typeInput'); inp.value = ""; inp.focus();
        }
    }

    function renderMC(word) {
        const box = document.getElementById('mcBox'); box.innerHTML = "";
        let choices = [word.e];
        while(choices.length < 4) {
            let r = DICT[Math.floor(Math.random()*DICT.length)].e;
            if(!choices.includes(r)) choices.push(r);
        }
        choices.sort(() => Math.random() - 0.5).forEach(c => {
            const btn = document.createElement('button'); btn.className = "option-button"; btn.innerText = c;
            btn.onclick = () => {
                if(c === word.e) {
                    btn.classList.add('correct');
                    currentIdx++;
                    setTimeout(loadWord, 250);
                } else {
                    btn.classList.add('wrong');
                    if (!mistakes.find(m => m.l === word.l)) mistakes.push(word);
                    setTimeout(() => btn.classList.remove('wrong'), 500);
                }
            };
            box.appendChild(btn);
        });
    }

    document.getElementById('typeInput').onkeyup = (e) => {
        if(e.key === 'Enter') {
            const word = pool[currentIdx];
            const val = e.target.value.toLowerCase().trim();
            const meanings = word.e.toLowerCase().split(',').map(s=>s.trim());
            if(meanings.some(m => m === val)) {
                currentIdx++; loadWord();
            } else {
                if (!mistakes.find(m => m.l === word.l)) mistakes.push(word);
                document.getElementById('feedback').innerText = "Correction: " + word.e;
            }
        }
    };

    function endTest() {
        clearInterval(timerId);
        document.getElementById('view-test').classList.add('hidden');
        document.getElementById('view-results').classList.remove('hidden');
        const correctCount = pool.length - mistakes.length;
        finalAccuracy = Math.round((correctCount / pool.length) * 100);
        finalScore = (mode === 'Type' ? correctCount * 25 : correctCount * 10);
        document.getElementById('scoreStats').innerText = `Score: ${finalScore} | Accuracy: ${finalAccuracy}%`;
        
        if (mistakes.length > 0) {
            document.getElementById('mistakePrompt').classList.remove('hidden');
            document.getElementById('mistakeCount').innerText = mistakes.length;
        }
        updateLeaderboardDisplay();
    }

    function submitScore() {
        const name = document.getElementById('userName').value.trim() || "Anonymous";
        let scores = JSON.parse(localStorage.getItem('drVocabLead') || "[]");
        scores.push({ name, score: finalScore, accuracy: finalAccuracy });
        scores.sort((a, b) => b.score - a.score || b.accuracy - a.accuracy);
        localStorage.setItem('drVocabLead', JSON.stringify(scores.slice(0, 8)));
        document.getElementById('nameEntrySection').innerHTML = "Submitted!";
        updateLeaderboardDisplay();
    }

    function updateLeaderboardDisplay() {
        const lead = document.getElementById('leaderboardBody'); lead.innerHTML = "";
        const scores = JSON.parse(localStorage.getItem('drVocabLead') || "[]");
        scores.forEach((s, i) => {
            const tr = document.createElement('tr');
            tr.innerHTML = `<td><span class="rank-badge">#${i+1}</span></td><td>${s.name}</td><td>${s.score}</td><td>${s.accuracy}%</td>`;
            lead.appendChild(tr);
        });
    }

    init();
</script>
</body>
</html>
