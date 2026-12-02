# Данные Instagram для поиска аккаунтов в нише и мониторинга Reels (состояние на 2 декабря 2026)

Как читать заметки:
- У каждого ключевого факта стоит дата источника. «прочитано 02.12.2026» значит живая страница или API без собственной даты, прочитанные в день исследования.
- [СТАРОЕ] значит источник старше 6 месяцев (до июня 2026), факт мог устареть.
- Метка метода, которым найден факт: [WS] веб-поиск; [DOC] документация и каталоги вендоров (Meta docs, публичный Apify Store API, OpenAPI HikerAPI, доки ScrapeCreators); [GH] GitHub через gh; [COM] сообщество (трекеры Issues акторов Apify через браузер, Hacker News через Algolia API).
- Ничего не запускалось и не покупалось. Поля и цены взяты из документации, примеров ответов и публичных каталогов, не из живых прогонов. Реальную заполненность полей (особенно shares) надо проверить коротким тестом в первый день.
- Цены Apify указаны в формате FREE / Starter (BRONZE) / Scale (SILVER) / Business (GOLD) за одно событие.
- Всё, что перечислено в подразделах Gaps, имеет статус «не проверено». Исследование остановлено по команде координатора; веб-поиск оборвался раньше из-за общего лимита сессии.

## 1. Какие источники отдают метрики Reels (views/plays, likes, comments, shares) и под какими полями

### Takeaway
Views, likes и comments чужих Reels отдают все источники, включая официальный Business Discovery (`view_count`, `like_count`, `comments_count`). Счётчик shares для чужих Reels официальный API не отдаёт вообще; он есть только у неофициальных источников (`sharesCount` у Apify как платная надбавка, `reshare_count` у HikerAPI) и в 2026 году пропадал на месяцы.

### Cited Findings

Официальный API (Meta):
- [DOC] `view_count`: «View count for Instagram Reels, which includes both paid and organic metrics», поле «Available for Business Discovery API only». То есть официальные просмотры чужого рилса включают платные показы и не разделяются на органику и рекламу (прочитано 02.12.2026) — [IG Media reference](https://developers.facebook.com/documentation/instagram-platform/reference/instagram-media)
- [DOC] `view_count` появился 16.06.2025 («only available using the Business Discovery API for Instagram Reels»). Запись от 03.12.2025 говорила, что в Business Discovery `view_count` считает только просмотры Instagram. Запись от 22.04.2026 это отменяет: «The `view_count` field now returns combined Instagram and Facebook views for crossposted video content». Две записи противоречат друг другу, действует более поздняя — [Instagram Platform changelog](https://developers.facebook.com/documentation/instagram-platform/changelog)
- [DOC] `shares_count` («Number of times the media has been shared. Available for FEED and REELS media») добавлен 22.04.2026, но «Not accessible through Business Discovery or hashtag API endpoints» и только для Facebook Login. `saved_count`: только владелец или принятый соавтор. `total_views_count`: «Not accessible through Business Discovery… use `view_count` instead». `reposts_count` помечен как публичное поле, про Business Discovery документация молчит, сказано только «Not accessible through hashtag API endpoints» (прочитано 02.12.2026) — [IG Media reference](https://developers.facebook.com/documentation/instagram-platform/reference/instagram-media)
- [DOC] Пост Meta от 22.04.2026 [СТАРОЕ, 7 мес.]: новые Reposts Count, Saved Count, Shares Count на Media endpoint, агрегаты Total Views/Likes/Comments; для чужих медиа всё это доступно только через Collaborative Media (где ты принятый соавтор) и `view_count` в Business Discovery — [Meta for Developers blog](https://developers.facebook.com/blog/post/2026/04/22/instagram-api-updates-for-partnerships-metrics-collaboration-and-engagement/)
- [DOC] `like_count` «omitted if the media owner has hidden like counts» при чтении через чужие эндпоинты; `media_url` с 30.07.2026 может отсутствовать (лицензионная музыка или владелец запретил скачивание), рекомендовано падать на `permalink` или `thumbnail_url` — [IG Media reference](https://developers.facebook.com/documentation/instagram-platform/reference/instagram-media); [changelog](https://developers.facebook.com/documentation/instagram-platform/changelog)

Apify, официальный актор `apify/instagram-reel-scraper`:
- [DOC] Поля вывода: `id`, `shortCode`, `url`, `type`, `productType`, `caption`, `hashtags`, `mentions`, `likesCount`, `commentsCount`, `videoViewCount`, `videoPlayCount`, `videoDuration`, `timestamp`, `ownerId`, `ownerUsername`, `ownerFullName`, `locationName`, `taggedUsers`, `sponsors`, `paidPartnership`, `musicInfo`, `latestComments`, `isPinned`, `videoUrl`, `displayUrl`. В примере у одного рилса `"videoViewCount": 4073` и `"videoPlayCount": 10977`, разницу README не объясняет (прочитано 02.12.2026) — [README актора](https://apify.com/apify/instagram-reel-scraper)
- [DOC] Shares: вход `includeSharesCount` («Extract the number of shares for each reel. Available for paying users only», по умолчанию `false`). Отдельное событие `shares-count`: $0.007 / $0.006 / $0.005 / $0.004 за рилс сверх базовой цены (тариф действует с 11.03.2026, прочитано 02.12.2026) — [input schema](https://apify.com/apify/instagram-reel-scraper/input-schema); [Apify API, карточка актора](https://api.apify.com/v2/acts/apify~instagram-reel-scraper)
- [DOC] Changelog 01.10.2026: добавлено `sharesCount` («the number of times a post was shared»), оно `null`, если владелец скрыл счётчик; `reshareCount` объявлен устаревшим и всегда пустой — [changelog актора](https://apify.com/apify/instagram-reel-scraper/changelog.md)
- [COM] Поддержка Apify (≈25.11.2026): «By default, the sharesCount field isn't included… turn on the Include shares count option… this is a paid add-on» — [issue «Missing sharesCount Field in Reels Data»](https://apify.com/apify/instagram-reel-scraper/issues/missing-sharescount-qjk42lnVEhKeM8cwc)
- [COM] История поля shares у Apify [СТАРОЕ, реплики 1–2 года назад]: сначала «part of the details is only available for the logged-Instagram users and the actor can not get such details because of legal reasons», потом «temporarily unlocked… Shares are available… as reshareCount… These values are unstable and may change or disappear at any time», потом добавили опцию для рилсов — [issue «Please add shares»](https://apify.com/apify/instagram-reel-scraper/issues/please-add-shares-PPh9gEdEUDTh8ItDK)
- [COM] Пользователь с ~100 тыс. постов в месяц: `reshareCount` перестал приходить 22.01.2026 (до этого был примерно у 90% рилсов), тест 28.09.2026 дал 0 из 442. Ответ Apify (≈октябрь 2026): «The share count for reels is back in the output, now in the sharesCount field… reshareCount is no longer returned». То есть счётчик shares отсутствовал около 8 месяцев 2026 года — [issue «reshareCount no longer returned since 2026-01-22»](https://apify.com/apify/instagram-hashtag-scraper/issues/resharecount-no-long-nhuGsPpseKsYSMpUs)
- [COM] Поддержка Apify (≈октябрь 2026): «The videoViewCount has been deprecated by Instagram recently, and you would need to use videoPlayCount instead… The videoPlayCount extracted by this Actor is the view count you see when you open the profile's reels page in an incognito window… the count presented to logged in users includes metrics from Facebook» — [issue «Video View Count Coming Null»](https://apify.com/apify/instagram-reel-scraper/issues/video-view-count-com-z7HOIEGcT3b6YvWqx)
- [DOC] README: «The Actor scrapes public data, so it gets the same counts Instagram shows a visitor who isn't signed in»; trial reels в выводе не помечены («you can't tell them apart from regular reels within a single run») — [README актора](https://apify.com/apify/instagram-reel-scraper.md)

Apify, `apify/instagram-hashtag-scraper` (поиск по хэштегу или ключевому слову):
- [DOC] Поля рилсов: `videoPlayCount`, `igPlayCount`, `sharesCount`, `reshareCount`; в режиме `keywordSearch` дополнительно `videoViewCount`, `fbLikeCount`, `fbPlayCount`. Пример из README: `likesCount` 457839, `videoPlayCount` 7455139, `sharesCount` 81690, `commentsCount` 3939. `likesCount` равен `-1`, если автор скрыл лайки. Отдельного платного события за shares у этого актора нет, только `result` (прочитано 02.12.2026) — [README](https://apify.com/apify/instagram-hashtag-scraper.md); [Apify API](https://api.apify.com/v2/acts/apify~instagram-hashtag-scraper)

HikerAPI (хостинг приватного мобильного API, авторы instagrapi):
- [DOC] OpenAPI 1.8.4 (прочитано 02.12.2026): пример элемента `"play_count":5041,"ig_play_count":2427,"fb_play_count":2614`, то есть `play_count` равен сумме Instagram и Facebook. Про shares: «on the single-media endpoints Instagram returns reshare_count only for reels», `/g2/user/medias` «includes reshare_count for all media types», «Trial publications have no "reshare_count" field if you need to filter them», `media_repost_count` «absent for about half of posts» на `/v2/media/info/*` — [HikerAPI OpenAPI](https://api.hikerapi.com/openapi.json)

ScrapeCreators:
- [DOC] `/v1/instagram/user/reels`: в примере `play_count`, `ig_play_count`, `like_count`, `comment_count`, `fb_aggregated_like_count`, `fb_aggregated_comment_count`, `has_views_fetching`; поля shares нет. Оговорки: «Play counts may be inaccurate and exclude Facebook views», закреплённые рилсы и подписи не отдаются, `boost_unavailable_reason: null` не означает, что рилс не продвигался (прочитано 02.12.2026) — [docs: user/reels](https://docs.scrapecreators.com/v1/instagram/user/reels)
- [DOC] `/v1/instagram/post`: `video_view_count` (1639) и `video_play_count` (4651) в одном примере, лайки `edge_media_preview_like.count`, комментарии `edge_media_to_parent_comment.count`, флаги `is_paid_partnership`, `is_ad`, `is_affiliate`; счётчика shares нет, только `viewer_can_reshare` (прочитано 02.12.2026) — [docs: post](https://docs.scrapecreators.com/v1/instagram/post)
- [WS] SocialCrawl (перепродаёт ScrapeCreators плюс второй мобильный источник): стандартный эндпоинт оставляет shares пустым, потому что «its upstream has no per-post reshare count»; композитный добирает `reshare_count`, но покрытие «best-effort and varies by account», есть поле `shares_coverage` (прочитано 02.12.2026) — [SocialCrawl profile-reels-full](https://www.socialcrawl.dev/platforms/instagram/profile-reels-full.md)

Прочие:
- [DOC] `memo23/instagram-reel-scraper` (Apify): `playCount` (алиас `videoPlayCount`), `viewCount` всегда `null` («Instagram returns a literal 0 on this route»), `likeCount`, `commentCount`, `sharesCount` включён в базовую цену (`includeSharesCount` по умолчанию `true`), `countsHidden`, `authorFollowerCount`. Как получен счётчик shares, не объясняется (прочитано 02.12.2026) — [README](https://apify.com/memo23/instagram-reel-scraper.md)
- [DOC] `apidojo/instagram-scraper` (Apify): `likeCount`, `commentCount`, `video.playCount`, `isLikeAndViewCountsDisabled`, `isPaidPartnership`, `owner.followerCount`; полей shares нет (прочитано 02.12.2026) — [README](https://apify.com/apidojo/instagram-scraper.md)
- [DOC] Bright Data Instagram Reels: в примере ответа `url`, `user_posted`, `description`, `hashtags`, `num_comments`, `date_posted`, `likes`; «Views» упомянуты только в маркетинговом тексте, shares не упомянуты (страница обновлена 29.11.2026) — [Bright Data](https://brightdata.com/products/web-scraper/instagram/reels)
- [GH] instagrapi, модель `Media`: `play_count`, `view_count`, `like_count`, `comment_count`, `like_and_view_counts_disabled`, `is_paid_partnership`; поля `reshare_count` в модели нет (прочитано 02.12.2026) — [instagrapi/types.py](https://github.com/subzeroid/instagrapi/blob/master/instagrapi/types.py)

Переход на «views»:
- [WS] 07.08.2024 [СТАРОЕ]: Instagram объявил Views основной метрикой для всех форматов, Reels «Plays» переименованы в «Views», повторные просмотры считаются; Views и «Sends per Reach» названы ключевыми метриками для авторов — [Social Media Today](https://socialmediatoday.com/news/instagram-updates-metrics-to-focus-creators-on-views/723645/)
- [DOC] API: 21.01.2025 добавлена метрика `views`, а `plays`, `impressions`, `clips_replays_count`, `ig_reels_aggregated_all_plays_count` сняты (v22.0+, во всех версиях с 21.04.2025); 03.12.2025 добавлены `reels_skip_rate`, `reposts`, `crossposted_views`, `facebook_views` (инсайты своих медиа) — [Instagram Platform changelog](https://developers.facebook.com/documentation/instagram-platform/changelog)

### Inferences
- Shares чужих рилсов можно взять только из неофициальных источников. Практичных вариантов два: `sharesCount` у Apify (надбавка $0.006 за рилс на Starter) и `reshare_count` у HikerAPI. Поле нестабильно: у Apify оно отсутствовало с 22.01.2026 примерно до октября 2026. Система должна жить и без него (считать shares усилителем оценки, а не обязательным полем).
- «Sends per reach» для чужих аккаунтов посчитать нельзя, охват не публичен. Рабочий заменитель: `sharesCount / videoPlayCount` и сравнение с медианой аккаунта.
- Просмотры из разных источников несравнимы. Официальный `view_count` с 22.04.2026 это Instagram + Facebook + платные показы; скрейперы без логина отдают число для незалогиненного посетителя (у Apify `videoPlayCount`, у ScrapeCreators «exclude Facebook views»); HikerAPI отдаёт и сумму, и разбивку `ig_play_count`/`fb_play_count`. Базу аккаунта и «взлетевший» рилс надо считать по одному источнику.
- Органику от платного продвижения не отделяет ни один источник. Для отсева накрутки остаются косвенные признаки: отношения likes/views, comments/views, shares/views к медиане аккаунта, флаги `paidPartnership`/`is_paid_partnership`.
- `videoViewCount` у Apify использовать нельзя (устарел, часто `null`), брать `videoPlayCount`.
- Trial reels и закреплённые рилсы искажают среднее по аккаунту: у Apify есть `skipPinnedPosts` и `skipTrialReels`, у HikerAPI trial reels узнаются по отсутствию `reshare_count`.

### Gaps
- Что именно считает `sharesCount`/`reshare_count` (только отправки в директ или все виды «поделиться»), ни один источник не объясняет.
- Доля `null` в `sharesCount` на реальных аккаунтах ниши не измерена (нужен живой прогон, в рамках исследования запрещён).
- Показывает ли Instagram счётчик shares незалогиненному посетителю веба: Apify пишет, что берёт публичные незалогиненные данные, но раньше писал, что shares видны только залогиненным. Не проверено.
- Отдаётся ли `reposts_count` для чужих медиа через Business Discovery: в документации не сказано.
- Первоисточник Instagram о настройке скрытия счётчика shares не найден (в поиске попадались только пересказы).

## 2. Официальный путь: Business Discovery, Hashtag Search, oEmbed и изменения 2025–2026

### Takeaway
Business Discovery бесплатно и стабильно отдаёт по чужим профессиональным аккаунтам `like_count`, `comments_count` и (с июня 2025) `view_count` рилсов, но не shares и не годится для поиска аккаунтов. Hashtag Search для поиска почти бесполезен: 30 хэштегов за 7 дней, нет `username`, нужен App Review.

### Cited Findings
- [DOC] Business Discovery «Returns data about another Instagram Business or Creator IG User»; ограничение: «Data about age-gated Instagram Business IG Users will not be returned». Нужен Facebook User access token с `instagram_basic`, `instagram_manage_insights`, `pages_read_engagement` (плюс `ads_management` или `ads_read`, если роль на странице выдана через Business Manager). Пагинация медиа курсорная (`before`/`after`), параметр `limit` не описан (прочитано 02.12.2026) — [Business Discovery reference](https://developers.facebook.com/documentation/instagram-platform/instagram-graph-api/reference/ig-user/business_discovery)
- [DOC] В примерах запрашиваются `followers_count`, `media_count`, `media{comments_count,like_count,view_count}`; предупреждение «Please note that `view_count` includes both paid and organic metrics»; пример на `graph.facebook.com/v27.0`. Гайд говорит, что API доступен «with both the Instagram API with Facebook Login and the Instagram API with Unified Login», а reference пишет только «Available for the Instagram API with Facebook Login» (расхождение внутри документации Meta, прочитано 02.12.2026) — [Business Discovery guide](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-facebook-login/business-discovery)
- [DOC] Публичные поля IG Media, которые можно запросить: `id`, `caption`, `comments_count`, `media_type`, `media_product_type` (`AD`, `FEED`, `STORY`, `REELS`), `media_url`, `permalink`, `shortcode`, `thumbnail_url`, `timestamp`, `username`, `is_shared_to_feed`, `media_audio_type` (с 01.06.2026), `view_count` (прочитано 02.12.2026) — [IG Media reference](https://developers.facebook.com/documentation/instagram-platform/reference/instagram-media)
- [DOC] Лимиты: «Business Discovery and Hashtag Search API are subject to Platform Rate Limits», формула уровня приложения «Calls within one hour = 200 * Number of Users»; для остального Instagram Platform действует «Calls within 24 hours = 4800 * Number of Impressions» (прочитано 02.12.2026) — [Graph API rate limiting](https://developers.facebook.com/docs/graph-api/overview/rate-limiting)
- [DOC] Уровни доступа: Standard Access «is intended for apps that will only be used by people who have roles on them»; Advanced Access нужен для чужих аккаунтов и «requires App Review and Business Verification». Три варианта входа: Unified Login (рекомендован для новых интеграций, страница Facebook не нужна), Instagram Login (`graph.instagram.com`, права `instagram_business_*`), Facebook Login (`graph.facebook.com`, права `instagram_*`). Hashtag Search поддерживается Unified и Facebook Login, но не Instagram Login; публикация контента поддерживается всеми тремя (прочитано 02.12.2026) — [Instagram Platform overview](https://developers.facebook.com/documentation/instagram-platform/overview)
- [DOC] Hashtag Search: «You can query a maximum of 30 unique hashtags within a 7 day period»; поля `top_media`/`recent_media`: `caption`, `children`, `comments_count`, `id`, `like_count`, `media_type`, `media_url`, `permalink`, `timestamp`; «You cannot request the `username` field on returned media objects»; «Will not return promoted/boosted/ads media»; максимум 50 результатов на страницу; «Beginning February 16, 2027, this edge returns at most 200 results per query»; нужна фича `Instagram Public Content Access` через App Review; `view_count` в списке полей нет (прочитано 02.12.2026) — [IG Hashtag top_media](https://developers.facebook.com/documentation/instagram-platform/instagram-graph-api/reference/ig-hashtag/top-media); [Hashtag Search guide](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-facebook-login/hashtag-search)
- [DOC] oEmbed: с 15.05.2026 «You can now call Instagram oEmbed API without an access token»; отдаёт `version`, `provider_name`, `provider_url`, `type`, `width`, `html`, метрик нет; использовать можно только для встраивания, аналитика запрещена; лимит 1 000 запросов в час. С 03.11.2025 из части ответов убраны `author_name`, `author_url`, `thumbnail_url` — [oEmbed docs](https://developers.facebook.com/documentation/instagram-platform/oembed); [changelog](https://developers.facebook.com/documentation/instagram-platform/changelog)
- [DOC] Что менялось в 2025–2026 (changelog, прочитано 02.12.2026): 21.01.2025 инсайты для Instagram Login, метрика `views`, снятие `plays`/`impressions`; 16.06.2025 `view_count` в Business Discovery; 03.12.2025 Trial Reels в Content Publishing API (`trial_params`), `DELETE /{ig_media_id}`, новые инсайты; 22.04.2026 `reposts_count`/`saved_count`/`shares_count`, агрегаты `total_*`, Collaborative Media API, лайки через API (`instagram_manage_engagement`); 15.05.2026 oEmbed без токена; 01.06.2026 Instagram Audio API и `media_audio_type`; 22.06.2026 параметр и поле `is_ai_generated`; 30.07.2026 `media_url` может отсутствовать — [Instagram Platform changelog](https://developers.facebook.com/documentation/instagram-platform/changelog)
- [DOC] Версии Graph API: v23.0 (29.05.2025), v24.0 (08.10.2025), v25.0 (18.02.2026), v26.0 (29.07.2026), v27.0 (04.11.2026, последняя) — [Graph API changelog](https://developers.facebook.com/docs/graph-api/changelog)

### Inferences
- Для мониторинга 30–50 аккаунтов Business Discovery хватает с запасом: один запрос на аккаунт в день, лимиты платформы далеко. Запрос вида `GET /{our-ig-user-id}?fields=business_discovery.username(NAME){followers_count,media_count,media{id,media_product_type,permalink,timestamp,caption,like_count,comments_count,view_count}}` даёт всё, кроме shares.
- Ограничения пути: работает только для профессиональных аккаунтов (отели и блогеры обычно такие, личные аккаунты отвалятся); нужен свой профессиональный аккаунт, приложение Meta и долгоживущий токен; через Instagram Login не работает, значит тестовый аккаунт надо подключать через Facebook Login или Unified Login.
- Hashtag Search и oEmbed в скелет не брать: первый требует App Review и не отдаёт автора, второй не отдаёт метрики и запрещает аналитику.
- Если приложение Meta всё равно создаётся для публикации рилсов, Business Discovery добавляется дёшево и даёт независимый от скрейперов канал.

### Gaps
- Работает ли Business Discovery по чужим аккаунтам на Standard Access (режим разработки, токен владельца приложения) без App Review: первоисточник в этой сессии не найден. По общим правилам доступа должно работать, но это надо проверить руками в первый день.
- Сколько медиа отдаёт одна страница ребра `media` и принимает ли оно `limit`: в reference не сказано.
- Дата появления Unified Login в changelog не найдена.

## 3. Сторонние источники: цены, поля, надёжность и стоимость мониторинга

### Takeaway
Самый зрелый и удобный для скелета вариант это Apify: официальные акторы с сотнями тысяч пользователей, оплата за результат, есть и мониторинг, и поиск, и shares. Дешевле всего ScrapeCreators и HikerAPI (единицы долларов в месяц на нашу нагрузку), но у первого нет shares, а у второго непрозрачные тарифы. Базы инфлюенсеров с фильтрами (Modash и аналоги) стоят от тысяч долларов в год и для теста избыточны.

### Cited Findings

Apify (платформа):
- [DOC] Тарифы платформы: Free $0 с $5 использования в месяц; Starter $19 (скидочный уровень BRONZE); Scale $199 (SILVER); Business $999 (GOLD) (прочитано 02.12.2026) — [Apify pricing](https://apify.com/pricing)

Карточка: `apify/instagram-reel-scraper`
- [DOC] URL https://apify.com/apify/instagram-reel-scraper. Что делает: рилсы по username, URL профиля или URL рилса. Цена: событие `reel` $0.0026 / $0.0023 / $0.0014 / $0.001; `actor-start` $0.001 за запуск; `shares-count` $0.007 / $0.006 / $0.005 / $0.004; `transcript` $0.048 / $0.041 / $0.034 / $0.027 за начатую минуту; `video-download` $0.02 / $0.015 / $0.012 / $0.01 за начатый 1 МБ (тариф с 11.03.2026). Свежесть: создан 23.11.2022, изменён 02.12.2026. Использование: 214 075 пользователей всего, 31 620 за 30 дней, 2 607 625 успешных запусков из 2 615 553 за 30 дней, рейтинг 4.39 (102 отзыва) (прочитано 02.12.2026) — [Apify API](https://api.apify.com/v2/acts/apify~instagram-reel-scraper)
- [DOC] Входы: `username` (массив), `resultsLimit` (на профиль; для прямых URL рилсов игнорируется), `onlyPostsNewerThan` (дата или относительное значение вроде `1 day`), `skipPinnedPosts`, `skipTrialReels`, `includeSharesCount`, `includeTranscript`, `includeDownloadedVideo` (прочитано 02.12.2026) — [input schema](https://apify.com/apify/instagram-reel-scraper/input-schema)
- [COM] Трекер: 227 issues, 3 открытых, время ответа «4 days» (прочитано 02.12.2026) — [issues](https://apify.com/apify/instagram-reel-scraper/issues/open)
- Риски: см. раздел 6 (блокировки, запуск `SUCCEEDED` без данных, пропажа полей).

Карточка: `apify/instagram-scraper` (универсальный)
- [DOC] URL https://apify.com/apify/instagram-scraper. Что делает: посты, рилсы, профили, хэштеги, места, комментарии, поиск. Цена: `result` $0.0027 / $0.0023 / $0.0019 / $0.0015. Свежесть: создан 30.04.2019, изменён 02.12.2026. Использование: 514 732 пользователя, 74 040 за 30 дней, 15 891 296 успешных запусков из 15 967 780 за 30 дней, рейтинг 4.68 (606) (прочитано 02.12.2026) — [Apify API](https://api.apify.com/v2/acts/apify~instagram-scraper)
- Риск: открытый issue о полной блокировке URL профилей с 27.11.2026, см. раздел 6.

Карточка: `apify/instagram-profile-scraper`
- [DOC] URL https://apify.com/apify/instagram-profile-scraper. Цена: `profile` $0.0026 / $0.0023 / $0.002 / $0.0016; надбавка `about-account` $0.007 / $0.006 / $0.005 / $0.004 («date joined and the country of the account… country is scraped only if the user filled in this information»). Использование: 315 922 пользователя, 9 527 828 успешных запусков из 9 580 046 за 30 дней, рейтинг 4.75 (175) (прочитано 02.12.2026) — [Apify API](https://api.apify.com/v2/acts/apify~instagram-profile-scraper)
- [DOC] Поля: `username`, `fullName`, `biography`, `followersCount`, `followsCount`, `postsCount`, `isBusinessAccount`, `businessCategoryName`, `verified`, `private`, `externalUrl`, `externalUrls`, `relatedProfiles` (`id`, `full_name`, `is_private`, `is_verified`, `username`), `latestPosts` (12 последних), блок `about` (`country`, `date_joined`, `former_usernames`, `accounts_with_shared_followers`) при `includeAboutSection: true` (только платным пользователям) (прочитано 02.12.2026) — [README](https://apify.com/apify/instagram-profile-scraper.md)

Карточка: `apify/instagram-hashtag-scraper`
- [DOC] URL https://apify.com/apify/instagram-hashtag-scraper. Входы: `hashtags`, `keywordSearch` (поиск по ключевой фразе вместо хэштега), `resultsType` (`posts` или `reels`), `resultsLimit`. Цена: `result` $0.0026 / $0.0023 / $0.0021 / $0.0019 (с 14.07.2026). Использование: 170 358 пользователей, 831 723 успешных запуска из 836 435 за 30 дней, рейтинг 3.49 (91), самый низкий среди официальных Instagram-акторов (прочитано 02.12.2026) — [Apify API](https://api.apify.com/v2/acts/apify~instagram-hashtag-scraper); [README](https://apify.com/apify/instagram-hashtag-scraper.md)

Карточка: `apify/instagram-search-scraper`
- [DOC] URL https://apify.com/apify/instagram-search-scraper. Входы: `search` (ключевые слова через запятую), `searchType` (профили, хэштеги, места, popular reels), `searchLimit` до 250 на ключ, `liveSearch`. Поля профилей: `username`, `fullName`, `biography`, `followersCount`, `isBusinessAccount`, `businessCategoryName`, `verified`, `relatedProfiles`, `latestPosts`. Popular reels: около 64 на ключ, с `likesCount`, `commentsCount`, `videoPlayCount`, `ownerUsername`. Цена: `result` $0.0027 / $0.0023 / $0.0019 / $0.0015 (прочитано 02.12.2026) — [README](https://apify.com/apify/instagram-search-scraper.md)
- [DOC] Использование и надёжность: 50 830 пользователей, рейтинг 4.84 (32); за 30 дней 632 939 успешных запусков из 851 855 (74,3%), 184 545 прерванных (21,7%), 31 558 по таймауту (прочитано 02.12.2026) — [Apify API](https://api.apify.com/v2/acts/apify~instagram-search-scraper)

Карточка: `apidojo/instagram-scraper` (сторонний, дешёвый)
- [DOC] URL https://apify.com/apidojo/instagram-scraper. Что делает: посты и рилсы по URL профиля, хэштега, места, аудио, по ключевым словам. Цена: $0.0005 за пост (Free) и до $0.00047 на старших тарифах (с 23.06.2026). Свежесть: создан 23.12.2023, изменён 02.12.2026. Использование: 11 240 пользователей, 1 437 603 успешных запуска из 1 453 348 за 30 дней, рейтинг 4.70 (36). Ограничения: бесплатным пользователям 5 запусков в месяц и 10 элементов на запуск; на URL рекомендуют брать не меньше 10 постов; shares не отдаёт (прочитано 02.12.2026) — [Apify API](https://api.apify.com/v2/acts/apidojo~instagram-scraper); [README](https://apify.com/apidojo/instagram-scraper.md)

Карточка: `memo23/instagram-reel-scraper` (сторонний, shares в базовой цене)
- [DOC] URL https://apify.com/memo23/instagram-reel-scraper. Цена: $0.0012 / $0.00099 / $0.00089 / $0.00079 за рилс. Свежесть: создан 26.08.2026, изменён 01.12.2026. Использование: 170 пользователей, 4 571 успешный запуск из 4 577 за 30 дней, отзывов нет. Заявлено: без логина, cookies и прокси; на бесплатном тарифе полные данные только в первых 3 строках. Риск: актору 3 месяца, один разработчик (прочитано 02.12.2026) — [Apify API](https://api.apify.com/v2/acts/memo23~instagram-reel-scraper); [README](https://apify.com/memo23/instagram-reel-scraper.md)

Прочие акторы для рилсов (только каталог, поля не проверялись):
- [DOC] `hpix/ig-reels-scraper` $0.0003 за элемент, 2 827 пользователей; `instagram-scraper/instagram-profile-reels-scraper` $0.0015 / $0.00085, 2 321 пользователь, берёт деньги за `restricted_profile` и `filtered-out`; `data-slayer/instagram-profile-reels` $0.0025 / $0.00217, заявляет «play counts, likes, comments, shares», 833 пользователя (прочитано 02.12.2026) — [Apify Store API](https://api.apify.com/v2/store?search=instagram%20reels&limit=40&sortBy=popularity)

Карточка: ScrapeCreators
- [DOC] URL https://scrapecreators.com. Что делает: REST API к публичным данным, 20 эндпоинтов Instagram (profile, user/reels, post, search/profiles, reels/search, search/hashtag, reels/trending, transcript и др.). Цена: Free 100 кредитов; Freelance $47 за 25 000 кредитов ($1.88 за 1 000); Business $497 за 500 000 ($0.99 за 1 000); «1 credit === 1 request (for most endpoints)», кредиты не сгорают, «No rate limits» (прочитано 02.12.2026) — [ScrapeCreators](https://scrapecreators.com/); [список эндпоинтов](https://docs.scrapecreators.com/v1/instagram/user/reels)
- [DOC] Собственный бенчмарк вендора от 19.08.2026 (источник заинтересованный): 50 профилей по 12 рилсов, ScrapeCreators 25,97 с и $0.08648 против 353,26 с и $1.3524 у Apify; при этом рилсы вернулись для 46 из 50 профилей с первого прохода (47 после повтора) против 49 из 50 у Apify, p95 запроса 25,65 с; автор сам пишет, что эндпоинт «needs reliability work» — [ScrapeCreators blog](https://scrapecreators.com/blog/apify-instagram-reels-scraper-benchmark)
- Соответствие задаче: дешёвый и простой мониторинг views/likes/comments; shares нет. Независимых данных о числе клиентов не найдено.

Карточка: HikerAPI
- [DOC] URL https://hikerapi.com. Что делает: хостинг приватного мобильного и веб-API Instagram, 171 путь в спецификации (версия 1.8.4): `/v1/user/clips/chunk`, `/gql/user/clips`, `/g2/user/clips`, `/v2/media/info/by/code`, `/gql/topsearch`, `/v2/fbsearch/accounts`, `/g2/hashtag/medias`, `/v2/user/suggested/profiles`, `/v2/user/explore/businesses/by/id` («recommended accounts for business category»), `/gql/user/about` («country of registration, date the account was created») (прочитано 02.12.2026) — [HikerAPI OpenAPI](https://api.hikerapi.com/openapi.json)
- [DOC] Цена: предоплаченный баланс без подписки, «From $0.0006 per request», «$1 per 1,000 on the popular plan», 100 бесплатных запросов; списывают за ответы 200, 400, 403, 404, не списывают за 50x и 410; сколько элементов в одном запросе, не указано (прочитано 02.12.2026) — [HikerAPI pricing](https://hikerapi.com/pricing)
- [WS] Расхождение по тарифам: обзор от 16.09.2026 даёт вход $1.00 за 1 000 запросов и $0.60 за 1 000 при предоплате $599; Capterra описывает план Start за $20 с ценой $0.02 за запрос. Что из этого действует, не проверено — [apiserpent](https://apiserpent.com/blog/best-instagram-api-providers-2026); [Capterra](https://capterra.com/p/10039767/HikerAPI/)
- [GH] Свидетельство использования: README instagrapi (7 221 звезда) рекомендует HikerAPI для продакшена и ведёт партнёрскую программу, то есть источник аффилирован (прочитано 02.12.2026) — [instagrapi README](https://github.com/subzeroid/instagrapi)
- Соответствие задаче: самый полный набор полей (shares, разбивка IG/FB, suggested profiles, страна), копеечная цена. Риски: один вендор без публичной статистики, непрозрачные тарифы, платные ответы 403/404.

Карточка: EnsembleData
- [DOC] URL https://ensembledata.com. Цена: Free Trial 50 единиц в день; Wood $100 в месяц (1 500 единиц в день); Bronze $200 (5 000); Silver $400 (11 000); Gold $800 (25 000). Эндпоинты Instagram: User Posts, User Reels, User Info, Post Info, Music Posts, Search. Стоимость рилсов в единицах на странице цен привязана к числу постов, но строки не подписаны по платформам, это моё чтение (прочитано 02.12.2026) — [EnsembleData pricing](https://ensembledata.com/pricing); [docs](https://ensembledata.com/apis/docs)
- Соответствие задаче: порог входа $100 в месяц, для теста дорого.

Карточка: Bright Data (Web Scraper API, Instagram Reels)
- [DOC] URL https://brightdata.com/products/web-scraper/instagram/reels. Цена: бесплатно 5 000 записей в месяц; pay as you go $1.5 за 1 000 записей («Pay only for success»); Scale $499 в месяц за 384 000 записей. Сбор по URL рилса или профиля, до 5 000 URL за вызов. Страница изменена 29.11.2026 — [Bright Data](https://brightdata.com/products/web-scraper/instagram/reels)
- Соответствие задаче: надёжный вендор с юридической историей (см. раздел 5), но точные имена полей views и наличие shares не подтверждены.

Карточки одной строкой (для скелета не подходят или не проверены):
- [DOC] SociaVault: пакеты кредитов $29 за 6 000, $79 за 20 000, $199 за 75 000, $399 за 200 000, не сгорают, 50 бесплатных; стоимость конкретных эндпоинтов Instagram на странице не указана (прочитано 02.12.2026) — [SociaVault pricing](https://sociavault.com/pricing)
- [DOC] Data365: 20+ эндпоинтов публичных данных Instagram, в примере `likes_count`, `comments_count`; цены не опубликованы, пробный период 14 дней через форму контакта (прочитано 02.12.2026) — [Data365](https://data365.co/instagram)
- [DOC] Phyllo: публичные данные плюс данные по согласию владельца аккаунта, есть Social Listening API и поиск авторов; цен на сайте нет (прочитано 02.12.2026) — [Phyllo](https://www.getphyllo.com/)
- [DOC] Modash: Discovery API от $16 200 в год, Raw API от $10 000 в год; 380M+ профилей; в примере фильтры по числу подписчиков, стране, языку, полу, контактам, достоверности аудитории (прочитано 02.12.2026) — [Modash API](https://www.modash.io/influencer-marketing-api)
- [DOC] Influencers.club: план Pro с API от $208 в месяц; discovery 0,01 кредита за профиль, обогащение профиля 0,2 кредита, посты автора 0,03 кредита за запрос; заявлено 800M+ авторов (прочитано 02.12.2026) — [Influencers.club pricing](https://influencers.club/pricing/)
- [WS] Блог авторов HikerAPI от 15.01.2026 [СТАРОЕ, источник заинтересованный]: RocketAPI €49 в месяц за 50 000 запросов, его листинг в начале 2026 временно убирали с RapidAPI; PhantomBuster $56 в месяц — [subzeroid blog](https://subzeroid.github.io/blog/best-instagram-api-2026/)

Open-source:
- [GH] instaloader: MIT, 14 046 звёзд, релизы v4.15.5 (24.10.2026), v4.16 (26.10.2026), v4.16.1 (29.11.2026); свойство `video_play_count` есть с версии 4.14.3 — [репозиторий](https://github.com/instaloader/instaloader); [structures.py](https://github.com/instaloader/instaloader/blob/master/instaloader/structures.py)
- [GH] instagrapi: 7 221 звезда, релизы 3.2.22 (26.11.2026), 3.2.23 (29.11.2026), 3.2.24 (30.11.2026); README: «Private API automation is fragile in production because account trust, proxies, device state, challenges, and rate limits can change independently of the library. For account-owned business workflows, prefer official Instagram APIs» — [instagrapi README](https://github.com/subzeroid/instagrapi)
- Проблемы обеих библиотек в 2026: см. раздел 6.

Стоимость мониторинга (расчёт по опубликованным ценам; сценарий A: 50 аккаунтов × 12 рилсов × 30 дней = 18 000 рилсов в месяц; сценарий B: 50 × 30 × 30 = 45 000):

| Источник | A, $/мес | B, $/мес | Shares |
|---|---|---|---|
| Meta Business Discovery | 0 | 0 | нет |
| `apify/instagram-reel-scraper`, Starter ($0.0023) | 41.4 | 103.5 | +108 (A) или +270 (B), если брать для всех |
| то же на Scale ($0.0014, тариф $199) | 25.2 | 63 | +$0.005 за рилс |
| `apidojo/instagram-scraper` ($0.0005) | 9 | 22.5 | нет |
| `memo23/instagram-reel-scraper`, Starter ($0.00099) | 17.8 | 44.6 | заявлено в цене |
| ScrapeCreators (1 кредит за запрос, около 12 рилсов в ответе) | около 2.8 (1 500 запросов) | около 8.5 (4 500 запросов) | нет |
| HikerAPI ($1 за 1 000 запросов, число рилсов в запросе не указано) | около 1.5 | около 4.5 | `reshare_count` |
| Bright Data ($1.5 за 1 000) | 27 (19.5 с учётом 5 000 бесплатных) | 67.5 | не указано |
| EnsembleData | 100 (Wood) | 100–200 | неизвестно |

Источники цен для таблицы: [Apify API reel-scraper](https://api.apify.com/v2/acts/apify~instagram-reel-scraper), [Apify API apidojo](https://api.apify.com/v2/acts/apidojo~instagram-scraper), [Apify API memo23](https://api.apify.com/v2/acts/memo23~instagram-reel-scraper), [ScrapeCreators](https://scrapecreators.com/), [HikerAPI pricing](https://hikerapi.com/pricing), [Bright Data](https://brightdata.com/products/web-scraper/instagram/reels), [EnsembleData pricing](https://ensembledata.com/pricing).

### Inferences
- На нашей нагрузке деньги не решают: даже самый дорогой разумный вариант (Apify с shares для всех рилсов, сценарий A) это около $150 в месяц, а умный вариант (shares только для кандидатов) укладывается в $45–60.
- Экономный режим для Apify: ежедневно брать 12 последних рилсов без shares, а `includeSharesCount` и `includeTranscript` запрашивать отдельным запуском по прямым URL только для рилсов, которые прошли порог по просмотрам. Это сокращает надбавку за shares примерно в 10 раз.
- Процент успешных запусков в каталоге Apify (99,7%) завышает реальную надёжность: заблокированный запуск завершается `SUCCEEDED` (см. раздел 6). Надёжность надо мерить по содержимому датасета.
- ScrapeCreators и HikerAPI считают запросы, а не рилсы, поэтому на порядок дешевле Apify. Число рилсов в одном ответе (около 12) для ScrapeCreators выведено из их же бенчмарка (549 записей на 50 запросов), для HikerAPI это предположение.
- Сторонние акторы-одиночки (memo23, data-slayer, hpix) дешевле официальных, но им месяцы, пользователей сотни, и гарантий нет. Годятся как запасной вариант на том же токене Apify, не как основа.

### Gaps
- RapidAPI: какие Instagram-скрейперы живы в декабре 2026, не проверено (лимит веб-поиска на сессию закончился раньше).
- HypeAuditor API: страница https://hypeauditor.com/api/ вернула 404, цены и фильтры не получены.
- EnsembleData: стоимость рилсов в единицах и поля ответа не подтверждены (документация слишком большая для чтения одним запросом).
- Bright Data: имя поля просмотров и наличие shares не подтверждены; страница документации API вернула 404.
- HikerAPI: действующая сетка тарифов и минимальный платёж (источники расходятся), число элементов на запрос.
- SociaVault: сколько кредитов стоит запрос рилсов.

## 4. Автоматический поиск аккаунтов в нише

### Takeaway
Практичная и дешёвая схема: собрать кандидатов из трёх каналов (поиск рилсов по ключевым фразам и взятие их авторов, поиск профилей по ключам, расширение через related/suggested profiles от 5–10 посевных аккаунтов), затем отфильтровать по данным профиля и по частоте рилсов. Хронологическая лента хэштегов с ноября 2026 недоступна, а поиск профилей в Instagram ищет по именам и хэндлам, а не по теме.

### Cited Findings
- [COM] Поддержка Apify (≈октябрь–ноябрь 2026): live search «matches account names and handles, not street addresses or suite numbers»; сообщение «blocked by Instagram» актор показывает и тогда, когда просто нет совпадений; советуют короткие запросы и проверку 2–3 ключей с малым лимитом — [issue «Instagram Search Scraper blocked — all 37 searches returned no_items»](https://apify.com/apify/instagram-search-scraper/issues/instagram-search-scr-3TtK2prdnVF4y5nLr)
- [DOC] `apify/instagram-search-scraper`: до 250 профилей на ключ, в выдаче сразу `followersCount`, `biography`, `businessCategoryName`, `isBusinessAccount`, `relatedProfiles`, 12 последних постов; popular reels около 64 на ключ с `ownerUsername` и `videoPlayCount` (прочитано 02.12.2026) — [README](https://apify.com/apify/instagram-search-scraper.md)
- [COM] Хэштеги: с ≈16.11.2026 Instagram изменил выдачу, акторы получают «the top/mixed feed and not newest posts in chronological order», и «This change isn't expected to be reversed» (ответы Apify ≈20 и ≈24.11.2026) — [issue «Hashtag scraper no longer returns recent posts»](https://apify.com/apify/instagram-hashtag-scraper/issues/hashtag-scraper-no-l-Eur2Ta9yx3CVTcu1X)
- [DOC] То же в спецификации HikerAPI: эндпоинты recent помечены «Gone: Instagram closed the recent tab, no replacement»; `/g2/hashtag/medias` отдаёт «reels and posts ranked by relevance, not sorted by date», первая страница около 8 элементов, следующие около 20 (прочитано 02.12.2026) — [HikerAPI OpenAPI](https://api.hikerapi.com/openapi.json)
- [COM] Баг режима рилсов (≈август 2026): `resultsType: "reels"` с `keywordSearch: true` возвращал 13–18 элементов при любом лимите, а тот же запрос с `resultsType: "posts"` возвращал 500 элементов, из них 493 с `productType: "clips"` — [issue «resultsType: "reels" returns only 13–31 items»](https://apify.com/apify/instagram-hashtag-scraper/issues/resultstype-reels-re-3c1NuUYJKHePjQsiV)
- [DOC] Related/suggested profiles: поле `relatedProfiles` есть в выдаче `apify/instagram-profile-scraper`; у ScrapeCreators `edge_related_profiles` в `/v1/instagram/profile`, но «doesn't appear for every account»; у HikerAPI `/gql/user/related/profiles` помечен «Gone: use /v2/user/suggested/profiles» (прочитано 02.12.2026) — [Apify profile scraper README](https://apify.com/apify/instagram-profile-scraper.md); [ScrapeCreators profile](https://docs.scrapecreators.com/v1/instagram/profile); [HikerAPI OpenAPI](https://api.hikerapi.com/openapi.json)
- [DOC] Специализированный актор `publicsignallabs/instagram-related-profiles`: до 80 предложенных аккаунтов на посевной (без гарантии числа), один шаг без рекурсии, $0.40 за 1 000 строк плюс $0.003 за посевной, обогащение профиля $3.60 за 1 000; без логина и cookies; создан 01.09.2026, 343 пользователя, 4 574 успешных запуска из 4 596 за 30 дней (прочитано 02.12.2026) — [README](https://apify.com/publicsignallabs/instagram-related-profiles.md); [Apify API](https://api.apify.com/v2/acts/publicsignallabs~instagram-related-profiles)
- [DOC] Аналоги в каталоге: `afanasenko/instagram-related-profiles-scraper` $0.01 за профиль (1 835 пользователей, рейтинг 4.64), `memo23/instagram-similar-profiles-scraper` $0.003 за профиль, `thenetaji/instagram-related-user-scraper` (рейтинг 2.25), `afanasenko/instagram-influencer-search` $0.015 за проанализированный профиль плюс $0.035–0.04 за проверку ИИ (прочитано 02.12.2026) — [Apify Store API](https://api.apify.com/v2/store?search=instagram%20discovery%20influencer&limit=30&sortBy=popularity)
- [DOC] Поиск по ключам вне Apify: ScrapeCreators `/v2/instagram/reels/search` ищет «Google-indexed reels», результат «best-effort, not a complete Instagram search», страницы 1–11, просмотров в ответе нет, 1 кредит за запрос; `/v1/instagram/search/profiles` без пагинации, детали (подписчики, био, категория) только для первых 10 результатов и могут быть `null` (прочитано 02.12.2026) — [reels/search](https://docs.scrapecreators.com/v2/instagram/reels/search); [search/profiles](https://docs.scrapecreators.com/v1/instagram/search/profiles)
- [DOC] SERP (`site:instagram.com ...`) через `apify/google-search-scraper`: $0.0045 (Free) или $0.0025 (Starter) за страницу выдачи; 247 565 пользователей, 9 618 001 успешный запуск из 9 989 400 за 30 дней (прочитано 02.12.2026) — [Apify API](https://api.apify.com/v2/acts/apify~google-search-scraper)
- [DOC] Локации: у `apidojo/instagram-scraper-api` событие `location-query` $0.025 (первые 50 постов включены), `tag-query` $0.015 (30 постов включены), `user-query` $0.005 (10 постов включены); у HikerAPI 7 эндпоинтов по локациям (прочитано 02.12.2026) — [Apify API](https://api.apify.com/v2/acts/apidojo~instagram-scraper-api); [HikerAPI](https://hikerapi.com/)
- [DOC] Страна аккаунта: надбавка `about-account` у `apify/instagram-profile-scraper` отдаёт `about.country` и `about.date_joined` (только платным пользователям, страна не у всех); у HikerAPI `/gql/user/about` отдаёт «country of registration»; у ScrapeCreators в профиле `business_address_json` (строка JSON с городом) и `category_name` (прочитано 02.12.2026) — [Apify profile scraper README](https://apify.com/apify/instagram-profile-scraper.md); [HikerAPI OpenAPI](https://api.hikerapi.com/openapi.json); [ScrapeCreators profile](https://docs.scrapecreators.com/v1/instagram/profile)
- [DOC] Базы инфлюенсеров с фильтрами по стране и языку есть (Modash от $16 200 в год, Influencers.club от $208 в месяц), но это другой порядок цен — [Modash API](https://www.modash.io/influencer-marketing-api); [Influencers.club pricing](https://influencers.club/pricing/)
- [DOC] Официальный Hashtag Search для поиска аккаунтов не подходит: поле `username` запрашивать нельзя, 30 хэштегов за 7 дней, нужен App Review — [IG Hashtag top_media](https://developers.facebook.com/documentation/instagram-platform/instagram-graph-api/reference/ig-hashtag/top-media)

### Inferences
- Оценка каналов по практичности для скелета:
  1. Поиск рилсов по ключевым фразам («boutique hotel», «surf resort», «bali villa», «hotel room tour» и т. п.) через `apify/instagram-hashtag-scraper` с `keywordSearch: true` и `resultsType: "posts"` (из-за бага режима reels), фильтр `productType == "clips"`, затем группировка по `ownerUsername`. Сразу находит аккаунты, у которых рилсы уже набирают просмотры, и отдаёт `sharesCount`. Около $2.3 за 1 000 результатов.
  2. Расширение от посевных аккаунтов через related profiles (5–10 известных отелей и тревел-блогеров дают сотни кандидатов за центы).
  3. Поиск профилей по ключам (`searchType` профили): работает как поиск по имени и хэндлу, поэтому ключи должны быть словами из названий («hotel», «resort», «villa», «surf camp», «retreat»).
  4. SERP и разбор обзорных статей силами LLM («best boutique hotel Instagram accounts», «top travel creators Australia»): дёшево, даёт качественный посев, но нерегулярно; хорошо подходит как источник начального списка.
  5. Локации и базы инфлюенсеров: для демо не нужны.
- Определение региона: сначала `about.country` (если есть), затем `businessAddress`/`business_address_json`, `locationName` в постах, домен и текст сайта из `externalUrl`. Язык: классификация LLM по `biography` и 5–10 последним `caption`. Аудиторию по странам дают только базы инфлюенсеров, для демо достаточно языка контента и страны аккаунта.
- Проверка регулярности рилсов: один запуск reel scraper с `resultsLimit: 30` на кандидата (около $0.07 за аккаунт на Starter), затем считать число рилсов за последние 30 и 60 дней по `timestamp` и медиану `videoPlayCount`. Критерий отбора в список: например, не меньше 4 рилсов за 30 дней.
- Полный цикл отбора 300 кандидатов до списка 30–50 стоит $5–10 (расчёт в разделе 7).

### Gaps
- Сколько related profiles реально возвращается для аккаунтов отелей в 2026 и насколько они релевантны, не измерено.
- Качество поиска профилей по теме (а не по имени) у Instagram не проверено живым запросом.
- Надёжные источники о выдаче Instagram Search по ключам для незалогиненных пользователей не найдены.

## 5. Право, ToS и безопасность собственного аккаунта

### Takeaway
Сторонний скрейпер, который не использует наш логин, наш аккаунт не затрагивает: Meta ограничивает аккаунты, с которых идёт автоматизация или чьи пароли отданы сторонним сервисам. Юридически сбор публичных данных без логина в США остаётся серой зоной с хорошим для скрейперов прецедентом 2024 года, но Meta с тех пор прямо запретила в условиях и незалогиненный автоматический сбор, а платформы в 2025–2026 перешли к искам по DMCA §1201.

### Cited Findings
- [DOC] Действующие Terms of Use Instagram (прочитано 02.12.2026): «You can't attempt to create accounts or access or collect information in unauthorized ways. This includes creating accounts or accessing or collecting information in an automated way without our express permission, regardless of whether such automated access or collection is undertaken while logged-in to an Instagram account» — [Instagram Terms of Use](https://help.instagram.com/581066165581870)
- [DOC] Справка Instagram о причинах ограничения аккаунта за скрейпинг (прочитано 02.12.2026): «Your account is automating access to, or collecting information in an automated way without our permission», «You may have provided your username and password to a third-party app or website», «You used an app or service to interact with Instagram in unauthorized ways» — [Instagram Help Center](https://help.instagram.com/740480200552298)
- [WS] Meta v. Bright Data [СТАРОЕ]: 23.01.2024 суд N.D. Cal. (дело 3:23-cv-00077-EMC) встал на сторону Bright Data по иску о нарушении договора: Bright Data рассматривалась как незалогиненный «visitor», а не «user», Meta не доказала сбор непубличных данных; обход CAPTCHA «is different from accessing a password-protected website» — [TechCrunch, 24.01.2024](https://techcrunch.com/2024/01/24/court-rules-in-favor-of-a-web-scraper-bright-data-which-meta-had-used-and-then-sued)
- [WS] Около 23.02.2024 стороны прекратили дело, Meta отказалась от апелляции [СТАРОЕ] — [Technology & Marketing Law Blog, 28.02.2024](https://blog.ericgoldman.org/?p=26145)
- [WS] Обзор ZwillGen от 09.02.2026 [СТАРОЕ, 10 мес.]: в X Corp. v. Bright Data суд отклонил договорный иск как вытесненный Copyright Act; поэтому платформы перешли к DMCA §1201: Reddit v. SerpApi и Perplexity (S.D.N.Y., подан 22.10.2025, обход rate limits, captcha и детекции ботов), Google v. SerpApi, иск авторов YouTube к Meta (начало 2026), Reddit v. Anthropic (подан 04.06.2025) — [ZwillGen](https://www.zwillgen.com/alternative-data/how-artificial-intelligence-shaping-web-scraping-litigation/)
- [WS] Reddit v. SerpApi: по обзору Loeb & Loeb от 31.07.2026 суд в основном отказал в прекращении дела, иски по DMCA §1201(a) об обходе технических мер (JavaScript-проверки, CAPTCHA, детекция ботов) устояли даже при том, что контент виден людям; это стадия motion to dismiss, не решение по существу — [Loeb & Loeb](https://www.loeb.com/zh-hans/insights/publications/2026/08/reddit-v-serpapi-llc)
- [WS] Google v. SerpApi (N.D. Cal.): по сводке поиска оба иска Google по DMCA §1201 отклонены, часть без права исправления; комментаторы подчёркивают, что это не признание скрейпинга законным. Первоисточник прочитать не удалось (403), дата решения не подтверждена — [Vondran Legal](https://www.vondranlegal.com/federal-court-rejects-google-s-broad-dmca-anti-scraping-theory)
- [DOC] Вендоры заявляют работу без логина: Apify «scrapes public data, so it gets the same counts Instagram shows a visitor who isn't signed in»; `apidojo/instagram-scraper` «takes no credentials, cookies, or session input»; `publicsignallabs/instagram-related-profiles` не принимает логин, cookies и прокси (прочитано 02.12.2026) — [Apify reel scraper README](https://apify.com/apify/instagram-reel-scraper.md); [apidojo README](https://apify.com/apidojo/instagram-scraper.md); [publicsignallabs README](https://apify.com/publicsignallabs/instagram-related-profiles.md)
- [COM] Два свидетельства с Hacker News о бане собственного аккаунта за чтение через свой логин: «I wrote a bot to scrape the feeds of local event organizers… My account was banned for bot activity. Never posted, commented, liked» (21.09.2026) и «when I wrote a scraper (read only - no likes, comments, or posts)… my account got banned for bot activity» (01.10.2026) — [HN 49785308](https://news.ycombinator.com/item?id=49785308); [HN 49919540](https://news.ycombinator.com/item?id=49919540)
- [DOC] oEmbed-данные Meta запрещает использовать для аналитики; Business Discovery это разрешённый Meta способ читать публичные данные профессиональных аккаунтов — [oEmbed docs](https://developers.facebook.com/documentation/instagram-platform/oembed); [Business Discovery reference](https://developers.facebook.com/documentation/instagram-platform/instagram-graph-api/reference/ig-user/business_discovery)

### Inferences
- Для нашего аккаунта опасны три вещи: скрейпинг через его сессию (instaloader, instagrapi с логином), передача его пароля стороннему сервису, неофициальная публикация. Сторонний API без нашего логина к аккаунту не привязан, и Meta технически не видит связи.
- Прецедент Meta v. Bright Data держался на том, что условия Meta тогда не охватывали незалогиненный сбор. Нынешняя формулировка Terms («regardless of whether… logged-in») эту лазейку закрывает на уровне текста договора. К тому же мы, в отличие от Bright Data в том деле, пользователи Instagram и условиями связаны. Практический риск для маленького отеля, который читает 50 публичных аккаунтов через Apify, низкий, но это нарушение условий, и в тестовом задании честно назвать его серой зоной.
- Снизить риск просто: метрики, которые даёт Business Discovery, брать официально; у скрейпера добирать только то, чего официально нет (shares, поиск аккаунтов); не хранить лишние персональные данные (комментарии, контакты); скачанные чужие видео использовать только для анализа, не перепубликовать.
- Юридический риск по DMCA §1201 лежит в первую очередь на вендоре скрейпинга, который обходит защиту, а не на его клиенте. Это моё чтение обзоров, не юридическое заключение.

### Gaps
- Дата, когда в Terms появилась формулировка про незалогиненный сбор, на странице не указана.
- Судебных решений 2025–2026 именно о скрейпинге Instagram не найдено.
- Даты решений X Corp. v. Bright Data и Google v. SerpApi по первоисточникам не подтверждены.
- Европейский аспект (GDPR и сбор публичных персональных данных) не исследовался.
- Случаев, когда Meta наказывала клиента стороннего скрейпинг-API (а не оператора скрейпера), не найдено; это отсутствие находок, не доказательство отсутствия риска.

## 6. Проблемы надёжности, о которых сообщество писало в 2026

### Takeaway
В 2026 ломается всё неофициальное: у Apify были волны блокировок (август, конец ноября), пропадали поля (`reshareCount` на 8 месяцев, `videoViewCount` насовсем), а заблокированные запуски помечаются `SUCCEEDED`. Библиотеки instaloader и instagrapi в октябре–ноябре 2026 массово получали 429, 401 и поломки логина.

### Cited Findings
Apify:
- [COM] 12.08.2026: запуск reel scraper исчерпал все сессии на публичном профиле и завершился `SUCCEEDED` с одной строкой-заглушкой. Ответ Apify: это «transient Instagram blocking», а статус такой «by design, so that in multi-input runs one problem input doesn't fail the entire batch»; надёжный признак в данных: `error: "no_items"` и массив `requestErrorMessages` — [issue «Reel Actor exhausts all sessions…»](https://apify.com/apify/instagram-reel-scraper/issues/reel-actor-exhausts-ktRCVDiJ99AUzzIhB)
- [COM] С 25.08.2026 22:00 UTC доля успешных выдач рилсов упала до ~5% у нескольких клиентов; причина оказалась в опции `skipTrialReels`, обход был её отключить, позже исправлено — [issue «Reels feed API return rate dropped to ~5%»](https://apify.com/apify/instagram-reel-scraper/issues/reels-feed-api-retur-RlXjzMlJox5u0yZog)
- [COM] Август–октябрь 2026: серия обращений «No views returned», «views not fetching», «Video View Count Coming Null»; причина в устаревании `videoViewCount` — [закрытые issues reel scraper](https://apify.com/apify/instagram-reel-scraper/issues/closed); [ответ поддержки](https://apify.com/apify/instagram-reel-scraper/issues/video-view-count-com-z7HOIEGcT3b6YvWqx)
- [COM] ≈24.11.2026 поддержка Apify извиняется за медленный ответ: «we were dealing with an unusually high amount of issues»; там же: число рилсов может отличаться от видимого в приложении из-за «content Instagram only shows to logged-in users» — [issue «Looks like the data scraping is missing things»](https://apify.com/apify/instagram-reel-scraper/issues/looks-like-the-data-Dm7PPa2PJaqABecD7)
- [COM] `apify/instagram-scraper`, открыт ≈30.11.2026, ответа Apify на момент чтения нет: «Since Nov 27, 2026, scraping public profile URLs… fails for every profile»; 27.11 частично, 30.11 «100% blocked», запуск при этом `SUCCEEDED`; частичный сбой был и 13.11 — [issue «All profile URLs return BLOCKED / no_items since Nov 27»](https://apify.com/apify/instagram-scraper/issues/all-profile-urls-ret-xbfoieCfx3xQ0aPDf)
- [COM] `apify/instagram-search-scraper`: в закрытых issues за июнь–ноябрь 2026 больше 15 обращений с заголовками вида «blocked by Instagram» — [закрытые issues search scraper](https://apify.com/apify/instagram-search-scraper/issues/closed)
- [COM] `apify/instagram-hashtag-scraper`: с ≈16.11.2026 нет хронологической ленты; «Only 30 results instead of a few hundred» (≈24.11.2026); «Scraper stops at 831 results… despite resultsLimit of 10,000» (≈октябрь 2026) — [закрытые issues hashtag scraper](https://apify.com/apify/instagram-hashtag-scraper/issues/closed)
- [DOC] Changelog подтверждает частые правки: 13–15.10.2026 запуски возвращали только первые страницы постов профиля; 16.10.2026 пропуск URL страницы логина; 14.10.2026 поиск popular reels без результатов больше не роняет запуск — [changelog](https://apify.com/apify/instagram-reel-scraper/changelog.md)

Open-source:
- [GH] instaloader #2786 (открыт 21.10.2026, 16 комментариев) «Is Instaloader still working reliably in 2026? Persistent 429 errors»: `429 Too Many Requests` на `web_profile_info`, у других `401`, `feedback_required` и `Checkpoint required` при логине; версии 4.15.x и 4.16 то работают, то нет — [issue #2786](https://github.com/instaloader/instaloader/issues/2786)
- [GH] instaloader #2797 (открыт 04.11.2026): «The returned list of Reels is always empty, the doc_id used seems to be deprecated»; #2794 (31.10.2026): анонимная загрузка даёт `401` несколько дней, «I even had a friend try from his residential IP… with the same result»; #2806 (21.11.2026): анонимная загрузка поста и профиля не работает, обход в PR #2807 — [#2797](https://github.com/instaloader/instaloader/issues/2797); [#2794](https://github.com/instaloader/instaloader/issues/2794); [#2806](https://github.com/instaloader/instaloader/issues/2806)
- [GH] instaloader: #2792 «login and load-cookies are broken» (30.10.2026, 16 комментариев), #2816 «Suddenly not work with cookies» (02.12.2026), #2809 об уязвимости с pickle-файлом сессии в общем temp-каталоге (30.11.2026) — [список issues](https://github.com/instaloader/instaloader/issues)
- [GH] instagrapi, октябрь–ноябрь 2026: #2881 «CAA returns no session…» (13.10.2026, открыт, 21 комментарий), #2971 «Login fails with "Your version of Instagram is out of date"» (22.11.2026), #2979 свежие сессии получают `login_required` через минуты (24.11.2026), #2994 «HTTP 404 from web_search_topsearch()» (01.12.2026); релизы выходят каждые 1–3 дня — [список issues](https://github.com/subzeroid/instagrapi/issues); [releases](https://github.com/subzeroid/instagrapi/releases)

Прочее:
- [DOC] HikerAPI: десятки эндпоинтов в спецификации помечены «Gone» (поиск рилсов `/v2/fbsearch/reels`, лента recent хэштегов, related profiles), то есть апстрим Instagram менялся и у платных API — [HikerAPI OpenAPI](https://api.hikerapi.com/openapi.json)
- [DOC] ScrapeCreators: в собственном тесте от 19.08.2026 4 из 50 профилей не отдали рилсы с первого прохода — [ScrapeCreators blog](https://scrapecreators.com/blog/apify-instagram-reels-scraper-benchmark)
- [COM] Hacker News, 01.11.2026: автор поста «I solved my insta scraping script with API» пишет, что самодельный сбор публичных данных Instagram постоянно ломался и он перешёл на API (пост похож на рекламный, вес низкий) — [HN 50327394](https://news.ycombinator.com/item?id=50327394)

### Inferences
- Для режима «работает без присмотра» нельзя доверять статусу запуска. Нужна своя проверка: число строк без `error`, доля `null` в `videoPlayCount`, сравнение с прошлым днём; при провале повтор через час и переключение на запасной источник.
- Реалистичная частота сбоев у Apify в 2026: заметный инцидент примерно раз в 1–2 месяца, длительностью от часов до нескольких дней. Для демо на несколько дней риск попасть в инцидент реален (прямо сейчас открыт issue от 30.11.2026), поэтому запасной канал нужен с первого дня.
- instaloader и instagrapi как основу брать нельзя: без логина 429/401, с логином риск для аккаунта и постоянные поломки авторизации.
- Поля shares и разбивка FB/IG считаются «бонусными»: схема БД должна допускать `null`, а логика оценки работать без них.

### Gaps
- Reddit (r/webscraping, r/n8n, r/InstagramMarketing) прочитать не удалось: браузерный инструмент блокирует reddit.com, а лимит веб-поиска закончился. Сигнал сообщества взят из трекеров Apify, GitHub и Hacker News.
- Затрагивает ли инцидент 27–30.11.2026 актор `apify/instagram-reel-scraper`, неизвестно (issue заведён на `apify/instagram-scraper`, ответа Apify нет).
- Публичной статистики аптайма у ScrapeCreators, HikerAPI, EnsembleData не найдено.

## 7. Итог: шорт-лист, рекомендация для скелета, стоимость демо, открытые вопросы

### Takeaway
Для скелета брать Apify как основной источник (поиск аккаунтов, ежедневные метрики рилсов, shares и транскрипт только для кандидатов) и официальный Business Discovery как бесплатный независимый запасной канал для views/likes/comments. Демо обойдётся примерно в $19–30.

### Cited Findings
- [DOC] Цены, на которых построен расчёт: `reel` $0.0023 и `shares-count` $0.006 на Starter, `transcript` $0.041 за начатую минуту, `actor-start` $0.001 — [Apify API reel-scraper](https://api.apify.com/v2/acts/apify~instagram-reel-scraper)
- [DOC] `result` $0.0023 у search и hashtag скрейперов, `profile` $0.0023 и `about-account` $0.006 у profile scraper на Starter — [Apify API search](https://api.apify.com/v2/acts/apify~instagram-search-scraper); [Apify API hashtag](https://api.apify.com/v2/acts/apify~instagram-hashtag-scraper); [Apify API profile](https://api.apify.com/v2/acts/apify~instagram-profile-scraper)
- [DOC] Related profiles: $0.003 за посевной плюс $0.0004 за строку — [Apify API publicsignallabs](https://api.apify.com/v2/acts/publicsignallabs~instagram-related-profiles)
- [DOC] Starter стоит $19 в месяц и включает $19 использования; README reel scraper: на Starter это «over 8,200 results per month»; на Free $5 в месяц, shares и about-секция недоступны («Available for paying users only») — [Apify pricing](https://apify.com/pricing); [README](https://apify.com/apify/instagram-reel-scraper.md)
- [DOC] Business Discovery бесплатен и ограничен только лимитами платформы — [Graph API rate limiting](https://developers.facebook.com/docs/graph-api/overview/rate-limiting)

### Inferences

Ранжированный шорт-лист:
1. Apify (`apify/instagram-reel-scraper` + `instagram-hashtag-scraper` в режиме ключевых слов + `instagram-search-scraper` + `instagram-profile-scraper` + актор related profiles). Один токен закрывает и поиск, и мониторинг, и shares; самая большая база пользователей; оплата за результат. Минусы: серая зона ToS, инциденты блокировок, молчаливые сбои.
2. Meta Graph API Business Discovery. Бесплатно, официально, стабильно, отдаёт `view_count`, `like_count`, `comments_count`. Минусы: нет shares, нет поиска, нужны приложение Meta и профессиональный аккаунт через Facebook или Unified Login, только профессиональные цели.
3. HikerAPI. Самые полные поля (`reshare_count`, `ig_play_count`/`fb_play_count`, suggested profiles, страна), стоит центы. Минусы: непрозрачные тарифы, платные 403/404, нет публичной статистики, вендор аффилирован с instagrapi.
4. ScrapeCreators. Простой REST, $47 хватит на год мониторинга, быстрый. Минусы: нет shares, собственный тест показал 46 из 50 с первого прохода.
5. Сторонние акторы Apify (`apidojo/instagram-scraper` $0.50 за 1 000 без shares; `memo23/instagram-reel-scraper` $0.99 за 1 000 с shares). Запасной вариант на том же токене.
6. Bright Data. $1.5 за 1 000, 5 000 записей бесплатно, сильная юридическая позиция. Минусы: поля не подтверждены, онбординг тяжелее.
7. Не брать в скелет: EnsembleData (от $100 в месяц), SociaVault и Data365 (нет данных по полям и ценам рилсов), Modash, Influencers.club, HypeAuditor, Phyllo (дорого или не про нашу задачу), instaloader и instagrapi (ломаются, риск для аккаунта), официальные Hashtag Search и oEmbed (не дают нужного).

Рекомендация:
- Основной источник: Apify.
  - Поиск (раз в неделю): ключевые фразы в `instagram-hashtag-scraper` (`keywordSearch: true`, `resultsType: "posts"`, фильтр `productType == "clips"`), ключи в `instagram-search-scraper`, related profiles от посевных; затем `instagram-profile-scraper` и классификация LLM (ниша, язык, регион); затем проверка частоты рилсов.
  - Мониторинг (раз в день): `instagram-reel-scraper` с `resultsLimit: 12`, `skipPinnedPosts: true`; снимок метрик в БД; порог «взлетел» относительно медианы `videoPlayCount` аккаунта.
  - Обогащение кандидатов: отдельный запуск по URL рилсов с `includeSharesCount: true` и `includeTranscript: true`.
  - Защита: строки с `error: "no_items"` считать сбоем, повтор, затем запасной канал.
- Запасной канал: Business Discovery для того же списка аккаунтов (views, likes, comments). Он же перекрёстная проверка цифр. Подключать, если приложение Meta создаётся для публикации; иначе запасным взять `apidojo/instagram-scraper` на том же токене или ScrapeCreators.
- В первый день сделать два коротких теста: (а) reel scraper на 3–5 аккаунтах ниши с `includeSharesCount`, посмотреть долю `null`; (б) один вызов Business Discovery по чужому аккаунту на своём токене.

Оценка стоимости демо (Apify Starter, расчёт):
- Поиск: 600 результатов поиска профилей ($1.38) + 1 000 результатов по ключевым фразам ($2.30) + related profiles от 20 посевных (20 × $0.003 + 1 600 × $0.0004 = $0.70) + 300 профилей ($0.69) + страна для 100 финалистов ($0.60) = около $5.7.
- База: 50 аккаунтов × 30 рилсов = 1 500 × $0.0023 = $3.45.
- Мониторинг 5 дней: 5 × 600 × $0.0023 = $6.90.
- Shares для 150 кандидатов: 150 × ($0.0023 + $0.006) = $1.25.
- Транскрипты 30 рилсов по минуте: 30 × $0.041 = $1.23.
- Итого около $18.5, то есть укладывается в Starter за $19; с запасом на повторы и отладку $25–30.
- Если брать shares для всех рилсов при каждом сборе: ещё около $27 (1 500 × $0.006 + 3 000 × $0.006), всего около $46.
- Business Discovery: $0.
- Месяц эксплуатации после демо: $41 (сценарий A без shares) плюс $10–15 на shares и транскрипты кандидатов.

### Gaps
Открытые вопросы и то, что проверить не удалось:
- Заполненность и смысл `sharesCount` на реальных аккаунтах ниши (нужен живой прогон).
- Работает ли Business Discovery по чужим аккаунтам на Standard Access без App Review.
- Отдаётся ли `reposts_count` через Business Discovery.
- Статус инцидента блокировок Apify от 27–30.11.2026 и касается ли он reel scraper.
- Действующие тарифы HikerAPI и число рилсов в одном запросе; единицы EnsembleData; поля Bright Data.
- RapidAPI-листинги и HypeAuditor API не проверены; Reddit не прочитан.
- Цена Starter $19 прочитана со страницы цен автоматическим инструментом; сходится с расчётом из README (8 200 результатов × $0.0023), но перед оплатой стоит взглянуть на страницу.
- Все относительные даты в трекерах Apify («22 days ago») пересчитаны от 02.12.2026 и приблизительны.
- На страницах акторов `publicsignallabs/instagram-related-profiles` и `apidojo/instagram-scraper` есть блоки «agent quickstart» с инструкциями, обращёнными к ИИ-агентам. Я их не выполнял и считал обычным содержимым страницы.

## Журнал методов поиска (какой метод что дал)

### Takeaway
Использованы четыре метода; веб-поиск оборвался на середине из-за общего лимита сессии, поэтому часть вендоров проверена только прямым чтением их страниц.

### Cited Findings
- [WS] Веб-поиск (до исчерпания лимита): вывел на страницы Meta docs и пост Meta от 22.04.2026, на issues Apify про shares и `videoPlayCount`, на SocialCrawl с объяснением про `reshare_count`, на обзоры цен (apiserpent, блог subzeroid, Capterra), на судебные обзоры (TechCrunch, блог Эрика Голдмана, ZwillGen, Loeb), на статьи о переходе на views — пример: [Meta blog](https://developers.facebook.com/blog/post/2026/04/22/instagram-api-updates-for-partnerships-metrics-collaboration-and-engagement/)
- [DOC] Документация и каталоги: `.md`-версии страниц Meta (changelog, IG Media, Business Discovery, Hashtag, oEmbed, overview, rate limiting); публичный Apify Store API дал точные тарифы по уровням, даты создания и изменения, статистику запусков за 30 дней для 20+ акторов; OpenAPI HikerAPI дал поля `reshare_count`, `ig_play_count`, `fb_play_count` и список закрытых эндпоинтов; доки ScrapeCreators дали примеры ответов — пример: [Apify Store API](https://api.apify.com/v2/store?search=instagram&limit=40&sortBy=popularity)
- [GH] GitHub через gh: списки issues и релизов instaloader и instagrapi, тексты issues #2786, #2797, #2794, #2806, модель `Media` в `types.py`, README instagrapi — пример: [instaloader issues](https://github.com/instaloader/instaloader/issues)
- [COM] Сообщество: трекеры Issues четырёх официальных акторов Apify через встроенный браузер (обычным fetch они не читаются) дали инциденты августа и ноября 2026, историю поля shares, объяснение `videoViewCount`, поведение поиска и хэштегов; Hacker News через Algolia API дал два свидетельства о бане аккаунтов; там же прочитаны Terms of Use Instagram и справка об ограничениях за скрейпинг — пример: [issues reel scraper](https://apify.com/apify/instagram-reel-scraper/issues/closed)

### Inferences
- Самые ценные находки дали не поиск, а первичные каталоги и трекеры: тарифная сетка Apify с надбавкой за shares, история пропажи `reshareCount`, открытый инцидент блокировок от 30.11.2026.
- Обзорные статьи вендоров (ScrapeCreators, HikerAPI, Serpent) заинтересованы и использованы только для цифр, которые сходятся с первичными страницами, с пометкой о конфликте интересов.

### Gaps
- Не выполнены из-за лимита поиска: проверка RapidAPI, поиск тредов Reddit, поиск независимых отзывов о ScrapeCreators и HikerAPI, поиск первоисточника Instagram о публичном показе счётчика shares.
