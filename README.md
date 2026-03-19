# TOPITOP MARKET — GitHub Pages Migration

Миграция инвест-системы TOPITOP MARKET на GitHub Pages с использованием Apps Script как backend API.

## Файлы

### Frontend (GitHub Pages)
- **index.html** — Главная страница с навигацией
- **scanner.html** — Сканер продаж (фото + ручной ввод штрихкодов)
- **investor.html** — Кабинет инвестора (портфели + общая статистика)
- **manifest.json** — PWA манифест для установки на главный экран
- **icons/** — Иконки приложения (192x192, 512x512, apple-touch, favicon)

### Backend (Apps Script)
- **Code.gs.updated** — Обновленный серверный код с API поддержкой

## Развёртывание

### 1. Обновить Apps Script

1. Откройте Google Apps Script редактор вашего проекта
2. Замените содержимое `Code.gs` на содержимое из `Code.gs.updated`
3. Сохраните (Ctrl+S)
4. Нажмите "Развернуть" → "Управление развёртываниями" → "Изменить"
5. Выберите "Новая версия" и развёрнете

### 2. Загрузить файлы на GitHub Pages

1. Создайте репозиторий `topitop-market` на GitHub (если не существует)
2. Убедитесь, что у вас есть эти файлы в корне репозитория:
   - `index.html`
   - `scanner.html`
   - `investor.html`
   - `manifest.json`
   - Папка `icons/` с иконками

3. Загрузьте файлы:
```bash
git add .
git commit -m "Add GitHub Pages frontend with fetch API"
git push origin main
```

4. Включите GitHub Pages в настройках репозитория:
   - Settings → Pages
   - Source: Deploy from branch (main)
   - Выберите `/root` folder

## API Endpoints

Все эндпоинты используют базовый URL Apps Script:
```
https://script.google.com/macros/s/{DEPLOYMENT_ID}/exec
```

### GET запросы

- **`?action=lookupProduct&barcode=XXX`**
  - Поиск товара по штрихкоду
  - Возвращает: `{found, barcode, name, cost, defaultPrice}`

- **`?action=loginInvestor&password=XXX`**
  - Вход инвестора
  - Возвращает: `{success, name, portfolios[], totalInvested, totalCurrent, earned, currentWeek}`

- **`?action=getGeneralPortfolio`**
  - Получить общую информацию по всем инвесторам
  - Возвращает: `{investors[], totalFund, currentWeek}`

- **`?action=getCycleInfo`**
  - Получить текущий цикл
  - Возвращает: `{currentCycle}`

### POST запросы

Отправляйте JSON в теле запроса:

- **`{action: 'registerSale', barcode, price, clientType, clientName, status}`**
  - Регистрация продажи
  - Возвращает: `{success, product, price, profit, kassa, mpCommission, warehouse, cost, status}`

- **`{action: 'investorChooseWithdrawal', password, row}`**
  - Выбор выдачи денег для закрытого портфеля
  - Возвращает: `{success, message}`

- **`{action: 'investorChooseReinvest', password, row}`**
  - Выбор реинвеста для закрытого портфеля
  - Возвращает: `{success, message}`

## CORS и безопасность

Apps Script автоматически обрабатывает CORS для веб-приложений. Клиентский код использует:
```javascript
fetch(API_URL, {
  method: 'POST',
  redirect: 'follow',
  body: JSON.stringify(data)
})
```

## PWA установка

Приложение поддерживает установку на домашний экран благодаря:
- `manifest.json` с иконками и конфигурацией
- `apple-touch-icon` для iOS
- Meta теги для мобильных браузеров

## Архитектура

```
Frontend (GitHub Pages)
├── index.html (главная)
├── scanner.html (fetch → API)
├── investor.html (fetch → API)
└── manifest.json

Backend (Apps Script)
├── doGet(e) - обработка GET запросов + HTML служба
├── doPost(e) - обработка POST запросов
├── handleApiRequest_() - роутинг
└── [все остальные функции, как раньше]
```

### Поток данных

1. **Пользователь открывает scanner.html/investor.html на GitHub Pages**
2. **JavaScript на странице делает fetch() запрос к Apps Script API**
3. **doGet() или doPost() обрабатывает запрос через handleApiRequest_()**
4. **Функция возвращает JSON через returnJson_()**
5. **Клиент обновляет UI на основе ответа**

## Важные замечания

### Переход с google.script.run на fetch()

Все вызовы `google.script.run.withSuccessHandler(...).functionName()` замены на:

```javascript
// Было:
google.script.run
  .withSuccessHandler(callback)
  .withFailureHandler(errorCallback)
  .lookupProduct(barcode);

// Теперь:
fetch(API_URL + '?action=lookupProduct&barcode=' + encodeURIComponent(barcode), {
  method: 'GET',
  redirect: 'follow'
})
.then(response => response.json())
.then(data => callback(data))
.catch(error => errorCallback(error));
```

### Обратная совместимость

Apps Script по-прежнему подает HTML страницы при:
- Прямом заходе без параметров
- `?page=scanner` или `?page=investor`

Это позволяет использовать старые URL если нужно.

## Статусы и версии

- **v5.2** — последняя стабильная версия на Apps Script
- **GitHub Pages Edition** — фронтенд на GitHub Pages, backend на Apps Script
- **API версия** — 1.0

## Контакты

Разработчик: Рустем Бірлік (rustembir)
GitHub: https://github.com/rustembir/topitop-market
