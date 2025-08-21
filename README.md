<!DOCTYPE html>
<html lang="my">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>IELTS Day 1 Interactive Vocabulary</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&family=Padauk:wght@400;700&display=swap" rel="stylesheet">
    <!-- Chosen Palette: Warm Neutral Harmony -->
    <!-- Application Structure Plan: A tab-based single-page application is designed for optimal user experience. The content from the report is categorized into three logical sections: Vocabulary, Phrases, and Grammar, accessible via tabs. This structure prevents overwhelming the user with a long list. The core interaction for vocabulary and phrases is an interactive flashcard system (click-to-flip) which promotes active learning and memorization, a more effective method than passive reading. A search/filter function is included for quick access to specific terms. This design prioritizes usability and effective learning over simply mirroring the report's static format. -->
    <!-- Visualization & Content Choices: Report Info: Vocabulary List -> Goal: Memorization -> Viz/Presentation: Interactive Flashcards (HTML/CSS Divs) -> Interaction: Click-to-flip, Search Filter -> Justification: Active recall is a superior learning strategy for vocabulary. The search filter enhances usability by allowing users to quickly find terms. | Report Info: Phrases List -> Goal: Memorization -> Viz/Presentation: Interactive Flashcards -> Interaction: Click-to-flip, Search Filter -> Justification: Same as vocabulary; active recall is key. | Report Info: Grammar Topics -> Goal: Inform -> Viz/Presentation: Styled List -> Interaction: Simple display -> Justification: This is a list of concepts, so a clear, readable format is most effective. No quantitative data is present, so no charts (Chart.js/Plotly) are necessary. -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        body {
            font-family: 'Padauk', 'Inter', sans-serif;
            background-color: #FDF8F0; /* Warm Neutral Background */
        }
        .tab-active {
            background-color: #4A5568; /* Darker accent */
            color: white;
            border-color: #4A5568;
        }
        .flip-card {
            background-color: transparent;
            perspective: 1000px;
        }
        .flip-card-inner {
            position: relative;
            width: 100%;
            height: 100%;
            text-align: center;
            transition: transform 0.6s;
            transform-style: preserve-3d;
        }
        .flip-card.is-flipped .flip-card-inner {
            transform: rotateY(180deg);
        }
        .flip-card-front, .flip-card-back {
            position: absolute;
            width: 100%;
            height: 100%;
            -webkit-backface-visibility: hidden;
            backface-visibility: hidden;
            display: flex;
            justify-content: center;
            align-items: center;
            border-radius: 0.75rem;
            padding: 1rem;
        }
        .flip-card-front {
            background-color: #FFFFFF;
            color: #2D3748;
            border: 1px solid #E2E8F0;
        }
        .flip-card-back {
            background-color: #60A5FA; /* Blue Accent */
            color: white;
            transform: rotateY(180deg);
        }
        .icon {
            font-size: 1.5rem;
            margin-right: 8px;
        }
    </style>
</head>
<body class="antialiased text-gray-800">
    <div class="container mx-auto p-4 sm:p-6 lg:p-8">
        <header class="text-center mb-8">
            <h1 class="text-3xl sm:text-4xl font-bold text-gray-700">IELTS Day 1 ဝေါဟာရ လေ့လာရန်</h1>
            <p class="text-gray-500 mt-2">အပြန်အလှန်တုံ့ပြန်လေ့လာနိုင်သော Application</p>
        </header>

        <main>
            <div class="w-full max-w-4xl mx-auto">
                <div class="mb-6 border-b border-gray-200">
                    <nav class="flex space-x-2 sm:space-x-4" id="tabs">
                        <button data-tab="vocabulary" class="tab-btn tab-active py-3 px-4 sm:px-6 font-semibold text-gray-600 rounded-t-lg border-b-2 border-transparent hover:bg-gray-200 transition"><span class="icon">📖</span>ဝေါဟာရ</button>
                        <button data-tab="phrases" class="tab-btn py-3 px-4 sm:px-6 font-semibold text-gray-600 rounded-t-lg border-b-2 border-transparent hover:bg-gray-200 transition"><span class="icon">💬</span>အသုံးအနှုန်းများ</button>
                        <button data-tab="grammar" class="tab-btn py-3 px-4 sm:px-6 font-semibold text-gray-600 rounded-t-lg border-b-2 border-transparent hover:bg-gray-200 transition"><span class="icon">📝</span>သဒ္ဒါ</button>
                    </nav>
                </div>

                <div id="tab-content">
                    <div id="vocabulary-content" class="tab-pane">
                        <p class="text-center text-gray-500 mb-4">ဤဝေါဟာရများကို လေ့လာရန် ကတ်ကိုနှိပ်ပါ။</p>
                        <input type="text" id="vocab-search" placeholder="စကားလုံးရှာရန်..." class="w-full p-3 mb-6 border border-gray-300 rounded-full focus:outline-none focus:ring-2 focus:ring-blue-400">
                        <div id="vocabulary-grid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-4">
                        </div>
                    </div>
                    <div id="phrases-content" class="tab-pane hidden">
                        <p class="text-center text-gray-500 mb-4">ဤအသုံးအနှုန်းများကို လေ့လာရန် ကတ်ကိုနှိပ်ပါ။</p>
                        <input type="text" id="phrase-search" placeholder="အသုံးအနှုန်းရှာရန်..." class="w-full p-3 mb-6 border border-gray-300 rounded-full focus:outline-none focus:ring-2 focus:ring-blue-400">
                        <div id="phrases-grid" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4">
                        </div>
                    </div>
                    <div id="grammar-content" class="tab-pane hidden">
                         <p class="text-center text-gray-500 mb-4">Day 1 အတွက် အဓိကကျသော သဒ္ဒါหัวข้อများ။</p>
                        <div id="grammar-list" class="bg-white p-6 rounded-lg shadow-sm">
                        </div>
                    </div>
                </div>
            </div>
        </main>
    </div>

    <!-- Responsive Voice Library -->
    <script src="https://code.responsivevoice.org/responsivevoice.js?key=YOUR_API_KEY"></script>
    <script>
        const vocabData = [
            { en: "Academic", my: "ပညာရပ်ဆိုင်ရာ" },
            { en: "General Training", my: "အထွေထွေလေ့ကျင့်မှု" },
            { en: "Essay", my: "စာစီစာကုံး" },
            { en: "Opinion", my: "သဘောထား၊ အမြင်" },
            { en: "Advantage", my: "အားသာချက်" },
            { en: "Disadvantage", my: "အားနည်းချက်" },
            { en: "Benefit", my: "အကျိုးကျေးဇူး" },
            { en: "Global", my: "ကမ္ဘာလုံးဆိုင်ရာ" },
            { en: "Environment", my: "ပတ်ဝန်းကျင်" },
            { en: "Technology", my: "နည်းပညာ" },
            { en: "Development", my: "ဖွံ့ဖြိုးတိုးတက်မှု" },
            { en: "Communication", my: "ဆက်သွယ်ရေး" },
            { en: "Education", my: "ပညာရေး" },
            { en: "Society", my: "လူ့အဖွဲ့အစည်း" }
        ];

        const phraseData = [
            { en: "In my opinion, ...", my: "ကျွန်တော့်အမြင်အရတော့..." },
            { en: "To begin with, ...", my: "စတင်ရမယ်ဆိုရင်တော့..." },
            { en: "On the one hand, ...", my: "တစ်ဖက်ကကြည့်မယ်ဆိုရင်..." },
            { en: "On the other hand, ...", my: "အခြားတစ်ဖက်ကကြည့်မယ်ဆိုရင်..." },
            { en: "In conclusion, ...", my: "နိဂုံးချုပ်ရမယ်ဆိုရင်တော့..." },
            { en: "It is generally believed that...", my: "ယေဘုယျအားဖြင့်တော့..." },
            { en: "The main advantage is...", my: "အဓိကအားသာချက်ကတော့..." }
        ];

        const grammarData = [
            { en: "Simple Present Tense", my: "ပစ္စုပ္ပန်ကာလရိုးရိုး" },
            { en: "Present Perfect Tense", my: "ပစ္စုပ္ပန်ကာလပြီးစီး" },
            { en: "Modal Verbs (can, must, should)", my: "ကြိယာအထောက်အကူများ" }
        ];

        const vocabGrid = document.getElementById('vocabulary-grid');
        const phraseGrid = document.getElementById('phrases-grid');
        const grammarList = document.getElementById('grammar-list');
        const vocabSearch = document.getElementById('vocab-search');
        const phraseSearch = document.getElementById('phrase-search');
        const tabs = document.getElementById('tabs');
        const tabPanes = document.querySelectorAll('.tab-pane');

        function createCard(item) {
            const card = document.createElement('div');
            card.className = 'flip-card h-32 cursor-pointer';
            card.innerHTML = `
                <div class="flip-card-inner">
                    <div class="flip-card-front font-semibold text-lg">${item.en}</div>
                    <div class="flip-card-back font-semibold text-lg">${item.my}</div>
                </div>
            `;
            card.addEventListener('click', () => {
                card.classList.toggle('is-flipped');
                if (card.classList.contains('is-flipped')) {
                    if (typeof responsiveVoice !== 'undefined') {
                        responsiveVoice.speak(item.en, "UK English Male");
                    }
                }
            });
            return card;
        }

        function displayData() {
            vocabGrid.innerHTML = '';
            vocabData.forEach(item => vocabGrid.appendChild(createCard(item)));

            phraseGrid.innerHTML = '';
            phraseData.forEach(item => phraseGrid.appendChild(createCard(item)));

            grammarList.innerHTML = '';
            const ul = document.createElement('ul');
            ul.className = 'space-y-4';
            grammarData.forEach(item => {
                const li = document.createElement('li');
                li.className = 'flex justify-between items-center';
                li.innerHTML = `<span class="font-semibold text-gray-700">${item.en}</span><span class="text-blue-500 font-medium">${item.my}</span>`;
                ul.appendChild(li);
            });
            grammarList.appendChild(ul);
        }

        function filterCards(grid, searchTerm) {
            const cards = grid.children;
            for (let card of cards) {
                const frontText = card.querySelector('.flip-card-front').textContent.toLowerCase();
                const backText = card.querySelector('.flip-card-back').textContent.toLowerCase();
                if (frontText.includes(searchTerm) || backText.includes(searchTerm)) {
                    card.style.display = '';
                } else {
                    card.style.display = 'none';
                }
            }
        }
        
        vocabSearch.addEventListener('keyup', () => {
            filterCards(vocabGrid, vocabSearch.value.toLowerCase());
        });

        phraseSearch.addEventListener('keyup', () => {
            filterCards(phraseGrid, phraseSearch.value.toLowerCase());
        });

        tabs.addEventListener('click', (e) => {
            const targetButton = e.target.closest('.tab-btn');
            if (targetButton) {
                const tabName = targetButton.dataset.tab;
                
                document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.remove('tab-active'));
                targetButton.classList.add('tab-active');

                tabPanes.forEach(pane => {
                    if (pane.id === `${tabName}-content`) {
                        pane.classList.remove('hidden');
                    } else {
                        pane.classList.add('hidden');
                    }
                });
            }
        });

        displayData();
    </script>
</body>
</html>
