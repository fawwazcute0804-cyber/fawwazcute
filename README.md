<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Definite Integration Calculator</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/mathjs/11.8.0/math.js"></script>
    <style>
        :root {
            --primary: #2563eb;
            --primary-hover: #1d4ed8;
            --bg: #f8fafc;
            --card: #ffffff;
            --text: #1e293b;
            --border: #e2e8f0;
        }

        body {
            font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background-color: var(--bg);
            color: var(--text);
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
        }

        .container {
            width: 100%;
            max-width: 1000px;
            background: var(--card);
            padding: 24px;
            border-radius: 12px;
            box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
        }

        h1 {
            font-size: 1.5rem;
            margin-top: 0;
            margin-bottom: 20px;
            text-align: center;
        }

        .grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 24px;
        }

        @media (min-width: 768px) {
            .grid {
                grid-template-columns: 350px 1fr;
            }
        }

        .controls {
            display: flex;
            flex-direction: column;
            gap: 16px;
        }

        .input-group {
            display: flex;
            flex-direction: column;
            gap: 6px;
        }

        label {
            font-weight: 600;
            font-size: 0.9rem;
        }

        input {
            padding: 10px;
            border: 1px solid var(--border);
            border-radius: 6px;
            font-size: 1rem;
            outline: none;
            transition: border-color 0.2s;
        }

        input:focus {
            border-color: var(--primary);
        }

        .limits-group {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 12px;
        }

        button {
            background-color: var(--primary);
            color: white;
            border: none;
            padding: 12px;
            border-radius: 6px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: background-color 0.2s;
        }

        button:hover {
            background-color: var(--primary-hover);
        }

        .result-box {
            margin-top: 10px;
            padding: 16px;
            background-color: #f1f5f9;
            border-radius: 6px;
            border-left: 4px solid var(--primary);
        }

        .result-title {
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            color: #64748b;
            margin-bottom: 4px;
        }

        .result-value {
            font-size: 1.4rem;
            font-weight: 700;
            font-family: monospace;
        }

        .error {
            color: #dc2626;
            background-color: #fef2f2;
            border-left-color: #dc2626;
        }

        .visualizer {
            position: relative;
            min-height: 300px;
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 8px;
        }

        canvas {
            width: 100% !important;
            height: 100% !important;
        }

        .info-text {
            font-size: 0.8rem;
            color: #64748b;
            line-height: 1.4;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>Definite Integration Visualizer</h1>
    
    <div class="grid">
        <div class="controls">
            <div class="input-group">
                <label for="function-input">Function f(x)</label>
                <input type="text" id="function-input" value="x^2 - 2x" placeholder="e.g., sin(x), x^2, exp(x)">
            </div>

            <div class="limits-group">
                <div class="input-group">
                    <label for="limit-a">Lower Limit (a)</label>
                    <input type="number" id="limit-a" value="0" step="any">
                </div>
                <div class="input-group">
                    <label for="limit-b">Upper Limit (b)</label>
                    <input type="number" id="limit-b" value="3" step="any">
                </div>
            </div>

            <button id="calculate-btn">Calculate & Plot</button>

            <div id="result-container" class="result-box">
                <div class="result-title">Definite Integral Value</div>
                <div id="result-value" class="result-value">0.0000</div>
            </div>
            
            <div class="info-text">
                * Supports standard math notation like <code>x^2</code>, <code>sin(x)</code>, <code>cos(x)</code>, <code>tan(x)</code>, <code>log(x)</code>, <code>sqrt(x)</code>, and <code>exp(x)</code>.
            </div>
        </div>

        <div class="visualizer">
            <canvas id="plotCanvas"></canvas>
        </div>
    </div>
</div>

<script>
    let chart = null;

    document.getElementById('calculate-btn').addEventListener('click', calculateAndPlot);
    // Also calculate on pressing Enter inside inputs
    document.querySelectorAll('input').forEach(input => {
        input.addEventListener('keypress', (e) => {
            if (e.key === 'Enter') calculateAndPlot();
        });
    });

    function calculateAndPlot() {
        const exprString = document.getElementById('function-input').value;
        const a = parseFloat(document.getElementById('limit-a').value);
        const b = parseFloat(document.getElementById('limit-b').value);
        const resultContainer = document.getElementById('result-container');
        const resultValue = document.getElementById('result-value');

        if (isNaN(a) || !isFinite(a) || isNaN(b) || !isFinite(b)) {
            showError("Please enter valid numeric limits.");
            return;
        }

        try {
            // Compile expression via math.js
            const expr = math.compile(exprString);
            
            // 1. Calculate the Definite Integral using Simpson's Rule (N = 1000 for high precision)
            const N = 1000; 
            const h = (b - a) / N;
            let integrationSum = expr.evaluate({x: a}) + expr.evaluate({x: b});

            for (let i = 1; i < N; i++) {
                const x = a + i * h;
                integrationSum += (i % 2 === 0 ? 2 : 4) * expr.evaluate({x: x});
            }
            const integralResult = (h / 3) * integrationSum;

            // Display result safely
            resultContainer.classList.remove('error');
            if(isNaN(integralResult) || !isFinite(integralResult)) {
                throw new Error("The function is undefined or contains imaginary results within these bounds.");
            }
            resultValue.textContent = Number(integralResult.toFixed(5)).toString();

            // 2. Prepare Data Points for Charting
            // Generate a padded view window wider than just [a, b] to give Desmos-like context
            const range = Math.abs(b - a) || 2;
            const viewMin = Math.min(a, b) - range * 0.5;
            const viewMax = Math.max(a, b) + range * 0.5;
            
            const totalPoints = 200;
            const step = (viewMax - viewMin) / totalPoints;
            
            const lineData = [];
            const fillData = [];

            for (let i = 0; i <= totalPoints; i++) {
                const x = viewMin + i * step;
                let y;
                try {
                    y = expr.evaluate({x: x});
                } catch(e) {
                    y = null; // Skip plotting points where function is undefined
                }

                if (typeof y === 'number' && isFinite(y)) {
                    lineData.push({x
