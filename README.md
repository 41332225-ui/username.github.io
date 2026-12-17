# username.github.io
期末作業
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- 網站標題 -->
    <title>GAME HUB 遊戲介紹網站</title>

    <style>
        /* 設定整個網站的基本樣式 */
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #071426;
            color: white;
        }

        /* 網站最上方導覽列 */
        header {
            background: #10243d;
            padding: 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        /* 網站 LOGO */
        .logo {
            font-size: 25px;
            font-weight: bold;
            color: #54e6e1;
        }

        /* 導覽列按鈕 */
        button {
            padding: 10px 15px;
            border: none;
            border-radius: 8px;
            background: #54e6e1;
            color: #071426;
            cursor: pointer;
            font-weight: bold;
        }

        button:hover {
            background: #9d83ff;
        }

        /* 首頁標題 */
        .hero {
            text-align: center;
            padding: 60px 20px;
        }

        .hero h1 {
            font-size: 45px;
            color: #54e6e1;
        }

        /* 遊戲卡片排列區域 */
        .game-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
            gap: 20px;
            padding: 30px;
            max-width: 1200px;
            margin: auto;
        }

        /* 單張遊戲卡片 */
        .game-card {
            background: #142d49;
            border-radius: 15px;
            padding: 20px;
            text-align: center;
            cursor: pointer;
            transition: 0.3s;
            border: 1px solid #294563;
        }

        /* 滑鼠移到卡片時的效果 */
        .game-card:hover {
            transform: translateY(-8px);
            border-color: #54e6e1;
        }

        /* 卡片遊戲圖片或圖示 */
        .game-image {
            font-size: 65px;
            margin: 15px;
        }

        .game-card h3 {
            font-size: 18px;
        }

        /* 遊戲詳細介紹區域 */
        #game-detail {
            display: none;
            max-width: 800px;
            margin: 30px auto;
            padding: 30px;
            background: #142d49;
            border-radius: 15px;
        }

        #game-detail h2 {
            color: #54e6e1;
        }

        /* 編輯表單 */
        .editor {
            max-width: 800px;
            margin: 30px auto;
            padding: 25px;
            background: #10243d;
            border-radius: 15px;
        }

        /* 輸入欄位 */
        input, textarea {
            width: 100%;
            padding: 12px;
            margin: 8px 0 15px;
            box-sizing: border-box;
            border-radius: 8px;
            border: 1px solid #45617e;
            background: #071426;
            color: white;
        }

        textarea {
            height: 100px;
        }

        /* 手機版畫面調整 */
        @media (max-width: 600px) {
            .hero h1 {
                font-size: 32px;
            }

            .game-container {
                grid-template-columns: repeat(2, 1fr);
                padding: 15px;
            }
        }
    </style>
</head>

<body>

    <!-- 網站導覽列 -->
    <header>
        <div class="logo">GAME HUB</div>

        <!-- 新增遊戲按鈕 -->
        <button onclick="addGame()">
            + 新增遊戲
        </button>
    </header>

    <!-- 網站首頁介紹 -->
    <section class="hero">
        <h1>我的遊戲收藏館</h1>
        <p>選擇喜歡的遊戲卡片，探索更多遊戲介紹！</p>
    </section>

    <!-- 遊戲卡片顯示區域 -->
    <div class="game-container" id="game-list"></div>

    <!-- 遊戲詳細介紹區域 -->
    <div id="game-detail">
        <h2 id="detail-name"></h2>

        <p id="detail-category"></p>

        <h3>遊戲介紹</h3>
        <p id="detail-description"></p>

        <h3>遊戲平台</h3>
        <p id="detail-platform"></p>

        <h3>遊戲特色</h3>
        <p id="detail-feature"></p>

        <!-- 編輯及返回按鈕 -->
        <button onclick="editGame()">編輯遊戲</button>
        <button onclick="closeDetail()">返回首頁</button>
        <button onclick="deleteGame()">刪除遊戲</button>
    </div>

    <!-- 遊戲編輯區域 -->
    <div class="editor" id="editor" style="display:none;">

        <h2>編輯遊戲內容</h2>

        <label>遊戲名稱</label>
        <input id="game-name" type="text">

        <label>遊戲類型</label>
        <input id="game-category" type="text">

        <label>遊戲平台</label>
        <input id="game-platform" type="text">

        <label>遊戲介紹</label>
        <textarea id="game-description"></textarea>

        <label>遊戲特色</label>
        <textarea id="game-feature"></textarea>

        <!-- 儲存及取消按鈕 -->
        <button onclick="saveGame()">儲存內容</button>
        <button onclick="cancelEdit()">取消</button>
    </div>

    <script>

        // 建立遊戲資料陣列
        let games = [
            {
                name: "Minecraft",
                category: "沙盒、生存、創造",
                platform: "PC、手機、Switch、Xbox",
                description: "Minecraft 是一款自由度很高的沙盒遊戲，玩家可以探索世界、收集資源及建造建築。",
                feature: "自由建築、探索世界、生存模式、多人連線。",
                image: "⛏️"
            },
            {
                name: "遊戲王：大師決鬥",
                category: "卡牌、策略、對戰",
                platform: "PC、PS、Xbox、Switch、手機",
                description: "玩家可以收集卡片並組成自己的牌組，與其他玩家進行卡牌決鬥。",
                feature: "卡牌收集、牌組組合、策略對戰。",
                image: "🃏"
            },
            {
                name: "幻獸帕魯 Palworld",
                category: "冒險、生存、開放世界",
                platform: "PC、Xbox、PlayStation",
                description: "玩家可以在開放世界探索，捕捉帕魯並與牠們一起冒險。",
                feature: "捕捉生物、基地建設、探索、多人遊玩。",
                image: "🐾"
            },
            {
                name: "Pokémon TCG Pocket",
                category: "卡牌、收集、休閒",
                platform: "Android、iOS",
                description: "以寶可夢卡牌為主題的手機遊戲，可以開啟卡包、收集卡片及進行對戰。",
                feature: "開啟卡包、收藏卡片、組成牌組。",
                image: "⚡"
            },
            {
                name: "PokeMMO",
                category: "多人連線、冒險、角色扮演",
                platform: "PC、Android、macOS、Linux",
                description: "以寶可夢世界為主題的多人連線遊戲，可以探索不同地區及挑戰道館。",
                feature: "多人冒險、培育寶可夢、道館挑戰。",
                image: "🌍"
            }
        ];

        // 儲存目前選擇的遊戲索引
        let currentIndex = -1;

        // 網頁載入時執行，顯示所有遊戲卡片
        window.onload = function() {

            // 從瀏覽器讀取之前儲存的遊戲資料
            let savedGames = localStorage.getItem("games");

            if (savedGames) {
                games = JSON.parse(savedGames);
            }

            // 顯示遊戲卡片
            showGames();
        };

        // 顯示所有遊戲卡片的函數
        function showGames() {

            // 取得遊戲卡片容器
            let container = document.getElementById("game-list");

            // 清空原本的卡片
            container.innerHTML = "";

            // 使用迴圈讀取每一款遊戲
            games.forEach(function(game, index) {

                // 建立一張遊戲卡片
                let card = document.createElement("div");

                // 設定卡片樣式
                card.className = "game-card";

                // 加入遊戲圖片、名稱及類型
                card.innerHTML = `
                    <div class="game-image">
                        ${game.image || "🎮"}
                    </div>

                    <h3>${escapeHTML(game.name)}</h3>

                    <p>${escapeHTML(game.category)}</p>
                `;

                // 點擊卡片時顯示遊戲介紹
                card.onclick = function() {
                    showDetail(index);
                };

                // 將卡片加入首頁
                container.appendChild(card);

            });
        }

        // 顯示遊戲詳細介紹
        function showDetail(index) {

            // 記錄目前選擇的遊戲
            currentIndex = index;

            // 取得遊戲資料
            let game = games[index];

            // 顯示遊戲名稱
            document.getElementById("detail-name").innerText =
                game.name;

            // 顯示遊戲類型
            document.getElementById("detail-category").innerText =
                game.category;

            // 顯示遊戲介紹
            document.getElementById("detail-description").innerText =
                game.description;

            // 顯示遊戲平台
            document.getElementById("detail-platform").innerText =
                game.platform;

            // 顯示遊戲特色
            document.getElementById("detail-feature").innerText =
                game.feature;

            // 顯示詳細介紹區域
            document.getElementById("game-detail").style.display =
                "block";

            // 隱藏首頁卡片
            document.getElementById("game-list").style.display =
                "none";

            // 隱藏首頁標題
            document.querySelector(".hero").style.display =
                "none";

            // 隱藏編輯區域
            document.getElementById("editor").style.display =
                "none";

            // 捲動到介紹區域
            document.getElementById("game-detail").scrollIntoView();
        }

        // 關閉遊戲介紹並返回首頁
        function closeDetail() {

            document.getElementById("game-detail").style.display =
                "none";

            document.getElementById("game-list").style.display =
                "grid";

            document.querySelector(".hero").style.display =
                "block";
        }

        // 開啟遊戲編輯功能
        function editGame() {

            // 取得目前選擇的遊戲
            let game = games[currentIndex];

            // 將原本資料放入輸入欄位
            document.getElementById("game-name").value =
                game.name;

            document.getElementById("game-category").value =
                game.category;

            document.getElementById("game-platform").value =
                game.platform;

            document.getElementById("game-description").value =
                game.description;

            document.getElementById("game-feature").value =
                game.feature;

            // 隱藏詳細介紹
            document.getElementById("game-detail").style.display =
                "none";

            // 顯示編輯區域
            document.getElementById("editor").style.display =
                "block";
        }

        // 儲存遊戲編輯內容
        function saveGame() {

            // 取得使用者輸入的資料
            let name = document.getElementById("game-name").value;

            let category = document.getElementById("game-category").value;

            let platform = document.getElementById("game-platform").value;

            let description = document.getElementById("game-description").value;

            let feature = document.getElementById("game-feature").value;

            // 檢查遊戲名稱是否為空白
            if (name.trim() === "") {
                alert("請輸入遊戲名稱！");
                return;
            }

            // 更新遊戲資料
            games[currentIndex] = {
                ...games[currentIndex],
                name: name,
                category: category,
                platform: platform,
                description: description,
                feature: feature
            };

            // 將資料儲存到瀏覽器
            localStorage.setItem("games", JSON.stringify(games));

            // 關閉編輯區域
            document.getElementById("editor").style.display =
                "none";

            // 重新顯示遊戲介紹
            showDetail(currentIndex);

            // 更新首頁卡片
            showGames();

            alert("遊戲資料儲存成功！");
        }

        // 新增遊戲功能
        function addGame() {

            // 建立新的遊戲資料
            let newGame = {
                name: "新遊戲",
                category: "請輸入遊戲類型",
                platform: "請輸入遊戲平台",
                description: "請輸入遊戲介紹",
                feature: "請輸入遊戲特色",
                image: "🎮"
            };

            // 將新遊戲加入陣列
            games.push(newGame);

            // 設定目前編輯的遊戲
            currentIndex = games.length - 1;

            // 開啟編輯畫面
            editGame();
        }

        // 刪除目前選擇的遊戲
        function deleteGame() {

            // 確認使用者是否真的要刪除
            if (confirm("確定要刪除這款遊戲嗎？")) {

                // 從陣列刪除遊戲
                games.splice(currentIndex, 1);

                // 儲存更新後的資料
                localStorage.setItem("games", JSON.stringify(games));

                // 返回首頁
                closeDetail();

                // 重新顯示卡片
                showGames();
            }
        }

        // 取消編輯並返回遊戲介紹
        function cancelEdit() {

            document.getElementById("editor").style.display =
                "none";

            if (currentIndex >= 0) {
                showDetail(currentIndex);
            } else {
                document.getElementById("game-list").style.display =
                    "grid";

                document.querySelector(".hero").style.display =
                    "block";
            }
        }

        // 避免遊戲名稱等文字被當成 HTML 程式碼執行
        function escapeHTML(text) {
            return String(text).replace(/[&<>"']/g, function(char) {
                return {
                    "&": "&amp;",
                    "<": "&lt;",
                    ">": "&gt;",
                    '"': "&quot;",
                    "'": "&#39;"
                }[char];
            });
        }

    </script>

</body>
</html>
