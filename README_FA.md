# انضباط‌یار

فایل app.py و پوشه templates باید در ریشه مخزن و هم‌سطح باشند.

Build: `pip install -r requirements.txt`

Start: `gunicorn app:app`

برای نگهداری پایدار اطلاعات روی Render، PostgreSQL متصل و متغیر DATABASE_URL را تنظیم کنید؛ فایل‌سیستم سرویس رایگان پایدار نیست.
