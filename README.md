# money
money
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>💠 ЭСКИ-система — Полная демо</title>
<script src="https://cdn.tailwindcss.com"></script>
<style>
  /* overlay animation */
  #bigOverlay {
    position: fixed;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 9999;
    transition: opacity 0.25s ease;
    pointer-events: none;
    opacity: 0;
  }
  #bigOverlay.show { opacity: 1; pointer-events: auto; }
  #bigOverlay .box {
    width: 70%;
    max-width: 800px;
    padding: 3rem;
    border-radius: 1rem;
    display:flex;
    align-items:center;
    justify-content:center;
    flex-direction:column;
    gap:1rem;
    box-shadow: 0 20px 60px rgba(0,0,0,0.4);
    transform: scale(1);
  }
  .tick { font-size:5rem; }
  /* toast */
  #toast {
    position: fixed;
    right: 20px;
    bottom: 20px;
    z-index: 10000;
    min-width: 260px;
  }
  .toast-item {
    background: #111827;
    color: white;
    padding: 12px 16px;
    margin-top: 8px;
    border-radius: 10px;
    box-shadow: 0 6px 18px rgba(0,0,0,0.2);
    display:flex;
    gap:10px;
    align-items:center;
  }
  .toast-item.success { background: linear-gradient(90deg,#10b981,#059669); }
  .toast-item.info { background: linear-gradient(90deg,#6366f1,#4f46e5); }
  .toast-item.warn { background: linear-gradient(90deg,#f97316,#f43f5e); }
</style>
</head>
<body class="bg-gray-50 min-h-screen p-6">

<!-- Hidden audio assets -->
<audio id="soundCash" preload="auto" src="https://actions.google.com/sounds/v1/cartoon/coin_drop.ogg"></audio>
<audio id="soundError" preload="auto" src="https://actions.google.com/sounds/v1/impacts/wrong_turn.ogg"></audio>

<div class="max-w-7xl mx-auto bg-white rounded-2xl shadow p-6">
  <div class="flex items-center justify-between mb-4">
    <h1 class="text-2xl font-bold">💠 ЭСКИ-система — Полная демо</h1>
    <div class="text-right">
      <div class="text-sm text-gray-500">Баланс директора</div>
      <div id="directorBalance" class="text-lg font-semibold text-green-700">—</div>
    </div>
  </div>

  <!-- Controls: add employee, calc, converter -->
  <div class="grid grid-cols-1 md:grid-cols-6 gap-2 mb-4">
    <input id="name" placeholder="Имя" class="border rounded p-2 col-span-2" />
    <select id="position" class="border rounded p-2">
      <option value="admin">Администратор</option>
      <option value="moderator">Модератор</option>
      <option value="designer">Дизайнер</option>
      <option value="programmer">Программист</option>
      <option value="deputy">Зам. директора</option>
      <option value="secretary">Секретарь</option>
    </select>
    <input id="experience" type="number" placeholder="Стаж (лет)" class="border rounded p-2" />
    <button id="addBtn" class="bg-blue-600 text-white rounded px-3 py-2">➕ Добавить</button>
    <button id="calcBtn" class="bg-green-600 text-white rounded px-3 py-2">💸 Рассчитать</button>
  </div>

  <!-- Bank / Credit -->
  <div class="bg-gray-50 border rounded-lg p-4 mb-4">
    <h2 class="font-semibold mb-2">🏦 ЭСКИ-Банк — Кредиты</h2>
    <div class="flex gap-2 flex-wrap">
      <select id="creditPerson" class="border rounded p-2">
        <option value="">Выбрать сотрудника</option>
      </select>
      <input id="creditAmount" type="number" placeholder="Сумма (ЭСКИ)" class="border rounded p-2 w-36" />
      <input id="creditMonths" type="number" placeholder="Срок (мес.)" class="border rounded p-2 w-36" />
      <input id="creditPercent" type="number" placeholder="Процент (%)" class="border rounded p-2 w-28" value="10" />
      <button id="giveCredit" class="bg-indigo-600 text-white rounded px-3 py-2">💰 Выдать</button>
      <div id="bankInfo" class="ml-auto text-sm text-gray-600">1 ЭСКИ = 10 сум</div>
    </div>
  </div>

  <!-- Converter -->
  <div class="bg-gray-50 border rounded-lg p-4 mb-4">
    <h2 class="font-semibold mb-2">💱 Конвертер ЭСКИ</h2>
    <div class="flex gap-2 flex-wrap items-center">
      <input id="convertValue" type="number" placeholder="Сколько ЭСКИ" class="border rounded p-2 w-36"/>
      <select id="convertTo" class="border rounded p-2">
        <option value="sum">в Сумы</option>
        <option value="usd">в Доллары</option>
        <option value="eur">в Евро</option>
      </select>
      <button id="convertBtn" class="bg-purple-600 text-white rounded px-3 py-2">🔄 Конвертировать</button>
      <div id="convertResult" class="ml-4 font-semibold text-gray-700"></div>
    </div>
  </div>

  <!-- Employees table -->
  <div class="overflow-x-auto">
    <table class="w-full text-sm border">
      <thead class="bg-gray-100">
        <tr>
          <th class="p-2">Имя</th>
          <th class="p-2">Должность</th>
          <th class="p-2">Стаж</th>
          <th class="p-2">Оклад (ЭСКИ)</th>
          <th class="p-2">Премия (ЭСКИ)</th>
          <th class="p-2">Кредит (Еж/платёж)</th>
          <th class="p-2">Итог Зарплата</th>
          <th class="p-2">Статус</th>
          <th class="p-2">Действия</th>
        </tr>
      </thead>
      <tbody id="tableBody" class="divide-y bg-white"></tbody>
    </table>
  </div>

  <div id="summary" class="mt-4 text-center text-gray-700 font-semibold"></div>
</div>

<!-- Big overlay for green/red animation -->
<div id="bigOverlay">
  <div id="overlayBox" class="box bg-white rounded-lg">
    <div id="overlayIcon" class="tick">✔</div>
    <div id="overlayText" class="text-2xl font-bold">Оплата завершена</div>
  </div>
</div>

<!-- Toast container -->
<div id="toast"></div>

<script>
/* -----------------------
   Data & initial config
------------------------ */
const STORAGE_KEY = 'eski_demo_v1';
const rates = { sum: 10, usd: 0.0008, eur: 0.00075 };
const baseSalaries = {
  admin: { name: "Администратор", base: 6000, coef: 1.10 },
  moderator: { name: "Модератор", base: 4300, coef: 1.03 },
  designer: { name: "Дизайнер", base: 4800, coef: 1.07 },
  programmer: { name: "Программист", base: 6200, coef: 1.12 },
  deputy: { name: "Зам. директора", base: 8000, coef: 1.2 },
  secretary: { name: "Секретарь", base: 5200, coef: 1.06 }
};
let directorBalance = 1_000_000_000_000;
let state = { employees: [], directorBalance, lastCalcTime: null };

/* load/save */
function loadState() {
  const raw = localStorage.getItem(STORAGE_KEY);
  if (raw) {
    try {
      state = JSON.parse(raw);
      if (typeof state.directorBalance !== 'number') state.directorBalance = directorBalance;
    } catch(e) { console.error(e); state = { employees: [], directorBalance, lastCalcTime: null }; }
  }
}
function saveState() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
  renderBalance();
}

/* helpers */
function uid() { return Math.random().toString(36).slice(2,9); }
function fmt(n) { return Math.round(n).toLocaleString(); }
function now() { return Date.now(); }

/* Toast */
const toastRoot = document.getElementById('toast');
function showToast(text, kind='info', ms=5000) {
  const el = document.createElement('div');
  el.className = 'toast-item ' + (kind==='success'?'success': kind==='warn'?'warn':'info');
  el.innerHTML = `<div class="font-semibold">${text}</div>`;
  toastRoot.appendChild(el);
  setTimeout(()=> { el.style.transition='opacity 0.3s'; el.style.opacity='0'; setTimeout(()=>el.remove(),300); }, ms);
}

/* Overlay */
const bigOverlay = document.getElementById('bigOverlay');
const overlayBox = document.getElementById('overlayBox');
const overlayIcon = document.getElementById('overlayIcon');
const overlayText = document.getElementById('overlayText');
const soundCash = document.getElementById('soundCash');
const soundErr = document.getElementById('soundError');

function playSound(type='cash') {
  try {
    if (type==='cash') { soundCash.currentTime=0; soundCash.play(); }
    else { soundErr.currentTime=0; soundErr.play(); }
  } catch(e) {}
}
function showBigOverlay(success=true, text='') {
  overlayBox.className = 'box rounded-lg ' + (success?'bg-white':'bg-white');
  overlayIcon.textContent = success?'✅':'✖';
  overlayIcon.style.color = success?'#16a34a':'#ef4444';
  overlayText.textContent = text || (success?'Оплата завершена':'Ошибка оплаты');
  bigOverlay.classList.add('show');
  playSound(success?'cash':'err');
  setTimeout(()=> bigOverlay.classList.remove('show'), 2000);
}

/* SMS imitation */
function sendSmsImitation(name, amount) {
  const txt = `💬 ${name}: вам начислено ${fmt(amount)} ЭСКИ`;
  showToast(txt, 'success', 6000);
  console.log(txt);
}

/* -----------------------
   Render UI
------------------------ */
const tableBody = document.getElementById('tableBody');
const summaryEl = document.getElementById('summary');

function renderBalance() {
  const el = document.getElementById('directorBalance');
  el.textContent = fmt(state.directorBalance) + ' ЭСКИ';
}

function renderEmployees() {
  tableBody.innerHTML = '';
  let total = 0;
  state.employees.forEach(emp => {
    const tr = document.createElement('tr');
    tr.className = 'hover:bg-gray-50';
    const creditInfo = emp.credit ? `${fmt(emp.credit.amount)} / ${fmt(emp.credit.totalReturn)} (мес:${emp.credit.months})` : '-';
    const paidBadge = emp.paid ? `<span class="inline-block px-2 py-1 rounded text-sm bg-green-100 text-green-800">Оплачено ✓</span>` : `<span class="inline-block px-2 py-1 rounded text-sm bg-gray-100 text-gray-800">Не оплачено</span>`;
    total += (emp.salary || 0);
    tr.innerHTML = `
      <td class="p-2 font-medium">${emp.name}</td>
      <td class="p-2">${baseSalaries[emp.position].name}</td>
      <td class="p-2">${emp.experience}</td>
      <td class="p-2">${fmt(emp.base)}</td>
      <td class="p-2">${fmt(emp.bonus || 0)}</td>
      <td class="p-2">${creditInfo}</td>
      <td class="p-2 font-semibold">${fmt(emp.salary || 0)}</td>
      <td class="p-2">${paidBadge}</td>
      <td class="p-2">
        <div class="flex gap-2">
          <button class="bg-emerald-600 text-white rounded px-2 py-1" onclick="onPay('${emp.id}')">${emp.paid?'✅':'💵 Выдать'}</button>
          <button class="bg-blue-500 text-white rounded px-2 py-1" onclick="onPayAgain('${emp.id}')">🔁 Повторно</button>
          <button class="bg-yellow-500 text-white rounded px-2 py-1" onclick="onEdit('${emp.id}')">✏️</button>
          <button class="bg-red-500 text-white rounded px-2 py-1" onclick="onDelete('${emp.id}')">🗑</button>
        </div>
      </td>
    `;
    tableBody.appendChild(tr);
  });
  summaryEl.textContent = `💰 Общий фонд выплат: ${fmt(total)} ЭСКИ`;
  renderBalance();
  updateCreditPersonList();
}

/* -----------------------
   Actions
------------------------ */
function addEmployeeAction() {
  const name = document.getElementById('name').value.trim();
  const position = document.getElementById('position').value;
  const experience = parseInt(document.getElementById('experience').value) || 0;
  if (!name) { alert('Введите имя'); return; }
  const base = baseSalaries[position].base;
  const id = uid();
  const emp = { id, name, position, experience, achievements: [], base, bonus:0, salary: base, credit: null, paid: false };
  state.employees.push(emp);
  saveState(); renderEmployees();
  document.getElementById('name').value = '';
  document.getElementById('experience').value = '';
  showToast(`Сотрудник ${name} добавлен`, 'info', 3000);
}

function calculateSalariesAction() {
  state.lastCalcTime = now();
  state.employees.forEach(emp => {
    const base = baseSalaries[emp.position].base;
    const totalBonusPercent = (emp.achievements || []).reduce((a,b)=>a+b, 0);
    emp.bonus = Math.round(base * (totalBonusPercent/100));
    emp.salary = Math.round(((base + emp.bonus) * baseSalaries[emp.position].coef) + (Math.random()*0.4-0.2)*(base));
    if (emp.credit) { emp.salary = Math.round(emp.salary - (emp.credit.monthlyPayment || 0)); if(emp.salary<0) emp.salary=0; }
    emp.paid = false;
  });
  saveState();
  renderEmployees();
  showToast('Зарплаты рассчитаны', 'info', 3000);
}

function onPay(empId) {
  const emp = state.employees.find(e=>e.id===empId); if(!emp) return;
  if(!emp.salary || emp.salary<=0){showBigOverlay(false,'Зарплата пустая'); playSound('err'); return;}
  if(emp.paid){showToast(`${emp.name} уже получил зарплату`,'warn',3000); return;}
  if(state.directorBalance<emp.salary){showBigOverlay(false,'Недостаточно средств'); playSound('err'); return;}
  state.directorBalance = Math.round(state.directorBalance-emp.salary);
  emp.paid = true;
  saveState();
  showBigOverlay(true, `Выплачено ${fmt(emp.salary)} ЭСКИ`);
  sendSmsImitation(emp.name, emp.salary);
  renderEmployees();
}

// Новая функция — Повторная выплата
function onPayAgain(empId) {
  const emp = state.employees.find(e=>e.id===empId);
  if(!emp) return;
  emp.paid = false; // сброс
  onPay(empId);
}

function onDelete(empId){if(!confirm('Удалить сотрудника?')) return; state.employees=state.employees.filter(e=>e.id!==empId); saveState(); renderEmployees();}
function onEdit(empId){const emp=state.employees.find(e=>e.id===empId); if(!emp) return; const newName=prompt('Имя',emp.name); if(newName!==null) emp.name=newName; saveState(); renderEmployees();}

/* Credits */
function updateCreditPersonList(){const sel=document.getElementById('creditPerson'); sel.innerHTML='<option value="">Выбрать сотрудника</option>'+state.employees.map(e=>`<option value="${e.id}">${e.name}</option>`).join('');}
function giveCreditAction(){
  const personId=document.getElementById('creditPerson').value;
  const amount=parseFloat(document.getElementById('creditAmount').value);
  const months=parseInt(document.getElementById('creditMonths').value);
  const percent=parseFloat(document.getElementById('creditPercent').value);
  if(!personId || isNaN(amount) || isNaN(months) || amount<=0 || months<=0){alert('Введите корректные данные для кредита'); return;}
  const emp=state.employees.find(e=>e.id===personId); if(!emp) return;
  const totalReturn=Math.round(amount*(1+percent/100));
  const monthlyPayment=Math.round(totalReturn/months);
  emp.credit={amount:Math.round(amount), months, percent:Math.round(percent), totalReturn, monthlyPayment, remainingMonths:months};
  saveState();
  renderEmployees();
  showToast(`Кредит ${fmt(amount)} ЭСКИ выдан ${emp.name}`,'info',4000);
}

/* Converter */
function convertAction(){
  const v=parseFloat(document.getElementById('convertValue').value);
  const to=document.getElementById('convertTo').value;
  if(isNaN(v)||v<=0){document.getElementById('convertResult').textContent='Введите сумму'; return;}
  const res=v*rates[to];
  const symbol=to==='sum'?'сум':to==='usd'?'$':'€';
  document.getElementById('convertResult').textContent=`${v} ЭСКИ = ${res.toFixed(2)} ${symbol}`;
}

/* Reminder timer */
let reminderTimeout=null;
function startReminderTimer(){
  if(reminderTimeout) clearTimeout(reminderTimeout);
  reminderTimeout=setTimeout(()=>{
    const unpaid=state.employees.filter(e=>!e.paid).length;
    if(unpaid>0) showToast(`⚠️ Не все зарплаты оплачены (${unpaid})`,'warn',7000);
  },60000);
}

/* -----------------------
   Init / event bindings
------------------------ */
document.getElementById('addBtn').addEventListener('click',addEmployeeAction);
document.getElementById('calcBtn').addEventListener('click',()=>{calculateSalariesAction(); startReminderTimer();});
document.getElementById('giveCredit').addEventListener('click',giveCreditAction);
document.getElementById('convertBtn').addEventListener('click',convertAction);

// load persisted state
loadState();
renderEmployees();
renderBalance();
updateCreditPersonList();

// ensure save on unload
window.addEventListener('beforeunload',()=>saveState());

window.onPay=onPay;
window.onPayAgain=onPayAgain;
window.onEdit=onEdit;
window.onDelete=onDelete;

</script>
</body>
</html>
