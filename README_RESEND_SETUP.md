# Resend Configuration - Step-by-Step Guide

## Что такое Resend?

**Resend** — это современный email API для разработчиков. Альтернатива SendGrid, Mailgun, AWS SES.

**Почему Resend?**
- ✅ Простая интеграция (один API key)
- ✅ Красивый dashboard для мониторинга
- ✅ **100 emails/day бесплатно** (достаточно для MVP)
- ✅ Поддержка кастомных доменов
- ✅ Отличная доставляемость (высокий Sender Score)

---

## Шаг 1: Создание аккаунта Resend

### 1.1 Регистрация

1. Перейди на **https://resend.com**
2. Нажми **"Sign Up"** (регистрация через GitHub/Google или email)
3. Подтверди email

**Время:** 2 минуты

---

### 1.2 Создание API Key

1. После входа перейди в **API Keys**: https://resend.com/api-keys
2. Нажми **"Create API Key"**
3. Введи название ключа: `NAVMOPO-YAGRO61 Production`
4. **Permissions:** `Full Access` (для отправки email)
5. Нажми **"Create"**
6. **ВАЖНО:** Скопируй API key в безопасное место. Он показывается **только один раз**.

**Формат ключа:**
```
re_AbCdEfGh123456789_XXXXXXXXXXXXXXXXXXXXXXXX
```

**Время:** 1 минута

---

## Шаг 2: Установка API Key в Supabase

### 2.1 Установить Supabase CLI (если ещё не установлено)

```bash
npm install -g supabase
```

**Проверка установки:**
```bash
supabase --version
```

Должно показать: `1.x.x` (любая версия 1.x или выше)

---

### 2.2 Авторизация в Supabase

```bash
supabase login
```

Откроется браузер для авторизации. Подтверди вход.

**Если браузер не открылся:**
```bash
supabase login --token YOUR_ACCESS_TOKEN
```

Access Token можно получить тут: https://app.supabase.com/account/tokens

---

### 2.3 Связать проект с Supabase

```bash
supabase link --project-ref YOUR_PROJECT_REF
```

**Где взять PROJECT_REF?**

1. Открой Supabase Dashboard: https://app.supabase.com
2. Выбери свой проект
3. В URL будет: `https://app.supabase.com/project/YOUR_PROJECT_REF`
4. Скопируй `YOUR_PROJECT_REF` (это короткий ID вроде `abcdefgh`)

**Альтернативно:**
```bash
# Показать список всех проектов
supabase projects list

# Выбрать проект интерактивно
supabase link
```

---

### 2.4 Установить Resend API Key как Secret

```bash
supabase secrets set RESEND_API_KEY=re_твой_ключ_сюда
```

**Пример:**
```bash
supabase secrets set RESEND_API_KEY=re_AbCdEfGh123456789_XXXXXXXXXXXXXXXXXXXXXXXX
```

**Проверка:**
```bash
supabase secrets list
```

Должно показать:
```
┌───────────────┬─────────────────────────────┐
│ NAME          │ VALUE                       │
├───────────────┼─────────────────────────────┤
│ RESEND_API_KEY│ re_AbCd... (hidden)         │
└───────────────┴─────────────────────────────┘
```

---

## Шаг 3: Деплой Edge Function

### 3.1 Задеплоить функцию send-email

```bash
supabase functions deploy send-email
```

**Что происходит:**
- Код из `supabase/functions/send-email/index.ts` загружается на Supabase
- Функция становится доступна по URL: `https://YOUR_PROJECT_REF.supabase.co/functions/v1/send-email`
- RESEND_API_KEY автоматически инжектится в окружение

**Ожидаемый output:**
```
Deploying function send-email (project ref: YOUR_PROJECT_REF)
  → Function deployed successfully
  → URL: https://YOUR_PROJECT_REF.supabase.co/functions/v1/send-email
```

---

### 3.2 Проверить логи функции

```bash
supabase functions logs send-email --tail
```

Эта команда покажет **real-time логи** Edge Function. Оставь терминал открытым.

---

## Шаг 4: Тестирование Email Отправки

### 4.1 Тест через cURL (из терминала)

**Тест 1: Callback Request (заявка на звонок)**

```bash
curl -X POST "https://YOUR_PROJECT_REF.supabase.co/functions/v1/send-email" \
  -H "Authorization: Bearer YOUR_ANON_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "callback",
    "data": {
      "name": "Иван Иванов",
      "phone": "+7 (999) 123-45-67",
      "time": "morning"
    }
  }'
```

**Замени:**
- `YOUR_PROJECT_REF` → твой project ref (из шага 2.3)
- `YOUR_ANON_KEY` → anon key из `.env` файла (переменная `VITE_SUPABASE_ANON_KEY`)

**Ожидаемый ответ:**
```json
{
  "success": true,
  "emailId": "re_abc123...",
  "autoReplyEmail": null
}
```

Если `success: true` — письмо отправлено на **yagro61@mail.ru**. Проверь почту.

---

**Тест 2: Contact Request с auto-reply (заявка на выезд)**

```bash
curl -X POST "https://YOUR_PROJECT_REF.supabase.co/functions/v1/send-email" \
  -H "Authorization: Bearer YOUR_ANON_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "contact",
    "data": {
      "name": "Пётр Петров",
      "phone": "+7 (999) 987-65-43",
      "email": "test@example.com",
      "region": "Москва и МО",
      "systems": ["at2-plus", "ah2"],
      "message": "Интересует покупка и установка"
    }
  }'
```

**Ожидаемый ответ:**
```json
{
  "success": true,
  "emailId": "re_admin123...",
  "autoReplyEmail": "re_user456..."
}
```

**Что проверить:**
- ✅ Письмо на **yagro61@mail.ru** (admin notification)
- ✅ Письмо на **test@example.com** (auto-reply пользователю)

---

### 4.2 Проверка в Resend Dashboard

1. Перейди: https://resend.com/emails
2. Увидишь список всех отправленных email:
   - **Subject:** "🔔 Новая заявка на звонок от Иван Иванов"
   - **To:** yagro61@mail.ru
   - **Status:** Delivered / Queued / Failed

**Если статус "Failed":**
- Кликни на email → увидишь причину ошибки
- Частые проблемы:
  - ❌ Неверный API key
  - ❌ Email не верифицирован (если используешь кастомный домен)
  - ❌ Превышен дневной лимит (100 emails для free tier)

---

## Шаг 5: Настройка Кастомного Домена (Опционально, но Рекомендуется)

### Зачем нужен кастомный домен?

**Текущее состояние:**
- Email отправляется от `noreply@navmopo-yagro61.ru`
- Но домен **НЕ верифицирован** в Resend
- Resend **временно использует** свой тестовый домен `onboarding@resend.dev`
- Письма могут попадать в спам

**После верификации домена:**
- ✅ Email отправляется от **твоего домена** (выглядит профессионально)
- ✅ Меньше вероятность попадания в спам
- ✅ Лучший Sender Score (репутация отправителя)
- ✅ Брендинг: пользователь видит **@navmopo-yagro61.ru** в письме

---

### 5.1 Добавить домен в Resend

1. Перейди: https://resend.com/domains
2. Нажми **"Add Domain"**
3. Введи: `navmopo-yagro61.ru` (без `https://`, без `www`)
4. Нажми **"Add"**

Resend покажет **3 DNS записи**, которые нужно добавить.

---

### 5.2 Добавить DNS-записи в панели управления доменом

**Где добавлять DNS-записи?**
- Reg.ru, Timeweb, Cloudflare, GoDaddy — где бы ни был куплен домен

**DNS-записи (пример, значения будут другие):**

#### Запись 1: SPF (Sender Policy Framework)
```
Type: TXT
Name: @
Value: v=spf1 include:_spf.resend.com ~all
TTL: 3600
```

#### Запись 2: DKIM (DomainKeys Identified Mail)
```
Type: TXT
Name: resend._domainkey
Value: p=MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQ... (длинное значение)
TTL: 3600
```

#### Запись 3: DKIM #2 (backup key)
```
Type: TXT
Name: resend2._domainkey
Value: p=MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQ... (другое значение)
TTL: 3600
```

#### Запись 4: DMARC (Domain-based Message Authentication)
```
Type: TXT
Name: _dmarc
Value: v=DMARC1; p=none; rua=mailto:yagro61@mail.ru
TTL: 3600
```

**Важно:**
- Копируй значения **точно** из Resend Dashboard (они уникальны для каждого домена)
- TTL можно ставить от 300 до 86400 (не критично)

---

### 5.3 Дождаться верификации

**Время распространения DNS:** 5-60 минут (зависит от провайдера)

**Проверка:**
1. В Resend Dashboard домен должен стать **"Verified"** (зелёная галочка)
2. Если через час статус "Pending" — нажми **"Verify Now"** вручную

**Проверка DNS через терминал:**
```bash
# Проверка SPF
dig TXT navmopo-yagro61.ru +short

# Проверка DKIM
dig TXT resend._domainkey.navmopo-yagro61.ru +short
```

Должны показать значения, которые ты добавил.

---

### 5.4 Обновить Edge Function (если нужно)

**Текущий код (строка 185):**
```typescript
from: 'NAVMOPO-YAGRO61 <noreply@navmopo-yagro61.ru>',
```

Это уже правильно! **Ничего менять не нужно.**

После верификации домена письма будут отправляться с **твоего домена**.

---

## Шаг 6: Проверка в Production (через сайт)

### 6.1 Тестирование Callback Modal

1. Открой свой сайт: `https://navmopo-yagro61.ru` (или dev URL)
2. Нажми **"Заказать звонок"** (зелёная кнопка в header)
3. Заполни форму:
   - Имя: Тестовый Пользователь
   - Телефон: +7 (999) 111-22-33
   - Время: Утро
4. Нажми **"Отправить"**
5. Должно появиться **"✅ Заявка отправлена!"**

**Проверка:**
- ✅ Email пришёл на **yagro61@mail.ru** с темой "🔔 Новая заявка на звонок от Тестовый Пользователь"

---

### 6.2 Тестирование Contact Form

1. Открой страницу **"Контакты"**: `/contact`
2. Заполни форму "Закажите выезд специалиста":
   - Имя: Иван
   - Телефон: +7 (999) 888-77-66
   - Email: **твой_реальный_email@example.com** (чтобы получить auto-reply)
   - Регион: Москва
   - Системы: выбери AT2 Plus, AH2
   - Сообщение: Хочу установить системы на 500 га
3. Нажми **"Отправить заявку"**

**Проверка:**
- ✅ Admin email на **yagro61@mail.ru** (детали заявки)
- ✅ Auto-reply на **твой_email** (подтверждение приёма заявки)

---

## Troubleshooting (Решение проблем)

### ❌ Проблема 1: "RESEND_API_KEY is not defined"

**Причина:** API key не установлен в Supabase secrets.

**Решение:**
```bash
supabase secrets set RESEND_API_KEY=re_твой_ключ
supabase functions deploy send-email
```

---

### ❌ Проблема 2: "401 Unauthorized" от Resend

**Причина:** Неверный API key или ключ не имеет прав.

**Решение:**
1. Проверь, что ключ скопирован правильно (без пробелов)
2. Создай новый API key с **Full Access**
3. Обнови secret:
```bash
supabase secrets set RESEND_API_KEY=re_новый_ключ
supabase functions deploy send-email
```

---

### ❌ Проблема 3: "Domain not verified"

**Причина:** Домен `navmopo-yagro61.ru` не верифицирован в Resend.

**Временное решение (для тестирования):**

Измени `from` в Edge Function на тестовый домен:
```typescript
from: 'NAVMOPO-YAGRO61 <onboarding@resend.dev>',
```

Redeploy:
```bash
supabase functions deploy send-email
```

**Постоянное решение:**
- Верифицируй домен (Шаг 5)

---

### ❌ Проблема 4: Письма не приходят

**Диагностика:**

1. **Проверь Resend Dashboard:**
   - https://resend.com/emails
   - Если email есть в списке со статусом "Delivered" — письмо отправлено
   - Проверь папку **Спам** в почте

2. **Проверь Edge Function Logs:**
```bash
supabase functions logs send-email --tail
```
   - Если видишь ошибки — они подскажут причину

3. **Проверь квоту:**
   - Free tier: 100 emails/day
   - Если превышен лимит — upgrade план в Resend

---

### ❌ Проблема 5: CORS ошибка в браузере

**Причина:** Неверный `VITE_SUPABASE_URL` в `.env`.

**Решение:**
1. Открой `.env` файл
2. Проверь, что `VITE_SUPABASE_URL` совпадает с project URL:
```bash
VITE_SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
```
3. Перезапусти dev server:
```bash
npm run dev
```

---

## Мониторинг и Аналитика

### Просмотр всех email в Resend

**Dashboard:** https://resend.com/emails

Показывает:
- Дата/время отправки
- От кого / кому
- Subject
- Статус: Delivered, Queued, Failed, Bounced
- Open Rate (если включить tracking)

---

### Real-time логи Edge Function

```bash
supabase functions logs send-email --tail
```

Показывает:
- Входящие запросы
- Ошибки (если есть)
- Response от Resend API
- Auto-reply статус

---

### Проверка квоты в Resend

1. Открой: https://resend.com/overview
2. Увидишь:
   - **Emails sent today:** 15 / 100
   - **Emails sent this month:** 450 / 3000

Если приближаешься к лимиту — upgrade на платный план ($20/month за 50,000 emails).

---

## Стоимость (Cost Breakdown)

### Free Tier (текущий план)

- **100 emails/day** (3,000/month)
- Unlimited domains
- API access
- Email logs (30 дней)

**Подходит для:** MVP, landing page с ~10-20 заявками/день

---

### Paid Plan (если понадобится)

**Pro Plan: $20/month**
- **50,000 emails/month**
- Priority support
- Custom SMTP
- Webhooks

**Когда upgrade?**
- Если заявок > 50/день
- Если нужны webhooks для интеграции с CRM
- Если нужна более детальная аналитика

---

## Следующие Шаги

Теперь email-система **полностью работает**. Что дальше?

### Опции для расширения:

1. **Telegram-уведомления:**
   - Каждая новая заявка → сообщение в Telegram
   - Можно добавить кнопки "Связался" / "Завершено"

2. **Google Sheets интеграция:**
   - Автоматически записывать заявки в Google Spreadsheet
   - Простая CRM без базы данных

3. **Email-аналитика:**
   - Включить Open Tracking в Resend
   - Смотреть, сколько пользователей открывают auto-reply письма

4. **A/B тестирование email-шаблонов:**
   - Тестировать разные версии auto-reply (другой текст, CTA)
   - Мерить conversion rate

---

## Контрольный Чек-лист

Перед запуском в production проверь:

- [ ] Resend аккаунт создан
- [ ] API key скопирован и сохранён в безопасном месте
- [ ] `supabase secrets set RESEND_API_KEY=...` выполнена
- [ ] `supabase functions deploy send-email` выполнена успешно
- [ ] Тест через cURL успешен (письмо пришло)
- [ ] Тест через сайт успешен (обе формы работают)
- [ ] Домен `navmopo-yagro61.ru` верифицирован в Resend (опционально, но рекомендуется)
- [ ] DNS-записи добавлены (SPF, DKIM, DMARC)
- [ ] Auto-reply письма приходят пользователям
- [ ] Письма **не попадают в спам** (проверь Inbox Placement)

---

## Полезные Ссылки

- **Resend Dashboard:** https://resend.com
- **Resend Documentation:** https://resend.com/docs
- **Supabase Dashboard:** https://app.supabase.com
- **Supabase Edge Functions Docs:** https://supabase.com/docs/guides/functions
- **DNS Checker (проверка DNS):** https://dnschecker.org

---

**Система готова к production!** 🚀
