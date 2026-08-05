# Моя Сцена❤️ — запись ведущих на канал

Система записи ведущих на эфиры канала «Моя Сцена» (BIGO LIVE, регион СНГ): страница регистрации, приём заявок, отбор по видео и автоматическая сборка расписания.

**[Русский](#русский) · [English](#english)**

---

## Русский

### Что это

Заменяет связку «форма в конструкторе + ручная сборка расписания». Ведущий выбирает свободные слоты и описывает выступление, заявка падает в Google-таблицу, проверяющий отсматривает видео и ставит статус — расписание собирается само.

### Из чего состоит

| Файл | Назначение |
|---|---|
| `index.html` | Страница записи для ведущих. Один файл, без сборки, выкладывается на любой статик-хостинг |
| `Code.gs` | Бэкенд: Google Apps Script, привязанный к таблице. Генерация слотов, приём заявок, сборка расписаний |
| `УСТАНОВКА.md` | Подробная пошаговая инструкция — читать при первой настройке |

Данные хранятся в одной Google-таблице. Никаких серверов, баз и платных сервисов.

### Как работает

```
index.html  ──POST──▶  Apps Script Web App  ──▶  Google Sheets
   (хостинг)              (/exec)                 Config / Slots / Registrations
        ◀──GET── слоты и свободные места ──         Schedule / Чистое расписание
```

Календарь не зашит в код. Пятницы месяца скрипт считает сам, темы и даты тематической недели вносятся в лист `Config`.

### Листы таблицы

- **Config** — всё, что меняется каждый месяц: месяц, темы пятниц, даты и таланты тематической недели, день ПК, длительность выступления, лимиты, категории.
- **Slots** — сгенерированная сетка слотов со счётчиком занятых мест.
- **Registrations** — заявки. Здесь проверяющий смотрит видео и ставит статус.
- **Schedule** — служебное расписание: все слоты, включая пустые, с пометками о конфликтах.
- **Чистое расписание** — готовая сетка эфиров по дням для публикации.
- **Dashboard** — сводка по месяцу.

### Быстрый старт

1. Создайте Google-таблицу → **Расширения → Apps Script** → вставьте `Code.gs`.
2. Обновите таблицу → меню **«Моя Сцена» → «1. Создать структуру таблицы»**.
3. Заполните лист `Config`: месяц, темы пятниц, даты тематической недели.
4. **«2. Пересобрать слоты»**.
5. **Deploy → New deployment → Web app**, доступ **Anyone** → скопируйте ссылку `/exec`.
6. Вставьте ссылку в `index.html` в строку `const API_URL = …`.
7. Выложите `index.html` на GitHub Pages, Netlify Drop или Cloudflare Pages.

Подробности каждого шага — в [УСТАНОВКА.md](УСТАНОВКА.md).

### Что заполняет ведущий

Четыре шага: данные (Bigo ID, ID агента, видео-интервью) → выбор слотов → категория и тема на каждый день → подтверждение. На один слот принимается не более трёх заявок, счётчик свободных мест виден сразу.

Числовой UID ведущий не вводит — скрипт достаёт его со страницы профиля на bigo.tv.

### Работа проверяющего

В листе `Registrations` открыть видео по ссылке и поставить статус:

- **Одобрено** — попадает в расписание, остальные заявки на слот уходят в «Резерв»;
- **Резерв** — запасной, место в слоте остаётся занятым;
- **Отклонено** — освобождает место, слот снова доступен для записи.

Дату, время и тему можно править прямо в таблице — расписания пересобираются автоматически и подсвечивают пересечения по времени.

### Ежемесячная рутина

Архивировать заявки → сменить `MONTH` → вписать новые даты тематической недели → «Пересобрать слоты» → вписать темы пятниц → «Пересобрать слоты» ещё раз → открыть запись. Код при этом не трогается.

### После правки `Code.gs`

Меню и триггеры подхватывают изменения сразу. Для страницы записи нужно передеплоить: **Deploy → Manage deployments → карандаш → Version: New version → Deploy**. Ссылка остаётся прежней.

---

## English

### What this is

A registration system for the «Моя Сцена» channel on BIGO LIVE (CIS region). Hosts book performance slots, submit an interview video, and the reviewer's approvals assemble the broadcast schedule automatically.

The interface is in Russian — it is built for Russian-speaking hosts.

### Files

| File | Purpose |
|---|---|
| `index.html` | Registration page. Single file, no build step, deploys to any static host |
| `Code.gs` | Backend: Google Apps Script bound to a spreadsheet. Slot generation, submissions, schedule assembly |
| `УСТАНОВКА.md` | Detailed setup guide, in Russian |

All data lives in one Google Spreadsheet. No servers, no database, no paid services.

### How it works

```
index.html  ──POST──▶  Apps Script Web App  ──▶  Google Sheets
  (static host)            (/exec)                Config / Slots / Registrations
        ◀──GET── slots and free seats ──          Schedule / Clean schedule
```

The calendar is not hardcoded. Fridays are derived from the configured month; theme-week dates and all topics are entered in the `Config` sheet.

### Spreadsheet tabs

- **Config** — everything that changes monthly: month, Friday topics, theme-week dates and talents, PC day, performance length, limits, categories.
- **Slots** — generated slot grid with a taken-seats counter.
- **Registrations** — submissions. The reviewer watches videos and sets statuses here.
- **Schedule** — working schedule: every slot including empty ones, with conflict flags.
- **Чистое расписание** (clean schedule) — publication-ready grid grouped by day.
- **Dashboard** — monthly summary.

### Quick start

1. Create a Google Spreadsheet → **Extensions → Apps Script** → paste `Code.gs`.
2. Reload the spreadsheet → menu **«Моя Сцена» → «1. Создать структуру таблицы»** (create structure).
3. Fill in the `Config` sheet: month, Friday topics, theme-week dates.
4. **«2. Пересобрать слоты»** (rebuild slots).
5. **Deploy → New deployment → Web app**, access **Anyone** → copy the `/exec` URL.
6. Paste it into `index.html` at `const API_URL = …`.
7. Publish `index.html` to GitHub Pages, Netlify Drop, or Cloudflare Pages.

Step-by-step details are in [УСТАНОВКА.md](УСТАНОВКА.md).

### Host flow

Four steps: details (Bigo ID, agent ID, interview video) → slot selection → category and topic per day → confirmation. Up to three applications per slot; remaining seats are shown live.

Hosts do not enter their numeric UID — the script pulls it from the bigo.tv profile page.

### Reviewer flow

In `Registrations`, open the video link and set a status:

- **Одобрено** (approved) — goes into the schedule; other applications for that slot move to reserve;
- **Резерв** (reserve) — backup; the seat stays taken;
- **Отклонено** (rejected) — frees the seat, the slot reopens for booking.

Date, time, and topic can be edited directly in the sheet — schedules rebuild automatically and highlight time overlaps.

### Monthly routine

Archive submissions → change `MONTH` → enter new theme-week dates → rebuild slots → fill in Friday topics → rebuild slots again → open registration. No code changes involved.

### After editing `Code.gs`

Menu items and triggers pick up changes immediately. The registration page needs a redeploy: **Deploy → Manage deployments → pencil → Version: New version → Deploy**. The URL stays the same.
