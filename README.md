# Road_log
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Road Log</title>
    <link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-deep: #0e1525;
            --bg-card: #141f36;
            --text-main: #e8e8e8;
            --accent-green: #59d57a;
            --accent-red: #ff4757;
            --accent-cyan: #00d2d3;
            --accent-yellow: #feca57;
            --accent-orange: #ff9f43;
            --accent-purple: #9b59b6;
            --border-default: #3a496a;
            --font-pixel: 'Press+Start+2P', monospace;
        }

        body { font-family: sans-serif; background-color: var(--bg-deep); color: var(--text-main); padding: 15px; margin: 0; }
        
        /* Pixel Font Utility Classes */
        .pixel-small { font-family: 'Press Start 2P', monospace; font-size: 8px; }
        .pixel-med { font-family: 'Press Start 2P', monospace; font-size: 10px; }
        .pixel-header { font-family: 'Press Start 2P', monospace; font-size: 14px; color: var(--accent-red); margin-top: 5px; }

        /* Header Layout */
        header { display: grid; grid-template-columns: auto 1fr auto; gap: 10px; align-items: center; padding-bottom: 10px; border-bottom: 2px solid #ff4757; margin-bottom: 15px;}
        header .title-block { grid-column: 2; }
        header button { grid-column: 3; padding: 6px 12px; border-radius: 4px; border: 1px solid currentColor; background: none; font-weight: bold; cursor: pointer; text-transform: uppercase; margin-bottom: 5px;}
        .btn-export { color: var(--accent-orange); }
        .btn-email { color: var(--accent-cyan); }

        /* Navigation Layout */
        nav { display: flex; justify-content: space-between; border-bottom: 2px solid var(--border-default); margin-bottom: 15px; }
        nav div { padding: 8px 15px; cursor: pointer; text-transform: uppercase; color: #8a96b3; font-weight: bold; font-size: 0.9rem; border-bottom: 2px solid transparent; }
        nav div.active { color: var(--accent-orange); border-bottom: 2px solid var(--accent-orange); }

        /* Subheader Layout */
        .section-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px; text-transform: uppercase; color: #aaa; font-size: 0.8rem; }
        .date-badge { padding: 4px 10px; border-radius: 4px; background-color: var(--accent-red); color: white; font-family: var(--font-pixel); font-size: 8px; }

        /* Grid of Log Buttons */
        .log-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; margin-bottom: 15px; }
        .log-card { background-color: var(--bg-card); padding: 15px; border-radius: 8px; display: flex; align-items: center; gap: 12px; border-width: 2px; border-style: solid; border-color: transparent; }
        .log-card img { width: 24px; height: 24px; }
        .log-title { color: #8a96b3; font-size: 0.8rem; text-transform: uppercase; font-weight: bold; }
        .log-value { font-size: 1.1rem; font-weight: bold; }
        
        /* Neon-border Classes for Log Cards */
        .card-fuel { border-color: var(--accent-red); }
        .card-food { border-color: var(--accent-cyan); }
        .card-miles { border-color: var(--accent-yellow); }
        .card-tolls { border-color: var(--accent-orange); }
        .card-misc { border-color: var(--accent-purple); }

        /* Summary Total Bar */
        .summary-bar { background-color: var(--bg-card); padding: 15px; border-radius: 8px; display: flex; justify-content: space-between; align-items: center; border: 2px solid #59d57a; font-weight: bold;}
        .summary-title { color: #8a96b3; font-size: 0.8rem; text-transform: uppercase; }
        .summary-total { color: var(--accent-orange); font-size: 1.4rem; }
        .summary-ppg { color: #8a96b3; font-size: 0.8rem; margin-top: 3px; }

        /* Footer Prompt */
        .footer-prompt { text-align: center; color: #8a96b3; font-size: 0.9rem; font-style: italic; margin-top: 15px; font-weight: bold; }

    </style>
</head>
<body>

    <header>
        <img src="https://static.thenounproject.com/png/221588-200.png" width="30" height="30" alt="Truck Icon" style="filter: invert(1);">
        <div class="title-block">
            <div class="pixel-small" style="color:#aaa;">TRUCK EXPENSE TRACKER</div>
            <div class="pixel-header">ROAD LOG</div>
        </div>
        <div style="display:flex; flex-direction:column;">
            <button class="pixel-small btn-export" onclick="exportCSV()">EXPORT</button>
            <button class="pixel-small btn-email" onclick="alert('Function not active')">EMAIL</button>
        </div>
    </header>

    <nav>
        <div class="active">LOG IT</div>
        <div>TODAY</div>
        <div>THIS WEEK</div>
    </nav>

    <div class="section-header">
        <div>TAP TO LOG</div>
        <div class="date-badge" id="currentDateBadge">May 5, 2026</div>
    </div>

    <div class="log-grid">
        <div class="log-card card-fuel" onclick="logPrompt('fuel')">
            <img src="https://static.thenounproject.com/png/3475765-200.png" style="filter: invert(1); filter: sepia(1) hue-rotate(-50deg) saturate(5);">
            <div><div class="log-title">FUEL</div><div class="log-value" id="fuelVal">$0.00</div></div>
        </div>
        <div class="log-card card-food" onclick="logPrompt('food')">
            <img src="https://static.thenounproject.com/png/1376823-200.png" style="filter: invert(1); filter: sepia(1) hue-rotate(130deg) saturate(5);">
            <div><div class="log-title">FOOD</div><div class="log-value" id="foodVal">$0.00</div></div>
        </div>
        <div class="log-card card-miles" onclick="logPrompt('miles')">
            <img src="https://static.thenounproject.com/png/1131100-200.png" style="filter: invert(1); filter: sepia(1) hue-rotate(0deg) saturate(5);">
            <div><div class="log-title">MILES</div><div class="log-value" id="milesVal">0 mi</div></div>
        </div>
        <div class="log-card card-tolls" onclick="logPrompt('tolls')">
            <img src="https://static.thenounproject.com/png/358872-200.png" style="filter: invert(1); filter: sepia(1) hue-rotate(10deg) saturate(5);">
            <div><div class="log-title">TOLLS/PARK</div><div class="log-value" id="tollsVal">$0.00</div></div>
        </div>
        <div class="log-card card-misc" onclick="logPrompt('misc')">
            <img src="https://static.thenounproject.com/png/1020275-200.png" style="filter: invert(1); filter: sepia(1) hue-rotate(240deg) saturate(5);">
            <div><div class="log-title">MISC</div><div class="log-value" id="miscVal">$0.00</div></div>
        </div>
    </div>

    <div class="summary-bar">
        <div>
            <div class="summary-title">TOTAL SPEND</div>
            <div class="summary-ppg" id="ppgVal">PRICE/GAL: N/A</div>
        </div>
        <div class="summary-total" id="dailyTotalVal">$0.00</div>
    </div>

    <div class="footer-prompt">No entries yet - tap a button above to log.</div>

    <script>
        // Set the dynamic date badge to match the user's provided time
        const initialDate = "May 5, 2026";
        document.getElementById('currentDateBadge').innerText = initialDate;

        // Core data structure (now including Gallons for ppg calculation)
        let dailyData = JSON.parse(localStorage.getItem('roadLogDaily')) || { 
            fuel: 0, gallons: 0, food: 0, miles: 0, tolls: 0, misc: 0, 
            lastDate: new Date().toLocaleDateString('en-US') 
        };
        let history = JSON.parse(localStorage.getItem('roadLogHistory')) || [];

        // Simple prompt logic for inputting data (can be refined to a custom form later)
        function logPrompt(type) {
            let newVal = 0;
            if (type === 'fuel') {
                const cost = parseFloat(prompt("Enter FUEL Cost ($):")) || 0;
                const gals = parseFloat(prompt("Enter FUEL Gallons:")) || 0;
                dailyData.fuel += cost;
                dailyData.gallons += gals;
            } else if (type === 'miles') {
                newVal = parseFloat(prompt(`Enter ${type.toUpperCase()} (mi):`)) || 0;
                dailyData[type] += newVal;
            } else {
                newVal = parseFloat(prompt(`Enter ${type.toUpperCase()} Cost ($):`)) || 0;
                dailyData[type] += newVal;
            }
            saveData();
        }

        // Logic to calculate PPG and Totals and update the UI
        function saveData() {
            localStorage.setItem('roadLogDaily', JSON.stringify(dailyData));
            updateUI();
        }

        function updateUI() {
            document.getElementById('fuelVal').innerText = `$${dailyData.fuel.toFixed(2)}`;
            document.getElementById('foodVal').innerText = `$${dailyData.food.toFixed(2)}`;
            document.getElementById('milesVal').innerText = `${dailyData.miles} mi`;
            document.getElementById('tollsVal').innerText = `$${dailyData.tolls.toFixed(2)}`;
            document.getElementById('miscVal').innerText = `$${dailyData.misc.toFixed(2)}`;

            // Dynamic daily total calculation
            const dailyTotal = dailyData.fuel + dailyData.food + dailyData.tolls + dailyData.misc;
            document.getElementById('dailyTotalVal').innerText = `$${dailyTotal.toFixed(2)}`;

            // Price/Gal calculation (Weighted average for the day)
            if (dailyData.gallons > 0) {
                const ppg = (dailyData.fuel / dailyData.gallons).toFixed(3);
                document.getElementById('ppgVal').innerText = `PRICE/GAL: $${ppg}`;
            } else {
                document.getElementById('ppgVal').innerText = "PRICE/GAL: N/A";
            }
        }

        // --- Core Application Logic (Midnight Reset and CSV Export) ---

        // Check date logic
        function checkDate() {
            const todayStr = new Date().toLocaleDateString('en-US');
            if (dailyData.lastDate !== todayStr) {
                // It's a new day! Save yesterday to history and reset
                history.push({...dailyData});
                localStorage.setItem('roadLogHistory', JSON.stringify(history));
                dailyData = { fuel: 0, gallons: 0, food: 0, miles: 0, tolls: 0, misc: 0, lastDate: todayStr };
                saveData();
            }
            updateUI();
        }

        function exportCSV() {
            let csv = "Date,FuelCost,Gallons,Food,Miles,Tolls,Misc\n";
            history.forEach(row => {
                csv += `${row.lastDate},${row.fuel},${row.gallons},${row.food},${row.miles},${row.tolls},${row.misc}\n`;
            });
            const blob = new Blob([csv], { type: 'text/csv' });
            const url = window.URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.setAttribute('href', url);
            a.setAttribute('download', 'trucking_log.csv');
            a.click();
        }

        setInterval(checkDate, 60000); // Check the date every minute
        checkDate(); // Run immediately on load

    </script>
</body>
</html>
