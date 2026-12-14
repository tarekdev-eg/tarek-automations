# tarek-automations / أتمتة طارق

مستودع الأتمتة بتاعي: سكريبتات صغيرة بتشتغل لوحدها على GitHub Actions، مجانًا ومن غير سيرفر.

My automations repository: small scripts that run on their own with GitHub Actions, free and with no server.

## إيه اللي بيشتغل هنا / What runs here

- `daily.yml` بيشتغل كل يوم الساعة 6 صباحًا بتوقيت UTC، يعني 8 صباحًا بتوقيت القاهرة. بيكتب التاريخ والوقت في `log.txt` وبيرفع التغيير على المستودع. وينفع تشغله بإيدك من تبويب Actions.
- `daily.yml` runs every day at 06:00 UTC (08:00 Cairo time). It appends the date and time to `log.txt` and commits it back. You can also run it by hand from the Actions tab.

## ليه / Why

مجاني بالكامل، من غير كارت ومن غير سيرفر. GitHub Actions بيقوم في الميعاد، ينفّذ المهمة، وينام تاني.

Free, with no card and no server. GitHub Actions wakes up on schedule, does the job, and goes back to sleep.
