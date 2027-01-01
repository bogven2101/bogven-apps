# Застосунки Богдана Венника (немедичні)

Медична астрологія, НУМЕРОЛОГІЯ, АНБ-модель, Господиня 365, Темний Бункер, Cyber Scanner.

Каталог: https://bogven2101.github.io/bogven-apps/apps/
Медичні застосунки: https://github.com/bogven2101/ekg-praktykum

## Перше налаштування
1. Settings → Secrets and variables → Actions: `KEYSTORE_BASE64` і `KEYSTORE_PASSWORD`. Ключ той самий, що в `ekg-praktykum`, інакше телефони не приймуть оновлень.
2. Settings → Pages → Source: GitHub Actions.
3. Actions → «Збірка Android і сайту» → Run workflow.

## Номери версій
Версія — `1.1.<номер збірки>`, внутрішній номер Android — 1000 + номер збірки. Так він завжди більший, ніж у старих випусків `1.0.x`. Не зменшувати.

## Cyber Scanner
`cyber/CyberScanner.apk` — готовий файл, підписаний власним ключем. Вихідного коду тут немає: щоб оновити, замініть файл новою версією.
