# food
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Мое приложение</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background-color: #333333;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        /* Контейнер для экранов */
        .app-container {
            width: 100%;
            max-width: 500px;
            height: 90vh;
            background-color: #333333;
            position: relative;
            overflow: hidden;
        }

        /* Базовые стили для всех экранов */
        .screen {
            width: 100%;
            height: 100%;
            position: absolute;
            top: 0;
            left: 0;
            transition: transform 0.3s ease-in-out;
            background-color: #333333;
            padding: 20px;
        }

        /* Скрываем экраны по умолчанию */
        .screen.hidden {
            transform: translateX(100%);
        }

        /* Главный экран всегда видим (или по умолчанию) */
        .screen#main-screen {
            transform: translateX(0);
        }

        /* Заголовки */
        .header {
            text-align: center;
            font-size: 50px;
            font-weight: bold;
            color: #4a9eff;
            margin-top: 30px;
            margin-bottom: 50px;
        }

        /* Строка с иконкой и кнопкой */
        .row {
            display: flex;
            align-items: center;
            gap: 15px;
            margin: 20px auto;
            width: 90%;
            max-width: 400px;
            cursor: pointer;
        }

        /* Иконка */
        .icon {
            width: 70px;
            height: 70px;
            background-color: #444;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 40px;
            color: white;
        }

        /* Кнопка */
        .action-btn {
            flex: 1;
            padding: 20px;
            text-align: center;
            font-weight: bold;
            font-size: 18px;
            color: white;
            border-radius: 10px;
            transition: opacity 0.2s;
        }

        .action-btn:active {
            opacity: 0.7;
        }

        /* Цвета кнопок */
        .btn-blue {
            background-color: #4a9eff;
        }

        .btn-red {
            background-color: #e64c4c;
        }

        .btn-green {
            background-color: #4caf50;
        }

        .btn-gray {
            background-color: #666;
        }

        .btn-orange {
            background-color: #ff9900;
        }

        /* Стили для экрана готовки */
        .cook-header {
            color: #4caf50;
            font-size: 40px;
            margin-bottom: 40px;
        }

        .cook-subheader {
            color: white;
            font-size: 20px;
            text-align: center;
            margin-bottom: 30px;
        }

        .cook-btn {
            width: 80%;
            margin: 15px auto;
            padding: 20px;
            text-align: center;
            font-weight: bold;
            font-size: 18px;
            color: white;
            border-radius: 10px;
            cursor: pointer;
            transition: opacity 0.2s;
        }

        .cook-btn:active {
            opacity: 0.7;
        }

        .back-btn {
            position: absolute;
            bottom: 30px;
            left: 20px;
            padding: 15px 30px;
            background-color: #666;
            color: white;
            border-radius: 10px;
            cursor: pointer;
            font-weight: bold;
            border: none;
            font-size: 16px;
        }

        .back-btn:active {
            background-color: #555;
        }

        /* Информационное сообщение */
        .info-message {
            color: white;
            font-size: 20px;
            text-align: center;
            margin-top: 100px;
            line-height: 1.5;
        }

        /* Стили для выбранного блюда */
        .selection-message {
            color: #ffaa00;
            font-size: 24px;
            text-align: center;
            margin-top: 30px;
            padding: 20px;
            background-color: #444;
            border-radius: 10px;
        }
    </style>
</head>
<body>
    <div class="app-container">
        <!-- ГЛАВНЫЙ ЭКРАН -->
        <div class="screen" id="main-screen">
            <div class="header">МОЕ ПРИЛОЖЕНИЕ</div>

            <div class="row" onclick="navigateTo('cook-screen')">
                <div class="icon">🍳</div>
                <div class="action-btn btn-blue">ХОЧУ ГОТОВИТЬ</div>
            </div>

            <div class="row" onclick="navigateTo('tasty-screen')">
                <div class="icon">🍕</div>
                <div class="action-btn btn-red">ХОЧУ ВКУСНЯШЕК</div>
            </div>

            <div class="row" onclick="navigateTo('order-screen')">
                <div class="icon">🍔</div>
                <div class="action-btn btn-green">ЧТО ЗАКАЗАТЬ?</div>
            </div>
        </div>

        <!-- ЭКРАН "ХОЧУ ГОТОВИТЬ" -->
        <div class="screen hidden" id="cook-screen">
            <div class="header cook-header">ГОТОВИМ</div>
            <div class="cook-subheader">Выбери что хочешь приготовить:</div>

            <div class="cook-btn btn-blue" onclick="selectDish('Пасту')">Паста</div>
            <div class="cook-btn btn-red" onclick="selectDish('Пиццу')">Пицца</div>
            <div class="cook-btn btn-green" onclick="selectDish('Суп')">Суп</div>
            <div class="cook-btn btn-orange" onclick="selectDish('Салат')">Салат</div>

            <!-- Контейнер для сообщения о выборе -->
            <div id="cook-selection" class="selection-message" style="display: none;"></div>

            <button class="back-btn" onclick="goBack()">← НАЗАД</button>
        </div>

        <!-- ЭКРАН "ХОЧУ ВКУСНЯШЕК" -->
        <div class="screen hidden" id="tasty-screen">
            <div class="header cook-header" style="color: #e64c4c;">ВКУСНЯШКИ</div>

            <div class="info-message" id="tasty-message">
                Тут будет список доставок еды
            </div>

            <!-- Скрытый список доставок (появится при выборе) -->
            <div id="delivery-list" style="display: none;">
                <div class="cook-btn btn-blue" onclick="orderFood('McDonald\'s')">🍔 McDonald's</div>
                <div class="cook-btn btn-red" onclick="orderFood('KFC')">🍗 KFC</div>
                <div class="cook-btn btn-green" onclick="orderFood('Pizza Hut')">🍕 Pizza Hut</div>
            </div>

            <div id="order-status" class="selection-message" style="display: none;"></div>

            <button class="back-btn" onclick="goBack()">← НАЗАД</button>
        </div>

        <!-- ЭКРАН "ЧТО ЗАКАЗАТЬ?" -->
        <div class="screen hidden" id="order-screen">
            <div class="header cook-header">ЗАКАЗ</div>

            <div class="info-message">
                Здесь будет работа с картами<br>и анализ доставки
            </div>

            <!-- Интерактивная карта (имитация) -->
            <div style="background-color: #444; height: 200px; margin: 20px; border-radius: 10px; display: flex; align-items: center; justify-content: center; color: white;">
                🗺️ Карта доставки
            </div>

            <button class="cook-btn btn-green" onclick="analyzeDelivery()">Анализировать доставку</button>
            <div id="analysis-result" class="selection-message" style="display: none;"></div>

            <button class="back-btn" onclick="goBack()">← НАЗАД</button>
        </div>
    </div>

    <script>
        // Функция для переключения экранов
        function navigateTo(screenId) {
            // Скрываем все экраны
            const screens = document.querySelectorAll('.screen');
            screens.forEach(screen => {
                screen.classList.add('hidden');
            });

            // Показываем выбранный экран
            const targetScreen = document.getElementById(screenId);
            targetScreen.classList.remove('hidden');

            // Скрываем предыдущие сообщения при переходе
            hideMessages();
        }

        // Функция возврата на главный экран
        function goBack() {
            navigateTo('main-screen');
        }

        // Функция для скрытия всех сообщений
        function hideMessages() {
            // Скрываем сообщения на экране готовки
            const cookSelection = document.getElementById('cook-selection');
            cookSelection.style.display = 'none';

            // Показываем обычное сообщение на экране вкусняшек
            document.getElementById('tasty-message').style.display = 'block';
            document.getElementById('delivery-list').style.display = 'none';
            document.getElementById('order-status').style.display = 'none';

            // Скрываем анализ на экране заказа
            document.getElementById('analysis-result').style.display = 'none';
        }

        // Функция для выбора блюда (экран готовки)
        function selectDish(dish) {
            const selectionDiv = document.getElementById('cook-selection');
            selectionDiv.textContent = `Вы выбрали: ${dish}! 🍽️`;
            selectionDiv.style.display = 'block';

            // Показываем сообщение и скрываем через 3 секунды
            setTimeout(() => {
                selectionDiv.style.display = 'none';
            }, 3000);
        }

        // Функция для заказа еды (экран вкусняшек)
        function orderFood(restaurant) {
            // Скрываем обычное сообщение
            document.getElementById('tasty-message').style.display = 'none';

            // Показываем список ресторанов (если еще не показан)
            const deliveryList = document.getElementById('delivery-list');
            deliveryList.style.display = 'block';

            // Показываем статус заказа
            const orderStatus = document.getElementById('order-status');
            orderStatus.textContent = `Заказ в ${restaurant} оформлен! 🎉`;
            orderStatus.style.display = 'block';

            // Скрываем статус через 3 секунды
            setTimeout(() => {
                orderStatus.style.display = 'none';
            }, 3000);
        }

        // Функция для анализа доставки (экран заказа)
        function analyzeDelivery() {
            const analysisResult = document.getElementById('analysis-result');

            // Генерируем случайный результат анализа
            const restaurants = ['McDonald\'s', 'KFC', 'Pizza Hut', 'Burger King'];
            const times = ['25-35', '30-40', '45-60', '15-25'];
            const randomIndex = Math.floor(Math.random() * restaurants.length);

            analysisResult.innerHTML = `🍽️ Анализ доставки:<br>
                Ближайший: ${restaurants[randomIndex]}<br>
                Время доставки: ${times[randomIndex]} минут<br>
                Рейтинг: ${(4 + Math.random()).toFixed(1)} ⭐`;

            analysisResult.style.display = 'block';
        }

        // Инициализация: показываем главный экран
        document.addEventListener('DOMContentLoaded', function() {
            navigateTo('main-screen');
        });
    </script>
</body>
</html>
