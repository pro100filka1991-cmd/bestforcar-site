# n8n — воронка BestForCar

Импорт: n8n → Workflows → Import from File, по очереди 3 файла.

1. **1-zayavka-s-saita.json** — форма на сайте → Google Таблица «Заявки» → уведомление в Telegram → ответ сайту.
2. **2-ii-konsultant-sait.json** — чат на сайте → ИИ-консультант (Gemini) → ответ → журнал «Диалоги».
3. **3-telegram-bot.json** — клиент пишет боту → тот же консультант → ответ в Telegram → журнал.

Что подключить в n8n (Credentials): Google Sheets (OAuth), Telegram (токен бота от @BotFather), Google Gemini (API-ключ из aistudio.google.com).
В узле «Уведомить в Telegram» заменить ВСТАВИТЬ_CHAT_ID на свой chat id.

Таблица: https://docs.google.com/spreadsheets/d/1XGFmXwUbh9EfJjZvYsnb1JSHh1CPCcxyyf_EBGrTQ3A
n8n: https://n8n-production-a460bc81.up.railway.app
Тестовый сайт: https://pro100filka1991-cmd.github.io/bestforcar-site/test/
