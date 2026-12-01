# inf01087_lab_genAI2
# Relatório da atividade com IA

## Parte 1:
**Ferramenta usada: Gemini AI**
**Data: 01/12/2026**
**Versão paga**
**Link da conversa:** [https://share.gemini.google/k0UQVuzimbtO](https://share.gemini.google/tundLTvwc0ey)

## Parte 2:
**Diferenças entre a resposta para o prompt mais simples e a resposta para o prompt mais especifico:** Prompt1: Explique o que é uma inteligencia artificial; Prompt2: Explique o que é uma inteligencia artifical tendo em vista que preciso explicar isso para um aluno do ensino médio que nunca teve contato com uma IA generativa, faça isso no formato de um relatório.

*A principal diferença foi que a resposta no segundo prompt foi perceptivelmente maior que a no primeiro, a segunda resposta foi mais organizada e aparentou uma explicação mais especifica para o contexto citado*

## Parte 3:
**Prompt:** "Agora gere um programa de um jogo da cobrinha"
**Código gerado:**
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Calculadora Básica</title>
    <!-- Carrega Tailwind CSS para estilização responsiva e moderna -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Fonte Inter e JetBrains Mono para números perfeitamente alinhados -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        /* Estilos personalizados para tema escuro, profundidade e resposta tátil */
        :root {
            --bg-canvas: #090d16;
            --calc-body: #111827;
            --screen-bg: #070b12;
            --btn-num: #1e293b;
            --btn-num-hover: #283548;
            --btn-action: #334155;
            --btn-action-hover: #475569;
            --btn-op: #1d4ed8;
            --btn-op-hover: #2563eb;
            --btn-eq: #059669;
            --btn-eq-hover: #10b981;
        }

        * {
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
            user-select: none;
            -webkit-user-select: none;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--bg-canvas);
            background-image: 
                radial-gradient(circle at 20% 20%, rgba(37, 99, 235, 0.12) 0%, transparent 45%),
                radial-gradient(circle at 80% 80%, rgba(16, 185, 129, 0.10) 0%, transparent 45%);
            color: #f8fafc;
            margin: 0;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 1rem;
        }

        .calc-shell {
            width: 100%;
            max-width: 380px;
            background: linear-gradient(180deg, #161f33 0%, #0f1624 100%);
            border-radius: 1.75rem;
            padding: 1.25rem;
            box-shadow: 
                0 25px 50px -12px rgba(0, 0, 0, 0.75),
                0 0 0 1px rgba(255, 255, 255, 0.08),
                inset 0 1px 0 rgba(255, 255, 255, 0.1);
        }

        .display-box {
            background-color: var(--screen-bg);
            border: 1px solid rgba(255, 255, 255, 0.07);
            border-radius: 1.25rem;
            padding: 1.15rem 1.25rem;
            box-shadow: inset 0 4px 12px rgba(0, 0, 0, 0.6);
            min-height: 118px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            overflow: hidden;
        }

        .font-mono-num {
            font-family: 'JetBrains Mono', monospace;
            font-variant-numeric: tabular-nums;
        }

        /* Estilo base dos botões da calculadora */
        .calc-btn {
            height: 62px;
            border-radius: 1rem;
            font-size: 1.35rem;
            font-weight: 600;
            display: flex;
            align-items: center;
            justify-content: center;
            border: 1px solid rgba(255, 255, 255, 0.06);
            cursor: pointer;
            transition: transform 0.08s ease, background-color 0.15s ease, box-shadow 0.15s ease, border-color 0.15s ease;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.35), inset 0 1px 0 rgba(255, 255, 255, 0.08);
        }

        .calc-btn:active, .calc-btn.key-active {
            transform: translateY(2px) scale(0.97);
            box-shadow: 0 1px 2px rgba(0, 0, 0, 0.4);
        }

        /* Botões numéricos */
        .btn-num {
            background-color: var(--btn-num);
            color: #f1f5f9;
        }
        .btn-num:hover {
            background-color: var(--btn-num-hover);
            border-color: rgba(255, 255, 255, 0.14);
        }

        /* Botões de controle (AC e Apagar) */
        .btn-ctrl {
            background-color: var(--btn-action);
            color: #e2e8f0;
            font-size: 1.15rem;
        }
        .btn-ctrl:hover {
            background-color: var(--btn-action-hover);
        }

        .btn-clear {
            background-color: rgba(225, 29, 72, 0.18);
            color: #fda4af;
            border-color: rgba(244, 63, 94, 0.25);
        }
        .btn-clear:hover {
            background-color: rgba(225, 29, 72, 0.28);
            color: #ffffff;
        }

        /* Botões de operadores (+, -, ×, ÷) */
        .btn-op {
            background-color: rgba(37, 99, 235, 0.22);
            color: #60a5fa;
            border-color: rgba(59, 130, 246, 0.3);
            font-size: 1.5rem;
        }
        .btn-op:hover {
            background-color: rgba(37, 99, 235, 0.34);
            color: #93c5fd;
        }
        .btn-op.op-selected {
            background-color: #2563eb;
            color: #ffffff;
            border-color: #60a5fa;
            box-shadow: 0 0 15px rgba(37, 99, 235, 0.45);
        }

        /* Botão de Igual (=) */
        .btn-eq {
            background: linear-gradient(135deg, #10b981 0%, #059669 100%);
            color: #ffffff;
            border-color: rgba(52, 211, 153, 0.4);
            font-size: 1.6rem;
            box-shadow: 0 6px 16px rgba(16, 185, 129, 0.3), inset 0 1px 0 rgba(255, 255, 255, 0.25);
        }
        .btn-eq:hover {
            filter: brightness(1.08);
        }

        /* Animação de alerta ao tentar dividir por zero */
        @keyframes shakeError {
            0%, 100% { transform: translateX(0); }
            20%, 60% { transform: translateX(-5px); }
            40%, 80% { transform: translateX(5px); }
        }
        .error-shake {
            animation: shakeError 0.32s ease-in-out;
        }
    </style>
</head>
<body>

    <main class="calc-shell" aria-label="Calculadora das quatro operações básicas">
        <!-- Cabeçalho minimalista -->
        <header class="flex items-center justify-between px-1 mb-3">
            <div class="flex items-center gap-2">
                <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 shadow-[0_0_8px_#34d399]"></span>
                <span class="text-xs font-semibold uppercase tracking-widest text-slate-400">Calculadora</span>
            </div>
            <span class="text-[11px] font-medium text-slate-500 bg-slate-800/70 px-2 py-0.5 rounded-md border border-white/5">
                + &nbsp;− &nbsp;× &nbsp;÷
            </span>
        </header>

        <!-- Visor Duplo: Secundário (expressão) e Principal (número atual) -->
        <section id="displayBox" class="display-box mb-4" aria-live="polite">
            <!-- Visor Secundário -->
            <div id="secondaryDisplay" class="font-mono-num text-right text-sm sm:text-base text-slate-400 min-h-[1.5rem] truncate">
                &nbsp;
            </div>

            <!-- Visor Principal -->
            <div id="primaryDisplay" class="font-mono-num text-right text-3xl sm:text-4xl font-bold text-white tracking-tight truncate mt-1">
                0
            </div>
        </section>

        <!-- Grade de Botões (4 colunas x 5 linhas) -->
        <section class="grid grid-cols-4 gap-2.5" role="group" aria-label="Teclado da calculadora">
            <!-- Linha 1: AC (ocupa 2 colunas), Apagar (⌫), Divisão (÷) -->
            <button type="button" data-action="clear" class="calc-btn btn-ctrl btn-clear col-span-2" title="Limpar tudo (Esc)">
                AC
            </button>
            <button type="button" data-action="backspace" class="calc-btn btn-ctrl" aria-label="Apagar último dígito" title="Apagar (Backspace)">
                ⌫
            </button>
            <button type="button" data-operator="/" class="calc-btn btn-op" aria-label="Dividir" title="Divisão (/)">
                ÷
            </button>

            <!-- Linha 2: 7, 8, 9, Multiplicação (×) -->
            <button type="button" data-digit="7" class="calc-btn btn-num">7</button>
            <button type="button" data-digit="8" class="calc-btn btn-num">8</button>
            <button type="button" data-digit="9" class="calc-btn btn-num">9</button>
            <button type="button" data-operator="*" class="calc-btn btn-op" aria-label="Multiplicar" title="Multiplicação (*)">
                ×
            </button>

            <!-- Linha 3: 4, 5, 6, Subtração (-) -->
            <button type="button" data-digit="4" class="calc-btn btn-num">4</button>
            <button type="button" data-digit="5" class="calc-btn btn-num">5</button>
            <button type="button" data-digit="6" class="calc-btn btn-num">6</button>
            <button type="button" data-operator="-" class="calc-btn btn-op" aria-label="Subtrair" title="Subtração (-)">
                −
            </button>

            <!-- Linha 4: 1, 2, 3, Adição (+) -->
            <button type="button" data-digit="1" class="calc-btn btn-num">1</button>
            <button type="button" data-digit="2" class="calc-btn btn-num">2</button>
            <button type="button" data-digit="3" class="calc-btn btn-num">3</button>
            <button type="button" data-operator="+" class="calc-btn btn-op" aria-label="Somar" title="Adição (+)">
                +
            </button>

            <!-- Linha 5: 0 (ocupa 2 colunas), Vírgula decimal (,), Igual (=) -->
            <button type="button" data-digit="0" class="calc-btn btn-num col-span-2">0</button>
            <button type="button" data-action="decimal" class="calc-btn btn-num" aria-label="Separador decimal" title="Vírgula ou ponto decimal">
                ,
            </button>
            <button type="button" data-action="equals" class="calc-btn btn-eq" aria-label="Calcular resultado" title="Igual (Enter)">
                =
            </button>
        </section>

        <!-- Dica discreta de atalhos de teclado -->
        <footer class="mt-4 text-center">
            <p class="text-[11px] text-slate-500">
                Suporta teclado: <span class="text-slate-400">0–9</span>, <span class="text-slate-400">+ − * /</span>, <span class="text-slate-400">Enter</span>, <span class="text-slate-400">Backspace</span> e <span class="text-slate-400">Esc</span>
            </p>
        </footer>
    </main>

    <script>
        /**
         * CALCULADORA DAS QUATRO OPERAÇÕES BÁSICAS
         * Lógica completa em JavaScript puro com:
         * - Formatação numérica no padrão brasileiro (vírgula decimal e separador de milhar)
         * - Precisão corrigida contra erros clássicos de ponto flutuante (ex: 0.1 + 0.2 = 0.3)
         * - Encadeamento de operações contínuas
         * - Tratamento amigável de divisão por zero
         * - Mapeamento completo do teclado físico com feedback visual nos botões
         */

        // ==========================================
        // 1. ELEMENTOS DO DOM
        // ==========================================
        const displayBox = document.getElementById('displayBox');
        const primaryDisplay = document.getElementById('primaryDisplay');
        const secondaryDisplay = document.getElementById('secondaryDisplay');
        const operatorButtons = document.querySelectorAll('[data-operator]');

        // ==========================================
        // 2. ESTADO DA CALCULADORA
        // ==========================================
        const state = {
            currentInput: '0',      // Número sendo digitado atualmente (usando '.' internamente)
            previousValue: null,    // Primeiro operando armazenado (Number)
            operator: null,         // Operador ativo: '+', '-', '*', '/'
            waitingForNext: false,  // Indica se o próximo dígito deve substituir o visor atual
            justEvaluated: false,   // Indica se o último comando foi '='
            hasError: false         // Indica estado de erro (ex: divisão por zero)
        };

        const MAX_DIGITS = 14;

        const OPERATOR_SYMBOLS = {
            '+': '+',
            '-': '−',
            '*': '×',
            '/': '÷'
        };

        // ==========================================
        // 3. FORMATAÇÃO E PRECISÃO MATEMÁTICA
        // ==========================================

        /**
         * Corrige imprecisões de ponto flutuante do IEEE 754 (ex: 0.1 + 0.2 -> 0.3)
         */
        function normalizeFloat(num) {
            if (!Number.isFinite(num)) return num;
            return Math.round((num + Number.EPSILON) * 1e12) / 1e12;
        }

        /**
         * Formata uma string numérica interna (com '.') para exibição em português (com ',')
         * mantendo separadores de milhar na parte inteira.
         */
        function formatForDisplay(rawStr) {
            if (state.hasError) return rawStr;
            if (rawStr === '' || rawStr === '-') return '0';

            // Caso esteja em notação científica (números extremamente grandes/pequenos)
            if (rawStr.includes('e')) {
                return rawStr.replace('.', ',');
            }

            const isNegative = rawStr.startsWith('-');
            const unsigned = isNegative ? rawStr.slice(1) : rawStr;
            const parts = unsigned.split('.');

            // Formata a parte inteira com pontos de milhar
            const intPart = parts[0].replace(/\B(?=(\d{3})+(?!\d))/g, '.');
            const sign = isNegative ? '-' : '';

            if (parts.length > 1) {
                return `${sign}${intPart},${parts[1]}`;
            }
            return `${sign}${intPart}`;
        }

        /**
         * Formata um número JavaScript para exibição no visor secundário
         */
        function formatNumberForSecondary(num) {
            const clean = normalizeFloat(num);
            return formatForDisplay(String(clean));
        }

        /**
         * Ajusta dinamicamente o tamanho da fonte do visor principal conforme o comprimento
         */
        function adjustDisplayFontSize(text) {
            primaryDisplay.classList.remove('text-3xl', 'sm:text-4xl', 'text-2xl', 'sm:text-3xl', 'text-lg', 'sm:text-xl');

            if (state.hasError || text.length > 16) {
                primaryDisplay.classList.add('text-lg', 'sm:text-xl');
            } else if (text.length > 11) {
                primaryDisplay.classList.add('text-2xl', 'sm:text-3xl');
            } else {
                primaryDisplay.classList.add('text-3xl', 'sm:text-4xl');
            }
        }

        /**
         * Atualiza ambos os visores e o destaque do operador ativo
         */
        function updateDisplay() {
            const mainText = state.hasError
                ? state.currentInput
                : formatForDisplay(state.currentInput);

            primaryDisplay.textContent = mainText;
            primaryDisplay.classList.toggle('text-rose-400', state.hasError);
            primaryDisplay.classList.toggle('text-white', !state.hasError);
            adjustDisplayFontSize(mainText);

            // Atualiza visor secundário
            if (state.hasError) {
                secondaryDisplay.textContent = 'Operação inválida';
            } else if (state.previousValue !== null && state.operator !== null && !state.justEvaluated) {
                const prevFormatted = formatNumberForSecondary(state.previousValue);
                const opSymbol = OPERATOR_SYMBOLS[state.operator];
                secondaryDisplay.textContent = `${prevFormatted} ${opSymbol}`;
            } else if (!state.justEvaluated) {
                secondaryDisplay.innerHTML = '&nbsp;';
            }

            // Destaca visualmente o botão do operador selecionado
            operatorButtons.forEach(btn => {
                const isSelected = !state.hasError &&
                                   state.operator === btn.dataset.operator &&
                                   state.waitingForNext;
                btn.classList.toggle('op-selected', isSelected);
            });
        }

        // ==========================================
        // 4. OPERAÇÕES DA CALCULADORA
        // ==========================================

        /**
         * Limpa todo o estado (AC)
         */
        function clearAll() {
            state.currentInput = '0';
            state.previousValue = null;
            state.operator = null;
            state.waitingForNext = false;
            state.justEvaluated = false;
            state.hasError = false;
            secondaryDisplay.innerHTML = '&nbsp;';
            updateDisplay();
        }

        /**
         * Dispara mensagem amigável de erro (ex: divisão por zero)
         */
        function triggerError(message) {
            state.currentInput = message;
            state.previousValue = null;
            state.operator = null;
            state.waitingForNext = true;
            state.justEvaluated = false;
            state.hasError = true;

            displayBox.classList.remove('error-shake');
            void displayBox.offsetWidth;
            displayBox.classList.add('error-shake');

            updateDisplay();
        }

        /**
         * Insere um dígito de 0 a 9
         */
        function inputDigit(digit) {
            if (state.hasError) {
                clearAll();
            }

            if (state.waitingForNext || state.justEvaluated) {
                state.currentInput = digit;
                state.waitingForNext = false;
                if (state.justEvaluated) {
                    state.previousValue = null;
                    state.operator = null;
                    state.justEvaluated = false;
                    secondaryDisplay.innerHTML = '&nbsp;';
                }
                updateDisplay();
                return;
            }

            // Conta apenas dígitos reais para respeitar o limite do visor
            const digitCount = state.currentInput.replace(/[^0-9]/g, '').length;
            if (digitCount >= MAX_DIGITS) return;

            if (state.currentInput === '0') {
                state.currentInput = digit;
            } else {
                state.currentInput += digit;
            }

            updateDisplay();
        }

        /**
         * Insere o separador decimal
         */
        function inputDecimal() {
            if (state.hasError) {
                clearAll();
            }

            if (state.waitingForNext || state.justEvaluated) {
                state.currentInput = '0.';
                state.waitingForNext = false;
                if (state.justEvaluated) {
                    state.previousValue = null;
                    state.operator = null;
                    state.justEvaluated = false;
                    secondaryDisplay.innerHTML = '&nbsp;';
                }
                updateDisplay();
                return;
            }

            if (!state.currentInput.includes('.')) {
                state.currentInput += '.';
                updateDisplay();
            }
        }

        /**
         * Apaga o último dígito digitado (⌫)
         */
        function handleBackspace() {
            if (state.hasError) {
                clearAll();
                return;
            }

            // Se acabou de calcular com '=', apenas limpa o visor secundário e permite editar
            if (state.justEvaluated) {
                state.justEvaluated = false;
                state.previousValue = null;
                state.operator = null;
                secondaryDisplay.innerHTML = '&nbsp;';
                updateDisplay();
                return;
            }

            if (state.waitingForNext) return;

            if (state.currentInput.length <= 1 || (state.currentInput.length === 2 && state.currentInput.startsWith('-'))) {
                state.currentInput = '0';
            } else {
                state.currentInput = state.currentInput.slice(0, -1);
                if (state.currentInput.endsWith('.')) {
                    state.currentInput = state.currentInput.slice(0, -1);
                }
            }

            updateDisplay();
        }

        /**
         * Executa o cálculo aritmético entre dois operandos
         */
        function compute(a, b, op) {
            switch (op) {
                case '+':
                    return normalizeFloat(a + b);
                case '-':
                    return normalizeFloat(a - b);
                case '*':
                    return normalizeFloat(a * b);
                case '/':
                    if (b === 0) return null; // Sinaliza divisão por zero
                    return normalizeFloat(a / b);
                default:
                    return b;
            }
        }

        /**
         * Define ou encadeia uma das 4 operações (+, -, *, /)
         */
        function chooseOperator(nextOp) {
            if (state.hasError) {
                clearAll();
            }

            const inputValue = parseFloat(state.currentInput);

            // Se o usuário já escolheu um operador e ainda não digitou o próximo número,
            // apenas troca o operador selecionado
            if (state.operator && state.waitingForNext && !state.justEvaluated) {
                state.operator = nextOp;
                updateDisplay();
                return;
            }

            if (state.previousValue === null || state.justEvaluated) {
                state.previousValue = inputValue;
            } else if (state.operator) {
                const result = compute(state.previousValue, inputValue, state.operator);
                if (result === null) {
                    triggerError('Não é possível dividir por zero');
                    return;
                }
                state.previousValue = result;
                state.currentInput = String(result);
            }

            state.operator = nextOp;
            state.waitingForNext = true;
            state.justEvaluated = false;
            updateDisplay();
        }

        /**
         * Finaliza o cálculo ao pressionar '=' ou Enter
         */
        function evaluateEquals() {
            if (state.hasError) {
                clearAll();
                return;
            }

            if (state.operator === null || state.previousValue === null) {
                return;
            }

            const secondOperand = parseFloat(state.currentInput);
            const firstFormatted = formatNumberForSecondary(state.previousValue);
            const secondFormatted = formatNumberForSecondary(secondOperand);
            const opSymbol = OPERATOR_SYMBOLS[state.operator];

            const result = compute(state.previousValue, secondOperand, state.operator);

            if (result === null) {
                triggerError('Não é possível dividir por zero');
                return;
            }

            // Exibe a expressão completa no visor secundário
            secondaryDisplay.textContent = `${firstFormatted} ${opSymbol} ${secondFormatted} =`;

            state.currentInput = String(result);
            state.previousValue = result;
            state.operator = null;
            state.waitingForNext = false;
            state.justEvaluated = true;

            updateDisplay();
        }

        // ==========================================
        // 5. EVENTOS DE CLIQUE / TOQUE NA INTERFACE
        // ==========================================
        document.querySelectorAll('.calc-btn').forEach(button => {
            button.addEventListener('click', () => {
                const { digit, operator, action } = button.dataset;

                if (digit !== undefined) {
                    inputDigit(digit);
                } else if (operator !== undefined) {
                    chooseOperator(operator);
                } else if (action === 'decimal') {
                    inputDecimal();
                } else if (action === 'clear') {
                    clearAll();
                } else if (action === 'backspace') {
                    handleBackspace();
                } else if (action === 'equals') {
                    evaluateEquals();
                }
            });
        });

        // ==========================================
        // 6. SUPORTE COMPLETO AO TECLADO FÍSICO
        // ==========================================
        function flashButton(selector) {
            const btn = document.querySelector(selector);
            if (!btn) return;
            btn.classList.add('key-active');
            setTimeout(() => btn.classList.remove('key-active'), 110);
        }

        window.addEventListener('keydown', (e) => {
            // Ignora atalhos com Ctrl/Alt/Meta (ex: Ctrl+R, Ctrl+C)
            if (e.ctrlKey || e.metaKey || e.altKey) return;

            const key = e.key;

            if (/^[0-9]$/.test(key)) {
                e.preventDefault();
                inputDigit(key);
                flashButton(`[data-digit="${key}"]`);
            } else if (key === '+' || key === '-' || key === '*' || key === '/') {
                e.preventDefault();
                chooseOperator(key);
                flashButton(`[data-operator="${key}"]`);
            } else if (key === ',' || key === '.') {
                e.preventDefault();
                inputDecimal();
                flashButton('[data-action="decimal"]');
            } else if (key === 'Enter' || key === '=') {
                e.preventDefault();
                evaluateEquals();
                flashButton('[data-action="equals"]');
            } else if (key === 'Backspace' || key === 'Delete') {
                e.preventDefault();
                handleBackspace();
                flashButton('[data-action="backspace"]');
            } else if (key === 'Escape') {
                e.preventDefault();
                clearAll();
                flashButton('[data-action="clear"]');
            }
        });

        // Inicializa o visor
        updateDisplay();
    </script>
</body>
</html>

**Explicação do Código:** A IA fez um código bem gigante, mas pelo que entendi ela criou um site com uma calculadora que faz as 4 operações basicas.
**Análise crítica da solução produzida:** Ela deixou um código muito grande e ainda fez um site para rodar a calculadora, não pedi para ela fazer um site e isso não me deixou satisfeito, ademais, como o código ficou grande demais, fica dificil de corrigir todo o código.
**Apresente ambos os prompts e soluções em seu relatório e comente: (1) como as respostas diferem? (2) O assistente de IA foi fiel ao seu comando? (3) Você compreendeu a solução proposta pela IA? (4) Como você verificou se os programas estavam corretos e adequados?**
1- Prompt1: agora gere um programa que simule uma calculadora com apenas  ascontas de adição, subtração, multiplicação e divisão. Prompt2: agora gere um programa em C que simule uma calculadora com apenas  as contas de adição, subtração, multiplicação e divisão, como se voce fosse um programador iniciante e que tenham comentários sobre o código. As respostas ficaram mais enxutas, melhores e mais curtas depois que especifiquei algumas coisas no pormpt. 
2- Sim, foi fiel.
3- Sim.
4- Eu usei a plataforma programad pela IA no prompt 1 testando alguns calculos e no segundo prompt, copiei e colei o código no code blocks e realizei algumas operações.
