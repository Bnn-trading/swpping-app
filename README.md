# swpping-app <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Swapping App · exchange two values</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', sans-serif;
            background: linear-gradient(145deg, #f6f9fc 0%, #e2eef9 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 1rem;
            margin: 0;
        }

        .card {
            background: rgba(255, 255, 255, 0.8);
            backdrop-filter: blur(8px);
            -webkit-backdrop-filter: blur(8px);
            border-radius: 2.5rem;
            padding: 2.5rem 2rem;
            max-width: 700px;
            width: 100%;
            box-shadow: 0 25px 40px -12px rgba(0, 20, 40, 0.35),
                        0 8px 18px rgba(0, 0, 0, 0.05),
                        inset 0 1px 2px rgba(255, 255, 255, 0.8);
            border: 1px solid rgba(255, 255, 255, 0.6);
            transition: all 0.2s ease;
        }

        h1 {
            font-size: 2.2rem;
            font-weight: 700;
            letter-spacing: -0.01em;
            color: #0b2b44;
            display: flex;
            align-items: center;
            gap: 0.6rem;
            margin-bottom: 0.6rem;
            padding-bottom: 0.75rem;
            border-bottom: 3px dashed #b6d4e8;
        }

        h1 span {
            background: #1e6f9f;
            color: white;
            font-size: 1.4rem;
            width: 2.8rem;
            height: 2.8rem;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            border-radius: 1.4rem;
            box-shadow: 0 6px 12px -4px #1e6f9f80;
            transform: rotate(3deg);
        }

        .subhead {
            color: #3a5e7a;
            font-weight: 400;
            margin-bottom: 2rem;
            font-size: 1.05rem;
            padding-left: 0.25rem;
        }

        .swap-panel {
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
            margin-bottom: 2rem;
        }

        .value-group {
            display: flex;
            align-items: center;
            gap: 1rem;
            flex-wrap: wrap;
        }

        .value-box {
            flex: 1;
            min-width: 160px;
            background: #ffffffd9;
            border-radius: 1.8rem;
            padding: 0.5rem 1rem 0.5rem 1.5rem;
            display: flex;
            align-items: center;
            box-shadow: 0 10px 18px -8px rgba(0, 30, 50, 0.15),
                        inset 0 0 0 1px rgba(255, 255, 255, 0.9),
                        inset 0 0 0 2px #d9e9f5;
            transition: box-shadow 0.2s;
        }

        .value-box:focus-within {
            box-shadow: 0 10px 18px -6px #1e6f9f60,
                        inset 0 0 0 1px #ffffff,
                        inset 0 0 0 3px #1e6f9f;
        }

        .value-box label {
            font-weight: 600;
            color: #1a4968;
            font-size: 1.1rem;
            margin-right: 0.5rem;
            background: #e8f0f9;
            padding: 0.3rem 1rem;
            border-radius: 2rem;
            letter-spacing: 0.3px;
        }

        .value-box input {
            border: none;
            background: transparent;
            font-size: 1.3rem;
            font-weight: 500;
            padding: 0.8rem 0.5rem;
            width: 100%;
            outline: none;
            color: #0f344b;
            font-family: 'SF Mono', 'Fira Code', monospace;
        }

        .value-box input::placeholder {
            color: #97b8cf;
            font-weight: 400;
            font-size: 1rem;
        }

        .swap-icon {
            font-size: 2rem;
            font-weight: 300;
            color: #1e6f9f;
            background: #ffffffcc;
            width: 3.5rem;
            height: 3.5rem;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 50%;
            box-shadow: 0 8px 16px -8px #0b2b4460, 0 0 0 1px #c6ddec inset;
            flex-shrink: 0;
            transition: transform 0.3s;
            user-select: none;
        }

        .actions {
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
            justify-content: center;
            margin-top: 0.5rem;
        }

        .btn {
            border: none;
            font-weight: 600;
            font-size: 1.1rem;
            padding: 1rem 2rem;
            border-radius: 3rem;
            cursor: pointer;
            transition: all 0.2s ease;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 0.5rem;
            background: white;
            color: #1e6f9f;
            box-shadow: 0 8px 16px -8px #0b2b4460, 0 0 0 1px #c6ddec inset;
            flex: 1 1 auto;
            min-width: 140px;
            letter-spacing: 0.2px;
        }

        .btn-primary {
            background: #1e6f9f;
            color: white;
            box-shadow: 0 14px 22px -10px #1e6f9f, 0 0 0 1px #ffffff40 inset;
        }

        .btn-primary:hover {
            background: #155b84;
            transform: scale(1.02);
            box-shadow: 0 18px 26px -10px #1e6f9f;
        }

        .btn-secondary:hover {
            background: #e7f1f9;
            transform: scale(1.02);
            box-shadow: 0 8px 16px -8px #0b2b4480, 0 0 0 2px #b6d4e8 inset;
        }

        .btn:active {
            transform: scale(0.98);
        }

        .status-badge {
            background: #f0f7ff;
            border-radius: 4rem;
            padding: 0.6rem 1.5rem;
            text-align: center;
            font-size: 0.95rem;
            font-weight: 500;
            color: #155b84;
            box-shadow: inset 0 1px 4px #b6d4e850, 0 4px 8px -6px #0b2b4420;
            border: 1px solid #ffffffd0;
            margin-top: 1.4rem;
            transition: all 0.15s;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 0.5rem;
            flex-wrap: wrap;
        }

        .status-badge i {
            font-style: normal;
            font-size: 1.2rem;
        }

        .history {
            margin-top: 1.8rem;
            background: #ffffffb3;
            border-radius: 2rem;
            padding: 1rem 1.2rem;
            backdrop-filter: blur(4px);
            border: 1px solid #ffffffd0;
        }

        .history-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-weight: 600;
            color: #1a4968;
            padding: 0 0.4rem 0.6rem 0.4rem;
            border-bottom: 1px solid #c2d9ec;
            margin-bottom: 0.8rem;
            font-size: 0.95rem;
            letter-spacing: 0.3px;
        }

        .history-list {
            list-style: none;
            display: flex;
            flex-direction: column;
            gap: 0.5rem;
            max-height: 120px;
            overflow-y: auto;
            padding-right: 0.3rem;
        }

        .history-list li {
            background: #f4faff;
            padding: 0.6rem 1rem;
            border-radius: 2rem;
            font-size: 0.9rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            color: #0d3c5a;
            font-weight: 500;
            border: 1px solid #d7e7f5;
            box-shadow: 0 2px 6px -4px #0b2b4420;
            word-break: break-word;
        }

        .history-list .swap-arrow {
            color: #1e6f9f;
            font-weight: 700;
            background: #ffffff;
            border-radius: 1rem;
            padding: 0.15rem 0.6rem;
            font-size: 0.8rem;
            letter-spacing: 0.5px;
        }

        .history-list li span:first-child {
            font-family: monospace;
            background: #e2eef9;
            padding: 0.2rem 0.7rem;
            border-radius: 1.5rem;
            font-size: 0.85rem;
        }

        .clear-history {
            background: none;
            border: none;
            color: #7a9bb3;
            cursor: pointer;
            font-size: 0.8rem;
            font-weight: 500;
            padding: 0.2rem 0.8rem;
            border-radius: 2rem;
            transition: 0.15s;
        }

        .clear-history:hover {
            background: #e2eef9;
            color: #1e6f9f;
        }

        .empty-history {
            color: #8aaec5;
            text-align: center;
            padding: 1rem 0;
            font-style: italic;
            font-size: 0.9rem;
        }

        @media (max-width: 550px) {
            .card { padding: 1.8rem 1.2rem; }
            h1 { font-size: 1.8rem; }
            .value-box { padding: 0.3rem 0.8rem 0.3rem 1rem; }
            .value-box label { font-size: 0.95rem; padding: 0.2rem 0.7rem; }
            .value-box input { font-size: 1.1rem; }
            .swap-icon { width: 2.8rem; height: 2.8rem; font-size: 1.6rem; }
            .btn { padding: 0.9rem 1.2rem; font-size: 1rem; }
        }
    </style>
</head>
<body>
    <div class="card">
        <h1>
            <span>⇄</span> Swapping App
        </h1>
        <div class="subhead">exchange two values instantly — safe, fast, reversible</div>

        <div class="swap-panel">
            <div class="value-group">
                <div class="value-box">
                    <label for="valueA">A</label>
                    <input type="text" id="valueA" placeholder="e.g. Hello" value="Apple" autocomplete="off">
                </div>
                <div class="swap-icon" aria-hidden="true">⇄</div>
                <div class="value-box">
                    <label for="valueB">B</label>
                    <input type="text" id="valueB" placeholder="e.g. World" value="Orange" autocomplete="off">
                </div>
            </div>
        </div>

        <div class="actions">
            <button class="btn btn-primary" id="swapBtn" title="Swap values (Ctrl+Enter)">
                <span>⇆</span> Swap now
            </button>
            <button class="btn btn-secondary" id="resetBtn" title="Reset to defaults">
                <span>↺</span> Reset
            </button>
        </div>

        <div class="status-badge" id="statusMessage">
            <i>✨</i> Ready to swap — values are independent
        </div>

        <!-- History section -->
        <div class="history">
            <div class="history-header">
                <span>📋 Recent swaps</span>
                <button class="clear-history" id="clearHistoryBtn" title="Clear history">clear all</button>
            </div>
            <ul class="history-list" id="historyList">
                <!-- dynamic history items will appear here -->
                <li class="empty-history">no swaps recorded yet</li>
            </ul>
        </div>
    </div>

    <script>
        (function(){
            // ----- DOM elements -----
            const inputA = document.getElementById('valueA');
            const inputB = document.getElementById('valueB');
            const swapBtn = document.getElementById('swapBtn');
            const resetBtn = document.getElementById('resetBtn');
            const statusEl = document.getElementById('statusMessage');
            const historyList = document.getElementById('historyList');
            const clearHistoryBtn = document.getElementById('clearHistoryBtn');

            // ----- state -----
            let swapHistory = [];        // array of { a, b, timestamp }
            const MAX_HISTORY = 6;

            // helper: update status badge with a message and optional emoji
            function setStatus(message, emoji = '✨') {
                statusEl.innerHTML = `<i>${emoji}</i> ${message}`;
            }

            // helper: render history list from swapHistory array
            function renderHistory() {
                if (!historyList) return;

                if (swapHistory.length === 0) {
                    historyList.innerHTML = '<li class="empty-history">no swaps recorded yet</li>';
                    return;
                }

                const fragment = document.createDocumentFragment();
                // show newest first (reverse chronological)
                const reversed = [...swapHistory].reverse();
                for (const entry of reversed) {
                    const li = document.createElement('li');
                    // format: "A: [value]  ⇄  B: [value]"
                    const aText = entry.a.length > 18 ? entry.a.slice(0, 16) + '…' : entry.a;
                    const bText = entry.b.length > 18 ? entry.b.slice(0, 16) + '…' : entry.b;

                    li.innerHTML = `
                        <span title="${escapeHtml(entry.a)}">${escapeHtml(aText)}</span>
                        <span class="swap-arrow">⇄</span>
                        <span title="${escapeHtml(entry.b)}">${escapeHtml(bText)}</span>
                    `;
                    fragment.appendChild(li);
                }
                historyList.innerHTML = '';
                historyList.appendChild(fragment);
            }

            // simple escape to prevent XSS in history display
            function escapeHtml(unsafe) {
                return unsafe
                    .replace(/&/g, "&amp;")
                    .replace(/</g, "&lt;")
                    .replace(/>/g, "&gt;")
                    .replace(/"/g, "&quot;")
                    .replace(/'/g, "&#039;");
            }

            // add swap to history (only if values differ OR always? — we add always, but if both empty we might skip? let's record only if at least one is non-empty to keep meaningful)
            function addToHistory(valueA, valueB) {
                // avoid recording if both are empty strings (optional)
                if (valueA.trim() === '' && valueB.trim() === '') {
                    // still record? maybe not meaningful, but let's skip to avoid spam
                    return;
                }
                swapHistory.push({
                    a: valueA,
                    b: valueB,
                    timestamp: Date.now()
                });
                // keep only last MAX_HISTORY entries
                if (swapHistory.length > MAX_HISTORY) {
                    swapHistory = swapHistory.slice(-MAX_HISTORY);
                }
                renderHistory();
            }

            // clear history
            function clearHistory() {
                swapHistory = [];
                renderHistory();
                setStatus('History cleared', '🧹');
            }

            // ----- core swap function -----
            function performSwap() {
                const a = inputA.value;
                const b = inputB.value;

                // swap values in the input fields
                inputA.value = b;
                inputB.value = a;

                // add to history (original values before swap)
                addToHistory(a, b);

                // update status with a fun message
                setStatus(`Swapped: "${truncate(a)}" ⇄ "${truncate(b)}"`, '🔄');

                // optional: small visual feedback on the swap icon
                const swapIcon = document.querySelector('.swap-icon');
                if (swapIcon) {
                    swapIcon.style.transform = 'rotate(180deg) scale(1.1)';
                    setTimeout(() => {
                        swapIcon.style.transform = 'rotate(0deg) scale(1)';
                    }, 200);
                }
            }

            // helper to truncate long strings for status
            function truncate(str, max = 18) {
                if (!str) return '∅';
                return str.length > max ? str.slice(0, max - 1) + '…' : str;
            }

            // ----- reset to defaults -----
            function resetToDefaults() {
                inputA.value = 'Apple';
                inputB.value = 'Orange';
                setStatus('Reset to defaults', '↺');
            }

            // ----- event listeners -----
            swapBtn.addEventListener('click', performSwap);

            resetBtn.addEventListener('click', resetToDefaults);

            // keyboard shortcut: Ctrl+Enter (or Cmd+Enter on Mac) triggers swap
            document.addEventListener('keydown', (e) => {
                if ((e.ctrlKey || e.metaKey) && e.key === 'Enter') {
                    e.preventDefault();
                    performSwap();
                }
            });

            // clear history button
            clearHistoryBtn.addEventListener('click', clearHistory);

            // optional: allow swap with Enter key on inputs? but Ctrl+Enter already global, we keep that.
            // for convenience, pressing Enter in either input could swap? But might conflict with typing.
            // We'll only use Ctrl+Enter to avoid accidental swaps.

            // initialize history display
            renderHistory();

            // set initial status with default values
            setStatus('Ready to swap — values are independent', '✨');

            // bonus: if user changes inputs manually, we update status to hint that values changed
            inputA.addEventListener('input', () => {
                setStatus('Values modified — press Swap or Ctrl+Enter', '✏️');
            });
            inputB.addEventListener('input', () => {
                setStatus('Values modified — press Swap or Ctrl+Enter', '✏️');
            });

            // also update status if they clear fields etc.
            // (handled by the same input listener)
        })();
    </script>
</body>
</html>
