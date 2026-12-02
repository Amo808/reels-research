# 06. Автопубликация Reels в Instagram без бана и чтение результатов (на 2 декабря 2026)

Как читать заметки. Методы поиска помечены у каждого факта: **[M1]** официальные доки Meta через WebFetch (developers.facebook.com, md-версии страниц и индекс llms.txt), **[M2]** страницы вендоров (цены, документация), **[M3]** GitHub через `gh` (issues, PR, релизы, файлы репозиториев Postiz, instagrapi, post-for-me), **[M4]** веб-поиск и найденные им блоги, сравнения, форум разработчиков Meta, **[M5]** Help Center и Terms of Use Instagram через встроенный браузер (WebFetch отдавал пустую страницу).

Ограничения исследования. Reddit закрыт для нашего user agent, поиск по нему вернул ошибку. Общий лимит веб-поиска на сессию закончился примерно на двух третях работы, дальше шли только прямые чтения известных страниц и `gh`. Поэтому «свидетельства с форумов» здесь это issues на GitHub, форум разработчиков Meta и блоги вендоров, а не Reddit.

Формулировки источников пересказаны, точный текст по ссылкам. Названия продуктов, поля API и элементы интерфейса оставлены в оригинале. «Без даты» значит, что на странице даты нет, прочитано 02.12.2026. Всё старше 02.06.2026 помечено «возможно устарело».

## 1. Официальный Content Publishing API сегодня

### Takeaway
Официальный путь жив и стал богаче (trial reels, метка AI, Audio API), но с осени 2026 новые приложения Meta обязаны работать через Instagram API with Unified Login: Facebook Login for Business с `config_id`, токен системного пользователя, хост `graph.facebook.com`, приложение принадлежит business portfolio. Публиковать в чужой тестовый аккаунт без App Review можно, если аккаунт добавлен как Instagram Tester, но публичная видимость таких Reels в Development mode источниками не подтверждена и требует проверки в первый день.

### Cited Findings

**Три варианта API и перелом для новых приложений**
- Meta описывает три настройки. Unified Login: рекомендуется для новых интеграций, вход через Instagram или Facebook, Facebook Page не нужна, нужен business portfolio, авторизация Facebook Login for Business, токен Business Integration System User Access Token, хост `graph.facebook.com`. Instagram Login: Business Login for Instagram, хост `graph.instagram.com`, Page не нужна. Facebook Login: аккаунт привязан к Facebook Page, хост `graph.facebook.com`. [M1, без даты] — [Overview](https://developers.facebook.com/documentation/instagram-platform/overview.md)
- Ключевой факт: «Newly created apps can't set up the Instagram API with Instagram Login.» Существующие интеграции на Instagram Login продолжают работать, даты отключения нет, новые функции API выходят только на Unified Login. [M1, без даты] — [Migration guide](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-instagram-login/migration-guide.md)
- Подтверждение с поля, 29.10.2026: новое приложение Meta показывает в дашборде, что настройка с Instagram login для новых приложений недоступна и вместо неё Unified login. Старый диалог со `scope` отвечает `Invalid Scopes`, `instagram.com/oauth/authorize` отвечает `Invalid platform app`. Второй пользователь подтвердил 31.10.2026. [M3] — [Postiz issue #2350](https://github.com/gitroomhq/postiz-app/issues/2350)
- В changelog Instagram Platform записи о вводе Unified Login нет, точную дату перехода установить не удалось. [M1] — [Changelog](https://developers.facebook.com/docs/instagram-platform/changelog)

**Требования к аккаунту и приложению**
- Аккаунт должен быть professional: Business или Creator. Для personal API отвечает ошибкой `#10` (тип аккаунта не business и не creator). Переключить personal в professional прямо в окне входа Unified Login нельзя, это надо сделать заранее. [M1, без даты] — [Eligibility and troubleshooting](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/eligibility-and-troubleshooting.md); [Migration guide](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-instagram-login/migration-guide.md)
- Facebook Page нужна только в варианте Facebook Login. В Unified Login и Instagram Login не нужна. [M1] — [Overview](https://developers.facebook.com/documentation/instagram-platform/overview.md)
- Приложение для Unified Login: use case «Manage messaging & content on Instagram», приложение принадлежит business portfolio (иначе вкладки API setup with Unified login нет), у разработчика роль admin, есть HTTPS redirect URL. Test users не поддерживаются, нужен настоящий professional-аккаунт. [M1, без даты] — [Get started (Unified Login)](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/get-started.md)
- Чтобы перевести приложение в Live, его надо привязать к бизнесу с пройденной Business Verification. Без верифицированного бизнеса у одного разработчика не больше 15 приложений. Для добавления аккаунта и выпуска токена в старом сценарии аккаунт должен быть публичным. [M1, без даты] — [Create a Meta App for Instagram Platform](https://developers.facebook.com/documentation/development/create-an-app/other-app-types/instagram-apis.md)

**Режимы приложения и уровни доступа**
- Standard Access выдаётся по умолчанию и рассчитан на людей с ролью в приложении. Для сценария «приложение только для бизнеса, которым я владею или управляю» App Review не требуется. Advanced Access (аккаунты без роли) требует App Review, Business Verification и Live mode. [M1, без даты] — [Overview](https://developers.facebook.com/documentation/instagram-platform/overview.md); [App Review](https://developers.facebook.com/docs/instagram-platform/app-review); [Permissions (Unified Login)](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/permissions.md)
- Development mode: в блоке Generate access tokens нажать Add account и пригласить аккаунт как Instagram Tester (до 50 тестеров). Владелец принимает приглашение в веб-версии Instagram: Settings > Website permissions > Apps and websites > Tester Invites. Дальше либо Generate token в дашборде (нужен вход в этот Instagram, токен показывается один раз), либо обычный вход по Login URL. Standard Access хватает для людей с ролью в приложении. [M1, без даты] — [Get started (Unified Login)](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/get-started.md); [Migration guide](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-instagram-login/migration-guide.md)
- Конфликт источников, не снят. Общая дока App Modes: данные, созданные приложением в Development mode, например тестовые посты, видят только люди с ролью в приложении. Оговорки про Instagram там нет. [M1, без даты] — [App Modes](https://developers.facebook.com/docs/development/build-and-test/app-modes)
- Вендорские гайды утверждают, что публикация в свой аккаунт через роль Instagram Tester работает без App Review, но про публичную видимость молчат (Blotato, обновлено 24.11.2026). [M4] — [Blotato: Instagram Posting API guide](https://www.blotato.com/blog/instagram-posting-api)
- Один гайд (по сниппету поиска, сам текст не читал) пишет, что Reels выходят видимыми только автору, пока разрешение не одобрено App Review. [M4] — [RapidDev guide](https://www.rapidevelopers.com/api-automations/how-to-automate-instagram-reels-scheduling-using-the-api)
- Известный сбой: после миграции Accounts Center 9 июня 2026 у части аккаунтов вход Business Login и Generate token падают с OAuthException про выключенную future activity. Около четырёх подтверждений (август, октябрь), ответа Meta и обходного пути нет. [M4] — [Meta developer community thread](https://developers.facebook.com/community/threads/2110394179831837/)

**Разрешения**
- Публикация. Unified Login: `instagram_basic`, `instagram_content_publish`. Instagram Login: `instagram_business_basic`, `instagram_business_content_publish`. Facebook Login: `instagram_basic`, `instagram_content_publish`, `pages_read_engagement` (плюс `ads_management` или `ads_read`, если роль на Page выдана через Business Manager). [M1, примеры v27.0] — [Content publishing](https://developers.facebook.com/docs/instagram-platform/content-publishing)
- Insights: `instagram_manage_insights` (Unified и Facebook Login) или `instagram_business_manage_insights` (Instagram Login). [M1] — [IG Media insights](https://developers.facebook.com/docs/instagram-platform/reference/instagram-media/insights)
- Конфигурация Unified Login по умолчанию включает ещё `instagram_manage_messages`, `instagram_manage_comments`, `ads_management`, `ads_read`. Страница Get started помечает `instagram_basic` и `instagram_manage_messages` как обязательные, страница Permissions обязательных не называет. Расхождение внутри доков Meta. [M1] — [Get started](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/get-started.md); [Permissions](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/permissions.md)
- Пользователей настораживает запрос доступа к сообщениям (комментарий 02.11.2026). [M3] — [Postiz issue #2350](https://github.com/gitroomhq/postiz-app/issues/2350)

**Токены и продление**
- Instagram Login (только старые приложения): код 1 час, короткий токен 1 час, длинный 60 дней через `ig_exchange_token`. Продление: `GET graph.instagram.com/refresh_access_token?grant_type=ig_refresh_token`, токену должно быть не меньше 24 часов и он не должен истечь. Не продлённый за 60 дней токен умирает насовсем. Запросы только с сервера. [M1, без даты] — [Business Login for Instagram](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-instagram-login/business-login.md)
- Unified Login: код меняется на Business Integration System User Access Token запросом `GET graph.facebook.com/v27.0/oauth/access_token` с `client_id`, `client_secret`, `code` (Meta app ID и secret). Срок жизни задаётся в конфигурации. ID аккаунта даёт `GET /me/assigned_instagram_accounts` (`/me` здесь системный пользователь, а не Instagram). Токен перестаёт работать, если клиент убрал приложение из своего business portfolio или перенёс аккаунт в другой portfolio, тогда нужен повторный вход. Токены держать только на сервере, не писать в логи и URL. [M1, без даты] — [Authentication (Unified Login)](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/authentication.md)
- На практике 31.10.2026 дашборд показывал тип токена System-user access token (SUAT) и срок Never. [M3] — [Postiz issue #2350](https://github.com/gitroomhq/postiz-app/issues/2350)

**Шаги публикации**
- Три шага: `POST /{ig-id}/media` с `media_type=REELS` и `video_url` (или `upload_type=resumable`) возвращает container id; `GET /{container-id}?fields=status_code` со значениями `EXPIRED`, `ERROR`, `FINISHED`, `IN_PROGRESS`, `PUBLISHED`, Meta советует опрашивать раз в минуту не дольше 5 минут; `POST /{ig-id}/media_publish` с `creation_id` возвращает media id. [M1, примеры v27.0] — [Content publishing](https://developers.facebook.com/docs/instagram-platform/content-publishing)
- Контейнер живёт 24 часа, не больше 400 контейнеров за 24 часа. Опубликованный Reel имеет `media_type=VIDEO`, отличать по `media_product_type=REELS`. [M1] — [IG User media reference](https://developers.facebook.com/docs/instagram-platform/instagram-graph-api/reference/ig-user/media)

**Хостинг видео или resumable upload**
- Обычный путь: файл лежит на публично доступном сервере в момент публикации, Meta забирает его cURL-ом. [M1] — [Content publishing](https://developers.facebook.com/docs/instagram-platform/content-publishing)
- Resumable: контейнер с `upload_type=resumable`, затем `POST https://rupload.facebook.com/ig-api-upload/{version}/{container-id}` с заголовками `Authorization: OAuth <token>`, `offset`, `file_size` и телом файла, либо заголовок `file_url`. Для локального файла публичный URL не нужен. Статус и `bytes_transferred` читаются через `fields=status_code,video_status`. Доступно только приложениям на Facebook Login for Business. В таблице требований `rupload.facebook.com` указан для Unified Login и Facebook Login, для Instagram Login нет. [M1, без даты] — [Resumable uploads](https://developers.facebook.com/documentation/instagram-platform/content-publishing/resumable-uploads.md); [Content publishing](https://developers.facebook.com/docs/instagram-platform/content-publishing)
- Практика: ссылки Google Drive не подходят даже публичные (дока Make от 03.02.2025, возможно устарело). Шаблон n8n ждёт 90 секунд между контейнером и публикацией, для тяжёлых файлов 120–180. [M2] — [Make: Instagram for Business](https://apps.make.com/instagram-business); [n8n template 8098](https://n8n.io/workflows/8098-automated-instagram-reels-posting-from-airtable-content-calendar/)

**Спецификация Reels (v27.0)**
- Контейнер MOV или MP4, без edit lists, moov atom в начале. Видео HEVC или H.264, progressive, closed GOP, 4:2:0, 23–60 FPS, ширина до 1920, VBR до 25 Mbps. Аудио AAC до 48 kHz, моно или стерео, 128 kbps. Соотношение сторон от 0.01:1 до 10:1, рекомендовано 9:16. Длительность от 3 секунд до 15 минут, файл до 300 MB. Обложка JPEG до 8 MB, sRGB, 9:16. [M1] — [IG User media reference](https://developers.facebook.com/docs/instagram-platform/instagram-graph-api/reference/ig-user/media)
- Вендоры называют другие потолки длительности (Zernio FAQ: 3–90 секунд, обновлено 01.12.2026). Это расходится с Meta. Для роликов 15–30 секунд не важно. [M2] — [Zernio blog: Instagram Graph API](https://zernio.com/blog/instagram-graph-api)

**Параметры контейнера Reels**
- `caption` (до 2200 символов, 30 хэштегов, 20 упоминаний), `share_to_feed`, `collaborators` (до 3), `cover_url` (перекрывает `thumb_offset`), `thumb_offset` в миллисекундах, `audio_name` (переименование оригинального звука, один раз), `user_tags`, `location_id` (ID Facebook Page с адресом, иначе ошибка `INVALID_LOCATION_ID`), `trial_params` с `graduation_strategy` = `MANUAL` или `SS_PERFORMANCE`, `is_ai_generated`. `alt_text` для Reels не поддерживается. `share_to_feed` не гарантирует показ во вкладке Reels. [M1] — [IG User media reference](https://developers.facebook.com/docs/instagram-platform/instagram-graph-api/reference/ig-user/media)
- Музыка: Audio API (с 01.06.2026) ищет `GET /ig_audio` и прикрепляет звук через `audio_configuration` (`audio_id`, `audio_volume`, `video_volume`). Работает на Facebook Login и Unified Login, на Instagram Login нет. Отдаёт только звук, разрешённый для сторонних приложений, набор может отличаться от приложения. В предусловиях страницы упомянута привязанная Facebook Page. [M1, без даты] — [Audio API](https://developers.facebook.com/documentation/instagram-platform/content-publishing/audio-api.md)

**Лимиты**
- Доки Meta противоречат сами себе: раздел Rate Limit говорит про 100 публикаций через API за скользящие 24 часа, раздел про карусели про 50, справочник `content_publishing_limit` показывает `quota_total` 50. Живое значение даёт `GET /{ig-id}/content_publishing_limit`. [M1] — [Content publishing](https://developers.facebook.com/documentation/instagram-platform/content-publishing.md); [Content Publishing Limit](https://developers.facebook.com/documentation/instagram-platform/instagram-graph-api/reference/ig-user/content_publishing_limit.md)
- Вендорские блоги до сих пор пишут про 25 в сутки (Zernio, обновлено 01.12.2026; DEV, 14.03.2026). Blotato объясняет историю: 25 в 2021, потом 50, теперь в доке 100. [M2][M4] — [Zernio blog](https://zernio.com/blog/instagram-graph-api); [Blotato guide](https://www.blotato.com/blog/instagram-posting-api)
- Общий лимит вызовов: 4800 × число показов аккаунта за 24 часа на пару приложение и пользователь. [M1] — [Overview](https://developers.facebook.com/documentation/instagram-platform/overview.md)

**Чего нельзя или что ограничено через API**
- Не поддерживаются shopping tags и фильтры. Изображения только JPEG. [M1] — [Content publishing](https://developers.facebook.com/documentation/instagram-platform/content-publishing.md)
- Полной музыкальной библиотеки приложения нет: только Audio API с разрешённым набором, и не на Instagram Login. Тегирование музыки работает только с оригинальным звуком. [M1] — [Audio API](https://developers.facebook.com/documentation/instagram-platform/content-publishing/audio-api.md); [IG User media reference](https://developers.facebook.com/docs/instagram-platform/instagram-graph-api/reference/ig-user/media)
- Метка AI теперь доступна: `is_ai_generated=true` при создании контейнера, с 22.06.2026, для обоих типов входа. [M1] — [Changelog](https://developers.facebook.com/docs/instagram-platform/changelog)
- Trial reels через API есть с 03.12.2025, но сам аккаунт должен быть публичным и иметь от 200 подписчиков (professional) или от 1000 (personal). Новому тестовому аккаунту недоступно. [M1][M5] — [Changelog](https://developers.facebook.com/docs/instagram-platform/changelog); [Help Center: About trial reels](https://help.instagram.com/1013292530224018)
- Первого комментария как параметра публикации в справочнике нет. Обёртки дают поле `first_comment` (Upload-Post) и `firstComment` (Zernio). [M1][M2] — [IG User media reference](https://developers.facebook.com/docs/instagram-platform/instagram-graph-api/reference/ig-user/media); [Upload-Post: Upload Video](https://docs.upload-post.com/api/upload-video)
- Стикеры и ссылки в Stories не поддерживаются, только загрузка медиа. [M2] — [Postiz docs: Instagram](https://docs.postiz.com/providers/instagram)

**Версия API и изменения 2026**
- Последняя версия Graph API v27.0, вышла 04.11.2026. v26.0 вышла 29.07.2026, v25.0 18.02.2026. v20.0 отключена 24.09.2026, v21.0 живёт до 21.01.2027. [M1] — [Graph API changelog](https://developers.facebook.com/docs/graph-api/changelog); [Versions](https://developers.facebook.com/docs/graph-api/changelog/versions)
- Из практики: Postiz держал в коде v20.0 и получил issue о её отключении (29.07.2026). Версию надо выносить в конфиг. [M3] — [Postiz issue #1807](https://github.com/gitroomhq/postiz-app/issues/1807)
- Changelog Instagram Platform, важное для нас: 03.12.2025 trial reels (`trial_params`), удаление медиа `DELETE /{ig-media-id}`, метрики `reels_skip_rate` и `reposts`, `crossposted_views` и `facebook_views`; 06.02.2026 параметр OAuth `enable_fb_login`; 22.04.2026 поля `reposts_count`, `saved_count`, `shares_count`, суммарные `total_*`, метка Paid partnership, API лайков; 01.06.2026 Audio API и поле `media_audio_type`; 22.06.2026 `is_ai_generated`; 30.07.2026 `media_url` не отдаётся для видео с защищённым или лицензионным звуком и для роликов с нарушением авторских прав. [M1] — [Changelog](https://developers.facebook.com/docs/instagram-platform/changelog)
- По сниппету поиска в changelog есть ещё запись 28.09.2026 про caption add-ons (опросы и comment prompt). При прямом чтении страницы я её не увидел. [M4] — [Changelog](https://developers.facebook.com/documentation/instagram-platform/changelog)

### Inferences
- Для нового приложения в декабре 2026 реальный прямой путь один: Unified Login. Большинство гайдов и open-source инструментов (в том числе self-hosted Postiz) написаны под старые потоки и с новым приложением не заработают.
- Вызовы Graph API с сервера в дата-центре нормальны по дизайну: Meta сама требует делать обмен кода и хранить токены на сервере. Риск «логин с IP дата-центра» относится к входу по паролю и приватному API, а не к OAuth-токену.
- Для 3–5 Reels лимиты публикации (50 или 100 в сутки) не играют роли. Играет роль аккуратная обработка статусов контейнера и отсутствие повторной публикации.
- Раз resumable upload доступен на Unified Login, публичный хостинг видео можно не поднимать. Но страница resumable про Unified Login прямо не говорит, поэтому надёжнее иметь публичный URL (S3, R2) как основной вариант.

### Gaps
- Видны ли всем Reels, опубликованные приложением в Development mode в аккаунт тестера. Источники расходятся, прямого ответа Meta для Instagram нет. Проверить на своём аккаунте до подключения клиента.
- Точная дата, с которой новым приложениям закрыт Instagram Login.
- Обязателен ли `instagram_manage_messages` в конфигурации Unified Login.
- Какие варианты срока токена предлагает конфигурация (Never видел один пользователь, в доке списка нет).
- Что именно видит владелец аккаунта в окне входа Unified Login, когда приложение в Development mode, и какой business portfolio он должен выбрать.
- Работает ли Audio API без Facebook Page на Unified Login (предусловия страницы упоминают Page).

## 2. Insights через API

### Takeaway
Просмотры и вовлечённость Reels читаются метриками медиа (`views`, `reach`, `likes`, `comments`, `shares`, `saved`, `total_interactions`, среднее время просмотра), число подписчиков берётся полем `followers_count` у IG User и порога не имеет. Порог в 100 подписчиков касается части аккаунтных метрик (прирост подписчиков, демография), данные могут опаздывать до 48 часов.

### Cited Findings
- Метрики Reels в `GET /{media-id}/insights`: `views`, `reach` (оценка), `likes`, `comments`, `shares`, `saved`, `total_interactions`, `reposts`, `ig_reels_avg_watch_time`, `ig_reels_video_view_total_time`, `reels_skip_rate`, `crossposted_views`, `facebook_views`. `total_comments`, `total_likes`, `total_views` только на Facebook Login. `views` и `total_interactions` помечены как «в разработке». [M1, v27.0] — [IG Media insights](https://developers.facebook.com/docs/instagram-platform/reference/instagram-media/insights)
- Ограничения метрик медиа: при отсутствии данных возвращается пустой набор, а не 0; задержка до 48 часов; хранение до 2 лет; `comments`, `likes`, `views`, `total_interactions` считают только органику. Порога по подписчикам для метрик Reels на странице нет. `plays` и `clips_replays_count` в актуальной доке отсутствуют. [M1] — [IG Media insights](https://developers.facebook.com/docs/instagram-platform/reference/instagram-media/insights)
- `impressions` устарела: для медиа, созданных после 02.07.2024, и на уровне аккаунта для всех версий с 21.04.2025. Замена `views`. [M1] — [IG User insights](https://developers.facebook.com/docs/instagram-platform/api-reference/instagram-user/insights)
- Метрики аккаунта (`period=day`): `reach`, `views`, `accounts_engaged`, `total_interactions`, `likes`, `comments`, `shares`, `saves`, `reposts`, `replies`, `profile_links_taps`, `follows_and_unfollows`; демография `follower_demographics`, `engaged_audience_demographics` с `timeframe`. [M1, v27.0] — [IG User insights](https://developers.facebook.com/docs/instagram-platform/api-reference/instagram-user/insights)
- Пороги: метрики `follower_count` и `online_followers` недоступны при менее чем 100 подписчиках; `follows_and_unfollows` и `follower_demographics` не возвращаются до 100 подписчиков; `engaged_audience_demographics` требует 100 вовлечений за период. [M1] — [IG User insights](https://developers.facebook.com/docs/instagram-platform/api-reference/instagram-user/insights)
- Обзорная страница формулирует мягче: некоторые метрики недоступны аккаунтам с менее чем 100 подписчиками; пользовательские метрики хранятся до 90 дней; для своих аккаунтов, добавленных в приложение, хватает Standard Access. [M1, без даты] — [Insights overview](https://developers.facebook.com/documentation/instagram-platform/insights.md)
- Число подписчиков без порога: поле `followers_count` у IG User (общее число подписчиков, публичное поле), рядом `media_count`, `username`, `follows_count`. [M1] — [IG User reference](https://developers.facebook.com/documentation/instagram-platform/instagram-graph-api/reference/ig-user.md)
- Поля IG Media без insights: `permalink`, `shortcode`, `like_count`, `comments_count`, `timestamp`, `thumbnail_url`, `media_product_type`, `is_ai_generated`, `media_audio_type`, `copyright_check_information`. `view_count` отдаётся только через Business Discovery. `reposts_count`, `saved_count`, `shares_count`, `total_*` только на Facebook Login. [M1] — [IG Media reference](https://developers.facebook.com/documentation/instagram-platform/reference/instagram-media.md)
- Сторонние формулировки строже Meta: Make пишет, что insights недоступны аккаунтам до 100 подписчиков (страница от 03.02.2025, возможно устарело); Upload-Post пишет, что аудиторные insights требуют 100+ подписчиков. [M2] — [Make: Instagram for Business](https://apps.make.com/instagram-business); [Upload-Post docs](https://docs.upload-post.com/)
- Аналитика в обёртках бывает неточной: в Postiz метрики Instagram показывались удвоенными (issue от 19.04.2026, закрыт), а время просмотра, skip rate и репосты только запрошены (issue от 28.11.2026, открыт). [M3] — [Postiz #1436](https://github.com/gitroomhq/postiz-app/issues/1436); [Postiz #2495](https://github.com/gitroomhq/postiz-app/issues/2495)

### Inferences
- Для страницы результатов достаточно четырёх вызовов: список медиа с `permalink`, `like_count`, `comments_count`; insights по каждому Reel (`views`, `reach`, `total_interactions`, `ig_reels_avg_watch_time`); `followers_count` аккаунта; `content_publishing_limit` для контроля.
- У аккаунта с нулём подписчиков прирост подписчиков по дням через insights не получить. Его надо считать самим: снимать `followers_count` по расписанию и хранить историю.
- Первые 48 часов `views` может приходить пустым. Страница должна показывать «данные ещё не пришли», а не ноль.

### Gaps
- Нет подтверждения, что `views` и `reach` реально возвращаются для совсем нового аккаунта с 0–100 подписчиков. В доке порога нет, проверка только опытом.
- Доступность `media_product_type` и `caption` на разных типах входа извлеклась неоднозначно, перепроверить по справочнику при реализации.

## 3. Сторонние API и планировщики поверх официального API

### Takeaway
Обёртки с уже одобренным приложением Meta снимают сразу три проблемы: Unified Login, вопрос видимости в Development mode и хостинг видео. Владелец аккаунта подключается по одноразовой ссылке через OAuth. По сочетанию цены, функций и свежести для теста подходят Zernio (2 аккаунта бесплатно), Upload-Post (10 загрузок в месяц бесплатно), Postiz Cloud (7 дней пробного периода, самое большое сообщество). Self-hosted Postiz с новым приложением Meta сейчас для Instagram не работает.

### Cited Findings

**Postiz** (https://postiz.com, https://github.com/gitroomhq/postiz-app)
- Что делает: планировщик с Public API, MCP и CLI; Instagram через Facebook Business или Standalone; посты, карусели, видео и Reels, Stories. Лицензия AGPL-3.0. 42 865 звёзд, последний коммит 02.12.2026, релиз v2.26.1 от 01.12.2026, 216 открытых issues. [M3] — [GitHub repo](https://github.com/gitroomhq/postiz-app)
- Цена облака: Standard $29 в месяц ($23 при годовой оплате), 5 каналов, посты без лимита; Team $39, Pro $49, Ultimate $99. На всех планах API, MCP, CLI, аналитика; пробный период 7 дней. [M2, без даты] — [Postiz pricing](https://postiz.com/pricing)
- API: `https://api.postiz.com/public/v1`, ключ в заголовке `Authorization`; лимит 100 запросов в час в облаке и 90 в self-hosted на создание постов; есть Node SDK и нода `n8n-nodes-postiz`. [M2] — [Postiz Public API](https://docs.postiz.com/public-api/introduction)
- Connect links (v2.26.0, 13.11.2026): `POST /public/v1/integrations/connect` даёт ссылку на 1 час, по которой человек без аккаунта Postiz подключает канал; есть шифрование токенов в базе. В v2.26.1 добавлены MCP-инструменты аналитики каналов и постов и закрыто 9 уязвимостей. [M3] — [Release v2.26.0](https://github.com/gitroomhq/postiz-app/releases/tag/v2.26.0); [Release v2.26.1](https://github.com/gitroomhq/postiz-app/releases/tag/v2.26.1)
- Риск self-hosted: нужно своё приложение Meta, а новые приложения работают только через Unified Login, который Postiz не поддерживает. Issue открыт с 29.10.2026, два PR с поддержкой `config_id` закрыты 10.11.2026 без слияния (вклад закрыт анкетой для контрибьюторов). [M3] — [Issue #2350](https://github.com/gitroomhq/postiz-app/issues/2350); [PR #2404](https://github.com/gitroomhq/postiz-app/pull/2404)
- Другие риски: при переподключении канал Standalone получает токены Facebook и падает с ошибкой 190 (23.11.2026, открыт); кастомную обложку Reels пользователи не могут передать через API (23.07.2026, открыт). [M3] — [Issue #2477](https://github.com/gitroomhq/postiz-app/issues/2477); [Issue #1770](https://github.com/gitroomhq/postiz-app/issues/1770)
- До одобрения App Review публиковать могут только аккаунты с ролью разработчика или тестера в приложении; тестер принимает приглашение в настройках Instagram. [M2] — [Postiz docs: Instagram](https://docs.postiz.com/providers/instagram)
- Годность: облако подходит (пробных 7 дней хватает на тест). Self-hosted не подходит по срокам.

**Zernio, бывший Late / getlate.dev** (https://zernio.com)
- Что делает: единый API публикации, аналитики, входящих; Reels с кастомной обложкой, trial reels, до 3 соавторов, `firstComment`; вебхуки, включая `post.failed`; MCP, CLI, 8 SDK. Только Business и Creator. [M2, без даты] — [Zernio Instagram](https://zernio.com/instagram)
- Цена: первые 2 подключённых аккаунта бесплатно с полным API, постами без лимита и аналитикой; далее $6 за аккаунт (3–10), $3 (11–100), $1 (101+). На странице отметки от 24.11.2026 и изменения с 01.12.2026. [M2] — [Zernio pricing](https://zernio.com/pricing.md)
- Подключение: по умолчанию через приложение Zernio (на экране согласия имя Zernio), можно своё OAuth-приложение. `GET /v1/connect/{platform}` возвращает `authUrl`; с `handoff=true` выдаётся ссылка и QR для человека на другом устройстве, живёт 30 минут, статус опрашивается или приходит вебхуком `account.connected`. Для Instagram по умолчанию поток `instagram_login`. Для аналитики нужен scope `analytics`. [M2, без даты] — [Zernio: Connecting accounts](https://docs.zernio.com/guides/connecting-accounts)
- Свидетельства использования и риски: карточки на Capterra и Trustpilot; на Trustpilot есть жалоба одного пользователя, что доступ к аккаунтам остался после отключения, компания отвечает, что публикует только через официальный API Meta (не проверено); при ребрендинге менялись тарифы. [M4] — [Trustpilot: zernio.com](https://at.trustpilot.com/review/zernio.com)
- Годность: высокая, для одного тестового аккаунта бесплатно.

**Upload-Post** (https://www.upload-post.com)
- Что делает: API загрузки видео в соцсети. `POST https://api.upload-post.com/api/upload`, заголовок `Authorization: Apikey ...`, принимает файл до 4 GB или URL, значит свой публичный хостинг не нужен. Параметры Instagram: `media_type` (`REELS` по умолчанию), `share_mode` (в том числе trial), `share_to_feed`, `collaborators`, `cover_url`, `thumb_offset`, `audio_name`, `user_tags`, `location_id`, `is_ai_generated`, `first_comment`. Асинхронный режим с `request_id` и статусом `GET /api/uploadposts/status`. В ответе ссылка на пост. [M2, без даты] — [Upload-Post: Upload Video](https://docs.upload-post.com/api/upload-video)
- Цена: Free 10 загрузок в месяц и 2 профиля, с API, аналитикой и MCP; Basic $24 в месяц ($16 при годовой), загрузки без лимита, 5 профилей. Страница помечена «Last updated: December 2026», цифры старших планов на ней противоречивы. [M2] — [Upload-Post pricing](https://www.upload-post.com/pricing)
- Подключение клиента: профиль через `POST /users`, затем `generate-jwt` возвращает `access_url`; владелец аккаунта проходит OAuth сам, аккаунт Upload-Post ему не нужен, пароли не передаются, доступ отзывается. Срок ссылки по гайду 48 часов (проверено 24.10.2026). Шаблон n8n называет 1 час. Расхождение. [M2] — [Upload-Post: let clients connect](https://www.upload-post.com/how-to/let-clients-connect-social-media-accounts/); [n8n template 8596](https://n8n.io/workflows/8596-generate-secure-social-media-connection-links-for-clients-with-upload-post/)
- Аналитика: метрики аккаунта и постов; аудиторные insights Instagram требуют 100+ подписчиков. [M2] — [Upload-Post docs](https://docs.upload-post.com/)
- Риски: на страницах не сказано прямо, что используется собственное одобренное приложение Meta (следует из схемы подключения); в документации trial reels указан порог 1000 подписчиков, а Help Center даёт 200 для professional; бесплатные 10 загрузок расходуются и на отладку.
- Годность: высокая, если уложиться в 10 загрузок или взять Basic.

**Blotato** (https://www.blotato.com)
- Приложение Meta прошло App Review, подключение через Instagram Login, Facebook Page не нужна, только Business или Creator. Поля Reels: `coverImageUrl`, `shareToFeed`, `audioName`, `trial.graduationStrategy`, `collaborators`. Поля метки AI на странице нет. Собственный потолок 50 постов за 24 часа. API только на платных планах от $29 в месяц, в пробный период API не входит. MCP на `mcp.blotato.com`. Обновлено в ноябре 2026. [M2] — [Blotato Instagram API](https://www.blotato.com/api/instagram)
- Годность: средняя, платно с первого вызова API.

**Post for Me** (https://www.postforme.dev)
- $10 в месяц до 1000 успешных постов, аккаунты без лимита. Quickstart Project работает на учётных данных вендора без одобрений (на экране OAuth имя Post for Me), White Label на своих. Аналитика постов, ленты, SDK, MCP. Reels на прочитанных страницах прямо не упомянуты. [M2, без даты] — [Post for Me pricing](https://www.postforme.dev/pricing); [Post for Me](https://www.postforme.dev/)
- Открытый код AGPL-3.0, 96 звёзд, последний коммит 30.11.2026. [M3] — [GitHub: post-for-me](https://github.com/DayMoonDevelopment/post-for-me)
- Годность: средняя, дёшево, но мало свидетельств использования.

**Ayrshare** (https://www.ayrshare.com)
- Premium $149 в месяц за 1 профиль без пробного периода, Launch $299 с пробным на 28 дней, Business $599. Самый широкий набор эндпоинтов. Даты на странице нет. [M2] — [Ayrshare pricing](https://www.ayrshare.com/pricing/)
- Годность: низкая, дорого для теста.

**bundle.social** (https://bundle.social)
- Free: 20 постов в месяц, 3 аккаунта на платформу, без аналитики. Pro $100 в месяц с аналитикой. SDK, MCP, CLI. Reels на странице цен не упомянуты. [M2, без даты] — [bundle.social pricing](https://bundle.social/pricing)
- Годность: низкая или средняя, аналитика только платно.

**Buffer API** (https://developers.buffer.com)
- Новый GraphQL API: `createPost` для текста, картинок и видео, медиа только по URL, авторизация личным ключом или OAuth PKCE, запросы метрик только с личным ключом. Reels в индексе документации не упомянуты. [M2, без даты] — [Buffer API docs](https://developers.buffer.com/index.md)
- По сниппетам поиска: API в публичной бете, стороннее руководство описывает случай, когда мутация для Reel вернула успех, а ролик не появился. [M4] — [DEV: Buffer GraphQL API and Reels](https://dev.to/whoffagents/buffers-graphql-api-has-exactly-3-mutations-heres-how-to-post-an-instagram-reel-with-them-3m2i)
- Цена от $6 за канал, на Free 3 канала и 3000 запросов API за 30 дней (сравнение от 21.10.2026, автор делает конкурирующий продукт). [M4] — [DEV: 9 posting APIs compared](https://dev.to/perufitlife/9-social-media-posting-apis-compared-by-price-october-2026-read-from-each-pricing-page-509b)
- Годность: низкая, Reels не подтверждены.

**Publer, Metricool, Later**
- Publer: $5 за аккаунт в месяц, API и MCP только на Business за $10 за аккаунт, есть суточные потолки (например 20 постов Instagram в день на Professional). Данные из сравнения от 21.10.2026, страница цен Publer не открылась. [M4] — [DEV: 9 posting APIs compared](https://dev.to/perufitlife/9-social-media-posting-apis-compared-by-price-october-2026-read-from-each-pricing-page-509b)
- Metricool: доступ к API на плане Advanced (от $53 в месяц при годовой оплате), MCP указан уже на Free. Даты нет. [M2] — [Metricool pricing](https://metricool.com/pricing/)
- Later: данных не нашёл.

**n8n и Make**
- n8n: шаблон публикации Reels ходит напрямую в `graph.facebook.com` через HTTP Request с ожиданием 90 секунд и требует свой токен и публичный URL видео. По сниппету поиска официальной ноды Instagram нет. Есть community-ноды, в том числе на приватном API (`@inite/n8n-nodes-instagram-private-api`), их не брать. [M2][M4] — [n8n template 8098](https://n8n.io/workflows/8098-automated-instagram-reels-posting-from-airtable-content-calendar/); [ShortSync: n8n + Instagram](https://www.shortsync.app/integrations/n8n/instagram)
- Make: приложение Instagram for Business с модулями Create a reel post, Get post insights, Get user insights. Требует Facebook Page и Business-аккаунт, Creator не поддерживается. Страница от 03.02.2025, возможно устарело. [M2] — [Make: Instagram for Business](https://apps.make.com/instagram-business)

### Inferences
- Обёртка не меняет природу публикации: это тот же официальный Content Publishing API под токеном OAuth. Для аргумента «как мы избегаем бана» прямой путь и обёртка равны.
- Обёртка добавляет третью сторону, которая хранит токен клиента. Для тестового аккаунта это приемлемо, но клиенту стоит заранее назвать имя приложения, которое он увидит на экране согласия.
- Ни один вендор не пишет на своих страницах о безопасности от банов. Это ожидаемо: гарантировать тут нечего.
- n8n и Make не упрощают задачу: им всё равно нужен свой токен Meta или обёртка.

### Gaps
- Нет независимых данных о надёжности Zernio, Upload-Post, Blotato, Post for Me (отзывы с Reddit недоступны, остались вендорские страницы и одна жалоба на Trustpilot).
- Не проверено, поддерживает ли Zernio метку AI и отдаёт ли число подписчиков в аналитике.
- Не проверено, включает ли облачный Postiz провайдер Instagram Standalone без Facebook Page.
- Later и актуальные планы Publer не проверены.

## 4. Неофициальные методы и их риски

### Takeaway
Приватный API и браузерная автоматизация прямо запрещены условиями Instagram и в 2026 году технически нестабильны: issues instagrapi за июнь–ноябрь 2026 это поток сломанных логинов, challenge, требований телефона и селфи. Сами мейнтейнеры советуют для действий, меняющих аккаунт, брать официальный API. Для нового чужого аккаунта этот путь не годится.

### Cited Findings
- Условия Instagram запрещают создавать аккаунты и получать доступ к информации автоматизированными средствами без прямого разрешения, запрашивать, собирать и использовать учётные данные других пользователей, обходить технические ограничения доступа. Instagram вправе удалить контент и отключить аккаунт. API регулируются Meta Platform Terms. [M5, без даты, страница открылась на русском] — [Instagram Terms of Use](https://help.instagram.com/581066165581870)
- instagrapi: библиотека приватного API, 7221 звезда, последний коммит 01.12.2026. Мейнтейнер (16.04.2026) пишет, что для действий, меняющих аккаунт, безопаснее официальные API там, где они покрывают сценарий, а внезапные ограничения это антиабуз Instagram, а не баг библиотеки. [M3] — [instagrapi repo](https://github.com/subzeroid/instagrapi); [issue #2279](https://github.com/subzeroid/instagrapi/issues/2279)
- Руководство instagrapi по гигиене (обновлено 04.05.2026): один аккаунт на один стабильный прокси или IP, та же страна, город и оператор; не логиниться заново по паролю при каждом запуске; новые и восстановленные аккаунты прогревать днями; не запускать пишущую автоматизацию сразу после создания аккаунта; предупреждения о подозрительном входе нельзя надёжно обойти из библиотеки. [M3] — [best-practices.md](https://github.com/subzeroid/instagrapi/blob/master/docs/usage-guide/best-practices.md); [issue #2424](https://github.com/subzeroid/instagrapi/issues/2424)
- Свежие сбои, 2026: логин падает с требованием обновить версию приложения (20.08 и 18.09.2026); `challenge_required` без возможности войти (04.07.2026); 403 Login Required при загрузке (04.06.2026); цикл «подтвердите вход», два аккаунта показаны как suspended и ожили после телефона и селфи (18–19.10.2026); свежие сессии разлогиниваются через 1–18 минут после первого действия записи (24.11.2026, открыт). [M3] — [#2773](https://github.com/subzeroid/instagrapi/issues/2773); [#2807](https://github.com/subzeroid/instagrapi/issues/2807); [#2718](https://github.com/subzeroid/instagrapi/issues/2718); [#2582](https://github.com/subzeroid/instagrapi/issues/2582); [#2890](https://github.com/subzeroid/instagrapi/issues/2890); [#2979](https://github.com/subzeroid/instagrapi/issues/2979)
- Более старые свидетельства (возможно устарело): все аккаунты умирают через 10–20 минут после лайков и комментариев (12.08.2025); аккаунт помечен после 40 сообщений при сохранённой сессии и хороших прокси, другой пользователь получил блок с требованием селфи после года работы только на чтение (февраль–март 2025). [M3] — [#2279](https://github.com/subzeroid/instagrapi/issues/2279); [#2136](https://github.com/subzeroid/instagrapi/issues/2136)
- Браузерная автоматизация и «телефонные фермы»: рынок существует, TokPortal продаёт публикацию с настоящих телефонов с локальными SIM в 20 странах (01.09.2026). Данных о доле банов нет. [M4] — [TokPortal: Graph API vs in-app](https://www.tokportal.com/vs/instagram-graph-api-vs-in-app-reels-posting-reach)
- Вендор DM-автоматизации называет риск бана 11–17% за квартал для браузерных ботов против 0% для официального API и описывает волну Account Integrity с мая 2026. Источников и методики нет, даты на странице противоречивы. Считать маркетингом. [M4] — [PilotDM blog](https://www.pilotdm.com/blog/instagram-account-ban-2026-what-is-happening-and-how-to-stay-safe)
- Зачем их всё же используют (по тем же источникам): личные аккаунты, которые API не обслуживает; полный выбор музыки и трендового звука; стикеры и нативные функции; действия вовлечения (лайки, подписки, сообщения); массовые сетки аккаунтов. [M4][M3] — [TokPortal](https://www.tokportal.com/vs/instagram-graph-api-vs-in-app-reels-posting-reach); [instagrapi #2136](https://github.com/subzeroid/instagrapi/issues/2136)

### Inferences
- Для нашей задачи неофициальный путь проигрывает по всем критериям оценки: не работает без присмотра (challenge требует человека), требует пароль клиента и вход из новой страны, ломается от обновлений Instagram.
- Требование телефона и селфи после challenge означает, что при блоке восстановить аккаунт сможет только клиент. Для чужого тестового аккаунта это неприемлемо.

### Gaps
- Количественных данных о частоте банов при приватном API или браузерных ботах в 2025–2026 нет. Есть только отдельные отчёты и вендорские оценки.
- Reddit как источник отзывов недоступен.
- Официального заявления Meta о «волне» блокировок 2026 не нашёл, только блоги сервисов восстановления аккаунтов.

## 5. Что на самом деле вызывает баны, ограничения и потерю рекомендаций

### Takeaway
Официально описаны три группы причин: спам-поведение (очень высокая частота действий, покупка вовлечённости), неоригинальный или низкокачественный контент (перезаливы, водяные знаки, рамки, размытое видео, текст на весь кадр), неразмеченный реалистичный AI-контент. Публикация через официальный API или планировщик в этих правилах не фигурирует, но заявления Мосcери об этом известны только в пересказе. Про логины из новых стран, прогрев новых аккаунтов и точную частоту постинга официальных правил нет.

### Cited Findings

**Спам и автоматизация**
- Стандарт Meta о спаме запрещает контент и действия с очень высокой частотой, вручную или автоматически; аккаунт с меньшей частотой тоже могут ограничить, если есть другие признаки спама или неподлинности. Запрещены покупка и продажа аккаунтов и вовлечённости, обманные ссылки. Последняя датированная редакция 26.06.2024 (возможно устарело). [M1] — [Meta: Spam standard](https://transparency.meta.com/policies/community-standards/spam/)
- Условия Instagram: нельзя автоматизированный доступ без разрешения, нельзя собирать и использовать чужие учётные данные, аккаунт не должен быть ранее отключён за нарушения, нельзя создавать аккаунты для других без их прямого разрешения. [M5] — [Instagram Terms of Use](https://help.instagram.com/581066165581870)

**Рекомендации и Account Status**
- Instagram старается не рекомендовать: неоригинальный контент, взятый из другого источника с незначительными правками; длинные подписи, не связанные с содержанием; сети согласованных комментариев; ложный контент. Аккаунты не рекомендуются, если недавно нарушали правила, покупали лайки, забанены в рекламе, либо часто публикуют фотореалистичного AI-персонажа без метки AI-generated profile. [M5, без даты] — [Help Center: Recommendations on Instagram](https://help.instagram.com/313829416281232)
- Reels показывают реже, если они без звука, размытые или в низком разрешении, содержат рамки, логотипы или водяные знаки, большая часть кадра закрыта текстом, либо это не оригинальное видео. В плюс: вертикальная съёмка, музыка из библиотеки Instagram или оригинальный звук. [M5, без даты] — [Help Center: What kind of reels you may see](https://help.instagram.com/1525585517644948)
- Статус проверяется в Account Status (для professional-аккаунтов): видно, может ли контент рекомендоваться, какие публикации нарушают правила, там же запрос пересмотра. Если аккаунт не допущен к рекомендациям, не рекомендуется ни одна его публикация. Правила касаются публичных аккаунтов и показов не подписчикам. [M5, без даты] — [Help Center: Recommendation eligibility](https://help.instagram.com/653964212890722)
- Новый Reel сначала показывают небольшой аудитории независимо от числа подписчиков, при хорошем отклике круг расширяют. При одинаковых роликах рекомендуется только оригинал. Допустимый контент без видимых водяных знаков. Опубликовано 30.04.2024 (возможно устарело). [M4] — [Instagram Creators: recommendations and originality](https://creators.instagram.com/recommendations-and-originality)

**Оригинальность (обновление 2026)**
- 30.04.2026 Instagram распространил правила оригинальности с Reels на фото и карусели. Аккаунты, которые в основном перезаливают чужое, теряют рекомендации. Рамка, водяной знак, субтитры или упоминание автора в подписи не делают контент оригинальным. Право на рекомендации возвращается, когда значимая доля публикаций за скользящие 30 дней оригинальна. Проверка и апелляция в Account Status. (Старше 6 месяцев на месяц, правило действующее.) [M4] — [Instagram Creators: Rewarding original creators](https://creators.instagram.com/blog/rewarding-original-creators-on-instagram)
- Оригинальный контент это то, что вы сняли или создали сами, либо существенно переработали с добавлением смысла. Правила оригинальности отдельны от правил об интеллектуальной собственности, разрешения на чужие материалы нужно получать самим. [M4, без даты] — [Original content guidelines](https://creators.instagram.com/original-content-guidelines/)
- Повторы: trial reel может получить ограниченный охват, если Instagram обнаружит, что этот же контент уже публиковался. Это прямое признание детекции дублей. [M5] — [Help Center: About trial reels](https://help.instagram.com/1013292530224018)

**AI-контент**
- Meta требует метку для фотореалистичного видео и реалистично звучащего аудио, созданных или изменённых цифровыми средствами, включая AI. Примеры: реалистичное видео людей на рынке, Reel с реалистичной AI-озвучкой. Изображения размечать не обязательно. За отсутствие метки возможны санкции. Метка может ставиться автоматически по отраслевым сигналам в файле. [M5, без даты] — [Help Center: Label AI content](https://help.instagram.com/761121959519495)
- Через API метка ставится параметром `is_ai_generated=true` (с 22.06.2026). По документации Upload-Post снять её после публикации нельзя. [M1][M2] — [Changelog](https://developers.facebook.com/docs/instagram-platform/changelog); [Upload-Post: Upload Video](https://docs.upload-post.com/api/upload-video)

**Музыка и авторские права**
- Пользователь заверяет, что владеет контентом или имеет права; музыка регулируется отдельным Music Guidelines; за повторные нарушения прав аккаунт могут отключить. [M5] — [Instagram Terms of Use](https://help.instagram.com/581066165581870)
- С 30.07.2026 API не отдаёт `media_url` для видео с защищённым или лицензионным звуком и для роликов, помеченных за нарушение авторских прав. У медиа есть поле `copyright_check_information`. То есть каждое загруженное видео проходит проверку звука. [M1] — [Changelog](https://developers.facebook.com/docs/instagram-platform/changelog); [IG Media reference](https://developers.facebook.com/documentation/instagram-platform/reference/instagram-media.md)

**Публикация через API и охват**
- В пересказе Kontentino (19.10.2026, вендор планировщика, первичных ссылок нет): Мосcери 29.03.2025 сказал, что отложенные посты не влияют на охват; 28.08.2026 про Reels, что разницы в охвате нет; в октябре 2024, что водяной знак с собственным логотипом на охват не влияет. [M4] — [Kontentino: does scheduling hurt reach](https://www.kontentino.com/blog/does-scheduling-instagram-posts-hurt-reach/)
- Последнее расходится с Help Center, где логотипы и водяные знаки названы причиной редких показов. [M5] — [Help Center: What kind of reels you may see](https://help.instagram.com/1525585517644948)
- Данных о разнице охвата нет: вендор нативной публикации признаёт, что Meta не публикует правила о пониженном охвате для Graph API, и своих замеров не приводит (01.09.2026). Единственный свежий эксперимент в подборке Kontentino это один аккаунт и по 5 постов на метод. [M4] — [TokPortal](https://www.tokportal.com/vs/instagram-graph-api-vs-in-app-reels-posting-reach); [Kontentino](https://www.kontentino.com/blog/does-scheduling-instagram-posts-hurt-reach/)

**Частота, хэштеги, прогрев**
- Исследование Buffer (13.08.2025, возможно устарело): около 2,1 млн постов и 102 тыс. аккаунтов; 3–5 постов в неделю дают заметно больший рост, чем 1–2, дальше отдача падает; отдельных выводов для новых аккаунтов нет; это корреляция. [M4] — [Buffer: how often to post](https://buffer.com/resources/how-often-to-post-on-instagram/)
- Официальной нормы частоты нет: по сниппетам поиска Мосcери в марте 2025 говорил, что идеального числа не существует, а совет 2021 года был про пару постов в неделю и пару сторис в день. Первичных ссылок нет. [M4] — [Kontentino](https://www.kontentino.com/blog/does-scheduling-instagram-posts-hurt-reach/)
- Хэштеги: API принимает до 30 в подписи. В пересказе (20.07.2026, без первички) Мосcери говорил, что хэштеги работают как контекст, но охват почти не увеличивают. Сообщения о лимите в 5 хэштегов не подтверждены. [M1][M4] — [IG User media reference](https://developers.facebook.com/docs/instagram-platform/instagram-graph-api/reference/ig-user/media); [Kontentino: hashtags](https://www.kontentino.com/q-and-a/instagram-hashtags-reach/)
- Прогрев: официальных правил нет. Единственный внятный текст написан для приватного API: начинать с чтения, наращивать действия днями, не менять пароль, почту, профиль и поведение одновременно с нового адреса. [M3] — [instagrapi best-practices.md](https://github.com/subzeroid/instagrapi/blob/master/docs/usage-guide/best-practices.md)
- Непроверенный гайд (14.03.2026, без ссылок на Meta, возможно устарело) советует случайную задержку перед публикацией, не постить одинаковое в несколько аккаунтов и не публиковать по точному расписанию. [M4] — [DEV: automate Instagram posts without getting banned](https://dev.to/fermainpariz/how-to-automate-instagram-posts-in-2026-without-getting-banned-3nc0)

### Inferences
- Главные риски для тестового аккаунта отеля лежат не в способе публикации, а в контенте: стоковые или чужие ролики, водяные знаки генераторов и редакторов, лицензионная музыка в файле, реалистичная AI-озвучка без метки, одинаковые ролики.
- Второй по важности риск это доступ: вход в аккаунт из Таиланда по паролю клиента. Официального правила нет, но это нарушение условий (использование чужих учётных данных) и самый частый практический повод для challenge по опыту instagrapi.
- Для нового аккаунта безопасная частота это 1 Reel в день или реже, в разное время. Это консервативный вывод из стандарта о спаме и данных Buffer, а не официальная норма.
- Статус рекомендаций через API не читается (в справочниках такого поля нет), поэтому проверка Account Status остаётся ручным шагом клиента.

### Gaps
- Первичных записей заявлений Мосcери найти не удалось, всё в пересказе вендоров.
- Нет официальных данных о том, как Instagram оценивает вход из новой страны, VPN и IP дата-центров.
- Нет официальных правил прогрева нового аккаунта и минимального возраста аккаунта для рекомендаций.
- Не подтверждён лимит в 5 хэштегов.
- Не найдено контролируемых сравнений охвата API и приложения.
- Не проверена дата последней редакции Terms of Use.

## 6. Безопасная передача тестового аккаунта

### Takeaway
Пароль не нужен и не должен передаваться: доступ выдаётся через OAuth, владелец входит в Instagram сам на своём устройстве. В варианте с обёрткой это одна ссылка. В варианте со своим приложением Meta это два шага клиента: принять приглашение Instagram Tester в веб-версии и пройти вход по Login URL.

### Cited Findings
- Кто создаёт приложение Meta: разработчик. Приложение принадлежит его business portfolio, он admin; в конфигурации выбирает нужные разрешения и сохраняет HTTPS redirect URL, получает Login URL с `config_id`. [M1] — [Get started (Unified Login)](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/get-started.md)
- Приглашение тестера: Generate access tokens → Add account → Instagram Tester. Владелец принимает в веб-версии Instagram: Settings > Website permissions > Apps and websites > Tester Invites. Кнопка Generate token требует входа в этот Instagram в браузере того, кто её нажимает. [M1] — [Get started (Unified Login)](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/get-started.md)
- Вход клиента по Login URL: выбирает business portfolio и аккаунт Instagram. У каждого professional-аккаунта portfolio уже есть. Вход идёт в браузере, не в приложении Instagram. Если клиент уже залогинен в Facebook, вариант входа через Instagram может не показаться, помогает `prompt=login`. [M1] — [Migration guide](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-instagram-login/migration-guide.md); [Eligibility and troubleshooting](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/eligibility-and-troubleshooting.md)
- Аккаунт надо заранее перевести в professional, иначе ошибка `#10`; в окне входа это сделать нельзя. [M1] — [Eligibility and troubleshooting](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/eligibility-and-troubleshooting.md)
- Ненужные разрешения в конфигурации снимаются галочками; по умолчанию туда попадают сообщения и реклама. [M1] — [Create a Meta App for Instagram Platform](https://developers.facebook.com/documentation/development/create-an-app/other-app-types/instagram-apis.md); [Permissions](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/permissions.md)
- Отзыв и поломка доступа: токен Unified Login перестаёт работать, когда клиент убирает приложение из portfolio или переносит аккаунт; тогда не повторять запросы, а просить подключиться заново. [M1] — [Authentication](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/authentication.md)
- Вариант с обёрткой: Zernio выдаёт handoff-ссылку и QR на 30 минут; Upload-Post выдаёт `access_url` на 48 часов, клиент входит только в свои соцсети и может отозвать доступ; Postiz выдаёт connect link на 1 час и перед переходом объясняет, что значит подключение. [M2][M3] — [Zernio: Connecting accounts](https://docs.zernio.com/guides/connecting-accounts); [Upload-Post guide](https://www.upload-post.com/how-to/let-clients-connect-social-media-accounts/); [Postiz v2.26.0](https://github.com/gitroomhq/postiz-app/releases/tag/v2.26.0)
- Запрет на передачу пароля следует из условий Instagram: нельзя запрашивать, собирать и использовать учётные данные других пользователей. [M5] — [Instagram Terms of Use](https://help.instagram.com/581066165581870)
- При блоке по подозрению Instagram требует подтверждения телефоном и селфи, которые может пройти только владелец (отчёт 19.10.2026). [M3] — [instagrapi #2890](https://github.com/subzeroid/instagrapi/issues/2890)
- Trial reels и рекомендации требуют публичного аккаунта. [M5] — [Help Center: About trial reels](https://help.instagram.com/1013292530224018); [Help Center: Recommendation eligibility](https://help.instagram.com/653964212890722)

### Inferences
- Кнопку Generate token в дашборде использовать не стоит: это вход в аккаунт клиента из браузера разработчика, то есть из Таиланда. Правильный путь это Login URL, открытый клиентом у себя.
- Код из redirect живёт недолго (в Instagram Login 1 час), поэтому обмен кода на токен должен происходить автоматически на нашем redirect-эндпоинте, без пересылки кода в мессенджере.
- Тип аккаунта лучше Business: он подходит всем инструментам (Make не поддерживает Creator), а музыка из библиотеки нам не нужна.
- Двухфакторная защита и доступ клиента к почте и телефону аккаунта нужны не для API, а на случай проверки со стороны Instagram.

### Gaps
- Не нашёл официальной страницы о том, влияет ли смена пароля на токены Unified Login.
- Не проверено на практике, сколько экранов проходит клиент в Unified Login и не требует ли вход аккаунта Facebook.
- Неизвестно, откуда клиент ведёт аккаунт. Если из России, то, насколько мне известно (источник в этой работе не проверялся), Instagram там заблокирован и вход идёт через VPN, что само даёт прыжки по странам.

## 7. Итог: маршрут, чек-лист против бана, запрос клиенту, открытые вопросы

### Takeaway
Публиковать только через официальный Content Publishing API. Основной маршрут для скелета: обёртка с одобренным приложением Meta и подключением клиента по OAuth-ссылке. Запасной: своё приложение Meta в Development mode через Unified Login и роль Instagram Tester. Приватный API и браузерные боты исключены.

### Cited Findings

**Рекомендуемый маршрут**
- Обёртка поверх официального API за интерфейсом `Publisher` (publish, status, metrics), чтобы реализацию можно было заменить. Кандидаты по порядку проверки: Zernio (2 аккаунта бесплатно, handoff-ссылка, аналитика), Upload-Post (10 загрузок бесплатно, приём файла без публичного хостинга, `is_ai_generated`, `first_comment`), Postiz Cloud (7 дней пробного периода, connect links, самое большое сообщество). [M2][M3] — [Zernio pricing](https://zernio.com/pricing.md); [Upload-Post: Upload Video](https://docs.upload-post.com/api/upload-video); [Postiz pricing](https://postiz.com/pricing)
- Почему обёртка первой: новое своё приложение обязано идти через Unified Login с business portfolio, а видимость постов из Development mode не подтверждена. Приложение вендора уже в Live с одобренными разрешениями. [M1][M3] — [Migration guide](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-instagram-login/migration-guide.md); [App Modes](https://developers.facebook.com/docs/development/build-and-test/app-modes); [Postiz #2350](https://github.com/gitroomhq/postiz-app/issues/2350)

**Запасной маршрут**
- Своё приложение Meta: business portfolio, use case Manage messaging & content on Instagram, конфигурация Unified Login с `instagram_basic`, `instagram_content_publish`, `instagram_manage_insights`, клиент как Instagram Tester, вход по Login URL, токен системного пользователя, публикация на `graph.facebook.com/v27.0` по схеме контейнер → статус → publish, видео по публичному URL или через rupload. [M1] — [Get started (Unified Login)](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/get-started.md); [Content publishing](https://developers.facebook.com/docs/instagram-platform/content-publishing)
- Запускать настройку запасного маршрута параллельно в первый день на своём аккаунте: он бесплатный и снимает зависимость от вендора. [M1] — [Get started (Unified Login)](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/get-started.md)

**Чек-лист против бана (у каждого пункта источник)**
1. Только официальный Content Publishing API, напрямую или через обёртку. Никакого приватного API, браузерных ботов, эмуляторов. — [Instagram Terms of Use](https://help.instagram.com/581066165581870); [instagrapi #2279](https://github.com/subzeroid/instagrapi/issues/2279)
2. Пароль клиента не запрашиваем и не храним. Доступ только через OAuth, отзывается клиентом в настройках. — [Instagram Terms of Use](https://help.instagram.com/581066165581870); [Authentication (Unified Login)](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/authentication.md)
3. В аккаунт никто не входит из Таиланда. Клиент проходит OAuth на своём обычном устройстве и в своей сети. Кнопку Generate token в дашборде не используем. — [Get started (Unified Login)](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/get-started.md); [instagrapi best-practices.md](https://github.com/subzeroid/instagrapi/blob/master/docs/usage-guide/best-practices.md)
4. Аккаунт заранее переведён в professional, публичный, профиль заполнен без нарушений в имени, фото и био. — [Eligibility and troubleshooting](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/eligibility-and-troubleshooting.md); [Help Center: Recommendation eligibility](https://help.instagram.com/653964212890722)
5. Запрашиваем минимум разрешений: basic, content_publish, manage_insights. Сообщения и рекламу снимаем. — [Permissions (Unified Login)](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/permissions.md); [Postiz #2350](https://github.com/gitroomhq/postiz-app/issues/2350)
6. Контент оригинальный: свои съёмки отеля или материалы с правами, каждая сцена собрана нами. Никаких перезаливов и чужих клипов с косметической правкой. — [Rewarding original creators (30.04.2026)](https://creators.instagram.com/blog/rewarding-original-creators-on-instagram); [Help Center: Recommendations](https://help.instagram.com/313829416281232)
7. В кадре нет водяных знаков и логотипов генераторов и редакторов, нет рамок, текст не закрывает большую часть кадра, видео вертикальное 9:16, резкое, со звуком. — [Help Center: What kind of reels you may see](https://help.instagram.com/1525585517644948)
8. Файл проверяется на соответствие спецификации до загрузки: MP4, H.264 или HEVC, AAC, 23–60 FPS, до 300 MB, от 3 секунд. — [IG User media reference](https://developers.facebook.com/docs/instagram-platform/instagram-graph-api/reference/ig-user/media)
9. Звук только свой или с лицензией, разрешающей коммерческое использование. Коммерческие треки в файл не вшиваем. — [Instagram Terms of Use](https://help.instagram.com/581066165581870); [Changelog 30.07.2026](https://developers.facebook.com/docs/instagram-platform/changelog)
10. Реалистичное AI-видео и реалистичная AI-озвучка публикуются с `is_ai_generated=true`. — [Help Center: Label AI content](https://help.instagram.com/761121959519495); [Changelog 22.06.2026](https://developers.facebook.com/docs/instagram-platform/changelog)
11. Каждый Reel уникален. Один и тот же файл не публикуется повторно и не уходит в несколько аккаунтов. — [Help Center: About trial reels](https://help.instagram.com/1013292530224018); [Recommendations and originality](https://creators.instagram.com/recommendations-and-originality)
12. Частота: не больше одного Reel в день, 3–5 штук за окно теста, время публикации с разбросом, без пачек. — [Meta: Spam standard](https://transparency.meta.com/policies/community-standards/spam/); [Buffer study](https://buffer.com/resources/how-often-to-post-on-instagram/)
13. Никакого автоматического вовлечения: лайков, подписок, комментариев, сообщений, накруток. — [Meta: Spam standard](https://transparency.meta.com/policies/community-standards/spam/); [Help Center: Recommendations](https://help.instagram.com/313829416281232)
14. Подписи по теме ролика, 3–5 уместных хэштегов, без длинных нерелевантных текстов и приманок на вовлечение. — [Help Center: Recommendations](https://help.instagram.com/313829416281232); [Kontentino: hashtags](https://www.kontentino.com/q-and-a/instagram-hashtags-reach/)
15. Публикация идемпотентна: статус контейнера опрашивается раз в минуту до 5 минут, при `ERROR` не больше одной повторной попытки с паузой, перед повтором проверяем, не вышел ли пост. Известен случай, когда Instagram опубликовал пост, отклонив `media_publish`. — [Content publishing](https://developers.facebook.com/docs/instagram-platform/content-publishing); [Postiz v2.26.0](https://github.com/gitroomhq/postiz-app/releases/tag/v2.26.0)
16. Перед каждой публикацией читаем `content_publishing_limit`, версия API вынесена в конфиг (сейчас v27.0). — [Content Publishing Limit](https://developers.facebook.com/documentation/instagram-platform/instagram-graph-api/reference/ig-user/content_publishing_limit.md); [Graph API changelog](https://developers.facebook.com/docs/graph-api/changelog)
17. Токены лежат только на сервере, в логи и URL не попадают; при ошибке токена запросы прекращаются до повторного подключения. — [Authentication (Unified Login)](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/authentication.md)
18. Сначала полный прогон на своём аккаунте, включая проверку, что Reel виден без входа. Клиентский аккаунт подключается только после этого. — [Get started (Unified Login)](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/get-started.md); [App Modes](https://developers.facebook.com/docs/development/build-and-test/app-modes)
19. После первого Reel клиент смотрит Account Status. При любом ограничении конвейер останавливается, а не повторяет попытки. — [Help Center: Recommendation eligibility](https://help.instagram.com/653964212890722); [instagrapi best-practices.md](https://github.com/subzeroid/instagrapi/blob/master/docs/usage-guide/best-practices.md)
20. Метрики читаем редко (раз в несколько часов), учитываем задержку до 48 часов и пустые ответы. — [IG Media insights](https://developers.facebook.com/docs/instagram-platform/reference/instagram-media/insights)

**Что запросить у клиента (точный список)**
1. Имя тестового аккаунта (@handle). Пароль не нужен. — [Instagram Terms of Use](https://help.instagram.com/581066165581870)
2. Перевести аккаунт в professional, тип Business, сделать публичным. — [Overview](https://developers.facebook.com/documentation/instagram-platform/overview.md); [Make: Instagram for Business](https://apps.make.com/instagram-business)
3. Заполнить профиль до первой публикации: фото, имя, описание, ссылка. — [Help Center: Recommendation eligibility](https://help.instagram.com/653964212890722)
4. Сказать, когда и из какой страны создан аккаунт, с какого устройства им пользуются, были ли ограничения. Прислать скриншот Account Status. — [Help Center: Recommendation eligibility](https://help.instagram.com/653964212890722)
5. Держать под рукой почту и телефон аккаунта и включить двухфакторную защиту на случай проверки. — [instagrapi #2890](https://github.com/subzeroid/instagrapi/issues/2890)
6. Согласовать время и пройти подключение на своём обычном устройстве. Вариант с обёрткой: открыть нашу ссылку, войти в Instagram, разрешить доступ (ссылка живёт от 30 минут до 48 часов в зависимости от сервиса). — [Zernio: Connecting accounts](https://docs.zernio.com/guides/connecting-accounts); [Upload-Post guide](https://www.upload-post.com/how-to/let-clients-connect-social-media-accounts/)
7. Вариант со своим приложением: открыть instagram.com, Settings > Website permissions > Apps and websites > Tester Invites, принять приглашение; затем открыть наш Login URL и разрешить доступ. — [Get started (Unified Login)](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/get-started.md)
8. На время теста не входить с новых устройств и через новые VPN, не менять пароль и почту. — [instagrapi best-practices.md](https://github.com/subzeroid/instagrapi/blob/master/docs/usage-guide/best-practices.md)
9. Передать материалы отеля с подтверждением прав: фото, видео, логотип, тексты. Подтвердить, можно ли использовать AI-видео и AI-голос и что они будут помечены. — [Original content guidelines](https://creators.instagram.com/original-content-guidelines/); [Help Center: Label AI content](https://help.instagram.com/761121959519495)
10. Разрешение опубликовать 3–5 публичных Reels, язык подписей, желаемые часы публикации (часовой пояс Бали). — [Buffer study](https://buffer.com/resources/how-often-to-post-on-instagram/)
11. После первого Reel и в конце теста прислать скриншот Account Status. — [Help Center: Recommendation eligibility](https://help.instagram.com/653964212890722)
12. После теста отозвать доступ: Settings > Website permissions > Apps and websites, удалить приложение. Мы удаляем токены. — [Authentication (Unified Login)](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/authentication.md)

### Inferences
- Аргумент для клиента на вопрос «что вы делаете, чтобы не забанили» сводится к четырём вещам: официальный API, вход только самим владельцем через OAuth, оригинальный размеченный контент, низкая частота без автоматического вовлечения. Всё остальное в чек-листе это детали исполнения.
- Гарантировать отсутствие ограничений нельзя ни одним методом. Честная формулировка: мы убираем известные и документированные причины.
- Запасной маршрут полезно довести до рабочего состояния даже при успехе основного: он показывает, что система не привязана к вендору.
- Пункты про прогрев, профиль и двухфакторную защиту опираются на практику и косвенные источники, а не на правила Instagram. В отчёте их стоит подавать как меры предосторожности.

### Gaps
Открытые вопросы и утверждения со статусом «не проверено»:
1. Публичная видимость Reels из приложения в Development mode. Общая дока Meta говорит «только для ролей», гайды вендоров подразумевают обратное. Нужен тест.
2. Обязательность `instagram_manage_messages` и варианты срока токена в конфигурации Unified Login.
3. Экраны входа Unified Login для владельца аккаунта в Development mode, выбор portfolio.
4. Resumable upload на Unified Login: в таблице требований есть, на странице resumable не назван.
5. Лимит публикаций: 100 или 50 в сутки. Читать живое значение.
6. Возвращаются ли `views` и `reach` для аккаунта с 0–100 подписчиков и с какой задержкой.
7. Заявления Мосcери об охвате, водяных знаках, хэштегах и частоте известны только в пересказе вендоров.
8. Волна блокировок 2026 (Account Integrity, «10 миллионов аккаунтов») описана только блогами вендоров и сервисов восстановления.
9. Как Instagram оценивает вход из новой страны и VPN: официального источника нет.
10. Жалоба на Trustpilot о сохранении доступа Zernio после отключения: один отзыв, не проверено.
11. Reddit не прочитан (домен закрыт), лимит веб-поиска исчерпан: Later, актуальные планы Publer, native-нода Instagram в n8n, свежие треды сообществ не проверены.
12. Лимит в 5 хэштегов и требования к длительности для попадания во вкладку Reels не подтверждены.
13. Сбой входа после миграции 9 июня 2026 (форум Meta): неизвестно, исправлен ли и затрагивает ли Unified Login.
14. Запись changelog от 28.09.2026 про caption add-ons известна по сниппету поиска, при прямом чтении не найдена.
