# МОДО-тренажёр

Статический сайт (без сборки): `index.html`, `data.json`, `img/`, `config.js`.

## Как выложить на GitHub Pages
1. github.com → **New repository**. Имя, например, `modo4`. Тип **Public** (для бесплатных Pages это обязательно). Без README и .gitignore.
2. На странице пустого репозитория нажми **uploading an existing file**, перетащи **содержимое** этой папки (index.html, data.json, config.js, .nojekyll и папку img) и нажми **Commit changes**.
   Файлы должны лежать в корне репозитория, а не в подпапке.
3. **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, папка `/ (root)` → **Save**.
4. Через 1–2 минуты адрес будет: `https://ТВОЙ_ЛОГИН.github.io/modo4/`

## Счётчик GoatCounter
1. goatcounter.com → Sign up, придумай код сайта (например `modo4`). Панель будет на `https://КОД.goatcounter.com`.
2. В репозитории открой `config.js` (карандаш ✎), впиши код: `window.MODO_GC = 'modo4';` → Commit.
3. Свои заходы не считать: открой сайт один раз со ссылкой `https://ТВОЙ_ЛОГИН.github.io/modo4/#toggle-goatcounter` в каждом своём браузере.

## Что считается (имён, ответов и результатов в счётчик не уходит)
- просмотры страницы (посетители, страны, устройства — стандартные данные GoatCounter, без cookie);
- события (в GoatCounter: Events):
  - `modo-open` — открыл тренажёр;
  - `modo-test-start/<раздел>` и `modo-test-finish/<раздел>` — начал и закончил;
    разделы: `math`, `read`, `sci` (тест по предмету), `full` (общий тест 50), `variant` (вариант учителя),
    `lesson-math` / `lesson-read` / `lesson-sci` (урок по теме), `errors` (работа над ошибками).
Если GoatCounter не загрузился или заблокирован, тренажёр работает как обычно.
