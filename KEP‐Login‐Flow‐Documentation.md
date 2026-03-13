# KEP (Особистий ключ) Login Flow — Документація

## Зміст
1. [Огляд](#огляд)
2. [Поточний стан — BankID авторизація](#поточний-стан)
3. [Флоу логування з КЕП (файловий ключ)](#флоу-логування-з-кеп)
4. [Автоматичний ре-логін при вилогуванні/401](#авто-ре-логін)
5. [Бронювання для іншої людини](#бронювання-для-іншої-людини)
6. [Заповнення даних при пошуку слотів](#заповнення-даних)
7. [Структура конфігурації](#структура-конфігурації)
8. [Зміни в коді — план імплементації](#план-імплементації)

---

## Огляд

Поточна версія e-consul-monitor підтримує лише **BankID** авторизацію (Monobank, ПриватБанк, Ощадбанк) через ланцюжок `id.e-consul.gov.ua → id.gov.ua → bankid-nbu-auth → банк`.

Ця документація описує додавання підтримки **КЕП (Кваліфікований Електронний Підпис)** — логін через "Особистий ключ" (файловий ключ `.jks/.pfx/.pk8/.zs2/.dat`) прямо на порталі `id.e-consul.gov.ua`, включаючи:
- Авто-релогін при вилогуванні (401 / session expired)
- Бронювання слоту для іншої людини (не тієї, хто логіниться)
- Автозаповнення даних в wizard при логіні з ключем

---

## Поточний стан

### Авторизація через BankID (як працює зараз)

```
BookingEngine.startAuth(bankName)
  │
  ├─ 1. loadURL('https://id.e-consul.gov.ua/')
  ├─ 2. click "id.gov.ua" button
  ├─ 3. click "Bank ID НБУ" link
  ├─ 4. select bank in dropdown (#selBankConnect → #btnBankIDChoose)
  ├─ 5. select bank on id.bank.gov.ua
  ├─ 6. wait for QR page (api.monobank.ua)
  ├─ 7. extract deep link from `conf.baseUrl + conf.bankid`
  ├─ 8. send link to Telegram
  └─ 9. waitForAuthComplete() — poll for localStorage.token
```

**Результат:** JWT токен в `localStorage.getItem("token")` — використовується для API calls.

### Re-auth при 401 (поточна логіка)

Файл: `main.js` → функція `reauth(config, authMethod, attempt)`

```
SlotMonitor → 401 error
  │
  ├─ onAuthExpired() → reauth()
  ├─ BookingEngine.startAuth(authMethod)  // знов BankID
  ├─ telegram.sendMessage("Токен протух — авторизуйся знову")
  ├─ waitForAuthComplete(120000)
  └─ monitor.resumeAfterReauth(webContents)
```

Максимум 3 спроби з інтервалом 30 секунд.

---

## Флоу логування з КЕП

### Сторінка порталу e-Consul (id.e-consul.gov.ua)

Головна сторінка входу пропонує 3 методи:

| # | Метод | Опис |
|---|-------|------|
| 1 | **Дія.Підпис** | QR через додаток Дія |
| 2 | **Особистий ключ** | Файловий КЕП (.jks, .pfx, .pk8, .zs2, .dat) |
| 3 | **id.gov.ua** | BankID НБУ (поточний метод) |

### Крок за кроком — "Особистий ключ"

#### Крок 1: Вибір методу

На `https://id.e-consul.gov.ua/` клікнути кнопку **"Особистий ключ"**.

```javascript
// DOM: MUI button з текстом "Особистий ключ"
const els = document.querySelectorAll('button, a, [role="button"], label, span');
for (const el of els) {
  if (el.textContent.includes('Особистий ключ')) {
    el.click();
    break;
  }
}
```

**Результат:** Відкривається форма з двома табами — "Файловий ключ" та "Апаратний ключ".

#### Крок 2: Завантаження файлу ключа

Таб **"Файловий ключ"** (активний за замовчуванням, id: `id-app-login-sign-form-tab-file-key`).

Форма містить:
- **File input** (`input[type="file"]`) — приймає формати: `.jks`, `.pfx`, `.pk8`, `.zs2`, `.dat`
- **КНЕДП dropdown** (combobox) — "Кваліфікований надавач електронних довірчих послуг" з опцією "Визначити автоматично" за замовчуванням
- **Пароль** (id: `id-app-login-sign-form-file-key-password`, type: password)
- **Продовжити** (button)

```javascript
// Завантаження файлу через CDP (Electron)
wc.debugger.attach('1.3');
const { root } = await wc.debugger.sendCommand('DOM.getDocument');
const { nodeId } = await wc.debugger.sendCommand('DOM.querySelector', {
  nodeId: root.nodeId,
  selector: 'input[type="file"]',
});
await wc.debugger.sendCommand('DOM.setFileInputFiles', {
  nodeId,
  files: [keyFilePath],  // e.g. "/path/to/key.jks"
});
wc.debugger.detach();
```

#### Крок 3: Вибір КНЕДП (опціонально)

Якщо "Визначити автоматично" не працює, потрібно вибрати конкретного надавача:

Список доступних КНЕДП:
- Визначити автоматично
- КНЕДП ДПС
- "Дія". Кваліфікований надавач електронних довірчих послуг
- КНЕДП ЦСК Укрзалізниці
- КНЕДП "MASTERKEY" ТОВ "АРТ-МАСТЕР"
- КНЕДП ДП "УСС"
- КНЕДП АТ "УКРСИББАНК"
- КНЕДП АЦСК АТ КБ "ПРИВАТБАНК"
- КНЕДП АТ "СЕНС БАНК"
- КНЕДП АТ "ПУМБ"
- КНЕДП ТОВ "ДЕПОЗИТ САЙН"
- КНЕДП ТОВ "Вчасно Сервіс"
- ... та інші

```javascript
// MUI Select — потрібно клікнути і вибрати опцію
const select = document.querySelector('[role="button"]'); // MUI Select trigger
select.click();
await wait(500);
// Потім вибрати опцію зі списку [role="option"]
const options = document.querySelectorAll('[role="option"]');
for (const opt of options) {
  if (opt.textContent.includes('КНЕДП назва')) {
    opt.click();
    break;
  }
}
```

#### Крок 4: Введення паролю ключа

```javascript
const pwd = document.querySelector('#id-app-login-sign-form-file-key-password')
  || document.querySelector('input[type="password"]');
const setter = Object.getOwnPropertyDescriptor(
  HTMLInputElement.prototype, 'value'
).set;
setter.call(pwd, keyPassword);
pwd.dispatchEvent(new Event('input', { bubbles: true }));
pwd.dispatchEvent(new Event('change', { bubbles: true }));
```

#### Крок 5: Клік "Продовжити" та очікування JWT

```javascript
// Клік "Продовжити"
const btns = document.querySelectorAll('button');
for (const btn of btns) {
  if (btn.textContent.trim() === 'Продовжити') {
    btn.click();
    break;
  }
}
```

Після натискання "Продовжити":
1. Портал відправляє файл ключа + пароль на сервер
2. Сервер перевіряє КЕП та повертає JWT
3. JWT зберігається в `localStorage.setItem("token", ...)`
4. Redirect на `https://my.e-consul.gov.ua/tasks` або `https://my.e-consul.gov.ua/messages`

```javascript
// Очікування появи токена (поллінг)
for (let i = 0; i < 30; i++) {
  const token = await wc.executeJavaScript('localStorage.getItem("token")');
  if (token && token.length > 20) {
    console.log('KEP auth success, token:', token.length, 'chars');
    break;
  }
  await wait(1000);
}
```

### Повна діаграма KEP login flow

```
┌─────────────────┐
│ Electron App    │
│ (BookingEngine) │
└────────┬────────┘
         │
    1. loadURL('https://id.e-consul.gov.ua/')
         │
    2. click "Особистий ключ"
         │
    3. CDP: setFileInputFiles(keyPath)
         │
    4. fill password (#id-app-login-sign-form-file-key-password)
         │
    5. click "Продовжити"
         │
    6. poll localStorage.getItem("token")
         │
    7. token found → AUTH COMPLETE
         │
┌────────▼────────┐
│   SlotMonitor   │──── API calls via webContents
│   (monitoring)  │     with token from localStorage
└─────────────────┘
```

---

## Авто-ре-логін

### Різниця з BankID

| Аспект | BankID | KEP |
|--------|--------|-----|
| Потрібна участь користувача | Так (сканування QR) | **Ні** (файл + пароль зберігаються) |
| Час авто-релогіну | ~2 хв (чекає на юзера) | **~15 сек** (автоматично) |
| Потрібен Telegram | Так (для лінка) | Ні |
| Потрібна нова сесія | Так | Так |

### Логіка авто-ре-логіну з KEP

Коли `SlotMonitor` отримує 401 (token expired):

```
SlotMonitor._poll() → 401
  │
  ├─ onAuthExpired()
  │
  ├─ reauth(config, 'kep')
  │   │
  │   ├─ Close old BrowserWindow
  │   ├─ Create new BrowserWindow (clean session)
  │   ├─ loadURL('https://id.e-consul.gov.ua/')
  │   ├─ wait 4s
  │   ├─ click "Особистий ключ"
  │   ├─ wait 4s
  │   ├─ CDP upload key file (config.kep.keyPath)
  │   ├─ wait 2s
  │   ├─ fill password (config.kep.keyPassword)
  │   ├─ click "Продовжити"
  │   ├─ wait up to 30s for token
  │   │
  │   ├─ SUCCESS:
  │   │   ├─ telegram.sendMessage("Ре-авторизація КЕП — ОК")
  │   │   └─ monitor.resumeAfterReauth(newWebContents)
  │   │
  │   └─ FAIL:
  │       ├─ retry (max 3 attempts, 30s delay)
  │       └─ telegram.sendMessage("Ре-авторизація не вдалась")
  │
  └─ Monitoring resumed with new token
```

### Ключова перевага KEP

Авторизація з КЕП **повністю автоматична** — не потрібно чекати на користувача. Файл ключа і пароль зберігаються в конфігурації. При 401 бот просто перелогінюється сам, без Telegram-повідомлення з лінком.

---

## Бронювання для іншої людини

### Концепція

Користувач логіниться своїм КЕП (своя ідентифікація), але бронює слот для іншої людини (з іншими персональними даними: ПІБ, дата народження, стать).

### Як це працює в e-Consul

Wizard бронювання (POST/PUT `/documents/{docId}`) має поле:

```json
{
  "path": "consularServiceInfo.whoReceivesService.1",
  "value": "applicant"  // або "other" для іншої людини
}
```

Коли `value: "other"`, портал дозволяє заповнити дані іншої людини в масиві `personArray`:

```json
{
  "properties": [
    { "path": "consularServiceInfo.whoReceivesService.1", "value": "other" },
    { "path": "consularServiceInfo.personArray.0.lastName", "value": "Прізвище" },
    { "path": "consularServiceInfo.personArray.0.firstName", "value": "Ім'я" },
    { "path": "consularServiceInfo.personArray.0.middleName", "value": "По батькові" },
    { "path": "consularServiceInfo.personArray.0.birthday", "value": "1990-05-15" },
    { "path": "consularServiceInfo.personArray.0.sex", "value": "male" }
  ]
}
```

### Структура даних — множинні користувачі

Зараз config зберігає одного користувача. Для бронювання для інших потрібно:

```yaml
# data/users_cfg/mykola.yaml
surname: Петренко
name: Микола
patronymic: Іванович
birthdate: 1990-05-15
gender: Чоловіча
```

```yaml
# data/users_cfg/maria.yaml
surname: Шевченко
name: Марія
patronymic: Олексіївна
birthdate: 1995-08-20
gender: Жіноча
```

В конфіг додається список людей для бронювання:

```json
{
  "kep": {
    "keyPath": "/path/to/my-key.jks",
    "keyPassword": "mypassword",
    "acskProvider": "auto"
  },
  "bookingFor": [
    { "alias": "mykola", "enabled": true },
    { "alias": "maria", "enabled": true }
  ]
}
```

### Флоу бронювання для кожного

```
Slot found in desired interval
  │
  ├─ For each person in bookingFor (enabled):
  │   │
  │   ├─ BookingService.book(configWithPerson, slot, timeZone)
  │   │   │
  │   │   ├─ Phase 1: createDocument()
  │   │   ├─ Phase 2: fillSteps()
  │   │   │   ├─ whoReceivesService = "other" (якщо не власник КЕП)
  │   │   │   ├─ personArray[0] = дані з YAML
  │   │   │   ├─ country, institution, service
  │   │   │   └─ updateDocument(docId, properties)
  │   │   ├─ Phase 3: selectSlot(date, timeFrom, timeTo)
  │   │   └─ Phase 4: confirm() → regNumber
  │   │
  │   └─ telegram.sendMessage("ЗАБРОНЬОВАНО для {alias}")
  │
  └─ Continue monitoring (або стоп якщо всі заброньовані)
```

---

## Заповнення даних

### При логіні з КЕП — що відбувається

Після авторизації КЕП портал **автоматично заповнює** деякі поля з сертифіката:
- ПІБ власника ключа
- ІПН
- Організація

Але при бронюванні для іншої людини ці дані **перезаписуються** через API (PUT `/documents/{docId}`).

### Дані для заповнення при пошуку слотів

Конфіг `UserFormScreen.jsx` збирає:

| Поле | API Path | Приклад |
|------|----------|---------|
| Прізвище | `consularServiceInfo.personArray.0.lastName` | Петренко |
| Ім'я | `consularServiceInfo.personArray.0.firstName` | Микола |
| По батькові | `consularServiceInfo.personArray.0.middleName` | Іванович |
| Дата народження | `consularServiceInfo.personArray.0.birthday` | 1990-05-15 |
| Стать | `consularServiceInfo.personArray.0.sex` | male / female |
| Країна | `consularServiceInfo.country` | Канада |
| Консульство | `consularServiceInfo.institution` | Посольство України в Канаді |
| Код установи | `consularServiceInfo.institutionCode` | 1000000519 |
| Послуга | `consularServiceInfo.service` | Оформлення паспорта... |
| Код послуги | `consularServiceInfo.serviceCode` | 1 |

### API Endpoints

Всі запити йдуть через `my.e-consul.gov.ua`:

```
POST /external_reader
  Headers: { "Content-Type": "application/json", "token": "<JWT>" }
  Body: { "service": "e-queue-register", "method": "...", "filters": {...} }
```

Методи для пошуку:
- `public-get-countries` — список країн
- `public-get-institutions` — консульства по країні
- `public-get-services-and-time` — послуги та час
- `public-calendar-get-actual-consuls-schedule` — розклад консулів
- `public-get-consuls-reserved-slots` — зайняті слоти
- `public-get-holidays` — святкові дні

Методи для бронювання:
- `POST /documents` — створити документ
- `PUT /documents/{docId}` — заповнити дані
- `POST /documents/{docId}/external-reader/check` — перевірки
- `POST /documents/{docId}/prepare` — підготовка
- `POST /documents/{docId}/validate?commit=true` — підтвердження

---

## Структура конфігурації

### Поточна (config.json)

```json
{
  "user": {
    "surname": "",
    "name": "",
    "patronymic": "",
    "birthdate": "",
    "gender": ""
  },
  "consulate": {
    "country": "",
    "institution": "",
    "institutionCode": "",
    "service": "",
    "serviceCode": ""
  },
  "auth": {
    "method": "monobank"
  },
  "telegram": {
    "botToken": "",
    "recipient": ""
  },
  "monitoring": {
    "pollIntervalMs": 3000,
    "minDate": "",
    "mode": "search",
    "bookingTimeFrom": "",
    "bookingTimeTo": ""
  }
}
```

### Розширена (з KEP та множинними юзерами)

```json
{
  "user": {
    "surname": "",
    "name": "",
    "patronymic": "",
    "birthdate": "",
    "gender": ""
  },
  "consulate": {
    "country": "Канада",
    "institution": "Посольство України в Канаді",
    "institutionCode": "1000000519",
    "institutionCodes": ["1000000519", "1000000518", "1000000520"],
    "service": "Оформлення паспорта громадянина України для виїзду за кордон",
    "serviceCode": "1",
    "monitorAll": true
  },
  "auth": {
    "method": "kep",
    "bankName": "monobank"
  },
  "kep": {
    "keyPath": "/Users/daria/keys/my-key.jks",
    "keyPassword": "securepassword123",
    "acskProvider": "auto"
  },
  "telegram": {
    "botToken": "123456:ABC-DEF",
    "recipient": "987654321"
  },
  "monitoring": {
    "pollIntervalMs": 3000,
    "minDate": "2026-04-01",
    "mode": "book",
    "bookingTimeFrom": "09:00",
    "bookingTimeTo": "15:00"
  },
  "bookingFor": [
    { "alias": "self", "enabled": true },
    { "alias": "mykola", "enabled": true }
  ]
}
```

### YAML файли користувачів (data/users_cfg/)

```yaml
# self.yaml — дані власника КЕП
surname: Чупріна
name: Дарія
patronymic: ""
birthdate: "2000-01-15"
gender: Жіноча
whoReceivesService: applicant
```

```yaml
# mykola.yaml — дані іншої людини
surname: Петренко
name: Микола
patronymic: Іванович
birthdate: "1990-05-15"
gender: Чоловіча
whoReceivesService: other
```

---

## План імплементації

### 1. Додати KEP auth method в BookingEngine

**Файл:** `electron/src/lib/bookingEngine.js`

Додати метод `startAuthKep(kepConfig)`:

```javascript
async startAuthKep(kepConfig) {
  this._authSession = session.fromPartition(`auth-${Date.now()}`);
  this.win = new BrowserWindow({
    width: 1920, height: 1080, show: false,
    webPreferences: {
      contextIsolation: false,
      nodeIntegration: false,
      session: this._authSession,
    },
  });
  
  const wc = this.win.webContents;
  
  // 1. Load login page
  await this.win.loadURL('https://id.e-consul.gov.ua/');
  await this._wait(4000);
  await wc.executeJavaScript('localStorage.removeItem("token")');
  
  // 2. Click "Особистий ключ"
  await wc.executeJavaScript(`
    (function() {
      const els = document.querySelectorAll('button, a, [role="button"]');
      for (const el of els) {
        if (el.textContent.includes('Особистий ключ')) {
          el.click(); return true;
        }
      }
      return false;
    })()
  `);
  await this._wait(4000);
  
  // 3. Upload key file via CDP
  wc.debugger.attach('1.3');
  const { root } = await wc.debugger.sendCommand('DOM.getDocument');
  const { nodeId } = await wc.debugger.sendCommand('DOM.querySelector', {
    nodeId: root.nodeId,
    selector: 'input[type="file"]',
  });
  await wc.debugger.sendCommand('DOM.setFileInputFiles', {
    nodeId,
    files: [kepConfig.keyPath],
  });
  wc.debugger.detach();
  await this._wait(2000);
  
  // 4. Select ACSK if needed
  if (kepConfig.acskProvider && kepConfig.acskProvider !== 'auto') {
    await this._selectAcskProvider(wc, kepConfig.acskProvider);
  }
  
  // 5. Fill password
  await wc.executeJavaScript(`
    (function() {
      const pwd = document.querySelector('#id-app-login-sign-form-file-key-password')
        || document.querySelector('input[type="password"]');
      if (!pwd) return false;
      const setter = Object.getOwnPropertyDescriptor(
        HTMLInputElement.prototype, 'value'
      ).set;
      setter.call(pwd, ${JSON.stringify(kepConfig.keyPassword)});
      pwd.dispatchEvent(new Event('input', { bubbles: true }));
      pwd.dispatchEvent(new Event('change', { bubbles: true }));
      return true;
    })()
  `);
  await this._wait(500);
  
  // 6. Click "Продовжити"
  await wc.executeJavaScript(`
    (function() {
      const btns = document.querySelectorAll('button');
      for (const btn of btns) {
        if (btn.textContent.trim() === 'Продовжити') {
          btn.click(); return true;
        }
      }
      return false;
    })()
  `);
  
  // 7. Wait for token (KEP is fast, no user interaction)
  for (let i = 0; i < 30; i++) {
    const token = await wc.executeJavaScript(
      'localStorage.getItem("token")'
    );
    if (token && token.length > 20) {
      this.onLog('KEP auth success');
      return { success: true };
    }
    await this._wait(1000);
  }
  
  this.onLog('KEP auth failed — token not received');
  return null;
}
```

### 2. Змінити reauth() в main.js

```javascript
async function reauth(config, authMethod, attempt = 1) {
  if (authMethod === 'kep') {
    // KEP: повністю автоматичний ре-логін
    sendToRenderer('monitor:log', 
      `KEP re-auth attempt ${attempt}/${REAUTH_MAX_RETRIES}...`);
    
    authEngine = new BookingEngine({ onLog, onStatus });
    const result = await authEngine.startAuthKep(config.kep);
    
    if (result) {
      sendToRenderer('monitor:log', 'KEP re-auth OK');
      await telegram.sendMessage('КЕП ре-авторизація — ОК');
      monitor.resumeAfterReauth(authEngine.win?.webContents);
      return;
    }
    // ... retry logic
  } else {
    // BankID: поточна логіка з Telegram лінком
    // ... existing code
  }
}
```

### 3. Додати KEP config в SettingsScreen

**Файл:** `electron/src/screens/SettingsScreen.jsx`

Додати нову опцію в `authOptions`:
```javascript
const authOptions = [
  { value: 'kep', label: 'Особистий ключ (КЕП)' },
  { value: 'monobank', label: 'id.gov.ua → Monobank' },
  { value: 'privatbank', label: 'id.gov.ua → ПриватБанк' },
  { value: 'oschadbank', label: 'id.gov.ua → Ощадбанк' },
];
```

Додати секцію для KEP настройок (показувати коли `method === 'kep'`):
- Шлях до файлу ключа (file picker)
- Пароль ключа (password input)
- КНЕДП (dropdown з опцією "auto")

### 4. Додати множинних юзерів для бронювання

**Файл:** `electron/src/screens/UserFormScreen.jsx`

Додати секцію "Бронювання для інших":
- Список YAML файлів з `data/users_cfg/`
- Кнопка "Додати людину"
- Для кожної людини: ПІБ, дата народження, стать
- Чекбокс "Активна" (включити/виключити з бронювання)

### 5. Змінити BookingService для множинних бронювань

**Файл:** `electron/src/lib/bookingService.js`

В `_fillSteps()` додати логіку `whoReceivesService`:

```javascript
async _fillSteps(docId, config, logId, person = null) {
  const target = person || config.user;
  const isOther = person && person.whoReceivesService === 'other';
  
  const properties = [
    {
      path: 'consularServiceInfo.whoReceivesService.1',
      value: isOther ? 'other' : 'applicant'
    },
    { path: 'consularServiceInfo.personArray.0.lastName', value: target.surname },
    { path: 'consularServiceInfo.personArray.0.firstName', value: target.name },
  ];
  // ... rest of properties
}
```

### 6. Оновити monitor:start для KEP

**Файл:** `electron/main.js`

```javascript
ipcMain.handle('monitor:start', async () => {
  const config = configStore.get();
  const authMethod = config.auth?.method || 'monobank';
  
  if (authMethod === 'kep') {
    // KEP auth — no Telegram link needed
    authEngine = new BookingEngine({ onLog, onStatus });
    const result = await authEngine.startAuthKep(config.kep);
    if (!result) {
      sendToRenderer('monitor:log', 'KEP auth failed');
      sendToRenderer('monitor:status', 'stopped');
      return false;
    }
    sendToRenderer('monitor:log', 'KEP auth OK');
  } else {
    // ... existing BankID flow
  }
  
  // Start monitoring (same for both methods)
  // ...
});
```

---

## Файли для зміни

| Файл | Що змінити |
|------|-----------|
| `electron/main.js` | `monitor:start` — додати KEP branch; `reauth()` — авто-релогін з KEP |
| `electron/src/lib/bookingEngine.js` | Додати `startAuthKep(kepConfig)` |
| `electron/src/lib/bookingService.js` | `_fillSteps()` — підтримка `whoReceivesService: "other"` |
| `electron/src/lib/configStore.js` | Розширити default config — `kep`, `bookingFor` |
| `electron/src/screens/SettingsScreen.jsx` | KEP settings UI, file picker |
| `electron/src/screens/UserFormScreen.jsx` | Множинні юзери, YAML управління |
| `electron/preload.js` | Додати IPC для file picker dialog |
| `electron/src/screens/MainScreen.jsx` | Показувати статус KEP auth |