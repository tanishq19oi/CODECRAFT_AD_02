<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Task Dungeon - Emerald Task Manager 🐍</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&family=Raleway:wght@800&display=swap');
        
        * {
            font-family: 'Poppins', sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #0a0f0d 0%, #1a2c25 25%, #0d3b2a 50%, #1e4532 75%, #2d5d46 100%);
            background-size: 400% 400%;
            animation: snakeBG 20s ease infinite;
            min-height: 100vh;
            overflow-x: hidden;
        }
        
        @keyframes snakeBG {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }
        
        .slytherin-card {
            background: rgba(10, 25, 20, 0.95);
            backdrop-filter: blur(12px);
            border: 3px solid #10b981;
            box-shadow: 0 25px 70px rgba(0, 0, 0, 0.4),
                        inset 0 0 40px rgba(16, 185, 129, 0.15);
        }
        
        .task-item {
            background: linear-gradient(135deg, #0f2a1f 0%, #1a3a2a 100%);
            border-left: 5px solid #10b981;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }
        
        .task-item:hover {
            transform: translateY(-3px);
            box-shadow: 0 12px 30px rgba(16, 185, 129, 0.25);
        }
        
        .task-completed {
            background: linear-gradient(135deg, #0d3525 0%, #1a4732 100%);
            border-left-color: #059669;
        }
        
        .snake-btn {
            background: linear-gradient(135deg, #065f46 0%, #047857 100%);
            color: #d1fae5;
            border: none;
            padding: 12px 24px;
            border-radius: 8px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            box-shadow: 0 4px 15px rgba(6, 95, 70, 0.4);
            position: relative;
            overflow: hidden;
        }
        
        .snake-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(6, 95, 70, 0.6);
        }
        
        .snake-btn:active {
            transform: translateY(0);
        }
        
        .snake-btn::after {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(209, 250, 229, 0.15), transparent);
            transition: 0.5s;
        }
        
        .snake-btn:hover::after {
            left: 100%;
        }
        
        .scale-anim {
            position: absolute;
            width: 20px;
            height: 20px;
            pointer-events: none;
            background: radial-gradient(circle, #10b981 0%, transparent 70%);
            border-radius: 50%;
            animation: scaleAnim 1s ease-out forwards;
        }
        
        @keyframes scaleAnim {
            0% {
                transform: scale(0) rotate(0deg);
                opacity: 1;
            }
            100% {
                transform: scale(1) rotate(180deg);
                opacity: 0;
            }
        }
        
        .task-checkbox {
            appearance: none;
            width: 24px;
            height: 24px;
            border: 2px solid #10b981;
            border-radius: 6px;
            cursor: pointer;
            position: relative;
            transition: all 0.3s;
        }
        
        .task-checkbox:checked {
            background-color: #10b981;
            border-color: #10b981;
        }
        
        .task-checkbox:checked::after {
            content: '✓';
            position: absolute;
            color: #0f172a;
            font-weight: bold;
            font-size: 16px;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
        }
        
        .snake-float {
            animation: snakeFloat 8s ease-in-out infinite;
        }
        
        @keyframes snakeFloat {
            0%, 100% { transform: translateY(0px) scale(1); }
            33% { transform: translateY(-15px) scale(1.05); }
            66% { transform: translateY(10px) scale(0.95); }
        }
        
        .emerald-text {
            background: linear-gradient(45deg, #10b981, #34d399, #059669, #047857, #065f46);
            background-size: 400% 400%;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: emeraldText 8s ease infinite;
        }
        
        @keyframes emeraldText {
            0%, 100% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
        }
        
        .pulse-ring {
            animation: pulseRing 2s infinite;
        }
        
        @keyframes pulseRing {
            0% { box-shadow: 0 0 0 0 rgba(16, 185, 129, 0.7); }
            70% { box-shadow: 0 0 0 20px rgba(16, 185, 129, 0); }
            100% { box-shadow: 0 0 0 0 rgba(16, 185, 129, 0); }
        }
        
        .typewriter {
            overflow: hidden;
            border-right: .15em solid #10b981;
            white-space: nowrap;
            animation: typing 3.5s steps(40, end), blink-caret .75s step-end infinite;
        }
        
        @keyframes typing {
            from { width: 0 }
            to { width: 100% }
        }
        
        @keyframes blink-caret {
            from, to { border-color: transparent }
            50% { border-color: #10b981; }
        }
        
        .scale-fall {
            position: absolute;
            width: 15px;
            height: 15px;
            border-radius: 50%;
            animation: scaleFall 5s linear infinite;
        }
        
        @keyframes scaleFall {
            0% {
                transform: translateY(-100vh) rotate(0deg);
                opacity: 1;
            }
            100% {
                transform: translateY(100vh) rotate(360deg);
                opacity: 0;
            }
        }
        
        .slytherin-text {
            font-family: 'Raleway', sans-serif;
            letter-spacing: 1px;
        }
        
        .scroll-shake {
            animation: scrollShake 0.5s ease;
        }
        
        @keyframes scrollShake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-5px); }
            75% { transform: translateX(5px); }
        }
        
        .task-text[contenteditable="true"] {
            background: #064e3b;
            padding: 5px 12px;
            border-radius: 6px;
            outline: 2px solid #10b981;
            color: #d1fae5;
        }
        
        .custom-scroll::-webkit-scrollbar {
            width: 8px;
        }
        
        .custom-scroll::-webkit-scrollbar-track {
            background: #0f172a;
            border-radius: 10px;
        }
        
        .custom-scroll::-webkit-scrollbar-thumb {
            background: linear-gradient(180deg, #10b981, #047857);
            border-radius: 10px;
        }
        
        .snake-track {
            position: absolute;
            height: 2px;
            background: linear-gradient(90deg, transparent, #10b981, transparent);
            animation: snakeMove 3s linear infinite;
        }
        
        @keyframes snakeMove {
            0% { left: -100px; }
            100% { left: calc(100% + 100px); }
        }
        
        .glow-border {
            border: 2px solid transparent;
            background: linear-gradient(#0f172a, #0f172a) padding-box,
                        linear-gradient(45deg, #10b981, #047857) border-box;
        }
    </style>
</head>
<body class="p-4">
    <div id="scale-container"></div>
    
    <div class="slytherin-card max-w-4xl mx-auto rounded-2xl p-8 mt-8 mb-8">
        <header class="text-center mb-8 relative">
            <div class="flex items-center justify-center mb-4">
                <div class="snake-float">
                    <div class="text-5xl mr-4">🐍</div>
                </div>
                <h1 class="text-5xl font-bold emerald-text slytherin-text">Task Dungeon</h1>
                <div class="snake-float">
                    <div class="text-5xl ml-4">⚡</div>
                </div>
            </div>
            
            <div class="inline-block mb-6 glow-border p-4 rounded-xl">
                <p class="text-lg font-bold text-emerald-300 slytherin-text flex items-center">
                    <span class="text-2xl mr-2">🏰</span> 
                    "Ambition is the path to success. Persistence is the vehicle you arrive in."
                    <span class="text-2xl ml-2">🎯</span>
                </p>
            </div>
            
            <p class="text-emerald-200 italic mb-2 typewriter">Pure-blood productivity awaits...</p>
            
            <div class="flex justify-center space-x-6 mb-6">
                <div class="text-center pulse-ring p-4 rounded-full bg-gradient-to-r from-emerald-900/50 to-teal-900/50">
                    <div class="text-2xl font-bold text-emerald-300" id="total-tasks">0</div>
                    <div class="text-sm text-emerald-200">Total Tasks</div>
                </div>
                <div class="text-center p-4 rounded-full bg-gradient-to-r from-green-900/50 to-emerald-900/50">
                    <div class="text-2xl font-bold text-green-300" id="completed-tasks">0</div>
                    <div class="text-sm text-emerald-200">Completed</div>
                </div>
            </div>
        </header>
        
        <form id="task-form" class="mb-8">
            <div class="flex gap-3">
                <div class="flex-grow relative">
                    <input 
                        type="text" 
                        id="task-input" 
                        placeholder="🐍 Add your ambitious task..." 
                        class="w-full p-4 rounded-xl bg-emerald-900/30 border-2 border-emerald-700 focus:border-emerald-400 focus:ring-4 focus:ring-emerald-900/30 outline-none transition-all text-lg text-emerald-100 placeholder-emerald-400"
                        autocomplete="off"
                    >
                    <div class="absolute right-3 top-1/2 transform -translate-y-1/2">
                        <span class="text-2xl text-emerald-400">📜</span>
                    </div>
                </div>
                <button 
                    type="submit" 
                    class="snake-btn flex items-center justify-center min-w-[120px]"
                    id="add-btn"
                >
                    <i class="fas fa-plus mr-2"></i>
                    <span>Add</span>
                </button>
            </div>
        </form>
        
        <div class="mb-8 p-5 bg-gradient-to-r from-emerald-900/40 to-teal-900/40 rounded-xl border-2 border-emerald-800">
            <div class="flex items-center">
                <div class="text-3xl mr-4 text-emerald-400">⚡</div>
                <div>
                    <h3 class="font-bold text-lg text-emerald-300 slytherin-text">Slytherin Wisdom:</h3>
                    <p class="text-emerald-200 italic" id="meme-quote">"Cunning and ambition will get you further than courage alone."</p>
                </div>
            </div>
        </div>
        
        <div id="task-list-container" class="mb-8">
            <div class="flex items-center justify-between mb-4">
                <h2 class="text-2xl font-bold text-emerald-300 slytherin-text flex items-center">
                    <span class="text-3xl mr-3">📋</span> Your Ambition Scroll
                </h2>
                <button 
                    id="clear-completed" 
                    class="text-sm bg-gradient-to-r from-emerald-800 to-teal-800 text-emerald-100 px-4 py-2 rounded-lg font-medium hover:from-emerald-700 hover:to-teal-700 transition-all"
                >
                    Clear Completed <i class="fas fa-broom ml-1"></i>
                </button>
            </div>
            
            <div id="task-list" class="space-y-4 max-h-[400px] overflow-y-auto pr-2 custom-scroll">
                <div id="empty-message" class="text-center py-12">
                    <div class="text-6xl mb-4 text-emerald-600">🐍</div>
                    <p class="text-2xl font-bold text-emerald-500 slytherin-text mb-2">The Chamber is Empty</p>
                    <p class="text-emerald-400">Your ambition scroll awaits its first command...</p>
                </div>
            </div>
        </div>
        
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
            <div class="p-4 bg-gradient-to-br from-emerald-900/40 to-teal-900/40 rounded-xl border-2 border-emerald-800 text-center">
                <div class="text-4xl mb-3 text-emerald-400">🎯</div>
                <p class="font-bold text-emerald-300 slytherin-text">"Cunning Over Courage"</p>
                <p class="text-sm text-emerald-300 mt-2">Plan your moves carefully</p>
            </div>
            
            <div class="p-4 bg-gradient-to-br from-emerald-900/40 to-green-900/40 rounded-xl border-2 border-emerald-800 text-center">
                <div class="text-4xl mb-3 text-emerald-400">🏆</div>
                <p class="font-bold text-emerald-300 slytherin-text">"Pure Blood Ambition"</p>
                <p class="text-sm text-emerald-300 mt-2">Quality over quantity</p>
            </div>
            
            <div class="p-4 bg-gradient-to-br from-teal-900/40 to-emerald-900/40 rounded-xl border-2 border-emerald-800 text-center">
                <div class="text-4xl mb-3 text-emerald-400">⚔️</div>
                <p class="font-bold text-emerald-300 slytherin-text">"Slytherin Legacy"</p>
                <p class="text-sm text-emerald-300 mt-2">Build your empire</p>
            </div>
        </div>
        
        <footer class="text-center pt-6 border-t border-emerald-800/50">
            <p class="text-emerald-300">
                <span class="text-xl mr-2">🐍</span>
                Task Dungeon - For the ambitious, by the cunning
                <span class="text-xl ml-2">⚡</span>
            </p>
            <p class="text-sm text-emerald-400 mt-2">Tasks conquered: <span id="footer-completed">0</span> | Ambitions pursued: <span id="footer-total">0</span></p>
        </footer>
    </div>

    <script>
        const slytherinQuotes = [
            "Cunning and ambition will get you further than courage alone. 🎯",
            "We Slytherins are brave, yes, but not stupid. 🧠",
            "Greatness inspires envy, envy engenders spite. 🐍",
            "Sometimes you've got to break the rules to make your own. ⚡",
            "Ambition is not a dirty word. It's the Slytherin way. 🏆",
            "We play to win, because we play for keeps. ♟️",
            "The Dark Arts are many, varied, ever-changing. As are tasks. 📜",
            "I can teach you how to bottle fame, brew glory, and even stopper death. ⚗️",
            "Slytherin will help you on your way to greatness. 🏰",
            "It's not cheating if you're not caught. 😏"
        ];

        document.addEventListener('DOMContentLoaded', () => {
            updateStats();
            updateSlytherinQuote();
            createScales(30);
            
            document.querySelectorAll('.snake-btn').forEach(btn => {
                btn.addEventListener('click', createScalesEffect);
            });
            
            loadTasks();
            createSnakeTracks();
        });

        const taskForm = document.getElementById('task-form');
        const taskInput = document.getElementById('task-input');
        const taskList = document.getElementById('task-list');
        const emptyMessage = document.getElementById('empty-message');
        const clearCompletedBtn = document.getElementById('clear-completed');
        const addBtn = document.getElementById('add-btn');

        taskForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const taskText = taskInput.value.trim();
            if (taskText) {
                addTask(taskText);
                taskInput.value = '';
                createScalesEffect();
                taskInput.focus();
            } else {
                taskInput.classList.add('scroll-shake');
                setTimeout(() => taskInput.classList.remove('scroll-shake'), 500);
            }
        });

        clearCompletedBtn.addEventListener('click', () => {
            const completedTasks = document.querySelectorAll('.task-completed');
            if (completedTasks.length > 0) {
                completedTasks.forEach(task => {
                    task.style.transform = 'scale(0)';
                    task.style.opacity = '0';
                    setTimeout(() => task.remove(), 300);
                });
                createScales(50);
                setTimeout(updateStats, 350);
                setTimeout(updateEmptyMessage, 350);
            }
        });

        function addTask(text) {
            const taskId = 'task-' + Date.now();
            const taskItem = document.createElement('div');
            taskItem.className = 'task-item p-5 rounded-xl flex items-center justify-between';
            taskItem.id = taskId;
            
            taskItem.innerHTML = `
                <div class="flex items-center flex-grow">
                    <input type="checkbox" class="task-checkbox mr-4">
                    <span class="task-text text-lg flex-grow cursor-pointer text-emerald-100" contenteditable="false">${text}</span>
                    <span class="task-emoji ml-2 text-xl text-emerald-400"></span>
                </div>
                <div class="flex items-center space-x-3">
                    <button class="edit-btn snake-btn !px-4 !py-2 !text-sm bg-gradient-to-r from-emerald-700 to-teal-700">
                        <i class="fas fa-pen mr-1"></i> Edit
                    </button>
                    <button class="delete-btn snake-btn !px-4 !py-2 !text-sm bg-gradient-to-r from-red-800 to-rose-800">
                        <i class="fas fa-trash mr-1"></i> Delete
                    </button>
                </div>
            `;
            
            const emojiSpan = taskItem.querySelector('.task-emoji');
            const emojis = getSlytherinEmoji(text);
            emojiSpan.textContent = emojis;
            
            if (emptyMessage.parentNode) {
                taskList.insertBefore(taskItem, emptyMessage);
            } else {
                taskList.appendChild(taskItem);
            }
            
            const checkbox = taskItem.querySelector('.task-checkbox');
            const editBtn = taskItem.querySelector('.edit-btn');
            const deleteBtn = taskItem.querySelector('.delete-btn');
            const taskText = taskItem.querySelector('.task-text');
            
            checkbox.addEventListener('change', () => {
                taskItem.classList.toggle('task-completed');
                if (taskItem.classList.contains('task-completed')) {
                    createScalesEffect(checkbox);
                    taskText.setAttribute('contenteditable', 'false');
                    editBtn.disabled = true;
                    editBtn.style.opacity = '0.5';
                } else {
                    editBtn.disabled = false;
                    editBtn.style.opacity = '1';
                }
                updateStats();
                saveTasks();
            });
            
            editBtn.addEventListener('click', () => {
                const isEditing = taskText.getAttribute('contenteditable') === 'true';
                if (!isEditing && !taskItem.classList.contains('task-completed')) {
                    taskText.setAttribute('contenteditable', 'true');
                    taskText.focus();
                    editBtn.innerHTML = '<i class="fas fa-check mr-1"></i> Save';
                    editBtn.classList.replace('from-emerald-700', 'from-green-700');
                    editBtn.classList.replace('to-teal-700', 'to-emerald-700');
                } else if (isEditing) {
                    const newText = taskText.textContent.trim();
                    if (newText) {
                        taskText.setAttribute('contenteditable', 'false');
                        taskText.textContent = newText;
                        editBtn.innerHTML = '<i class="fas fa-pen mr-1"></i> Edit';
                        editBtn.classList.replace('from-green-700', 'from-emerald-700');
                        editBtn.classList.replace('to-emerald-700', 'to-teal-700');
                        saveTasks();
                    }
                }
            });
            
            deleteBtn.addEventListener('click', () => {
                taskItem.style.transform = 'scale(0)';
                taskItem.style.opacity = '0';
                setTimeout(() => {
                    taskItem.remove();
                    updateEmptyMessage();
                    updateStats();
                    saveTasks();
                }, 300);
            });
            
            taskText.addEventListener('keydown', (e) => {
                if (e.key === 'Enter') {
                    e.preventDefault();
                    editBtn.click();
                }
            });
            
            updateEmptyMessage();
            updateStats();
            saveTasks();
        }

        function getSlytherinEmoji(text) {
            const emojiCategories = {
                study: ['📚', '⚗️', '🧪', '🔬', '📖'],
                work: ['💼', '🏆', '🎯', '⚔️', '🗡️'],
                home: ['🏰', '👑', '💎', '🏺', '🛡️'],
                fun: ['🐍', '♟️', '🎮', '⚡', '🌑'],
                health: ['💪', '🧠', '🦅', '🐉', '⚕️'],
                default: ['✨', '⭐', '🌀', '💫', '🌟']
            };
            
            const textLower = text.toLowerCase();
            let category = 'default';
            
            if (textLower.includes('study') || textLower.includes('read') || textLower.includes('learn')) category = 'study';
            else if (textLower.includes('work') || textLower.includes('job') || textLower.includes('meeting')) category = 'work';
            else if (textLower.includes('clean') || textLower.includes('cook') || textLower.includes('home')) category = 'home';
            else if (textLower.includes('game') || textLower.includes('watch') || textLower.includes('fun')) category = 'fun';
            else if (textLower.includes('exercise') || textLower.includes('gym') || textLower.includes('health')) category = 'health';
            
            const emojis = emojiCategories[category];
            return emojis[Math.floor(Math.random() * emojis.length)];
        }

        function updateEmptyMessage() {
            const tasks = document.querySelectorAll('.task-item');
            if (tasks.length === 0) {
                emptyMessage.style.display = 'block';
            } else {
                emptyMessage.style.display = 'none';
            }
        }

        function updateStats() {
            const totalTasks = document.querySelectorAll('.task-item').length;
            const completedTasks = document.querySelectorAll('.task-completed').length;
            
            document.getElementById('total-tasks').textContent = totalTasks;
            document.getElementById('completed-tasks').textContent = completedTasks;
            document.getElementById('footer-total').textContent = totalTasks;
            document.getElementById('footer-completed').textContent = completedTasks;
        }

        function createScalesEffect(element = null) {
            const x = element ? element.getBoundingClientRect().left + element.offsetWidth/2 : Math.random() * window.innerWidth;
            const y = element ? element.getBoundingClientRect().top + element.offsetHeight/2 : Math.random() * window.innerHeight;
            
            for (let i = 0; i < 5; i++) {
                const scale = document.createElement('div');
                scale.className = 'scale-anim';
                scale.style.left = x + 'px';
                scale.style.top = y + 'px';
                scale.style.animationDelay = (i * 0.1) + 's';
                document.body.appendChild(scale);
                
                setTimeout(() => scale.remove(), 1000);
            }
        }

        function createScales(count = 20) {
            const colors = ['#10b981', '#34d399', '#059669', '#047857', '#065f46'];
            const container = document.getElementById('scale-container');
            
            for (let i = 0; i < count; i++) {
                const scale = document.createElement('div');
                scale.className = 'scale-fall';
                scale.style.left = Math.random() * 100 + 'vw';
                scale.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                scale.style.animationDelay = Math.random() * 5 + 's';
                scale.style.width = Math.random() * 10 + 5 + 'px';
                scale.style.height = scale.style.width;
                container.appendChild(scale);
                
                setTimeout(() => scale.remove(), 5000);
            }
        }

        function updateSlytherinQuote() {
            const quoteElement = document.getElementById('meme-quote');
            const randomQuote = slytherinQuotes[Math.floor(Math.random() * slytherinQuotes.length)];
            quoteElement.textContent = randomQuote;
        }

        function saveTasks() {
            const tasks = [];
            document.querySelectorAll('.task-item').forEach(task => {
                const text = task.querySelector('.task-text').textContent;
                const completed = task.classList.contains('task-completed');
                tasks.push({ text, completed });
            });
            localStorage.setItem('taskdungeon-tasks', JSON.stringify(tasks));
        }

        function loadTasks() {
            const savedTasks = JSON.parse(localStorage.getItem('taskdungeon-tasks') || '[]');
            savedTasks.forEach(task => {
                addTask(task.text);
                const lastTask = document.querySelector('.task-item:last-child');
                if (lastTask && task.completed) {
                    lastTask.querySelector('.task-checkbox').checked = true;
                    lastTask.classList.add('task-completed');
                    lastTask.querySelector('.edit-btn').disabled = true;
                    lastTask.querySelector('.edit-btn').style.opacity = '0.5';
                }
            });
            updateStats();
            updateEmptyMessage();
        }

        function createSnakeTracks() {
            for (let i = 0; i < 3; i++) {
                const track = document.createElement('div');
                track.className = 'snake-track';
                track.style.top = Math.random() * 100 + 'vh';
                track.style.width = Math.random() * 200 + 100 + 'px';
                track.style.animationDelay = i * 1 + 's';
                document.body.appendChild(track);
                
                setTimeout(() => track.remove(), 3000);
            }
            setTimeout(createSnakeTracks, 4000);
        }

        setInterval(updateSlytherinQuote, 30000);
        setInterval(() => {
            if (Math.random() > 0.7) {
                createScales(10);
            }
        }, 15000);
    </script>
</body>
</html>
