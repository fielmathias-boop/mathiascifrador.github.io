@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@600&display=swap');

body {
    background: linear-gradient(135deg,#232526,#414345 100%);
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    margin: 0;
}

.calc-container {
    background: rgba(30,33,38,0.98);
    box-shadow: 0 10px 30px #000a, 0 1.5px 10px #08f6  inset;
    border-radius: 25px;
    padding: 2rem;
    min-width: 340px;
    display: flex;
    flex-direction: column;
    align-items: center;
    border: 2px solid #3ff0cd;
}

.calc-title {
    font-family: 'Orbitron', sans-serif;
    font-size: 2rem;
    color: #3ff0cd;
    letter-spacing: 0.12em;
    margin-bottom: 0.5em;
    text-shadow: 0 0 8px #3ff0cd44;
}

.calc-display {
    font-family: 'Orbitron', monospace;
    width: 100%;
    background: #1a1c22;
    color: #3ff0cd;
    border-radius: 12px;
    font-size: 2.2em;
    text-align: right;
    padding: 0.5em 0.7em;
    margin-bottom: 1.3em;
    box-shadow: inset 0 0 10px #3ff0cd26, 0 1px 2px #111c;
    letter-spacing: 2px;
    min-height: 1.5em;
    user-select: text;
}

.calc-buttons {
    display: grid;
    grid-template-columns: repeat(4, 72px);
    grid-template-rows: repeat(5, 55px);
    gap: 14px;
}

.btn {
    font-family: 'Orbitron', 'Segoe UI', Arial, sans-serif;
    font-size: 1.4em;
    background: linear-gradient(135deg,#232526,#3a3a4d 80%);
    color: #fff;
    border: none;
    border-radius: 14px;
    box-shadow: 0 2px 8px #0fc4b344, 0 1px 2px #0008;
    cursor: pointer;
    transition: background 0.23s, color 0.2s, box-shadow 0.18s;
    outline: none;
}

.btn:active,
.btn:hover {
    background: linear-gradient(135deg, #3ff0cd, #232526 90%);
    color: #111;
    box-shadow: 0 0 18px #3ff0cd88, 0 1px 10px #0ff7;
}

.equal {
    grid-row: 4 / span 2;
    grid-column: 4 / 5;
    background: linear-gradient(135deg, #3ff0cd 70%, #31b3a3 80%);
    color: #0e2222;
    font-size: 1.55em;
    font-weight: bold;
    box-shadow: 0 0 16px #3ff0cd44, 0 2px 4px #0ff4;
}

.zero {
    grid-column: 1 / span 2;
}

.btn[data-value="C"] {
    color: #f23d76;
    background: linear-gradient(135deg, #36194f97, #111215 90%);
    font-weight: bold;
}

.btn[data-value="Back"] {
    color: #ffb437;
    background: linear-gradient(135deg, #36334f97, #181815 90%);
    font-size: 1.35em;
}

.btn[data-value="/"], 
.btn[data-value="*"], 
.btn[data-value="-"], 
.btn[data-value="+"] {
    color: #3ff0cd;
}

@media (max-width: 600px) {
    .calc-container { min-width: 90vw; }
    .calc-buttons { grid-template-columns: repeat(4, 1fr); }
}