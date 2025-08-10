# Bentelina-Delivery
Calculator for calculating the cost of order delivery
<!DOCTYPE html>
<!--
Created using JS Bin
http://jsbin.com

Copyright (c) 2025 by anonymous (http://jsbin.com/guhusiguzo/1/edit)

Released under the MIT license: http://jsbin.mit-license.org
-->
<meta name="robots" content="noindex">
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Bentelina ДОСТАВКА</title>
<style>
  :root {
    --primary: #2c3e50;
    --secondary: #34495e;
    --accent: #3498db;
    --text: #333;
    --light: #ecf0f1;
    --border: 1px solid #ddd;
    --shadow: 0 2px 10px rgba(0,0,0,0.1);
    --success: #27ae60;
  }

  * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
  }

  body {
    background-color: #f5f7fa;
    color: var(--text);
    line-height: 1.6;
    padding: 20px;
  }

  .container {
    max-width: 900px;
    margin: 0 auto;
    background: white;
    border-radius: 8px;
    box-shadow: var(--shadow);
    overflow: hidden;
  }

  header {
    background: var(--primary);
    color: white;
    padding: 25px 30px;
    border-bottom: 4px solid var(--accent);
  }

  h1 {
    font-weight: 600;
    font-size: 1.8rem;
    display: flex;
    align-items: center;
    gap: 12px;
    text-transform: uppercase;
  }

  h1::before {
    content: "🚛";
    font-size: 1.5em;
  }

  .fixed-from {
    background: var(--light);
    padding: 15px;
    margin: 20px;
    border-radius: 6px;
    font-weight: 500;
    border-left: 4px solid var(--accent);
  }

  .routes {
    padding: 0 20px;
  }

  .route-row {
    display: grid;
    grid-template-columns: 2fr 1fr 1.5fr;
    gap: 15px;
    padding: 20px;
    border-bottom: var(--border);
    position: relative;
  }

  .route-row:last-child {
    border-bottom: none;
  }

  .input-group {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  label {
    font-size: 0.85rem;
    font-weight: 500;
    color: var(--secondary);
  }

  input {
    padding: 10px 12px;
    border: var(--border);
    border-radius: 4px;
    font-size: 0.95rem;
    transition: all 0.2s;
  }

  input:focus {
    outline: none;
    border-color: var(--accent);
    box-shadow: 0 0 0 2px rgba(52, 152, 219, 0.2);
  }

  .phone-input {
    display: flex;
    align-items: center;
  }

  .phone-prefix {
    padding: 10px 5px 10px 12px;
    background: #f1f1f1;
    border: 1px solid #ddd;
    border-right: none;
    border-radius: 4px 0 0 4px;
    font-size: 0.95rem;
  }

  .phone-input input {
    border-radius: 0 4px 4px 0;
    flex: 1;
  }

  .btn {
    padding: 12px 24px;
    border: none;
    border-radius: 4px;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.2s;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
  }

  .btn-primary {
    background: var(--accent);
    color: white;
  }

  .btn-primary:hover {
    background: #2980b9;
  }

  .btn-secondary {
    background: var(--light);
    color: var(--secondary);
  }

  .btn-secondary:hover {
    background: #dfe6e9;
  }

  .btn-success {
    background: var(--success);
    color: white;
  }

  .btn-success:hover {
    background: #219653;
  }

  .actions {
    display: flex;
    gap: 15px;
    padding: 20px;
    border-top: var(--border);
    justify-content: center;
  }

  .delete-btn {
    position: absolute;
    top: 10px;
    right: 10px;
    width: 24px;
    height: 24px;
    border-radius: 50%;
    background: #e74c3c;
    color: white;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    font-size: 0.8rem;
    opacity: 0;
    transition: opacity 0.2s;
  }

  .route-row:hover .delete-btn {
    opacity: 1;
  }

  .results {
    padding: 25px;
    background: #f8f9fa;
    border-top: var(--border);
    display: none;
  }

  .receipt {
    background: white;
    padding: 25px;
    border-radius: 8px;
    box-shadow: var(--shadow);
    margin-bottom: 20px;
    max-width: 500px;
    margin-left: auto;
    margin-right: auto;
  }

  .receipt h3 {
    text-align: center;
    margin-bottom: 20px;
    color: var(--primary);
    border-bottom: 2px dashed var(--light);
    padding-bottom: 10px;
  }

  .receipt-item {
    display: flex;
    justify-content: space-between;
    margin-bottom: 10px;
  }

  .receipt-total {
    font-weight: bold;
    margin-top: 15px;
    padding-top: 10px;
    border-top: 2px dashed var(--light);
  }

  .checklist {
    margin-top: 25px;
  }

  .checklist-item {
    display: flex;
    align-items: center;
    padding: 12px 15px;
    background: white;
    border-radius: 4px;
    margin-bottom: 8px;
    box-shadow: var(--shadow);
  }

  .checklist-item.completed {
    background: #e8f5e9;
  }

  .checklist-item input {
    margin-right: 12px;
  }

  .total-summary {
    text-align: center;
    padding: 20px;
    background: var(--primary);
    color: white;
    border-radius: 6px;
    margin-top: 25px;
  }

  .total-summary h3 {
    margin-bottom: 10px;
    font-weight: 500;
  }

  .total-summary .amount {
    font-size: 1.8rem;
    font-weight: 600;
    color: var(--accent);
  }

  @media (max-width: 768px) {
    .route-row {
      grid-template-columns: 1fr;
    }
    
    .actions {
      flex-direction: column;
    }
    
    .receipt {
      padding: 15px;
    }
  }
</style>
</head>
<body>
  <div class="container">
    <header>
      <h1>Bentelina ДОСТАВКА</h1>
    </header>

    <div class="fixed-from">
      <strong>Пункт отправления:</strong> г. Махачкала, ул. Газопроводная, д. 11
    </div>

    <div class="routes" id="routes-container">
      <!-- Маршруты будут добавляться здесь -->
    </div>

    <div class="actions">
      <button id="add-route-btn" class="btn btn-secondary">
        <span>+</span> Добавить маршрут
      </button>
      <button id="start-btn" class="btn btn-primary">
        Старт
      </button>
      <button id="done-btn" class="btn btn-success" style="display: none;">
        Выполнено
      </button>
      <button id="next-btn" class="btn btn-primary" style="display: none;">
        Следующий заказ
      </button>
    </div>

    <div class="results" id="results">
      <div class="receipt" id="client-receipt" style="display: none;">
        <h3>Чек для клиента</h3>
        <div id="receipt-content"></div>
      </div>
      <div class="checklist" id="checklist" style="display: none;">
        <!-- Чек-лист выполненных маршрутов -->
      </div>
      <div class="total-summary" id="total-info" style="display: none;">
        <h3>Все маршруты выполнены</h3>
        <div id="final-distance"></div>
        <div class="amount" id="final-sum"></div>
      </div>
    </div>
  </div>

<script>
  // Константы и элементы
  const fixedFromAddress = 'г. Махачкала, ул. Газопроводная, д. 11';
  const routesContainer = document.getElementById('routes-container');
  const addRouteBtn = document.getElementById('add-route-btn');
  const startBtn = document.getElementById('start-btn');
  const doneBtn = document.getElementById('done-btn');
  const nextBtn = document.getElementById('next-btn');
  const resultsDiv = document.getElementById('results');
  const clientReceipt = document.getElementById('client-receipt');
  const receiptContent = document.getElementById('receipt-content');
  const checklistDiv = document.getElementById('checklist');
  const totalInfoDiv = document.getElementById('total-info');
  
  let routeCount = 0;
  let routes = [];
  let currentRouteIndex = 0;
  let totalDistance = 0;
  let totalSum = 0;

  // Инициализация
  document.addEventListener('DOMContentLoaded', () => {
    addRoute();
  });

  // Функции
  function calculatePrice(km) {
    const basePrice = 150;
    const baseDistance = 2;
    const pricePerKm = 14;
    return km <= baseDistance ? basePrice : basePrice + (km - baseDistance) * pricePerKm;
  }

  function createRouteRow(index) {
    const row = document.createElement('div');
    row.className = 'route-row';
    row.dataset.index = index;

    // Адрес назначения
    const addressGroup = document.createElement('div');
    addressGroup.className = 'input-group';
    addressGroup.innerHTML = `
      <label for="to-${index}">Адрес назначения</label>
      <input type="text" id="to-${index}" placeholder="Укажите адрес" required>
    `;
    row.appendChild(addressGroup);

    // Дистанция
    const distanceGroup = document.createElement('div');
    distanceGroup.className = 'input-group';
    distanceGroup.innerHTML = `
      <label for="km-${index}">Дистанция (км)</label>
      <input type="number" id="km-${index}" min="0.1" step="0.1" placeholder="0.0" required>
    `;
    row.appendChild(distanceGroup);

    // Контактная информация
    const contactGroup = document.createElement('div');
    contactGroup.className = 'input-group';
    contactGroup.innerHTML = `
      <label for="name-${index}">Имя получателя</label>
      <input type="text" id="name-${index}" placeholder="ФИО" required>
      <label for="phone-${index}" style="margin-top: 8px;">Телефон</label>
      <div class="phone-input">
        <span class="phone-prefix">+7</span>
        <input type="tel" id="phone-${index}" placeholder="XXX-XXX-XX-XX" pattern="[0-9]{10}" maxlength="10" required>
      </div>
    `;
    row.appendChild(contactGroup);

    // Кнопка удаления
    const deleteBtn = document.createElement('div');
    deleteBtn.className = 'delete-btn';
    deleteBtn.innerHTML = '×';
    deleteBtn.addEventListener('click', () => {
      row.remove();
      routeCount--;
    });
    row.appendChild(deleteBtn);

    return row;
  }

  function addRoute() {
    routeCount++;
    const routeRow = createRouteRow(routeCount);
    routesContainer.appendChild(routeRow);
    routeRow.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
    setTimeout(() => routeRow.querySelector('input').focus(), 100);
  }

  function validateRoutes() {
    let isValid = true;
    
    for(let i = 1; i <= routeCount; i++) {
      const inputs = {
        to: document.getElementById(`to-${i}`),
        km: document.getElementById(`km-${i}`),
        name: document.getElementById(`name-${i}`),
        phone: document.getElementById(`phone-${i}`)
      };

      if (!inputs.to || !inputs.km || !inputs.name || !inputs.phone) continue;

      // Сброс стилей ошибок
      Object.values(inputs).forEach(inp => {
        if (inp.style) inp.style.borderColor = '';
      });

      // Проверка адреса
      if (!inputs.to.value.trim()) {
        inputs.to.style.borderColor = '#e74c3c';
        isValid = false;
      }

      // Проверка дистанции
      const kmVal = parseFloat(inputs.km.value);
      if (isNaN(kmVal) || kmVal <= 0) {
        inputs.km.style.borderColor = '#e74c3c';
        isValid = false;
      }

      // Проверка имени
      if (!inputs.name.value.trim()) {
        inputs.name.style.borderColor = '#e74c3c';
        isValid = false;
      }

      // Проверка телефона
      const phoneRegex = /^[0-9]{10}$/;
      if (!phoneRegex.test(inputs.phone.value.trim())) {
        inputs.phone.style.borderColor = '#e74c3c';
        isValid = false;
      }
    }

    if (!isValid) {
      alert('Пожалуйста, заполните все поля корректно');
      return false;
    }
    return true;
  }

  function prepareRoutes() {
    routes = [];
    totalDistance = 0;
    totalSum = 0;
    currentRouteIndex = 0;

    for(let i = 1; i <= routeCount; i++) {
      const inputs = {
        to: document.getElementById(`to-${i}`),
        km: document.getElementById(`km-${i}`),
        name: document.getElementById(`name-${i}`),
        phone: document.getElementById(`phone-${i}`)
      };

      if (!inputs.to || !inputs.km || !inputs.name || !inputs.phone) continue;

      const kmVal = parseFloat(inputs.km.value);
      const price = calculatePrice(kmVal);
      totalDistance += kmVal;

      routes.push({
        index: i,
        from: fixedFromAddress,
        to: inputs.to.value.trim(),
        km: kmVal,
        price,
        name: inputs.name.value.trim(),
        phone: '+7' + inputs.phone.value.trim()
      });
    }

    // Сортировка маршрутов по расстоянию (по возрастанию)
    routes.sort((a, b) => a.km - b.km);
  }

  function showClientReceipt() {
    const route = routes[currentRouteIndex];
    receiptContent.innerHTML = `
      <div class="receipt-item">
        <span>Маршрут №:</span>
        <span>${route.index}</span>
      </div>
      <div class="receipt-item">
        <span>Откуда:</span>
        <span>${route.from}</span>
      </div>
      <div class="receipt-item">
        <span>Куда:</span>
        <span>${route.to}</span>
      </div>
      <div class="receipt-item">
        <span>Получатель:</span>
        <span>${route.name}</span>
      </div>
      <div class="receipt-item">
        <span>Дистанция:</span>
        <span>${route.km.toFixed(1)} км</span>
      </div>
      <div class="receipt-total">
        <span>Итого к оплате:</span>
        <span>${route.price.toLocaleString('ru-RU')} ₽</span>
      </div>
    `;
    
    clientReceipt.style.display = 'block';
    checklistDiv.style.display = 'none';
    totalInfoDiv.style.display = 'none';
    doneBtn.style.display = 'none';
    nextBtn.style.display = 'inline-flex';
  }

  function updateChecklist() {
    checklistDiv.innerHTML = '<h3>Выполненные маршруты:</h3>';
    
    routes.forEach((route, index) => {
      const item = document.createElement('div');
      item.className = `checklist-item ${index <= currentRouteIndex ? 'completed' : ''}`;
      item.innerHTML = `
        <input type="checkbox" ${index <= currentRouteIndex ? 'checked' : ''} disabled>
        <div>
          <strong>Маршрут №${route.index}</strong> (${route.km.toFixed(1)} км)
          <div style="font-size:0.8em;color:#666;">${route.to}</div>
        </div>
      `;
      checklistDiv.appendChild(item);
    });
    
    checklistDiv.style.display = 'block';
    clientReceipt.style.display = 'none';
  }

  function showFinalSummary() {
    document.getElementById('final-distance').textContent = `Общая дистанция: ${totalDistance.toFixed(1)} км`;
    document.getElementById('final-sum').textContent = `${totalSum.toLocaleString('ru-RU')} ₽`;
    
    clientReceipt.style.display = 'none';
    totalInfoDiv.style.display = 'block';
    doneBtn.style.display = 'none';
    nextBtn.style.display = 'none';
    updateChecklist();
    
    // Сброс формы через 5 секунд
    setTimeout(resetForm, 5000);
  }

  function resetForm() {
    routesContainer.innerHTML = '';
    routeCount = 0;
    addRoute();
    resultsDiv.style.display = 'none';
    addRouteBtn.style.display = 'inline-flex';
    startBtn.style.display = 'inline-flex';
  }

  // Обработчики событий
  addRouteBtn.addEventListener('click', addRoute);

  startBtn.addEventListener('click', () => {
    if (!validateRoutes()) return;
    
    prepareRoutes();
    
    if (routes.length === 0) {
      alert('Добавьте хотя бы один маршрут');
      return;
    }
    
    resultsDiv.style.display = 'block';
    showClientReceipt();
  });

  doneBtn.addEventListener('click', () => {
    totalSum += routes[currentRouteIndex].price;
    showClientReceipt();
    doneBtn.style.display = 'none';
  });

  nextBtn.addEventListener('click', () => {
    currentRouteIndex++;
    
    if (currentRouteIndex < routes.length) {
      updateChecklist();
      doneBtn.style.display = 'inline-flex';
      nextBtn.style.display = 'none';
    } else {
      showFinalSummary();
    }
  });

  // Маска для телефона
  document.addEventListener('input', function(e) {
    if (e.target.id && e.target.id.startsWith('phone-')) {
      e.target.value = e.target.value.replace(/\D/g, '').slice(0, 10);
    }
  });
</script>
</body>
</html>
