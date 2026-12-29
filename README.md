<!DOCTYPE html>
<html lang="nl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-title" content="RekenApp" />
  <title>Rekenmachine</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, sans-serif;
      background: #f2f2f7;
      color: #111;
      padding: 16px;
    }
    .app {
      max-width: 420px;
      margin: 0 auto;
    }
    .topbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
    }
    h1 { font-size: 22px; margin: 0; }
    select, button {
      font-size: 16px;
      border-radius: 12px;
      border: none;
      padding: 10px 12px;
    }
    select { background: #fff; }
    .display {
      background: #fff;
      border-radius: 16px;
      padding: 18px;
      font-size: 42px;
      font-weight: 700;
      text-align: right;
      min-height: 86px;
      overflow: hidden;
      margin-bottom: 12px;
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
    }
    .grid button {
      height: 64px;
      font-size: 22px;
      font-weight: 600;
      background: #fff;
    }
    .grid button.op { background: #dbeafe; }
    .grid button.func { background: #e5e7eb; }
    .grid button.eq { background: #bfdbfe; }
    .history {
      margin-top: 16px;
      background: #fff;
      border-radius: 16px;
      padding: 12px;
    }
    .history h2 { font-size: 18px; margin: 0 0 8px; }
    .history-item {
      padding: 8px 0;
      border-bottom: 1px solid #eee;
      font-size: 15px;
    }
    .history-item:last-child { border-bottom: none; }
    .empty { color: #777; font-size: 15px; }
    .clear-history {
      margin-top: 8px;
      background: #fee2e2;
      width: 100%;
    }
  </style>
</head>
<body>
  <div class="app">
    <div class="topbar">
      <h1 id="title">Rekenmachine</h1>
      <select id="language">
        <option value="nl">Nederlands</option>
        <option value="en">English</option>
      </select>
    </div>

    <div class="display" id="display">0</div>

    <div class="grid">
      <button class="func" data-key="C">C</button>
      <button class="func" data-key="⌫">⌫</button>
      <button class="op" data-key="÷">÷</button>
      <button class="op" data-key="×">×</button>

      <button data-key="7">7</button>
      <button data-key="8">8</button>
      <button data-key="9">9</button>
      <button class="op" data-key="-">-</button>

      <button data-key="4">4</button>
      <button data-key="5">5</button>
      <button data-key="6">6</button>
      <button class="op" data-key="+">+</button>

      <button data-key="1">1</button>
      <button data-key="2">2</button>
      <button data-key="3">3</button>
      <button class="eq" data-key="=">=</button>

      <button data-key="0">0</button>
      <button data-key=".">.</button>
      <button></button>
      <button></button>
    </div>

    <div class="history">
      <h2 id="historyTitle">Geschiedenis</h2>
      <div id="historyList"></div>
      <button class="clear-history" id="clearHistory">Wis geschiedenis</button>
    </div>
  </div>

  <script>
    const translations = {
      nl: {
        title: "Rekenmachine",
        history: "Geschiedenis",
        clearHistory: "Wis geschiedenis",
        noHistory: "Nog geen berekeningen"
      },
      en: {
        title: "Calculator",
        history: "History",
        clearHistory: "Clear history",
        noHistory: "No history yet"
      }
    };

    let lang = localStorage.getItem("calc_lang") || "nl";
    let current = "0";
    let previous = null;
    let operation = null;
    let resetNext = false;
    let history = JSON.parse(localStorage.getItem("calc_history") || "[]");

    const display = document.getElementById("display");
    const language = document.getElementById("language");
    const title = document.getElementById("title");
    const historyTitle = document.getElementById("historyTitle");
    const historyList = document.getElementById("historyList");
    const clearHistoryBtn = document.getElementById("clearHistory");

    language.value = lang;

    function t(key) {
      return translations[lang][key];
    }

    function updateTexts() {
      title.textContent = t("title");
      historyTitle.textContent = t("history");
      clearHistoryBtn.textContent = t("clearHistory");
      renderHistory();
    }

    function formatNumber(value) {
      if (!isFinite(value)) return "Error";
      if (Number.isInteger(value)) return String(value);
      return String(Number(value.toFixed(8)));
    }

    function updateDisplay() {
      display.textContent = current;
    }

    function calculate(a, b, op) {
      if (op === "+") return a + b;
      if (op === "-") return a - b;
      if (op === "×") return a * b;
      if (op === "÷") return b === 0 ? NaN : a / b;
      return b;
    }

    function pressDigit(d) {
      if (resetNext) {
        current = d;
        resetNext = false;
      } else {
        current = current === "0" ? d : current + d;
      }
      updateDisplay();
    }

    function pressDecimal() {
      if (resetNext) {
        current = "0.";
        resetNext = false;
      } else if (!current.includes(".")) {
        current += ".";
      }
      updateDisplay();
    }

    function pressOperation(op) {
      const value = parseFloat(current);

      if (operation !== null && previous !== null) {
        const result = calculate(previous, value, operation);
        if (Number.isNaN(result)) {
          current = "Error";
          previous = null;
          operation = null;
          resetNext = true;
          updateDisplay();
          return;
        }
        current = formatNumber(result);
        previous = result;
      } else {
        previous = value;
      }

      operation = op;
      resetNext = true;
      updateDisplay();
    }

    function pressEquals() {
      if (operation === null || previous === null) return;

      const value = parseFloat(current);
      const result = calculate(previous, value, operation);

      if (Number.isNaN(result)) {
        current = "Error";
        previous = null;
        operation = null;
        resetNext = true;
        updateDisplay();
        return;
      }

      const text = `${formatNumber(previous)} ${operation} ${formatNumber(value)} = ${formatNumber(result)}`;
      history.unshift(text);
      if (history.length > 50) history = history.slice(0, 50);
      localStorage.setItem("calc_history", JSON.stringify(history));

      current = formatNumber(result);
      previous = null;
      operation = null;
      resetNext = true;

      updateDisplay();
      renderHistory();
    }

    function backspace() {
      if (resetNext) return;
      current = current.length > 1 ? current.slice(0, -1) : "0";
      updateDisplay();
    }

    function clearAll() {
      current = "0";
      previous = null;
      operation = null;
      resetNext = false;
      updateDisplay();
    }

    function renderHistory() {
      historyList.innerHTML = "";

      if (history.length === 0) {
        const p = document.createElement("p");
        p.className = "empty";
        p.textContent = t("noHistory");
        historyList.appendChild(p);
        return;
      }

      history.forEach(item => {
        const div = document.createElement("div");
        div.className = "history-item";
        div.textContent = item;
        historyList.appendChild(div);
      });
    }

    document.querySelectorAll("button[data-key]").forEach(btn => {
      btn.addEventListener("click", () => {
        const key = btn.dataset.key;

        if (/^[0-9]$/.test(key)) pressDigit(key);
        else if (key === ".") pressDecimal();
        else if (["+", "-", "×", "÷"].includes(key)) pressOperation(key);
        else if (key === "=") pressEquals();
        else if (key === "C") clearAll();
        else if (key === "⌫") backspace();
      });
    });

    language.addEventListener("change", () => {
      lang = language.value;
      localStorage.setItem("calc_lang", lang);
      updateTexts();
    });

    clearHistoryBtn.addEventListener("click", () => {
      history = [];
      localStorage.removeItem("calc_history");
      renderHistory();
    });

    updateTexts();
    updateDisplay();
    renderHistory();
  </script>
</body>
</html>
