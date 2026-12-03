# AppSec Writeups & Labs

[English Version](README.md)

Этот репозиторий содержит мои практические разборы (writeups) и решения лабораторных работ по веб-безопасности — в основном с **PortSwigger Web Security Academy** и **Root-Me**.

Репозиторий — часть моего самостоятельного плана обучения AppSec. Его цель: документировать прогресс, демонстрировать практические навыки поиска и эксплуатации веб-уязвимостей, а также служить личной базой знаний. Дорожная карта напрямую соответствует учебному плану курса AppSec (AppSec Training Course Plan).

## 🎯 Прогресс по дорожной карте

- [x] Этапы 1 и 2 (Уроки 1–4): Основы Python и устройство веб-приложений — завершено (см. локальное Flask-приложение)
- [x] Этап 3 (Урок 3): Клиентская часть (HTML + CSS + JS) — завершено в репозитории `appsec-messenger`
- [x] Этап 4 (Урок 4): Бэкенд на Flask и аутентификация — завершено в репозитории `appsec-messenger-flask`
- [x] Этап 5 (Урок 5): База данных SQLite и CRUD — завершено
- [x] Этап 6 (Урок 6): SQL-инъекции (In-band / UNION) — завершено (см. папку `sql-injection/`)
- [x] Этап 7 (Урок 7): Слепые SQL-инъекции (Time, Boolean, Error) — завершено (см. папку `blind-sql-injection/`)
- [x] Этап 8 (Урок 8): Межсайтовый скриптинг (XSS) — Reflected и Stored — завершено (см. папку `xss/`)
- [x] Этап 9 (Урок 9): DOM-based XSS — завершено (см. папку `dom-xss/`)
- [x] Этап 10 (Урок 10): Межсайтовая подделка запроса (CSRF) — завершено (см. папку `csrf/`)
- [x] Этап 11 (Урок 11): Подделка запросов на стороне сервера (SSRF) — завершено (см. папку `ssrf/`)
- [x] Этап 12 (Урок 12): Уязвимости бизнес-логики — завершено (см. папку `blv/`)
- [x] Этап 13 (Урок 13): Обход пути (Path Traversal) — завершено (см. папку `dt/`)
- [x] Этап 14 (Урок 14): Подключение локальных файлов (LFI) — завершено (см. папку `lfi/`)
- [x] Этап 15 (Урок 15): Кликджекинг (UI Redressing) — завершено (см. папку `clickjacking/`)
- [x] Этап 16 (Урок 16): Внешние XML-сущности (XXE) — завершено (см. папку `xxe/`)
- [x] Этап 17 (Урок 17): Состояния гонки (Race Condition) — завершено (см. папку `rc/`)
- [x] Этап 18 (Урок 18): Небезопасные прямые ссылки на объекты (IDOR) — завершено (см. папку `idor/`)
- [x] Этап 19 (Урок 45/20): Аутентификация и безопасность API (обход 2FA) — завершено (см. папку `api-sec-auth/`)
- [ ] Этап 20 (Уроки 19, 21–25): Варианты Path Traversal, SQLmap, XSStrike, Git, Docker — в процессе

## 🛠 Продемонстрированные навыки

- **SQL-инъекции (SQLi):** атаки на основе UNION, обход аутентификации, извлечение данных.
- **Слепые SQL-инъекции:** вывод данных на основе времени (Time-based), логических условий (Boolean-based) и ошибок (Error-based). Автоматизация с помощью Python-скриптов.
- **Межсайтовый скриптинг (XSS):** отражённый (Reflected), хранимый (Stored) и DOM-based. Выход из контекста, обход HTML-экранирования, sink-функции jQuery.
- **Межсайтовая подделка запроса (CSRF):** обход отсутствующих защит, трюки с переопределением HTTP-метода, изъяны привязки токена к сессии, обходы SameSite/Referer.
- **Подделка запросов на стороне сервера (SSRF):** сканирование внутренних сетей, обход чёрных и белых списков, эксплуатация открытых редиректов.
- **Уязвимости бизнес-логики:** подмена цены, отрицательные количества, обход последовательности шагов (workflow bypass), логический изъян «бесконечных денег».
- **Обход пути (Path Traversal):** обход фильтров через абсолютные пути, нерекурсивное вырезание, URL-кодирование, проверку префикса и нулевые байты.
- **Подключение локальных файлов (LFI):** обход ограничений `open_basedir`, двойное URL-кодирование против фильтров traversal, PHP-обёртки потоков (`zip://`, `php://`, `data://`) для чтения произвольных файлов и выполнения произвольного кода через цепочки «загрузка файла + подключение».
- **Внешние XML-сущности (XXE):** эксплуатация разрешения внешних сущностей для чтения локальных файлов (`/etc/passwd`), SSRF против внутренних сервисов (например, облачных метаданных `169.254.169.254`), слепое OOB-извлечение данных через вредоносные внешние DTD, обход ограничений DTD с помощью `XInclude` при загрузке SVG. Защита: `defusedxml`, `lxml` (`resolve_entities=False`, `no_network=True`), отключение `XInclude` в Apache Batik.
- **Кликджекинг (UI Redressing):** обход CSRF-токенов через iframe-оверлеи, манипуляции с предзаполненными формами, обход frame-buster скриптов (`sandbox`), связка кликджекинга с DOM-based XSS, многошаговые атаки.
- **Состояния гонки (Race Condition):** эксплуатация TOCTOU-изъянов при применении купонов, обход ограничений частоты запросов при логине, перезапись через один эндпоинт, многоэндпоинтовые workflow.
- **Небезопасные прямые ссылки на объекты (IDOR):** горизонтальная и вертикальная эскалация привилегий через контролируемые клиентом ID, cookie с ролью, утечки данных в редиректах, раскрытие паролей, обход контроля доступа на основе HTTP-метода.
- **Обход аутентификации:** брутфорс 2FA-кодов с обходом механизма сброса сессии при помощи собственных Python-скриптов и параллельного выполнения.

**Далее:** File Upload, Secrets Management, CORS, JWT, SAST/DAST.

## 📂 Структура репозитория

```
appsec-writeups/
 ├── sql-injection/            # Разборы In-band SQLi
 │   ├── screenshots/
 │   └── 01-where-clause.md ...
 ├── blind-sql-injection/      # Разборы слепых (inferential) SQLi
 │   ├── screenshots/
 │   ├── scripts/              # Скрипты автоматизации эксплойтов
 │   ├── 01-blind-time-retrieval.md
 │   └── ...
 ├── xss/                      # Разборы XSS (Reflected / Stored)
 │   ├── screenshots/
 │   ├── 01-reflected-xss.md
 │   ├── 02-stored-xss.md
 │   ├── 03-dom-xss.md
 │   └── 04-attribute-xss.md
 ├── dom-xss/                  # Разборы DOM-based XSS
 │   ├── screenshots/
 │   ├── 01-dom-innerhtml.md
 │   ├── 02-dom-jquery.md
 │   ├── 03-dom-jquery-selector.md
 │   └── 04-document-write-select.md
 ├── csrf/                     # Разборы CSRF
 │   ├── screenshots/
 │   ├── 01-csrf-no-defenses.md
 │   ├── 02-csrf-method-override.md
 │   ├── 03-csrf-token-session.md
 │   ├── 04-csrf-samesite-lax.md
 │   └── 05-csrf-referer-validation.md
 ├── ssrf/                     # Разборы SSRF
 │   ├── screenshots/
 │   ├── 01-basic-ssrf-local.md
 │   ├── 02-basic-ssrf-backend.md
 │   ├── 03-ssrf-blacklist.md
 │   ├── 04-ssrf-open-redirect.md
 │   └── 05-ssrf-whitelist.md
 ├── blv/                      # Уязвимости бизнес-логики
 │   ├── screenshots/
 │   ├── 01-excessive-trust.md
 │   ├── 02-high-level-logic.md
 │   ├── 03-workflow-validation.md
 │   └── 04-infinite-money.md
 ├── dt/                       # Разборы Path Traversal
 │   ├── screenshots/
 │   ├── 01-simple-case.md
 │   ├── 02-absolute-path.md
 │   ├── 03-prefix-validation.md
 │   ├── 04-non-recursive.md
 │   ├── 05-url-decode.md
 │   └── 06-null-byte.md
 ├── lfi/                      # Разборы LFI (Root-Me)
 │   ├── screenshots/
 │   ├── 01-lfi.md
 │   ├── 01-lfi.ru.md
 │   ├── 02-lfi-double-encoding.md
 │   ├── 02-lfi-double-encoding.ru.md
 │   ├── 03-lfi-wrappers.md
 │   └── 03-lfi-wrappers.ru.md
 ├── clickjacking/             # Разборы кликджекинга (PortSwigger)
 │   ├── screenshots/
 │   ├── 01-basic-clickjacking-csrf.md
 │   ├── 01-basic-clickjacking-csrf.ru.md
 │   ├── 02-clickjacking-prefilled.md
 │   ├── 02-clickjacking-prefilled.ru.md
 │   ├── 03-clickjacking-frame-buster.md
 │   ├── 03-clickjacking-frame-buster.ru.md
 │   ├── 04-clickjacking-dom-xss.md
 │   ├── 04-clickjacking-dom-xss.ru.md
 │   ├── 05-multistep-clickjacking.md
 │   └── 05-multistep-clickjacking.ru.md
 ├── xxe/                      # Разборы XXE (PortSwigger)
 │   ├── screenshots/
 │   ├── 01-xxe-external-entity.md
 │   ├── 02-xxe-ssrf.md
 │   ├── 03-xxe-blind-oob-dtd.md
 │   └── 04-xxe-svg-xinclude.md
 ├── rc/                       # Разборы Race Condition (PortSwigger)
 │   ├── screenshots/
 │   ├── 01-limit-overrun.md
 │   ├── 01-limit-overrun.ru.md
 │   ├── 02-rate-limit-bypass.md
 │   ├── 02-rate-limit-bypass.ru.md
 │   ├── 03-single-endpoint.md
 │   └── 04-multi-endpoint.md
 ├── idor/                     # Разборы IDOR (PortSwigger)
 │   ├── screenshots/
 │   ├── 01-role-cookie.md
 │   ├── 01-role-cookie.ru.md
 │   ├── 02-user-id-parameter.md
 │   ├── 02-user-id-parameter.ru.md
 │   ├── 03-user-id-guid.md
 │   ├── 03-user-id-guid.ru.md
 │   ├── 04-user-id-redirect-leak.md
 │   ├── 04-user-id-redirect-leak.ru.md
 │   ├── 05-user-id-password-disclosure.md
 │   ├── 05-user-id-password-disclosure.ru.md
 │   ├── 06-method-based-access-control.md
 │   └── 06-method-based-access-control.ru.md
 ├── api-sec-auth/             # Уязвимости аутентификации (PortSwigger)
 │   ├── screenshots/
 │   ├── 01-username-enumeration.md
 │   ├── 02-2fa-simple-bypass.md
 │   ├── 03-bruteforce-ip-block.md
 │   ├── 04-2fa-bruteforce.md
 │   └── 04-2fa-bruteforce.ru.md
 └── README.md
```

## 📝 Методология

Каждый разбор лабораторной работы следует стандартной структуре:

1. **Анализ уязвимости:** понимание первопричины и запроса на стороне бэкенда.
2. **Шаги эксплуатации:** точные пейлоады и логика, стоящая за ними.
3. **Доказательства:** PoC-скриншоты, демонстрирующие успешную атаку.
4. **Устранение:** как уязвимость должна быть исправлена в исходном коде.

## 📚 Индекс лабораторных работ

### SQL-инъекции (In-band)

| № | Название лабораторной | Сложность | Ссылка |
| --- | --- | --- | --- |
| 01 | SQL-инъекция в WHERE-условии (скрытые данные) | Новичок | [Открыть разбор](sql-injection/01-where-clause.md) |
| 02 | Обход аутентификации | Новичок | [Открыть разбор](sql-injection/02-login-bypass.md) |
| 03 | Определение числа колонок | Практик | [Открыть разбор](sql-injection/03-union-columns.md) |
| 04 | Поиск колонки, содержащей текст | Практик | [Открыть разбор](sql-injection/04-union-find-text.md) |
| 05 | Извлечение данных из других таблиц | Практик | [Открыть разбор](sql-injection/05-union-retrieve-data.md) |
| 06 | Получение нескольких значений в одной колонке | Практик | [Открыть разбор](sql-injection/06-union-single-column.md) |

### Слепые SQL-инъекции (Inferential)

| № | Название лабораторной | Сложность | Ссылка |
| --- | --- | --- | --- |
| 01 | Задержки по времени и извлечение информации | Практик | [Открыть разбор](blind-sql-injection/01-blind-time-retrieval.md) |
| 02 | Условные ответы (Boolean-based) | Практик | [Открыть разбор](blind-sql-injection/02-blind-boolean.md) |
| 03 | Условные ошибки (Error-based) | Практик | [Открыть разбор](blind-sql-injection/03-blind-error.md) |
| 04 | Полный дамп БД (автоматизация) | Custom | [Открыть разбор](blind-sql-injection/04-full-db-dump.md) |
| 05 | Сравнение методов защиты | Теория | [Открыть разбор](blind-sql-injection/05-protection-methods.md) |

### Межсайтовый скриптинг (XSS)

| № | Название лабораторной | Сложность | Ссылка |
| --- | --- | --- | --- |
| 01 | Отражённый XSS в HTML-контексте | Новичок | [Открыть разбор](xss/01-reflected-xss.md) |
| 02 | Хранимый XSS в HTML-контексте | Новичок | [Открыть разбор](xss/02-stored-xss.md) |
| 03 | DOM XSS в sink-функции document.write | Новичок | [Открыть разбор](xss/03-dom-xss.md) |
| 04 | Отражённый XSS в атрибуте | Практик | [Открыть разбор](xss/04-attribute-xss.md) |

### DOM-based XSS

| № | Название лабораторной | Сложность | Ссылка |
| --- | --- | --- | --- |
| 01 | DOM XSS в innerHTML с источником location.search | Новичок | [Открыть разбор](dom-xss/01-dom-innerhtml.md) |
| 02 | DOM XSS в атрибуте href якоря jQuery с источником location.search | Новичок | [Открыть разбор](dom-xss/02-dom-jquery.md) |
| 03 | DOM XSS в селекторе jQuery через событие hashchange | Новичок | [Открыть разбор](dom-xss/03-dom-jquery-selector.md) |
| 04 | DOM XSS в document.write с источником location.search внутри элемента select | Практик | [Открыть разбор](dom-xss/04-document-write-select.md) |

### Межсайтовая подделка запроса (CSRF)

| № | Название лабораторной | Сложность | Ссылка |
| --- | --- | --- | --- |
| 01 | CSRF без каких-либо защит | Новичок | [Открыть разбор](csrf/01-csrf-no-defenses.md) |
| 02 | CSRF: проверка токена зависит от метода запроса | Практик | [Открыть разбор](csrf/02-csrf-method-override.md) |
| 03 | CSRF: токен не привязан к сессии пользователя | Практик | [Открыть разбор](csrf/03-csrf-token-session.md) |
| 04 | Обход SameSite Lax через переопределение метода | Практик | [Открыть разбор](csrf/04-csrf-samesite-lax.md) |
| 05 | CSRF: проверка Referer зависит от наличия заголовка | Практик | [Открыть разбор](csrf/05-csrf-referer-validation.md) |

### Подделка запросов на стороне сервера (SSRF)

| № | Название лабораторной | Сложность | Ссылка |
| --- | --- | --- | --- |
| 01 | Базовый SSRF против локального сервера | Новичок | [Открыть разбор](ssrf/01-basic-ssrf-local.md) |
| 02 | Базовый SSRF против другой бэкенд-системы | Новичок | [Открыть разбор](ssrf/02-basic-ssrf-backend.md) |
| 03 | SSRF с фильтром на основе чёрного списка | Практик | [Открыть разбор](ssrf/03-ssrf-blacklist.md) |
| 04 | SSRF: обход фильтра через открытый редирект | Практик | [Открыть разбор](ssrf/04-ssrf-open-redirect.md) |
| 05 | SSRF с фильтром на основе белого списка | Эксперт | [Открыть разбор](ssrf/05-ssrf-whitelist.md) |

### Уязвимости бизнес-логики

| № | Название лабораторной | Сложность | Ссылка |
| --- | --- | --- | --- |
| 01 | Чрезмерное доверие клиентским элементам управления | Новичок | [Открыть разбор](blv/01-excessive-trust.md) |
| 02 | Уязвимость высокоуровневой логики | Новичок | [Открыть разбор](blv/02-high-level-logic.md) |
| 03 | Недостаточная проверка последовательности шагов | Практик | [Открыть разбор](blv/03-workflow-validation.md) |
| 04 | Логический изъян «бесконечные деньги» | Практик | [Открыть разбор](blv/04-infinite-money.md) |

### Обход пути (Path Traversal)

| № | Название лабораторной | Сложность | Ссылка |
| --- | --- | --- | --- |
| 01 | Обход пути к файлу, простой случай | Новичок | [Открыть разбор](dt/01-simple-case.md) |
| 02 | Последовательности обхода заблокированы: обход через абсолютный путь | Практик | [Открыть разбор](dt/02-absolute-path.md) |
| 03 | Проверка начала пути | Практик | [Открыть разбор](dt/03-prefix-validation.md) |
| 04 | Нерекурсивное вырезание последовательностей обхода | Практик | [Открыть разбор](dt/04-non-recursive.md) |
| 05 | Вырезание последовательностей обхода с лишним URL-декодированием | Практик | [Открыть разбор](dt/05-url-decode.md) |
| 06 | Проверка расширения файла: обход нулевым байтом | Практик | [Открыть разбор](dt/06-null-byte.md) |

### Подключение локальных файлов (LFI) — Root-Me

| № | Название лабораторной | Сложность | Ссылка |
| --- | --- | --- | --- |
| 01 | Local File Inclusion (обход open_basedir) | 30 очков | [Открыть разбор](lfi/01-lfi.ru.md) |
| 02 | Local File Inclusion — двойное кодирование | 30 очков | [Открыть разбор](lfi/02-lfi-double-encoding.ru.md) |
| 03 | Local File Inclusion — обёртки (zip://) | 40 очков | [Открыть разбор](lfi/03-lfi-wrappers.ru.md) |

### Внешние XML-сущности (XXE) — PortSwigger

| № | Название лабораторной | Сложность | Ссылка |
| --- | --- | --- | --- |
| 01 | Эксплуатация XXE для чтения файлов | Новичок | [Открыть разбор](xxe/01-xxe-external-entity.md) |
| 02 | Эксплуатация XXE для проведения SSRF-атак | Практик | [Открыть разбор](xxe/02-xxe-ssrf.md) |
| 03 | Эксплуатация слепого XXE через OOB DTD | Практик | [Открыть разбор](xxe/03-xxe-blind-oob-dtd.md) |
| 04 | Эксплуатация XXE через SVG XInclude | Практик | [Открыть разбор](xxe/04-xxe-svg-xinclude.md) |

### Кликджекинг (UI Redressing) — PortSwigger

| № | Название лабораторной | Сложность | Ссылка |
| --- | --- | --- | --- |
| 01 | Базовый кликджекинг при защите CSRF-токеном | Практик | [Открыть разбор](clickjacking/01-basic-clickjacking-csrf.ru.md) |
| 02 | Кликджекинг с предзаполнением формы из URL-параметра | Практик | [Открыть разбор](clickjacking/02-clickjacking-prefilled.ru.md) |
| 03 | Кликджекинг с frame-buster скриптом | Практик | [Открыть разбор](clickjacking/03-clickjacking-frame-buster.ru.md) |
| 04 | Кликджекинг для запуска DOM-based XSS | Практик | [Открыть разбор](clickjacking/04-clickjacking-dom-xss.ru.md) |
| 05 | Многошаговый кликджекинг | Практик | [Открыть разбор](clickjacking/05-multistep-clickjacking.ru.md) |

### Состояния гонки (Race Condition) — PortSwigger

| № | Название лабораторной | Сложность | Ссылка |
| --- | --- | --- | --- |
| 01 | Превышение лимита через состояние гонки | Практик | [Открыть разбор](rc/01-limit-overrun.ru.md) |
| 02 | Обход ограничений частоты запросов через состояние гонки | Практик | [Открыть разбор](rc/02-rate-limit-bypass.ru.md) |
| 03 | Состояния гонки на одном эндпоинте | Практик | [Открыть разбор](rc/03-single-endpoint.md) |
| 04 | Состояния гонки на нескольких эндпоинтах | Практик | [Открыть разбор](rc/04-multi-endpoint.md) |

### Небезопасные прямые ссылки на объекты (IDOR) — PortSwigger

| № | Название лабораторной | Сложность | Ссылка |
| --- | --- | --- | --- |
| 01 | Роль пользователя управляется параметром запроса | Новичок | [Открыть разбор](idor/01-role-cookie.ru.md) |
| 02 | ID пользователя управляется параметром запроса | Новичок | [Открыть разбор](idor/02-user-id-parameter.ru.md) |
| 03 | ID пользователя управляется параметром запроса, с непредсказуемыми ID | Новичок | [Открыть разбор](idor/03-user-id-guid.ru.md) |
| 04 | ID пользователя управляется параметром запроса, с утечкой данных в редиректе | Новичок | [Открыть разбор](idor/04-user-id-redirect-leak.ru.md) |
| 05 | ID пользователя управляется параметром запроса, с раскрытием пароля | Новичок | [Открыть разбор](idor/05-user-id-password-disclosure.ru.md) |
| 06 | Обход контроля доступа на основе HTTP-метода | Практик | [Открыть разбор](idor/06-method-based-access-control.ru.md) |

### Аутентификация — PortSwigger

| № | Название лабораторной | Сложность | Ссылка |
| --- | --- | --- | --- |
| 01 | Перебор имён пользователей по различающимся ответам | Новичок | [Открыть разбор](api-sec-auth/01-username-enumeration.md) |
| 02 | Простой обход 2FA | Новичок | [Открыть разбор](api-sec-auth/02-2fa-simple-bypass.md) |
| 03 | Брутфорс cookie «оставаться в системе» | Практик | [Открыть разбор](api-sec-auth/03-bruteforce-ip-block.md) |
| 04 | Обход 2FA с помощью брутфорса | Эксперт | [Открыть разбор](api-sec-auth/04-2fa-bruteforce.ru.md) |

---

**Дисклеймер:** Все атаки выполнялись в легальных, намеренно уязвимых окружениях, предоставленных PortSwigger Web Security Academy и Root-Me. Эти знания предназначены исключительно для образовательных целей и защиты.