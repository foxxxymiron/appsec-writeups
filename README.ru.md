# AppSec Writeups & Labs

[English Version](README.md)

Этот репозиторий содержит мои практические отчеты (writeups) и решения для лабораторий по веб-безопасности, в основном с **PortSwigger Web Security Academy** и **Root-Me**.

Это часть моего самостоятельного учебного плана по AppSec. Цель репозитория — документировать прогресс, демонстрировать практические навыки поиска и эксплуатации уязвимостей, а также служить личной базой знаний.

## 🎯 Прогресс по роудмапу

- [x] **Этап 3:** Клиентская часть (HTML + CSS + JS) - *Завершено (репозиторий `appsec-messenger`)*
- [x] **Этап 4:** Flask Backend & Auth - *Завершено (репозиторий `appsec-messenger-flask`)*
- [x] **Этап 5:** SQLite Database & CRUD - *Завершено (репозиторий `appsec-messenger-flask`)*
- [x] **Этап 6:** SQL Injection (In-band / UNION) - *Завершено (папка `sql-injection/`)*
- [x] **Этап 7:** Blind SQL Injection (Time, Boolean, Error) - *Завершено (папка `blind-sql-injection/`)*
- [x] **Этап 8:** Cross-Site Scripting (XSS) - *Завершено (папка `xss/`)*
- [x] **Этап 9:** DOM-based XSS - *Завершено (папка `dom-xss/`)*
- [x] **Этап 10:** Cross-Site Request Forgery (CSRF) - *Завершено (папка `csrf/`)*
- [x] **Этап 11:** Server-Side Request Forgery (SSRF) - *Завершено (папка `ssrf/`)*
- [x] **Этап 12:** Уязвимости бизнес-логики - *Завершено (папка `blv/`)*
- [x] **Этап 13:** Path Traversal - *Завершено (папка `dt/`)*
- [x] **Этап 14:** File Inclusion (LFI) - *Завершено (папка `lfi/`)*
- [x] **Этап 15:** Clickjacking (UI Redressing) - *Завершено (папка `clickjacking/`)*
- [x] **Этап 16:** XML External Entity (XXE) - *Завершено (папка `xxe/`)*
- [x] **Этап 17:** Race Condition - *Завершено (папка `rc/`)*
- [x] **Этап 18:** Insecure Direct Object Reference (IDOR) - *Завершено (папка `idor/`)*
- [ ] **Этап 19+:** File Upload и др. - *В процессе*

## 🛠 Продемонстрированные навыки

- **SQL-инъекции (SQLi):** UNION-атаки, обход авторизации, эксфильтрация данных.
- **Слепые SQL-инъекции (Blind SQLi):** Вывод данных на основе времени (Time-based), логики (Boolean-based) и ошибок (Error-based). Автоматизация через Python-скрипты.
- **Cross-Site Scripting (XSS):** Отраженный, Сохраненный, DOM-based. Разрыв контекста, обход HTML-кодирования, jQuery-стоки (sinks).
- **Cross-Site Request Forgery (CSRF):** Обход отсутствующих защит, трюки с переопределением методов, уязвимости токенов сессий, обходы SameSite/Referer.
- **Server-Side Request Forgery (SSRF):** Сканирование внутренних сетей, обход черных и белых списков, эксплуатация открытых перенаправлений.
- **Уязвимости бизнес-логики:** Подмена цен, отрицательные количества, обход этапов оформления заказа, бесконечные деньги.
- **Path Traversal:** Обход фильтров через абсолютные пути, нерекурсивное удаление, URL-кодирование, проверка префикса и нулевые байты.
- **Local File Inclusion (LFI):** Обход ограничений `open_basedir`, двойное URL-кодирование для обхода фильтров, PHP-обертки (`zip://`, `php://`, `data://`) для чтения файлов и выполнения кода через цепочки загрузки файлов.
- **XML External Entity (XXE):** Эксплуатация разрешения внешних сущностей для чтения локальных файлов (`/etc/passwd`), выполнения SSRF против внутренних сервисов (например, метаданные облака `169.254.169.254`), слепой OOB-эксфильтрации через вредоносные внешние DTD и обхода ограничений DTD с помощью `XInclude` в SVG. Защита через `defusedxml`, `lxml` (`resolve_entities=False`, `no_network=True`).
- **Clickjacking (UI Redressing):** Обход CSRF-токенов через наложение iframe, манипуляция предзаполненными формами, обход frame-buster скриптов (`sandbox`), объединение кликджекинга с DOM-based XSS, многошаговые атаки.
- **Race Condition:** Эксплуатация TOCTOU-уязвимостей в применении купонов, ограничениях скорости входа, перезаписи одного эндпоинта и многоэндпоинтных сценариях.
- **Insecure Direct Object Reference (IDOR):** Горизонтальное и вертикальное повышение привилегий через клиентские ID, куки ролей, утечку данных в редиректах, раскрытие паролей и обход контроля доступа на основе HTTP-методов.
- *В планах: File Upload и др.*

## 📂 Структура репозитория

```text
appsec-writeups/
├── sql-injection/            # Отчеты по In-band SQLi
│   ├── screenshots/
│   └── 01-where-clause.md ...
├── blind-sql-injection/      # Отчеты по слепым SQLi (Inferential)
│   ├── screenshots/
│   ├── scripts/              # Скрипты для автоматизации эксплуатации
│   ├── 01-blind-time-retrieval.md
│   └── ...
├── xss/                      # Отчеты по Cross-Site Scripting (Reflected / Stored)
│   ├── screenshots/
│   ├── 01-reflected-xss.md
│   ├── 02-stored-xss.md
│   ├── 03-dom-xss.md
│   └── 04-attribute-xss.md
├── dom-xss/                  # Отчеты по DOM-based XSS
│   ├── screenshots/
│   ├── 01-dom-innerhtml.md
│   ├── 02-dom-jquery.md
│   ├── 03-dom-jquery-selector.md
│   └── 04-document-write-select.md
├── csrf/                     # Отчеты по CSRF
│   ├── screenshots/
│   ├── 01-csrf-no-defenses.md
│   ├── 02-csrf-method-override.md
│   ├── 03-csrf-token-session.md
│   ├── 04-csrf-samesite-lax.md
│   └── 05-csrf-referer-validation.md
├── ssrf/                     # Отчеты по SSRF
│   ├── screenshots/
│   ├── 01-basic-ssrf-local.md
│   ├── 02-basic-ssrf-backend.md
│   ├── 03-ssrf-blacklist.md
│   ├── 04-ssrf-open-redirect.md
│   └── 05-ssrf-whitelist.md
├── blv/                      # Отчеты по уязвимостям бизнес-логики
│   ├── screenshots/
│   ├── 01-excessive-trust.md
│   ├── 02-high-level-logic.md
│   ├── 03-workflow-validation.md
│   └── 04-infinite-money.md
├── dt/                       # Отчеты по Path Traversal
│   ├── screenshots/
│   ├── 01-simple-case.md
│   ├── 02-absolute-path.md
│   ├── 03-prefix-validation.md
│   ├── 04-non-recursive.md
│   ├── 05-url-decode.md
│   └── 06-null-byte.md
├── lfi/                      # Отчеты по Local File Inclusion (Root-Me)
│   ├── screenshots/
│   ├── 01-lfi.md
│   ├── 01-lfi.ru.md
│   ├── 02-lfi-double-encoding.md
│   ├── 02-lfi-double-encoding.ru.md
│   ├── 03-lfi-wrappers.md
│   └── 03-lfi-wrappers.ru.md
├── clickjacking/             # Отчеты по Clickjacking (PortSwigger)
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
├── xxe/                      # Отчеты по XML External Entity (PortSwigger)
│   ├── screenshots/
│   ├── 01-xxe-external-entity.md
│   ├── 02-xxe-ssrf.md
│   ├── 03-xxe-blind-oob-dtd.md
│   └── 04-xxe-svg-xinclude.md
├── rc/                       # Отчеты по Race Condition (PortSwigger)
│   ├── screenshots/
│   ├── 01-limit-overrun.md
│   ├── 01-limit-overrun.ru.md
│   ├── 02-rate-limit-bypass.md
│   ├── 02-rate-limit-bypass.ru.md
│   ├── 03-single-endpoint.md
│   └── 04-multi-endpoint.md
├── idor/                     # Отчеты по IDOR (PortSwigger)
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
└── README.md
```

## 📝 Методология

Для каждой лаборатории отчет имеет стандартную структуру:

1. **Анализ уязвимости:** Понимание корневой причины и уязвимого кода.
2. **Шаги эксплуатации:** Точные пейлоады и логика их работы.
3. **Доказательства (PoC):** Скриншоты, демонстрирующие успешную атаку.
4. **Меры защиты (Mitigation):** Как уязвимость должна быть исправлена в исходном коде.

## 📚 Индекс лабораторий

### SQL-инъекции (In-band)
| # | Название | Сложность | Ссылка |
|---|---|---|---|
| 01 | SQL injection in WHERE clause (Hidden Data) | Apprentice | [View Writeup](sql-injection/01-where-clause.md) |
| 02 | Login Bypass | Apprentice | [View Writeup](sql-injection/02-login-bypass.md) |
| 03 | Determining the number of columns | Practitioner | [View Writeup](sql-injection/03-union-columns.md) |
| 04 | Finding a column containing text | Practitioner | [View Writeup](sql-injection/04-union-find-text.md) |
| 05 | Retrieving data from other tables | Practitioner | [View Writeup](sql-injection/05-union-retrieve-data.md) |
| 06 | Retrieving multiple values in a single column | Practitioner | [View Writeup](sql-injection/06-union-single-column.md) |

### Слепые SQL-инъекции (Inferential)
| # | Название | Сложность | Ссылка |
|---|---|---|---|
| 01 | Time delays and information retrieval | Practitioner | [View Writeup](blind-sql-injection/01-blind-time-retrieval.md) |
| 02 | Conditional responses (Boolean-based) | Practitioner | [View Writeup](blind-sql-injection/02-blind-boolean.md) |
| 03 | Conditional errors (Error-based) | Practitioner | [View Writeup](blind-sql-injection/03-blind-error.md) |
| 04 | Full Database Dump (Automation) | Custom | [View Writeup](blind-sql-injection/04-full-db-dump.md) |
| 05 | Protection Methods Comparison | Theory | [View Writeup](blind-sql-injection/05-protection-methods.md) |

### Cross-Site Scripting (XSS)
| # | Название | Сложность | Ссылка |
|---|---|---|---|
| 01 | Reflected XSS into HTML context | Apprentice | [View Writeup](xss/01-reflected-xss.md) |
| 02 | Stored XSS into HTML context | Apprentice | [View Writeup](xss/02-stored-xss.md) |
| 03 | DOM XSS in document.write sink | Apprentice | [View Writeup](xss/03-dom-xss.md) |
| 04 | Reflected XSS into attribute | Practitioner | [View Writeup](xss/04-attribute-xss.md) |

### DOM-based XSS
| # | Название | Сложность | Ссылка |
|---|---|---|---|
| 01 | DOM XSS in innerHTML sink using source location.search | Apprentice | [View Writeup](dom-xss/01-dom-innerhtml.md) |
| 02 | DOM XSS in jQuery anchor href attribute sink using location.search source | Apprentice | [View Writeup](dom-xss/02-dom-jquery.md) |
| 03 | DOM XSS in jQuery selector sink using a hashchange event | Apprentice | [View Writeup](dom-xss/03-dom-jquery-selector.md) |
| 04 | DOM XSS in document.write sink using source location.search inside a select element | Practitioner | [View Writeup](dom-xss/04-document-write-select.md) |

### Cross-Site Request Forgery (CSRF)
| # | Название | Сложность | Ссылка |
|---|---|---|---|
| 01 | CSRF vulnerability with no defenses | Apprentice | [View Writeup](csrf/01-csrf-no-defenses.md) |
| 02 | CSRF where token validation depends on request method | Practitioner | [View Writeup](csrf/02-csrf-method-override.md) |
| 03 | CSRF where token is not tied to user session | Practitioner | [View Writeup](csrf/03-csrf-token-session.md) |
| 04 | SameSite Lax bypass via method override | Practitioner | [View Writeup](csrf/04-csrf-samesite-lax.md) |
| 05 | CSRF where Referer validation depends on header being present | Practitioner | [View Writeup](csrf/05-csrf-referer-validation.md) |

### Server-Side Request Forgery (SSRF)
| # | Название | Сложность | Ссылка |
|---|---|---|---|
| 01 | Basic SSRF against the local server | Apprentice | [View Writeup](ssrf/01-basic-ssrf-local.md) |
| 02 | Basic SSRF against another back-end system | Apprentice | [View Writeup](ssrf/02-basic-ssrf-backend.md) |
| 03 | SSRF with blacklist-based input filter | Practitioner | [View Writeup](ssrf/03-ssrf-blacklist.md) |
| 04 | SSRF with filter bypass via open redirection vulnerability | Practitioner | [View Writeup](ssrf/04-ssrf-open-redirect.md) |
| 05 | SSRF with whitelist-based input filter | Expert | [View Writeup](ssrf/05-ssrf-whitelist.md) |

### Уязвимости бизнес-логики (Business Logic)
| # | Название | Сложность | Ссылка |
|---|---|---|---|
| 01 | Excessive trust in client-side controls | Apprentice | [View Writeup](blv/01-excessive-trust.md) |
| 02 | High-level logic vulnerability | Apprentice | [View Writeup](blv/02-high-level-logic.md) |
| 03 | Insufficient workflow validation | Practitioner | [View Writeup](blv/03-workflow-validation.md) |
| 04 | Infinite money logic flaw | Practitioner | [View Writeup](blv/04-infinite-money.md) |

### Path Traversal
| # | Название | Сложность | Ссылка |
|---|---|---|---|
| 01 | File path traversal, simple case | Apprentice | [View Writeup](dt/01-simple-case.md) |
| 02 | File path traversal, traversal sequences blocked with absolute path bypass | Practitioner | [View Writeup](dt/02-absolute-path.md) |
| 03 | File path traversal, validation of start of path | Practitioner | [View Writeup](dt/03-prefix-validation.md) |
| 04 | File path traversal, traversal sequences stripped non-recursively | Practitioner | [View Writeup](dt/04-non-recursive.md) |
| 05 | File path traversal, traversal sequences stripped with superfluous URL-decode | Practitioner | [View Writeup](dt/05-url-decode.md) |
| 06 | File path traversal, validation of file extension with null byte bypass | Practitioner | [View Writeup](dt/06-null-byte.md) |

### Local File Inclusion (LFI) — Root-Me
| # | Название | Сложность | Ссылка |
|---|---|---|---|
| 01 | Local File Inclusion (open_basedir bypass) | 30 pts | [View Writeup](lfi/01-lfi.md) |
| 02 | Local File Inclusion - Double Encoding | 30 pts | [View Writeup](lfi/02-lfi-double-encoding.md) |
| 03 | Local File Inclusion - Wrappers (zip://) | 40 pts | [View Writeup](lfi/03-lfi-wrappers.md) |

### XML External Entity (XXE) — PortSwigger
| # | Название | Сложность | Ссылка |
|---|---|---|---|
| 01 | Exploiting XXE to retrieve files | Apprentice | [View Writeup](xxe/01-xxe-external-entity.md) |
| 02 | Exploiting XXE to perform SSRF attacks | Practitioner | [View Writeup](xxe/02-xxe-ssrf.md) |
| 03 | Exploiting blind XXE using OOB DTD | Practitioner | [View Writeup](xxe/03-xxe-blind-oob-dtd.md) |
| 04 | Exploiting XXE via SVG XInclude | Practitioner | [View Writeup](xxe/04-xxe-svg-xinclude.md) |

### Clickjacking (UI Redressing) — PortSwigger
| # | Название | Сложность | Ссылка |
|---|---|---|---|
| 01 | Basic clickjacking with CSRF token protection | Practitioner | [View Writeup](clickjacking/01-basic-clickjacking-csrf.md) |
| 02 | Clickjacking with form input data prefilled from a URL parameter | Practitioner | [View Writeup](clickjacking/02-clickjacking-prefilled.md) |
| 03 | Clickjacking with a frame buster script | Practitioner | [View Writeup](clickjacking/03-clickjacking-frame-buster.md) |
| 04 | Exploiting clickjacking vulnerability to trigger DOM-based XSS | Practitioner | [View Writeup](clickjacking/04-clickjacking-dom-xss.md) |
| 05 | Multistep clickjacking | Practitioner | [View Writeup](clickjacking/05-multistep-clickjacking.md) |

### Race Condition — PortSwigger
| # | Название | Сложность | Ссылка |
|---|---|---|---|
| 01 | Limit overrun race conditions | Practitioner | [View Writeup](rc/01-limit-overrun.md) |
| 02 | Bypassing rate limits via race conditions | Practitioner | [View Writeup](rc/02-rate-limit-bypass.md) |
| 03 | Single-endpoint race conditions | Practitioner | [View Writeup](rc/03-single-endpoint.md) |
| 04 | Multi-endpoint race conditions | Practitioner | [View Writeup](rc/04-multi-endpoint.md) |

### Insecure Direct Object Reference (IDOR) — PortSwigger
| # | Название | Сложность | Ссылка |
|---|---|---|---|
| 01 | User role controlled by request parameter | Apprentice | [View Writeup](idor/01-role-cookie.md) |
| 02 | User ID controlled by request parameter | Apprentice | [View Writeup](idor/02-user-id-parameter.md) |
| 03 | User ID controlled by request parameter, with unpredictable user IDs | Apprentice | [View Writeup](idor/03-user-id-guid.md) |
| 04 | User ID controlled by request parameter with data leakage in redirect | Apprentice | [View Writeup](idor/04-user-id-redirect-leak.md) |
| 05 | User ID controlled by request parameter with password disclosure | Apprentice | [View Writeup](idor/05-user-id-password-disclosure.md) |
| 06 | Method-based access control can be circumvented | Practitioner | [View Writeup](idor/06-method-based-access-control.md) |

---

*Отказ от ответственности: Все атаки проводились на легальных, намеренно уязвимых средах, предоставленных PortSwigger Web Security Academy и Root-Me. Эти знания предназначены исключительно для образовательных и защитных целей.*