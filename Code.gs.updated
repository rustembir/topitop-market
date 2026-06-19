// ============================================================
// СИСТЕМА УЧЁТА ИНВЕСТИЦИЙ И ПРОДАЖ v6
// ============================================================
// Статусы заказа: на доставке → выдан → завершён / возврат
// Статусы портфеля: активный → закрыт → выдача → выдано
//                                     → реинвест → реинвестировано
// 100% прибыли → в портфели (владелец тоже инвестор)
// ============================================================

var CONFIG = {
  SHEETS: {
    BASE: 'База',
    SALES: 'Продажи',
    PORTFOLIOS: 'Портфели',
    INVESTORS: 'Инвесторы',
    CYCLES: 'Циклы',
    SETTINGS: 'Настройки',
    TOTALS: 'Итого'
  }
};

// ============================================================
// WEB APP - ROUTING WITH API SUPPORT
// ============================================================
function doGet(e) {
  try {
    // API routing: check for action parameter
    if (e && e.parameter && e.parameter.action) {
      return handleApiRequest_(e, 'GET');
    }

    // Legacy HTML serving (backwards compatibility)
    var page = (e && e.parameter && e.parameter.page) || 'scanner';
    if (page === 'investor') {
      return HtmlService.createHtmlOutputFromFile('InvestorCabinet')
        .setTitle('Кабинет инвестора')
        .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL);
    }
    return HtmlService.createHtmlOutputFromFile('ScannerPage')
      .setTitle('Сканер продаж')
      .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL);
  } catch (err) {
    return HtmlService.createHtmlOutput('<h2>Ошибка: ' + err.message + '</h2>');
  }
}

function doPost(e) {
  try {
    return handleApiRequest_(e, 'POST');
  } catch (err) {
    return returnJson_({ error: 'Ошибка сервера: ' + err.message });
  }
}

// --- API Request Handler ---
function handleApiRequest_(e, method) {
  var action = '';
  var params = {};

  if (method === 'GET') {
    action = e.parameter.action;
    params = e.parameter;
  } else if (method === 'POST') {
    try {
      var postData = JSON.parse(e.postData.contents);
      action = postData.action;
      params = postData;
    } catch (err) {
      return returnJson_({ error: 'Некорректный JSON в теле запроса' });
    }
  }

  // Route to appropriate function
  switch (action) {
    case 'lookupProduct':
      return returnJson_(lookupProduct(params.barcode));
    case 'loginInvestor':
      return returnJson_(loginInvestor(params.phone, params.password));
    case 'getGeneralPortfolio':
      return returnJson_(getGeneralPortfolio());
    case 'getCycleInfo':
      return returnJson_(getCycleInfo());
    case 'registerSale':
      return returnJson_(registerSale(params.barcode, params.price, params.clientType, params.clientName, params.status, params.partnerPhone, params.orderNumber));
    case 'getRecentSales':
      return returnJson_(getRecentSales(params.limit));
    case 'updateSaleStatus':
      return returnJson_(updateSaleStatus(params.row, params.status));
    case 'lookupPartnerByPhone':
      return returnJson_(lookupPartnerByPhone(params.phone));
    case 'investorChooseWithdrawal':
      return returnJson_(investorChooseWithdrawal(params.phone, params.password, params.row));
    case 'investorChooseReinvest':
      return returnJson_(investorChooseReinvest(params.phone, params.password, params.row));
    default:
      return returnJson_({ error: 'Неизвестное действие: ' + action });
  }
}

function returnJson_(data) {
  return ContentService
    .createTextOutput(JSON.stringify(data))
    .setMimeType(ContentService.MimeType.JSON);
}

// ============================================================
// API: ТОВАРЫ
// ============================================================
function lookupProduct(barcode) {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var data = ss.getSheetByName(CONFIG.SHEETS.BASE).getDataRange().getValues();
  barcode = String(barcode).trim();

  // Нормализация: убрать ведущие нули для числового сравнения
  var barcodeNum = barcode.replace(/^0+/, '') || '0';

  for (var i = 1; i < data.length; i++) {
    var cellValue = String(data[i][0]).trim();
    var cellNum = cellValue.replace(/^0+/, '') || '0';

    // Совпадение по точной строке ИЛИ по числовому значению
    if (cellValue === barcode || cellNum === barcodeNum) {
      return {
        found: true,
        barcode: cellValue,
        name: String(data[i][1] || '').trim(),
        cost: Number(data[i][2]) || 0,
        defaultPrice: Number(data[i][3]) || 0
      };
    }
  }
  // Fallback: если товар не найден, трактуем введённое число как себестоимость
  var numericCost = Number(barcode);
  if (numericCost > 0) {
    return {
      found: true,
      barcode: barcode,
      name: 'Товар ' + barcode,
      cost: numericCost,
      defaultPrice: 0
    };
  }
  return { found: false, error: 'Товар не найден: ' + barcode };
}

// ============================================================
// API: ПРОДАЖИ
// clientType: "mp" (маркетплейс) или "direct" (партнёр)
// status: "на доставке" / "выдан" / "завершён" / "возврат"
// Прибыль считается при закрытии цикла только для "завершён"
// ============================================================
function registerSale(barcode, actualPrice, clientType, clientName, status, partnerPhone, orderNumber) {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var product = lookupProduct(barcode);
  if (!product.found) return { success: false, error: product.error };

  actualPrice = Number(actualPrice);
  if (!status) status = (clientType === 'mp') ? 'на доставке' : 'завершён';

  // Партнёрская продажа: поиск по телефону
  if (clientType === 'direct' && partnerPhone) {
    partnerPhone = String(partnerPhone).trim();
    var invData = ss.getSheetByName(CONFIG.SHEETS.INVESTORS).getDataRange().getValues();
    for (var i = 1; i < invData.length; i++) {
      if (String(invData[i][0]).trim() === partnerPhone) {
        clientName = String(invData[i][3] || invData[i][2]).trim(); // Имя или ФИО
        break;
      }
    }
    if (!clientName) clientName = 'Партнёр ' + partnerPhone;
  }
  if (!clientName) clientName = (clientType === 'mp') ? 'Маркетплейс' : 'Партнёр';

  var settings = getSettings_(ss);

  var mpCommission = 0;
  if (clientType === 'mp') {
    mpCommission = actualPrice * (settings.mpPercent / 100);
  }
  var warehouse = actualPrice * (settings.warehousePercent / 100);
  var totalExpenses = mpCommission + warehouse;
  var profit = actualPrice - totalExpenses - product.cost;
  var kassa = actualPrice - totalExpenses;

  var salesSheet = ss.getSheetByName(CONFIG.SHEETS.SALES);
  salesSheet.appendRow([
    new Date(),            // A: Дата
    settings.currentCycle, // B: Неделя
    product.barcode,       // C: Штрихкод
    clientName,            // D: Клиент
    status,                // E: Статус заказ
    actualPrice,           // F: Цена продажа
    mpCommission,          // G: Расход МП
    warehouse,             // H: Склад
    product.cost,          // I: Себестоимость
    profit,                // J: Чистая прибыль
    kassa,                 // K: Касса
    partnerPhone || '',    // L: Телефон партнёра
    orderNumber || ''      // M: Номер заказа
  ]);

  var lr = salesSheet.getLastRow();
  salesSheet.getRange(lr, 6, 1, 6).setNumberFormat('#,##0');

  return {
    success: true,
    product: product.name || product.barcode,
    barcode: product.barcode,
    price: actualPrice,
    mpCommission: Math.round(mpCommission),
    warehouse: Math.round(warehouse),
    status: status
  };
}

// ============================================================
// API: КАБИНЕТ ИНВЕСТОРА
// ============================================================

// Вход по телефону + паролю (или только по паролю для обратной совместимости)
function loginInvestor(phone, password) {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var invData = ss.getSheetByName(CONFIG.SHEETS.INVESTORS).getDataRange().getValues();

  var investor = null;

  if (phone) {
    // Новый режим: поиск по телефону (col A) + проверка пароля (col B)
    phone = String(phone).trim();
    password = String(password || '').trim();
    for (var i = 1; i < invData.length; i++) {
      if (String(invData[i][0]).trim() === phone) {
        if (String(invData[i][1]).trim() === password) {
          investor = { id: phone, fio: invData[i][2], name: invData[i][3] };
        } else {
          return { success: false, error: 'Неверный пароль' };
        }
        break;
      }
    }
    if (!investor) return { success: false, error: 'Инвестор не найден' };
  } else {
    // Обратная совместимость: поиск только по паролю
    password = String(password).trim();
    for (var i = 1; i < invData.length; i++) {
      if (String(invData[i][1]).trim() === password) {
        investor = { id: String(invData[i][0]).trim(), fio: invData[i][2], name: invData[i][3] };
        break;
      }
    }
    if (!investor) return { success: false, error: 'Неверный пароль' };
  }

  var pfData = ss.getSheetByName(CONFIG.SHEETS.PORTFOLIOS).getDataRange().getValues();
  var portfolios = [];
  var totalInvested = 0, totalCurrent = 0;

  for (var i = 1; i < pfData.length; i++) {
    if (String(pfData[i][0]).trim() !== investor.id) continue;

    var status = String(pfData[i][8]).trim();
    var opened = Number(pfData[i][4]) || 0;
    var current = Number(pfData[i][6]) || 0;
    var goal = Number(pfData[i][7]) || 0;
    var share = Number(pfData[i][5]) || 0;

    if (!current && status === 'активный') current = opened;

    portfolios.push({
      row: i + 1,
      date: formatDate_(pfData[i][3]),
      initialInvestment: goal > 0 ? Math.round(goal / 1.3) : opened,
      opened: opened,
      share: share,
      current: current,
      goal: goal,
      status: status
    });

    if (status === 'активный') {
      totalInvested += opened;
      totalCurrent += current;
    }
  }

  var settings = getSettings_(ss);

  return {
    success: true,
    investorId: investor.id,
    name: investor.name,
    fio: investor.fio,
    portfolios: portfolios,
    totalInvested: totalInvested,
    totalCurrent: totalCurrent,
    earned: totalCurrent - totalInvested,
    currentWeek: settings.currentCycle
  };
}

// Общий портфель — прозрачность для всех инвесторов
function getGeneralPortfolio() {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var pfData = ss.getSheetByName(CONFIG.SHEETS.PORTFOLIOS).getDataRange().getValues();
  var settings = getSettings_(ss);

  var investorsMap = {};
  var totalFund = 0;

  for (var i = 1; i < pfData.length; i++) {
    var id = String(pfData[i][0]).trim();
    var name = String(pfData[i][2]).trim();
    var status = String(pfData[i][8]).trim();
    var opened = Number(pfData[i][4]) || 0;
    var current = Number(pfData[i][6]) || 0;
    var share = Number(pfData[i][5]) || 0;
    var goal = Number(pfData[i][7]) || 0;

    if (!current && status === 'активный') current = opened;

    if (!investorsMap[id]) {
      investorsMap[id] = { name: name, portfolios: [], totalInvested: 0, totalShare: 0, totalCurrent: 0 };
    }

    investorsMap[id].portfolios.push({
      date: formatDate_(pfData[i][3]),
      opened: opened,
      current: current,
      share: share,
      goal: goal,
      status: status
    });

    if (status === 'активный') {
      investorsMap[id].totalInvested += opened;
      investorsMap[id].totalShare += share;
      investorsMap[id].totalCurrent += current;
      totalFund += opened;
    }
  }

  var investors = [];
  for (var id in investorsMap) {
    investors.push(investorsMap[id]);
  }
  investors.sort(function(a, b) { return b.totalShare - a.totalShare; });

  return {
    investors: investors,
    totalFund: totalFund,
    currentWeek: settings.currentCycle
  };
}

// Инвестор выбирает "Выдача" для закрытого портфеля
function investorChooseWithdrawal(phone, password, portfolioRow) {
  return investorAction_(phone, password, portfolioRow, 'выдача');
}

// Инвестор выбирает "Реинвест" для закрытого портфеля
function investorChooseReinvest(phone, password, portfolioRow) {
  return investorAction_(phone, password, portfolioRow, 'реинвест');
}

// Внутренняя функция: действие инвестора над портфелем
function investorAction_(phone, password, portfolioRow, action) {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var invData = ss.getSheetByName(CONFIG.SHEETS.INVESTORS).getDataRange().getValues();

  var investorId = null;
  if (phone) {
    phone = String(phone).trim();
    password = String(password || '').trim();
    for (var i = 1; i < invData.length; i++) {
      if (String(invData[i][0]).trim() === phone && String(invData[i][1]).trim() === password) {
        investorId = phone;
        break;
      }
    }
  } else {
    password = String(password).trim();
    for (var i = 1; i < invData.length; i++) {
      if (String(invData[i][1]).trim() === password) {
        investorId = String(invData[i][0]).trim();
        break;
      }
    }
  }
  if (!investorId) return { success: false, error: 'Неверный пароль' };

  var pfSheet = ss.getSheetByName(CONFIG.SHEETS.PORTFOLIOS);
  var rowData = pfSheet.getRange(portfolioRow, 1, 1, 9).getValues()[0];

  if (String(rowData[0]).trim() !== investorId) {
    return { success: false, error: 'Портфель не принадлежит вам' };
  }
  if (String(rowData[8]).trim() !== 'закрыт') {
    return { success: false, error: 'Действие доступно только для закрытых портфелей' };
  }

  pfSheet.getRange(portfolioRow, 9).setValue(action);

  var messages = {
    'выдача': 'Заявка на выдачу принята. Ожидайте пополнения кассы.',
    'реинвест': 'Реинвест принят. Новый портфель будет создан в начале следующего цикла.'
  };
  return { success: true, message: messages[action] };
}

// Текущий цикл (для сканера)
function getCycleInfo() {
  var settings = getSettings_(SpreadsheetApp.getActiveSpreadsheet());
  return { currentCycle: settings.currentCycle };
}

// ============================================================
// API: УПРАВЛЕНИЕ СТАТУСАМИ ПРОДАЖ
// ============================================================
function getRecentSales(limit) {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var settings = getSettings_(ss);
  var salesSheet = ss.getSheetByName(CONFIG.SHEETS.SALES);
  var data = salesSheet.getDataRange().getValues();
  limit = Number(limit) || 20;

  var sales = [];
  for (var i = data.length - 1; i >= 1 && sales.length < limit; i--) {
    sales.push({
      row: i + 1,
      date: formatDate_(data[i][0]),
      barcode: String(data[i][2]),
      client: String(data[i][3]),
      status: String(data[i][4]).trim(),
      price: Number(data[i][5]) || 0,
      orderNumber: String(data[i][12] || '')
    });
  }
  return { success: true, sales: sales };
}

function updateSaleStatus(rowNumber, newStatus) {
  rowNumber = Number(rowNumber);
  newStatus = String(newStatus).trim();
  var validStatuses = ['на доставке', 'выдан', 'завершён', 'возврат'];
  if (validStatuses.indexOf(newStatus) === -1) {
    return { success: false, error: 'Недопустимый статус: ' + newStatus };
  }

  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var salesSheet = ss.getSheetByName(CONFIG.SHEETS.SALES);
  if (rowNumber < 2 || rowNumber > salesSheet.getLastRow()) {
    return { success: false, error: 'Неверный номер строки' };
  }

  salesSheet.getRange(rowNumber, 5).setValue(newStatus);
  return { success: true, message: 'Статус обновлён: ' + newStatus };
}

function lookupPartnerByPhone(phone) {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var invData = ss.getSheetByName(CONFIG.SHEETS.INVESTORS).getDataRange().getValues();
  phone = String(phone).trim();
  for (var i = 1; i < invData.length; i++) {
    if (String(invData[i][0]).trim() === phone) {
      return { found: true, name: String(invData[i][3] || invData[i][2]).trim(), phone: phone };
    }
  }
  return { found: false, error: 'Партнёр не найден: ' + phone };
}

// ============================================================
// ЗАКРЫТИЕ ЦИКЛА (НЕДЕЛИ)
// ============================================================
function closeCycle() {
  var ui = SpreadsheetApp.getUi();
  if (ui.alert('Закрыть текущую неделю?', 'Прибыль распределится по активным портфелям.', ui.ButtonSet.YES_NO) !== ui.Button.YES) return;

  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var settings = getSettings_(ss);
  var currentCycle = settings.currentCycle;

  var salesSheet = ss.getSheetByName(CONFIG.SHEETS.SALES);
  var pfSheet = ss.getSheetByName(CONFIG.SHEETS.PORTFOLIOS);
  var cyclesSheet = ss.getSheetByName(CONFIG.SHEETS.CYCLES);

  // --- 1. Итоги продаж (только "завершён") ---
  var salesData = salesSheet.getDataRange().getValues();
  var totalSales = 0, totalProfit = 0, totalKassa = 0;
  for (var i = 1; i < salesData.length; i++) {
    if (Number(salesData[i][1]) === currentCycle && String(salesData[i][4]).trim() === 'завершён') {
      totalSales += Number(salesData[i][5]) || 0;
      totalProfit += Number(salesData[i][9]) || 0;
      totalKassa += Number(salesData[i][10]) || 0;
    }
  }

  // --- 2. Общий фонд активных портфелей ---
  var pfData = pfSheet.getDataRange().getValues();
  var totalFund = 0;
  for (var i = 1; i < pfData.length; i++) {
    if (String(pfData[i][8]).trim() === 'активный') {
      totalFund += Number(pfData[i][4]) || 0;
    }
  }

  if (totalFund === 0) { ui.alert('Общий фонд = 0. Нет активных портфелей.'); return; }

  // --- 3. Распределить прибыль по активным портфелям ---
  var closedCount = 0;
  for (var i = 1; i < pfData.length; i++) {
    if (String(pfData[i][8]).trim() !== 'активный') continue;

    var opened = Number(pfData[i][4]) || 0;
    var share = opened / totalFund;
    var profitShare = totalProfit * share;
    var currentSum = opened + profitShare;
    var goal = Number(pfData[i][7]) || Math.round(opened * 1.3);

    // Обновить долю и текущую сумму
    pfSheet.getRange(i + 1, 6).setValue(share);
    pfSheet.getRange(i + 1, 6).setNumberFormat('0.00%');
    pfSheet.getRange(i + 1, 7).setValue(Math.round(currentSum));
    pfSheet.getRange(i + 1, 7).setNumberFormat('#,##0');

    // Проверить цель +30%
    if (currentSum >= goal) {
      pfSheet.getRange(i + 1, 9).setValue('закрыт');
      closedCount++;
    } else {
      // Обновить рабочий капитал для следующего цикла (компаундинг)
      pfSheet.getRange(i + 1, 5).setValue(Math.round(currentSum));
      pfSheet.getRange(i + 1, 5).setNumberFormat('#,##0');
    }
  }

  // --- 4. Обработать очередь реинвестов (от предыдущих решений) ---
  var reinvestCount = 0;
  pfData = pfSheet.getDataRange().getValues(); // перечитать после изменений
  for (var i = 1; i < pfData.length; i++) {
    if (String(pfData[i][8]).trim() === 'реинвест') {
      var amount = Number(pfData[i][6]) || Number(pfData[i][7]) || 0;
      var investorId = String(pfData[i][0]).trim();
      var fio = pfData[i][1];
      var name = pfData[i][2];

      // Закрыть старый портфель
      pfSheet.getRange(i + 1, 9).setValue('реинвестировано');

      // Создать новый портфель
      pfSheet.appendRow([
        investorId, fio, name,
        new Date(), Math.round(amount), '', '', Math.round(amount * 1.3), 'активный'
      ]);
      reinvestCount++;
    }
  }

  // --- 5. Обновить запись цикла ---
  var cyclesData = cyclesSheet.getDataRange().getValues();
  var cycleRow = -1;
  for (var i = 1; i < cyclesData.length; i++) {
    if (Number(cyclesData[i][0]) === currentCycle) { cycleRow = i + 1; break; }
  }
  if (cycleRow === -1) { ui.alert('Цикл не найден!'); return; }

  cyclesSheet.getRange(cycleRow, 3).setValue(new Date());
  cyclesSheet.getRange(cycleRow, 4).setValue(totalFund);
  cyclesSheet.getRange(cycleRow, 5).setValue(totalSales);
  cyclesSheet.getRange(cycleRow, 6).setValue(totalKassa);
  cyclesSheet.getRange(cycleRow, 7).setValue(totalProfit);
  cyclesSheet.getRange(cycleRow, 8).setValue(closedCount);
  cyclesSheet.getRange(cycleRow, 9).setValue(reinvestCount);
  cyclesSheet.getRange(cycleRow, 10).setValue('Закрыт');
  cyclesSheet.getRange(cycleRow, 10).setBackground('#f4cccc');
  cyclesSheet.getRange(cycleRow, 4, 1, 4).setNumberFormat('#,##0');

  // --- 6. Пересчитать доли, создать новый цикл ---
  recalcShares_(ss);

  var newCycle = currentCycle + 1;
  var newFund = 0;
  var pfFinal = pfSheet.getDataRange().getValues();
  for (var i = 1; i < pfFinal.length; i++) {
    if (String(pfFinal[i][8]).trim() === 'активный') newFund += Number(pfFinal[i][4]) || 0;
  }

  cyclesSheet.appendRow([newCycle, new Date(), '', newFund, 0, 0, 0, 0, 0, 'Активный']);
  cyclesSheet.getRange(cyclesSheet.getLastRow(), 10).setBackground('#d9ead3');
  cyclesSheet.getRange(cyclesSheet.getLastRow(), 4).setNumberFormat('#,##0');

  ss.getSheetByName(CONFIG.SHEETS.SETTINGS).getRange('B2').setValue(newCycle);

  ui.alert(
    'НЕДЕЛЯ ' + currentCycle + ' ЗАКРЫТА\n\n' +
    'Товарооборот: ' + Math.round(totalSales) + '\n' +
    'Касса: ' + Math.round(totalKassa) + '\n' +
    'Чистая прибыль: ' + Math.round(totalProfit) + '\n\n' +
    'Портфелей достигли +30%: ' + closedCount + '\n' +
    'Реинвестов обработано: ' + reinvestCount + '\n\n' +
    'Новая неделя: ' + newCycle + '\nНовый фонд: ' + Math.round(newFund)
  );
}

// ============================================================
// УПРАВЛЕНИЕ ИНВЕСТОРАМИ
// ============================================================
function addInvestor() {
  var ui = SpreadsheetApp.getUi();
  var phoneResult = ui.prompt('Номер телефона инвестора (логин):');
  if (phoneResult.getSelectedButton() !== ui.Button.OK) return;
  var fio = ui.prompt('ФИО инвестора (полное):');
  if (fio.getSelectedButton() !== ui.Button.OK) return;
  var shortName = ui.prompt('Имя (короткое, напр. Аскар А.):');
  if (shortName.getSelectedButton() !== ui.Button.OK) return;
  var pwd = ui.prompt('Пароль (уникальный код, напр. 111222333):');
  if (pwd.getSelectedButton() !== ui.Button.OK) return;

  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var sheet = ss.getSheetByName(CONFIG.SHEETS.INVESTORS);
  var phone = phoneResult.getResponseText().trim();

  sheet.appendRow([phone, pwd.getResponseText().trim(), fio.getResponseText().trim(), shortName.getResponseText().trim()]);
  ui.alert('Инвестор добавлен!\nТелефон: ' + phone + '\nПароль: ' + pwd.getResponseText().trim());
}

function addPortfolio() {
  var ui = SpreadsheetApp.getUi();
  var idResult = ui.prompt('Телефон инвестора:');
  if (idResult.getSelectedButton() !== ui.Button.OK) return;
  var investorId = idResult.getResponseText().trim();

  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var invSheet = ss.getSheetByName(CONFIG.SHEETS.INVESTORS);
  var invData = invSheet.getDataRange().getValues();
  var investor = null;
  for (var i = 1; i < invData.length; i++) {
    if (String(invData[i][0]).trim() === investorId) {
      investor = { id: invData[i][0], fio: invData[i][2], name: invData[i][3] };
      break;
    }
  }
  if (!investor) { ui.alert('Инвестор ' + investorId + ' не найден!'); return; }

  var amtResult = ui.prompt('Сумма портфеля для ' + investor.name + ':');
  if (amtResult.getSelectedButton() !== ui.Button.OK) return;
  var amount = Number(amtResult.getResponseText());
  if (!amount || amount <= 0) { ui.alert('Неверная сумма!'); return; }

  var goal = Math.round(amount * 1.3);

  ss.getSheetByName(CONFIG.SHEETS.PORTFOLIOS).appendRow([
    investor.id, investor.fio, investor.name,
    new Date(), amount, '', '', goal, 'активный'
  ]);

  recalcShares_(ss);
  updateCycleFund_(ss);

  ui.alert('Портфель добавлен!\n' + investor.name + ': ' + amount + ' тг\nЦель +30%: ' + goal + ' тг');
}

// Отметить выдачу денег (владелец)
function markMoneyPaid() {
  var ui = SpreadsheetApp.getUi();
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var pfSheet = ss.getSheetByName(CONFIG.SHEETS.PORTFOLIOS);
  var pfData = pfSheet.getDataRange().getValues();

  var list = '';
  var count = 0;
  for (var i = 1; i < pfData.length; i++) {
    if (String(pfData[i][8]).trim() === 'выдача') {
      var amount = Number(pfData[i][6]) || 0;
      list += 'Строка ' + (i + 1) + ': ' + pfData[i][2] + ' — ' + amount + ' тг\n';
      count++;
    }
  }

  if (count === 0) { ui.alert('Нет портфелей на выдачу.'); return; }

  var rowResult = ui.prompt('Портфели ожидающие выдачу (' + count + '):\n\n' + list + '\nВведите номер строки для подтверждения:');
  if (rowResult.getSelectedButton() !== ui.Button.OK) return;
  var row = Number(rowResult.getResponseText());

  if (row > 1 && row <= pfSheet.getLastRow()) {
    var status = String(pfSheet.getRange(row, 9).getValue()).trim();
    if (status === 'выдача') {
      pfSheet.getRange(row, 9).setValue('выдано');
      var name = pfSheet.getRange(row, 3).getValue();
      var amount = pfSheet.getRange(row, 7).getValue();
      ui.alert('Деньги выданы!\n' + name + ': ' + amount + ' тг\nПортфель закрыт.');
    } else {
      ui.alert('Строка ' + row + ' не в статусе "выдача"! Текущий статус: ' + status);
    }
  } else {
    ui.alert('Неверный номер строки!');
  }
}

// ============================================================
// УПРАВЛЕНИЕ ТОВАРАМИ
// ============================================================
function addProduct() {
  var ui = SpreadsheetApp.getUi();
  var code = ui.prompt('Штрихкод (напр. 0001):');
  if (code.getSelectedButton() !== ui.Button.OK) return;
  var n = ui.prompt('Название:');
  if (n.getSelectedButton() !== ui.Button.OK) return;
  var c = ui.prompt('Себестоимость:');
  if (c.getSelectedButton() !== ui.Button.OK) return;
  var p = ui.prompt('Цена продажи (база):');
  if (p.getSelectedButton() !== ui.Button.OK) return;

  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var sheet = ss.getSheetByName(CONFIG.SHEETS.BASE);
  var barcode = code.getResponseText().trim();
  sheet.appendRow([barcode, n.getResponseText().trim(), Number(c.getResponseText()), Number(p.getResponseText()), '']);
  var lr = sheet.getLastRow();
  var url = 'https://barcode.tec-it.com/barcode.ashx?data=' + encodeURIComponent(barcode) + '&code=Code128&translate-esc=on&dmsize=Default&unit=Fit&imagetype=Png&rotation=0&color=000000&bgcolor=FFFFFF&qunit=Mm&quiet=0';
  sheet.getRange(lr, 5).setFormula('=IMAGE("' + url + '")');
  sheet.setRowHeight(lr, 60);
  ui.alert('Товар добавлен! Штрихкод: ' + barcode);
}

function generateBarcodes() {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var sheet = ss.getSheetByName(CONFIG.SHEETS.BASE);
  var data = sheet.getDataRange().getValues();
  for (var i = 1; i < data.length; i++) {
    var code = data[i][0];
    if (!code) continue;
    var url = 'https://barcode.tec-it.com/barcode.ashx?data=' + encodeURIComponent(String(code)) + '&code=Code128&translate-esc=on&dmsize=Default&unit=Fit&imagetype=Png&rotation=0&color=000000&bgcolor=FFFFFF&qunit=Mm&quiet=0';
    sheet.getRange(i + 1, 5).setFormula('=IMAGE("' + url + '")');
    sheet.setRowHeight(i + 1, 60);
  }
  SpreadsheetApp.getUi().alert('Штрихкоды обновлены в столбце E.');
}

function registerSaleManual() {
  var ui = SpreadsheetApp.getUi();
  var bc = ui.prompt('Штрихкод:');
  if (bc.getSelectedButton() !== ui.Button.OK) return;
  var product = lookupProduct(bc.getResponseText().trim());
  if (!product.found) { ui.alert(product.error); return; }

  var pr = ui.prompt(product.name + '\nЦена (база ' + product.defaultPrice + '):');
  if (pr.getSelectedButton() !== ui.Button.OK) return;
  var price = Number(pr.getResponseText()) || product.defaultPrice;

  var type = ui.alert('Маркетплейс (Да) или партнёр (Нет)?', ui.ButtonSet.YES_NO);
  var clientType = (type === ui.Button.YES) ? 'mp' : 'direct';

  var statusChoice = ui.alert('Статус "завершён"? (Нет = "на доставке")', ui.ButtonSet.YES_NO);
  var status = (statusChoice === ui.Button.YES) ? 'завершён' : 'на доставке';

  var res = registerSale(bc.getResponseText().trim(), price, clientType, '', status);
  if (res.success) {
    ui.alert(
      res.product + '\nПродажа: ' + res.price +
      '\nМП: ' + res.mpCommission + ' | Склад: ' + res.warehouse +
      '\nСебест: ' + res.cost + '\nПрибыль: ' + res.profit +
      '\nСтатус: ' + res.status
    );
  } else {
    ui.alert(res.error);
  }
}

// ============================================================
// ДАШБОРД
// ============================================================
function showDashboard() {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var settings = getSettings_(ss);
  var cyc = settings.currentCycle;

  var sd = ss.getSheetByName(CONFIG.SHEETS.SALES).getDataRange().getValues();
  var cnt = 0, rev = 0, prf = 0, kas = 0;
  var onDelivery = 0, delivered = 0, returned = 0;
  for (var i = 1; i < sd.length; i++) {
    if (Number(sd[i][1]) !== cyc) continue;
    var status = String(sd[i][4]).trim();
    if (status === 'завершён') { cnt++; rev += Number(sd[i][5]) || 0; prf += Number(sd[i][9]) || 0; kas += Number(sd[i][10]) || 0; }
    else if (status === 'на доставке') onDelivery++;
    else if (status === 'выдан') delivered++;
    else if (status === 'возврат') returned++;
  }

  var pf = ss.getSheetByName(CONFIG.SHEETS.PORTFOLIOS).getDataRange().getValues();
  var ap = 0, tf = 0, closedPf = 0, waitingPayout = 0;
  for (var i = 1; i < pf.length; i++) {
    var s = String(pf[i][8]).trim();
    if (s === 'активный') { ap++; tf += Number(pf[i][4]) || 0; }
    else if (s === 'закрыт') closedPf++;
    else if (s === 'выдача') waitingPayout++;
  }

  SpreadsheetApp.getUi().alert(
    'НЕДЕЛЯ ' + cyc + ' | МП: ' + settings.mpPercent + '% | Склад: ' + settings.warehousePercent + '%\n\n' +
    '=== ПРОДАЖИ ===\n' +
    'Завершённых: ' + cnt + ' (оборот: ' + Math.round(rev) + ', прибыль: ' + Math.round(prf) + ')\n' +
    'На доставке: ' + onDelivery + ' | Выдан: ' + delivered + ' | Возврат: ' + returned + '\n\n' +
    '=== ПОРТФЕЛИ ===\n' +
    'Активных: ' + ap + ' | Фонд: ' + Math.round(tf) + '\n' +
    'Закрыто (+30%): ' + closedPf + ' | Ожидают выдачу: ' + waitingPayout
  );
}

// ============================================================
// ИНИЦИАЛИЗАЦИЯ
// ============================================================
function initSystem() {
  var ss = SpreadsheetApp.getActiveSpreadsheet();

  // --- База товаров ---
  var sh = getOrCreateSheet_(ss, CONFIG.SHEETS.BASE);
  if (sh.getLastRow() === 0) {
    sh.appendRow(['Штрихкод', 'Название', 'Себестоимость', 'Цена продажи', 'Штрихкод изображение']);
    sh.getRange('A1:E1').setFontWeight('bold').setBackground('#93c47d').setFontColor('white');
    sh.setColumnWidth(2, 250);
    sh.setColumnWidth(5, 200);
    sh.setFrozenRows(1);
  }

  // --- Продажи ---
  sh = getOrCreateSheet_(ss, CONFIG.SHEETS.SALES);
  if (sh.getLastRow() === 0) {
    sh.appendRow(['Дата', 'Неделя', 'Штрихкод', 'Клиент', 'Статус заказ', 'Цена продажа', 'Расход МП', 'Склад', 'Себестоимость', 'Чистая прибыль', 'Касса', 'Телефон партнёра', 'Номер заказа']);
    sh.getRange('A1:M1').setFontWeight('bold').setBackground('#f1c232').setFontColor('black');
    sh.setFrozenRows(1);
  }

  // --- Портфели ---
  sh = getOrCreateSheet_(ss, CONFIG.SHEETS.PORTFOLIOS);
  if (sh.getLastRow() === 0) {
    sh.appendRow(['ID инвестора', 'ФИО', 'Имя', 'Дата', 'Открыто', 'Доля %', 'Текущая сумма', 'Цель +30%', 'Статус']);
    sh.getRange('A1:I1').setFontWeight('bold').setBackground('#a64d79').setFontColor('white');
    sh.setFrozenRows(1);
  }

  // --- Инвесторы ---
  sh = getOrCreateSheet_(ss, CONFIG.SHEETS.INVESTORS);
  if (sh.getLastRow() === 0) {
    sh.appendRow(['Телефон', 'Пароль', 'ФИО', 'Имя (короткое)']);
    sh.getRange('A1:D1').setFontWeight('bold').setBackground('#6fa8dc').setFontColor('white');
    sh.setFrozenRows(1);
  }

  // --- Циклы ---
  sh = getOrCreateSheet_(ss, CONFIG.SHEETS.CYCLES);
  if (sh.getLastRow() === 0) {
    sh.appendRow(['Неделя', 'Дата начала', 'Дата конца', 'Общий фонд', 'Товарооборот', 'Касса', 'Чистая прибыль', 'Закрыто (+30%)', 'Реинвестов', 'Статус']);
    sh.getRange('A1:J1').setFontWeight('bold').setBackground('#8e7cc3').setFontColor('white');
    sh.setFrozenRows(1);
    sh.appendRow([1, new Date(), '', 0, 0, 0, 0, 0, 0, 'Активный']);
    sh.getRange('J2').setBackground('#d9ead3');
  }

  // --- Настройки ---
  sh = getOrCreateSheet_(ss, CONFIG.SHEETS.SETTINGS);
  if (sh.getLastRow() === 0) {
    sh.appendRow(['Параметр', 'Значение', 'Описание']);
    sh.appendRow(['Текущий цикл', 1, 'Номер активной недели']);
    sh.appendRow(['% МП', 29, 'Комиссия маркетплейса (Kaspi/WB)']);
    sh.appendRow(['% склад', 10, 'Услуга склада']);
    sh.getRange('A1:C1').setFontWeight('bold');
  }

  // --- Итого (формульный дашборд) ---
  sh = getOrCreateSheet_(ss, CONFIG.SHEETS.TOTALS);
  if (sh.getLastRow() === 0) {
    sh.appendRow(['Показатель', 'Значение']);
    sh.appendRow(['Общая чистая прибыль (завершён)', '=SUMIFS(Продажи!J:J,Продажи!E:E,"завершён")']);
    sh.appendRow(['Доход склада (завершён)', '=SUMIFS(Продажи!H:H,Продажи!E:E,"завершён")']);
    sh.appendRow(['Касса (завершён)', '=SUMIFS(Продажи!K:K,Продажи!E:E,"завершён")']);
    sh.appendRow(['Товарооборот (завершён)', '=SUMIFS(Продажи!F:F,Продажи!E:E,"завершён")']);
    sh.appendRow(['Всего продаж (завершён)', '=COUNTIF(Продажи!E:E,"завершён")']);
    sh.appendRow(['На доставке', '=COUNTIF(Продажи!E:E,"на доставке")']);
    sh.appendRow(['Возвратов', '=COUNTIF(Продажи!E:E,"возврат")']);
    sh.getRange('A1:B1').setFontWeight('bold').setBackground('#d5a6bd').setFontColor('white');
    sh.getRange('B2:B8').setNumberFormat('#,##0');
    sh.setColumnWidth(1, 250);
    sh.setColumnWidth(2, 150);
    sh.setFrozenRows(1);
  }

  createMenu_();
  SpreadsheetApp.getUi().alert(
    'Система v6 инициализирована!\n\n' +
    'Настройки: МП 29%, Склад 10%\n\n' +
    'Статусы заказа: на доставке → выдан → завершён / возврат\n' +
    'Статусы портфеля: активный → закрыт (+30%) → выдача/реинвест\n\n' +
    'Далее: Добавить тестовые данные (меню)'
  );
}

// ============================================================
// ТЕСТОВЫЕ ДАННЫЕ
// ============================================================
function addTestData() {
  var ui = SpreadsheetApp.getUi();
  if (ui.alert('Добавить тестовые данные?', ui.ButtonSet.YES_NO) !== ui.Button.YES) return;

  var ss = SpreadsheetApp.getActiveSpreadsheet();

  // --- Товары ---
  var baseSheet = ss.getSheetByName(CONFIG.SHEETS.BASE);
  var products = [
    ['0001', 'Товар А', 5000, 10000],
    ['0002', 'Товар Б', 20000, 40000],
    ['0003', 'Товар В', 3000, 7000],
    ['0004', 'Товар Г', 8000, 15000]
  ];
  for (var i = 0; i < products.length; i++) {
    var p = products[i];
    baseSheet.appendRow([p[0], p[1], p[2], p[3], '']);
    var lr = baseSheet.getLastRow();
    var url = 'https://barcode.tec-it.com/barcode.ashx?data=' + encodeURIComponent(p[0]) + '&code=Code128&translate-esc=on&dmsize=Default&unit=Fit&imagetype=Png&rotation=0&color=000000&bgcolor=FFFFFF&qunit=Mm&quiet=0';
    baseSheet.getRange(lr, 5).setFormula('=IMAGE("' + url + '")');
    baseSheet.setRowHeight(lr, 60);
  }

  // --- Инвесторы (телефон = логин) ---
  var invSheet = ss.getSheetByName(CONFIG.SHEETS.INVESTORS);
  invSheet.appendRow(['87011111111', '111222', 'Нурланов Аскар Сериккалиевич', 'Аскар Н.']);
  invSheet.appendRow(['87012222222', '333444', 'Сагатов Ерлан Муратович', 'Ерлан С.']);
  invSheet.appendRow(['87013333333', '555666', 'Кожабекова Дана Бауыржановна', 'Дана К.']);

  // --- Портфели ---
  var pfSheet = ss.getSheetByName(CONFIG.SHEETS.PORTFOLIOS);
  // Аскар — 4 портфеля
  pfSheet.appendRow(['87011111111', 'Нурланов Аскар Сериккалиевич', 'Аскар Н.', new Date(2026, 2, 1), 18000, '', '', Math.round(18000*1.3), 'активный']);
  pfSheet.appendRow(['87011111111', 'Нурланов Аскар Сериккалиевич', 'Аскар Н.', new Date(2026, 2, 1), 20000, '', '', Math.round(20000*1.3), 'активный']);
  pfSheet.appendRow(['87011111111', 'Нурланов Аскар Сериккалиевич', 'Аскар Н.', new Date(2026, 2, 1), 50000, '', '', Math.round(50000*1.3), 'активный']);
  pfSheet.appendRow(['87011111111', 'Нурланов Аскар Сериккалиевич', 'Аскар Н.', new Date(2026, 1, 28), 15000, '', '', Math.round(15000*1.3), 'активный']);
  // Ерлан — 1 портфель
  pfSheet.appendRow(['87012222222', 'Сагатов Ерлан Муратович', 'Ерлан С.', new Date(2026, 2, 1), 15000, '', '', Math.round(15000*1.3), 'активный']);
  // Дана — 2 портфеля
  pfSheet.appendRow(['87013333333', 'Кожабекова Дана Бауыржановна', 'Дана К.', new Date(2026, 2, 1), 18000, '', '', Math.round(18000*1.3), 'активный']);
  pfSheet.appendRow(['87013333333', 'Кожабекова Дана Бауыржановна', 'Дана К.', new Date(2026, 2, 1), 20000, '', '', Math.round(20000*1.3), 'активный']);

  recalcShares_(ss);
  updateCycleFund_(ss);

  ui.alert(
    'Тестовые данные добавлены!\n\n' +
    'Товары: 0001-0004\n' +
    'Инвесторы:\n' +
    '  Аскар Н. (тел: 87011111111, пароль: 111222) — 4 портфеля\n' +
    '  Ерлан С. (тел: 87012222222, пароль: 333444) — 1 портфель\n' +
    '  Дана К. (тел: 87013333333, пароль: 555666) — 2 портфеля\n' +
    'Цель: +30%\nОбщий фонд: 156 000 тг'
  );
}

// ============================================================
// УТИЛИТЫ
// ============================================================
function getSettings_(ss) {
  var sh = ss.getSheetByName(CONFIG.SHEETS.SETTINGS);
  return {
    currentCycle: Number(sh.getRange('B2').getValue()) || 1,
    mpPercent: Number(sh.getRange('B3').getValue()) || 29,
    warehousePercent: Number(sh.getRange('B4').getValue()) || 10
  };
}

function getOrCreateSheet_(ss, name) {
  var s = ss.getSheetByName(name);
  if (!s) s = ss.insertSheet(name);
  return s;
}

function recalcShares_(ss) {
  var sheet = ss.getSheetByName(CONFIG.SHEETS.PORTFOLIOS);
  var data = sheet.getDataRange().getValues();
  var totalFund = 0;
  for (var i = 1; i < data.length; i++) {
    if (String(data[i][8]).trim() === 'активный') totalFund += Number(data[i][4]) || 0;
  }
  for (var i = 1; i < data.length; i++) {
    if (String(data[i][8]).trim() === 'активный' && totalFund > 0) {
      sheet.getRange(i + 1, 6).setValue((Number(data[i][4]) || 0) / totalFund);
      sheet.getRange(i + 1, 6).setNumberFormat('0.00%');
    }
  }
}

function updateCycleFund_(ss) {
  var pf = ss.getSheetByName(CONFIG.SHEETS.PORTFOLIOS).getDataRange().getValues();
  var cs = ss.getSheetByName(CONFIG.SHEETS.CYCLES);
  var settings = getSettings_(ss);
  var f = 0;
  for (var i = 1; i < pf.length; i++) {
    if (String(pf[i][8]).trim() === 'активный') f += Number(pf[i][4]) || 0;
  }
  var cd = cs.getDataRange().getValues();
  for (var i = 1; i < cd.length; i++) {
    if (Number(cd[i][0]) === settings.currentCycle) { cs.getRange(i + 1, 4).setValue(f); break; }
  }
}

function formatDate_(d) {
  if (!d) return '';
  try {
    return Utilities.formatDate(new Date(d), Session.getScriptTimeZone(), 'dd.MM.yyyy');
  } catch (e) {
    return '';
  }
}

// ============================================================
// ГЕНЕРАЦИЯ БАЗЫ ТОВАРОВ (200 строк: 100–20000, шаг 100)
// ============================================================
function generateProductBase() {
  var ui = SpreadsheetApp.getUi();
  if (ui.alert('Сгенерировать базу товаров?\n200 позиций (100–20000 тг, шаг 100)\nНазвания обуви, цена = себестоимость × 2', ui.ButtonSet.YES_NO) !== ui.Button.YES) return;

  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var sheet = ss.getSheetByName(CONFIG.SHEETS.BASE);

  // Очистить старые данные (оставить заголовок)
  if (sheet.getLastRow() > 1) {
    sheet.getRange(2, 1, sheet.getLastRow() - 1, sheet.getLastColumn()).clear();
  }

  // Названия обуви на основе реальных товаров Kaspi
  var brands = [
    'Royal', 'Tom-Miki', 'Panda Kids', '1/33 EDITION', 'All Systems',
    'Nike', 'Adidas', 'Skechers', 'New Balance', 'Puma',
    'ECCO', 'Geox', 'Котофей', 'Kapika', 'Nordman',
    'Kakadu', 'Zebra', 'Kenka', 'Flamingo', 'Mursu'
  ];
  var types = [
    'Кроссовки', 'Сандалии', 'Ботинки', 'Кеды', 'Туфли',
    'Мокасины', 'Слипоны', 'Сапоги', 'Полуботинки', 'Босоножки'
  ];
  var colors = [
    'черный', 'белый', 'серый', 'темно-синий', 'розовый',
    'красный', 'бежевый', 'серебристый', 'голубой', 'зеленый'
  ];

  var rows = [];
  for (var cost = 100; cost <= 20000; cost += 100) {
    var idx = (cost / 100) - 1;
    var brand = brands[idx % brands.length];
    var type = types[idx % types.length];
    var color = colors[idx % colors.length];
    var size = 20 + (idx % 26); // размеры 20-45
    var name = type + ' ' + brand + ' ' + color + ' ' + size;
    var salePrice = cost * 2;

    rows.push([cost, name, cost, salePrice, '']);
  }
  sheet.getRange(2, 1, rows.length, 5).setValues(rows);

  // Генерировать штрихкоды в столбце E
  for (var i = 0; i < rows.length; i++) {
    var code = String(rows[i][0]).padStart(6, '0');
    var url = 'https://barcode.tec-it.com/barcode.ashx?data=' + encodeURIComponent(code) + '&code=Code128&translate-esc=on&dmsize=Default&unit=Fit&imagetype=Png&rotation=0&color=000000&bgcolor=FFFFFF&qunit=Mm&quiet=0';
    sheet.getRange(i + 2, 5).setFormula('=IMAGE("' + url + '")');
    sheet.setRowHeight(i + 2, 50);
  }

  sheet.getRange(2, 1, rows.length, 1).setNumberFormat('0');
  sheet.getRange(2, 3, rows.length, 2).setNumberFormat('#,##0');

  ui.alert('База товаров создана!\n200 позиций (100–20000 тг)\nЦена продажи = себестоимость × 2\nШтрихкоды в столбце E.');
}

// ============================================================
// МИГРАЦИЯ v5 → v6
// ============================================================
function migrateToV6() {
  var ui = SpreadsheetApp.getUi();
  if (ui.alert('Миграция v5 → v6\n\n1. Пересчитать цели портфелей: x2 → +30%\n2. Обновить заголовки листов\n\nПродолжить?', ui.ButtonSet.YES_NO) !== ui.Button.YES) return;

  var ss = SpreadsheetApp.getActiveSpreadsheet();

  // 1. Пересчитать цели активных портфелей
  var pfSheet = ss.getSheetByName(CONFIG.SHEETS.PORTFOLIOS);
  var pfData = pfSheet.getDataRange().getValues();
  var updated = 0;
  for (var i = 1; i < pfData.length; i++) {
    var status = String(pfData[i][8]).trim();
    if (status === 'активный') {
      var opened = Number(pfData[i][4]) || 0;
      var newGoal = Math.round(opened * 1.3);
      pfSheet.getRange(i + 1, 8).setValue(newGoal);
      pfSheet.getRange(i + 1, 8).setNumberFormat('#,##0');
      updated++;
    }
  }

  // 2. Обновить заголовки
  if (pfSheet.getRange(1, 8).getValue() === 'Цель x2') {
    pfSheet.getRange(1, 8).setValue('Цель +30%');
  }

  var cyclesSheet = ss.getSheetByName(CONFIG.SHEETS.CYCLES);
  if (cyclesSheet && cyclesSheet.getRange(1, 8).getValue() === 'Закрыто (x2)') {
    cyclesSheet.getRange(1, 8).setValue('Закрыто (+30%)');
  }

  var invSheet = ss.getSheetByName(CONFIG.SHEETS.INVESTORS);
  if (invSheet && invSheet.getRange(1, 1).getValue() === 'ID') {
    invSheet.getRange(1, 1).setValue('Телефон');
  }

  ui.alert('Миграция завершена!\n\nПортфелей обновлено: ' + updated + '\nЦель: +30% вместо x2\nИнвесторы: ID → Телефон (заголовок)\n\nНе забудьте обновить ID инвесторов на номера телефонов!');
}

// ============================================================
// МЕНЮ
// ============================================================
function onOpen() { createMenu_(); }

function createMenu_() {
  SpreadsheetApp.getUi().createMenu('Инвест-система')
    .addItem('Инициализировать систему', 'initSystem')
    .addItem('Миграция v5 → v6', 'migrateToV6')
    .addItem('Добавить тестовые данные', 'addTestData')
    .addSeparator()
    .addItem('Генерировать базу товаров (200)', 'generateProductBase')
    .addItem('Добавить товар', 'addProduct')
    .addItem('Сгенерировать штрихкоды', 'generateBarcodes')
    .addItem('Ручная продажа', 'registerSaleManual')
    .addSeparator()
    .addItem('Добавить инвестора', 'addInvestor')
    .addItem('Добавить портфель', 'addPortfolio')
    .addItem('Отметить выдачу денег', 'markMoneyPaid')
    .addSeparator()
    .addItem('Закрыть неделю', 'closeCycle')
    .addItem('Дашборд', 'showDashboard')
    .addToUi();
}
