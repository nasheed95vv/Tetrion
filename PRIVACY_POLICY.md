# Политика конфиденциальности

Дата последнего обновления: 27 декабря 2026 года

Эта политика описывает, какие данные обрабатывает мобильная игра «TETRION INFINITI» (далее — «Игра») для Android и сторонний рекламный SDK, встроенный в Игру. Рабочее название Игры может быть изменено до публикации; политика относится к приложению с идентификатором пакета com.studiaislam.blocksinfinite.

## 1. Кто отвечает за Игру

Разработчик: Studia ISLAM.
Контакт для вопросов о данных: ra1111vvhh@gmail.com.

## 2. Коротко

- Регистрация и аккаунт не нужны. Игра не просит имя, телефон, e-mail или другие контактные данные.
- Прогресс хранится только на вашем устройстве. Разработчик не получает его и не имеет собственного сервера.
- При первом запуске Игра спрашивает, вам меньше 13 лет или 13 и больше. Сохраняется только эта группа и только на вашем устройстве, точный возраст не запрашивается и не хранится. Для пользователей младше 13 лет вся реклама отключена, а рекламный SDK не запускается.
- Пользователям 13 лет и старше Игра показывает рекламу через Yandex Mobile Ads SDK (ООО «Яндекс»). Этот SDK обрабатывает технические данные устройства, как описано в разделе 4. Игра не запрашивает рекламный идентификатор (разрешение AD_ID).
- Игра не запрашивает доступ к геолокации, контактам, SMS, камере, микрофону, фото и файлам.

## 3. Данные, которые Игра хранит на устройстве

Игра сохраняет локально (база данных Room, файлы настроек DataStore и файл незавершённой партии):

- настройки (звук, управление, графика, язык, выбранное оформление);
- возрастная группа (младше 13 / 13 и больше) — только группа, без точного возраста и даты рождения;
- необязательное имя игрока, если вы его ввели (оно не покидает устройство);
- монеты, опыт, уровень игрока, купленные за игровые монеты предметы;
- результаты партий и статистику (счёт, линии, уровень, длительность, режим, дата);
- достижения, задания, прогресс карты, ежедневные бонусы и испытания;
- незавершённую партию;
- служебные отметки внутренних часов (защита ежедневных наград от перевода даты);
- прогресс рекламных наград и срок действия привилегии «Без обычной рекламы», а также служебные идентификаторы подтверждённых наград (случайные значения, защищающие от повторной выдачи).

Эти данные не передаются разработчику. Игра работает без сервера.

Резервная копия в файл. Если вы используете «Резервная копия прогресса», Игра записывает перечисленные выше игровые данные (без рекламных данных) в файл, который вы сами выбираете в системном диалоге. Где хранится этот файл и кому вы его передаёте, решаете вы; разработчик к нему доступа не имеет.

Кроме того, данные могут попасть в резервную копию Android, если вы её включили (Google Backup / перенос на новое устройство); такие копии регулируются настройками вашего устройства и политикой Google.

Сроки хранения: данные хранятся, пока Игра установлена. Они удаляются при удалении Игры или очистке её данных в настройках Android. Служебные идентификаторы наград и устаревшие задания автоматически удаляются по мере обновления.

## 4. Реклама: Yandex Mobile Ads SDK

Реклама и рекламный SDK доступны только тем, кто при первом запуске подтвердил, что ему 13 лет или больше. Пока вопрос не отвечен, SDK не запускается, а для пользователей младше 13 лет не запускается никогда: запросы рекламы не отправляются, данные рекламной сети не передаются. Для пользователей 13+ SDK запускается с выключенным возрастным ограничением.

Игра использует Yandex Mobile Ads SDK для показа:

- рекламы с наградой — только по вашему нажатию (продолжение партии, монеты, временный доступ к испытанию, привилегия «Без обычной рекламы»);
- полноэкранной рекламы (interstitial) — редко, между партиями, с ограничением частоты.

Баннерная реклама не используется.

Рекламный идентификатор. Игра не запрашивает рекламный идентификатор: разрешение com.google.android.gms.permission.AD_ID удалено из манифеста приложения. На Android 13 и новее SDK поэтому не может его прочитать; на более ранних версиях Android рекламный идентификатор может быть доступен SDK по правилам самой системы.

Чтобы выбирать, показывать и учитывать рекламу и предотвращать мошенничество, SDK может обрабатывать: другие (не рекламные) идентификаторы устройства, IP-адрес, сведения об устройстве и ОС (модель, версия Android, язык, часовой пояс, оператор, тип подключения), сведения о приложении, данные о взаимодействии с рекламой (показы, клики, просмотры). По данным Яндекса, данные передаются в зашифрованном виде; точная геолокация в Игре не собирается — Игра отключает передачу местоположения в SDK и не запрашивает соответствующих разрешений.

В состав SDK входит аналитический компонент Яндекса (AppMetrica), который SDK использует для учёта рекламы. Игра отключает передачу рекламной аналитики этим SDK. Разработчик Игры не подключает собственную аналитику.

Персонализация. В настройках Игры (раздел «Конфиденциальность») есть переключатель «Персонализированная реклама». Его значение передаётся в SDK как ваше согласие или отказ (по умолчанию — выключено; SDK запускается без согласия, пока вы сами не включите персонализацию). Если персонализация выключена, реклама может показываться, но без персонализации. Также вы можете сбросить или отключить рекламный идентификатор в настройках Android.

Обработку этих данных осуществляет Яндекс как самостоятельный оператор в соответствии со своими документами:
- Политика конфиденциальности Яндекса: https://yandex.ru/legal/confidential/
- Документация SDK о данных: https://ads.yandex.com/helpcenter/en/dev/android/app-privacy-android

Без подключения к интернету реклама не загружается; остальная Игра работает.

## 5. Диагностика

Игра не содержит собственных средств сбора отчётов о сбоях. Если вы используете функцию «Сообщить об ошибке», откроется ваше почтовое приложение с письмом разработчику; в текст письма подставляются версия Игры, версия Android и модель устройства — вы видите их и решаете, отправлять ли письмо. Отчёты о сбоях Android, которые вы разрешили в настройках устройства, обрабатываются Google по его правилам.

## 6. Передача третьим лицам

Разработчик не продаёт и не передаёт ваши данные. Данные, перечисленные в разделе 4, обрабатывает рекламная сеть Яндекса (и, в рамках её работы, рекламодатели и партнёры сети) для показа и учёта рекламы.

## 7. Дети

Игра не предназначена специально для детей младше 13 лет и не собирает намеренно их персональные данные. При первом запуске Игра спрашивает возрастную группу игрока. Если пользователь указывает, что ему меньше 13 лет, вся реклама отключается, рекламный SDK не запускается и запросы рекламы не отправляются; сама Игра остаётся полностью доступной. Сохраняется только группа и только на устройстве. Если вы считаете, что ребёнок использовал Игру и данные были обработаны рекламным SDK, свяжитесь с нами — мы поможем обратиться к Яндексу.

## 8. Ваши права

- Удалить все данные Игры: удалите Игру или очистите её данные в настройках Android.
- Ограничить рекламу: выключите персонализацию в настройках Игры, сбросьте или удалите рекламный идентификатор в настройках Android.
- Изменить ответ о возрасте: очистите данные Игры в настройках Android (или переустановите Игру); вопрос будет задан снова.
- Запросы о данных, обрабатываемых Яндексом: в соответствии с политикой Яндекса.
- Вопросы к разработчику: ra1111vvhh@gmail.com. Мы ответим в разумный срок.

В зависимости от страны проживания у вас могут быть дополнительные права (например, по Федеральному закону № 152-ФЗ «О персональных данных» или GDPR).

## 9. Изменения политики

При изменении политики мы обновим дату в начале документа и опубликуем новую версию по этой же ссылке. Существенные изменения будут отражены в описании обновления Игры.

[Документ требует юридической проверки перед публикацией.]

---

# Privacy Policy

Last updated: December 27, 2026

This policy explains what data the Android game "TETRION INFINITI" (the "Game") and the third-party advertising SDK built into it process. The working title may change before publication; this policy applies to the app with package name com.studiaislam.blocksinfinite.

## 1. Who is responsible

Developer: Studia ISLAM.
Contact for data questions: ra1111vvhh@gmail.com.

## 2. In short

- No registration or account. The Game never asks for your name, phone, e-mail or other contact details.
- Your progress is stored only on your device. The developer does not receive it and runs no server of its own.
- At first launch the Game asks whether you are under 13 or 13 and older. Only this group is stored, on your device; your exact age is never asked for or stored. For users under 13 all ads are turned off and the advertising SDK is never started.
- Users aged 13 and older see ads through the Yandex Mobile Ads SDK (Yandex LLC). This SDK processes technical device data as described in section 4. The Game does not request the advertising ID (AD_ID permission).
- The Game does not request access to location, contacts, SMS, camera, microphone, photos or files.

## 3. Data stored on your device

The Game stores locally (Room database, DataStore settings files and an unfinished-game file):

- settings (sound, controls, graphics, language, selected appearance);
- your age group (under 13 / 13 and older) — a group only, never an exact age or date of birth;
- an optional player name if you entered one (it never leaves the device);
- coins, experience, player level and items bought with in-game coins;
- game results and statistics (score, lines, level, duration, mode, date);
- achievements, quests, map progress, daily bonuses and challenges;
- an unfinished game;
- internal clock markers (protect daily rewards from date changes);
- rewarded-ad progress, the end time of the "No regular ads" privilege and technical ids of confirmed rewards (random values that prevent double rewards).

This data is not sent to the developer. The Game works without a server.

File backup. If you use "Progress backup", the Game writes the game data listed above (no advertising data) to a file you choose in the system dialog. You decide where the file is stored and who you share it with; the developer has no access to it.

In addition, the data may be included in your Android backup if you enabled it (Google Backup / device transfer); such backups follow your device settings and Google's policies.

Retention: data is kept while the Game is installed and is deleted when you uninstall the Game or clear its data in Android settings. Technical reward ids and expired quests are removed automatically over time.

## 4. Advertising: Yandex Mobile Ads SDK

Ads and the advertising SDK are available only to users who confirmed at first launch that they are 13 or older. Until that question is answered the SDK is not started, and for users under 13 it is never started: no ad requests are made and no data is sent to the ad network. For users 13 and older the SDK is started with the age restriction switched off.

The Game uses the Yandex Mobile Ads SDK to show:

- rewarded ads — only when you tap a button (continue a game, coins, temporary access to a challenge, the "No regular ads" privilege);
- full-screen (interstitial) ads — rarely, between games, with frequency limits.

Banner ads are not used.

Advertising ID. The Game does not request the advertising ID: the permission com.google.android.gms.permission.AD_ID is removed from the app's manifest. On Android 13 and later the SDK therefore cannot read it; on earlier Android versions the advertising ID may be available to the SDK under Android's own rules.

To select, show and measure ads and to prevent fraud, the SDK may process: device identifiers other than the advertising ID, IP address, device and OS information (model, Android version, language, time zone, carrier, connection type), app information and ad interaction data (impressions, clicks, views). According to Yandex, data is encrypted in transit. Precise location is not collected: the Game disables location sharing in the SDK and requests no location permissions.

The SDK includes Yandex's analytics component (AppMetrica), which the SDK uses for ad measurement. The Game switches off the SDK's ad analytics reporting. The developer does not add any analytics of its own.

Personalisation. Game settings (Privacy) include a "Personalised ads" switch. Its value is passed to the SDK as your consent or refusal (off by default; the SDK is started with no consent unless you turn it on). When it is off, ads may still be shown, but without personalisation. You can also reset or delete your advertising ID in Android settings.

Yandex processes this data as an independent controller under its own documents:
- Yandex Privacy Policy: https://yandex.com/legal/confidential/
- SDK data documentation: https://ads.yandex.com/helpcenter/en/dev/android/app-privacy-android

Without an internet connection no ads are loaded; the rest of the Game works.

## 5. Diagnostics

The Game has no crash-reporting service of its own. If you use "Report a problem", your e-mail app opens a message to the developer pre-filled with the Game version, Android version and device model — you see this text and decide whether to send it. Android crash reports you allowed in device settings are handled by Google under its rules.

## 6. Sharing

The developer does not sell or share your data. The data listed in section 4 is processed by the Yandex ad network (and, as part of its operation, advertisers and network partners) to show and measure ads.

## 7. Children

The Game is not specifically directed at children under 13 and does not knowingly collect their personal data. At first launch the Game asks for the player's age group. If a user says they are under 13, all ads are turned off, the advertising SDK is not started and no ad requests are made; the Game remains fully playable. Only the group is stored, on the device. If you believe a child used the Game and data was processed by the ad SDK, contact us and we will help you reach Yandex.

## 8. Your rights

- Delete all Game data: uninstall the Game or clear its data in Android settings.
- Limit advertising: turn off personalisation in Game settings and reset or delete the advertising ID in Android settings.
- Change your age answer: clear the Game's data in Android settings (or reinstall the Game); the question is then asked again.
- Requests about data processed by Yandex: under the Yandex privacy policy.
- Questions to the developer: ra1111vvhh@gmail.com. We will answer within a reasonable time.

Depending on where you live you may have additional rights (for example under GDPR or Russian Federal Law No. 152-FZ "On Personal Data").

## 9. Changes

If this policy changes we will update the date above and publish the new version at the same address. Material changes will be mentioned in the Game's release notes.

[This document requires legal review before publication.]
