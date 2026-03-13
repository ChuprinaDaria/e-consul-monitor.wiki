# КЕП логін + авто-релогін + бронювання для іншого — що додати в додаток

> Задокументовано після реального проходження флоу на `e-consul.gov.ua` з КЕП (файловий ключ `.pfx`)

---

## 1. Конфіг: додати KEP ключ та пароль

### Що додати в `configStore.js` (default config)

```json
{
  "auth": {
    "method": "kep"
  },
  "kep": {
    "keyPath": "/path/to/key.pfx",
    "keyPassword": "password123",
    "acskProvider": "auto"
  }
}
```

`auth.method` — тепер може бути `"kep"` або `"monobank"` / `"privatbank"` / `"oschadbank"`.

### Що додати в `SettingsScreen.jsx`

Нова опція в `authOptions`:
```javascript
const authOptions = [
  { value: 'kep', label: 'Особистий ключ (КЕП)' },  // NEW
  { value: 'monobank', label: 'id.gov.ua → Monobank' },
  { value: 'privatbank', label: 'id.gov.ua → ПриватБанк' },
  { value: 'oschadbank', label: 'id.gov.ua → Ощадбанк' },
];
```

Коли `method === 'kep'` — показувати:
- File picker для `.jks/.pfx/.pk8/.zs2/.dat`
- Password input для пароля ключа
- Dropdown КНЕДП (за замовчуванням "auto" = "Визначити автоматично")

### IPC для file picker

```javascript
// preload.js
selectKeyFile: () => ipcRenderer.invoke('dialog:selectKeyFile'),

// main.js
const { dialog } = require('electron');
ipcMain.handle('dialog:selectKeyFile', async () => {
  const result = await dialog.showOpenDialog({
    properties: ['openFile'],
    filters: [{ name: 'Key files', extensions: ['jks', 'pfx', 'pk8', 'zs2', 'dat'] }],
  });
  return result.filePaths[0] || null;
});
```

---

## 2. KEP логін — `BookingEngine.startAuthKep()`

### Реальний флоу (задокументовано з живого порталу)

```
id.e-consul.gov.ua
  │
  ├─ Сторінка: "Вхід на Портал е-Консул"
  ├─ 3 кнопки: "Дія.Підпис" | "Особистий ключ" | "id.gov.ua"
  │
  ├─ Click "Особистий ключ"
  │   └─ Форма: "Увійдіть за допомогою особистого ключа"
  │       ├─ Таби: "Файловий ключ" (default) | "Апаратний ключ"
  │       ├─ input[type="file"] — завантаження ключа
  │       ├─ MUI Select "КНЕДП" — dropdown з провайдерами
  │       ├─ input#id-app-login-sign-form-file-key-password — пароль
  │       └─ button "Продовжити"
  │
  ├─ Після "Продовжити":
  │   ├─ Redirect → e-consul.gov.ua/?code=XXXXX&state=YYYY
  │   ├─ Обмін code → JWT (413 chars, eyJhbG...)
  │   ├─ localStorage.setItem("token", JWT)
  │   └─ Redirect → e-consul.gov.ua/messages
  │
  └─ DONE — token в localStorage
```

**Ключова різниця з BankID:** КЕП логін повністю автоматичний — не потрібен Telegram, не потрібен QR, не потрібна участь користувача.

### DOM селектори

| Елемент | Селектор |
|---------|----------|
| Кнопка "Особистий ключ" | `.MuiButton-root` з текстом "Особистий ключ" |
| Таб "Файловий ключ" | `#id-app-login-sign-form-tab-file-key` |
| File input | `input[type="file"]` |
| Пароль | `#id-app-login-sign-form-file-key-password` |
| Продовжити | `button` з текстом "Продовжити" |

---

## 3. Авто-релогін при 401

### BankID vs KEP

| | BankID | KEP |
|---|--------|-----|
| Потрібен юзер | Так (QR) | **Ні** |
| Час | ~2 хв | **~15 сек** |
| Telegram | Так (лінк) | Ні |

### Зміни в `main.js` → `reauth()`

```javascript
async function reauth(config, authMethod, attempt = 1) {
  if (authEngine) { authEngine.close(); authEngine = null; }
  authEngine = new BookingEngine({ onLog, onStatus });

  if (authMethod === 'kep') {
    // KEP: повністю автоматичний
    const result = await authEngine.startAuthKep(config.kep);
    if (result) {
      await telegram.sendMessage('КЕП ре-авторизація — ОК ✅');
      monitor.resumeAfterReauth(authEngine.win?.webContents);
      return;
    }
    // retry logic...
  } else {
    // BankID: існуюча логіка з Telegram лінком
  }
}
```

---

## 4. Бронювання для іншої людини

### Що на реальному порталі (Крок 3 із 4)

```
Отримати послугу плануєте:
  ☐ Для себе
  ☐ Для своєї дитини, підопічного
```

При виборі "Для своєї дитини" з'являються:
```
Дитина або підопічний:
  - Прізвище (textbox)
  - Ім'я (textbox)
  - По батькові (textbox)
  - ☐ Немає по батькові
  - [+ Додати ще одну особу]
```

**Обидва чекбокси можна вибрати одночасно.**

### API properties

```javascript
// Для себе:
{ path: 'consularServiceInfo.whoReceivesService.1', value: 'applicant' }

// Для дитини:
{ path: 'consularServiceInfo.whoReceivesService.2', value: 'child' }

// Дані дитини (personArray.1):
{ path: 'consularServiceInfo.personArray.1.lastName', value: 'Прізвище' }
{ path: 'consularServiceInfo.personArray.1.firstName', value: "Ім'я" }
{ path: 'consularServiceInfo.personArray.1.middleName', value: 'По батькові' }
```

### Що додати в конфіг

```json
{
  "bookingFor": {
    "self": true,
    "other": true,
    "otherPersons": [
      {
        "surname": "Прізвище",
        "name": "Ім'я",
        "patronymic": "По батькові",
        "noPatronymic": false
      }
    ]
  }
}
```

### Зміни в `BookingService._fillSteps()`

Додати логіку `whoReceivesService` та `personArray.1` для дитини.

---

## 5. URL wizard кроків (реальні)

| Крок | URL | Заголовок |
|------|-----|-----------|
| Dashboard | `/messages` | Вітаємо, {ім'я} |
| Візити | `/visits` | Мої візити |
| 1/4 | `/tasks/{id}/applicantInfo` | Відомості про заявника |
| 2/4 | `/tasks/{id}/placeOfVisitInfo` | Місце візиту |
| 3/4 | `/tasks/{id}/consularServiceInfo` | Консульська послуга |
| 4/4 | `/tasks/{id}/dateAndTimeVisitInfo` | Дата та час візиту |

---

## 6. Файли для зміни — чеклист

- [ ] `bookingEngine.js` — додати `startAuthKep(kepConfig)`
- [ ] `main.js` — KEP branch в `monitor:start` + `reauth()` + IPC file picker
- [ ] `preload.js` — `selectKeyFile` IPC
- [ ] `configStore.js` — default config: `kep`, `bookingFor`
- [ ] `SettingsScreen.jsx` — KEP UI (file picker, password)
- [ ] `UserFormScreen.jsx` — "Для кого бронювати" (checkboxes + поля дитини)
- [ ] `bookingService.js` — `_fillSteps()` з `whoReceivesService` + `personArray.1`