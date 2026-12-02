# n8n и выбор оркестрации для конвейера «вирусные Reels → анализ → свои ролики → автопубликация» (срез на 2 декабря 2026)

Как собирались данные (метки стоят у фактов):
- [API-n8n] публичный API библиотеки шаблонов n8n (`api.n8n.io/api/templates/search` и `/workflows/{id}`), около 45 запросов по ключевым словам, 2.12.2026. Счётчик просмотров беру из карточки шаблона (`totalViews`), это просмотры, а не число установок.
- [API-CN] каталог проверенных community-нод n8n (`api.n8n.io/api/community-nodes`, 2 647 записей).
- [npm] реестр npm: версия, дата релиза, скачивания за месяц.
- [gh] GitHub через `gh`: релизы и репозиторий n8n, файлы репозитория документации `n8n-io/n8n-docs`, README и статистика сторонних репозиториев, поиск.
- [hub] теги Docker Hub.
- [docs] официальные страницы (цены, доки, Meta, вендоры) через WebFetch.
- [forum] форум community.n8n.io (поиск форума и треды).
- [web] общий веб-поиск. Успел выполнить 6 запросов, после этого общий лимит поиска на сессию закончился. Поэтому Reddit, YouTube и X не покрыты (Reddit к тому же не отдаётся), статья на Medium вернула 403. Это главный пробел заметок.

Всё, что старше 6 месяцев (раньше июня 2026), помечено «возможно устарело». Оценки времени и денег в конце мои, это выводы, а не факты из источников.

## 1. Текущий n8n: версии, возможности 2026 года, цены, лицензия

### Takeaway
На 2 декабря 2026 стабильной веткой стала 3.x (Docker `latest` = 3.4.2), при этом 2.x продолжает выходить, а документация ещё называет 3.0 «early access». Для задачи важны: устойчивый планировщик, Data Tables, встроенный MCP-сервер, узел Google Gemini с анализом и генерацией видео; на Cloud мешают лимит длительности выполнения (5 минут на Starter), 640 МБ памяти и отсутствие Execute Command, поэтому для видео практичнее self-host в Docker. Лицензия разрешает внутреннее использование компанией бесплатно.

### Cited Findings
- [gh] Релизы на 2.12.2026: `n8n@3.4.2` (latest, не prerelease), `n8n@3.5.1` (beta), параллельно `n8n@2.50.6` (ветка v2) и `n8n@1.123.103`. `n8n@3.0.0` вышел 27.10.2026 как prerelease — [GitHub releases](https://github.com/n8n-io/n8n/releases)
- [hub] Теги Docker `latest` и `stable` указывают на тот же образ, что `3.4.2` (обновлены 2.12.2026 08:23 UTC), `beta`/`next` на 3.5.1 — [Docker Hub](https://hub.docker.com/r/n8nio/n8n/tags)
- [docs] Конфликт источников: шапка страницы release notes в тот же день показывала stable 2.49.9 и beta 2.50.5, а страница breaking changes называет 3.0 «early access release» — [Release notes](https://docs.n8n.io/release-notes/); [v3.0 breaking changes](https://github.com/n8n-io/n8n-docs/blob/main/docs/changelog/v30-breaking-changes.md)
- [gh] Минорные версии выходят раз в неделю: 3.1 (3.11), 3.2 (10.11), 3.3 (17.11), 3.4 (24.11.2026) — [release-notes.md](https://github.com/n8n-io/n8n-docs/blob/main/docs/changelog/release-notes.md)
- [gh] Ломающие изменения 3.0: self-host только в Docker (npm и `npx n8n` не поддерживаются); удалены старые узлы (Function, Cron, Interval, Read/Write Binary File, legacy OpenAI, HTTP Request Tool, AI Agent v1 и другие); неподтверждённые community-пакеты выключены по умолчанию (`N8N_UNVERIFIED_PACKAGES_ENABLED=false`); таймаут задач Code-узла снижен с 300 до 60 секунд (`N8N_RUNNERS_TASK_TIMEOUT`); режим бинарных данных «в памяти» удалён; импорт workflow по URL из редактора убран — [v3.0 breaking changes](https://github.com/n8n-io/n8n-docs/blob/main/docs/changelog/v30-breaking-changes.md)
- [forum] Статический скан 13 429 публичных шаблонов (21.10.2026, сторонний автор): 2 284 (17%) требуют правок под 3.0, из них 1 493 из-за AI Agent v1; у 1 823 community-ноды, статус неизвестен — [форум](https://community.n8n.io/t/3-0-upgrade-prep-what-breaks-in-the-public-templates-static-scan-of-13-429-and-how-to-fix-it/323284)
- [docs] Возможности 2026 года по журналу изменений: human-in-the-loop для вызовов инструментов агентом (2.6, 26.01.2026); фиксация того, кто одобрил шаг (2.30, 7.07.2026); n8n Assistant (2.29.9, 9.07.2026) заменил AI Workflow Builder, на self-host с 2.35 (18.08.2026, Preview); запуски error-workflow не считаются в квоту (2.38, 1.09.2026); Agents в Preview (2.40, 21.09.2026); устойчивый планировщик включён по умолчанию, расписания переживают рестарт (2.45, 20.10.2026) — [Release notes](https://docs.n8n.io/release-notes/)
- [docs] Встроенный MCP-сервер уровня инстанса: создаёт workflow по описанию, правит существующие (с 2.13), работает с Data Tables, запускает и тестирует; есть узлы MCP Server Trigger и MCP Client Tool — [n8n docs](https://docs.n8n.io/build/ways-of-building-workflows/connect-to-n8n-mcp-server)
- [docs] n8n Assistant доступен на Cloud Starter/Pro/Enterprise и на self-host (включая Community); на Cloud тратит кредиты, на self-host работает на своём ключе провайдера. Цитата: «n8n Assistant can make mistakes. Always review generated workflows before using them in production.» — [n8n docs](https://docs.n8n.io/build/ways-of-building-workflows/n8n-assistant)
- [gh] Data Tables: по умолчанию суммарно 200 MiB на инстанс (`N8N_DATA_TABLES_MAX_SIZE_BYTES` на self-host), таблица привязана к проекту, прямого доступа из Code-узла нет — [Data tables](https://docs.n8n.io/build/work-with-data/data-tables)
- [gh] Узел Google Gemini встроен и умеет: Analyze Video, Upload Media File, Generate a Video, Download Video — [docs repo](https://github.com/n8n-io/n8n-docs/blob/main/docs/integrations/builtin/app-nodes/n8n-nodes-langchain.googlegemini.md)
- [gh] Execute Command отключён по умолчанию с 2.0 и недоступен в n8n Cloud; базовый образ на Alpine — [docs repo](https://github.com/n8n-io/n8n-docs/blob/main/docs/integrations/builtin/core-nodes/n8n-nodes-base.executecommand/README.md)
- [docs] Бинарные данные по умолчанию пишутся на диск; в queue mode по умолчанию в базу, а файловый режим требует общего тома для всех процессов — [Handle binary data](https://docs.n8n.io/deploy/host-n8n/configure-n8n/scaling/handle-binary-data)
- [gh] Community-редакция не включает: Git-версионирование, environments, external secrets, внешнее хранилище бинарных данных, log streaming, custom variables, шаринг workflow. Queue mode включён — [Community edition features](https://docs.n8n.io/deploy/host-n8n/community-edition-features)
- [docs] Цены Cloud (страница от 2.12.2026, при годовой оплате): Starter €20/мес, 2,5 тыс. выполнений, 5 одновременных, максимум 5 минут на выполнение, 1 600 кредитов Assistant; Pro €50/мес, 10 тыс. выполнений, до 40 минут; Business €667/мес только self-host; пробный период: 1 000 выполнений и таймаут 180 секунд — [n8n pricing](https://n8n.io/pricing/)
- [web] При помесячной оплате сторонние обзоры дают около €24 (Starter) и €60 (Pro) — [Dupple](https://dupple.com/learn/n8n-pricing)
- [gh] Память Cloud: Starter и Pro-1 по 640 MiB, Pro-2 1 280 MiB; сам n8n занимает около 180 MiB — [Manage your data](https://docs.n8n.io/deploy/use-n8n-cloud/configure-cloud/manage-your-data)
- [gh] Лицензия Sustainable Use License 1.0: «You may use or modify the software only for your own internal business purposes or for non-commercial or personal use.» — [LICENSE.md](https://github.com/n8n-io/n8n/blob/master/LICENSE.md)
- [gh] FAQ лицензии: «If workflows are only created or modified by you or people in your organization, you can use n8n under the Community license for free.» Разрешено вести на n8n свой бизнес, строить автоматизации клиентам на своём инстансе (если клиент не редактирует workflow), брать деньги за настройку и сопровождение. Запрещено хостить n8n как сервис, давать внешним пользователям собирать workflow, white-label. Пример из FAQ про сайт с фоновой маркетинговой автоматизацией (идеи контента, планирование постов) отмечен как разрешённый — [license-faq.md](https://github.com/n8n-io/n8n-docs/blob/main/docs/n8n-community-license/license-faq.md)

### Inferences
- Для теста безопаснее закрепить конкретный тег образа, а не `latest`: стабильная ветка только что сменилась на 3.x, и часть шаблонов и инструментов ещё рассчитана на 2.x. Варианты: `2.50.x` (совместимость с шаблонами) или `3.4.x` с явными `N8N_RUNNERS_TASK_TIMEOUT` и, если нужны непроверенные ноды, `N8N_UNVERIFIED_PACKAGES_ENABLED=true`.
- Отель, который использует n8n для собственного Instagram, попадает под «internal business purposes». Инженер-подрядчик может собрать и сопровождать это за деньги.
- Cloud Starter плохо подходит под видео: 5 минут на выполнение, 640 MiB, нет ffmpeg. Self-host на небольшом VPS снимает все три ограничения.

### Gaps
- Не проверено: точная дата, когда `latest` переключился на 3.x, и официальное объявление о статусе GA.
- Не проверено: входит ли время ожидания в Wait-узле в лимит длительности выполнения на Cloud и считаются ли под-workflow в квоту выполнений.
- Конфликт: кредиты Assistant на Starter 1 600 (страница цен 2.12.2026) против 2 300 (ответ на форуме 28.09.2026, [тред](https://community.n8n.io/t/new-to-building-workflows-used-up-all-ai-credits-in-a-few-hours-use-claude-instead/317313)).

## 2. Лучшие шаблоны n8n по этапам

### Takeaway
Готового шаблона «весь конвейер целиком» нет, но каждый этап закрыт свежими шаблонами, и их можно сшить из 4–5 штук. Самые полезные по надёжности появились осенью 2026: мониторинг с медианным порогом на аккаунт (19256), реестр обработанного с ретраями в Data Table (20808), очередь публикации через Graph API (19738). Самые просматриваемые шаблоны генерации видео старые (весна–лето 2025) и принадлежат авторам, продающим курсы или связанные сервисы.

### Cited Findings
- [API-n8n] Размер библиотеки: 14 133 шаблона. Число шаблонов по ключевому слову: veo 99, blotato 82, reels 63, fal.ai 37, heygen 36, sora 34, seedance 33, kling 22, shotstack 21, kie.ai 19, creatomate 18, postiz 12, upload-post 8, json2video 6, submagic 4, zapcap 1, zernio 1 — [templates API](https://api.n8n.io/api/templates/search?search=blotato)

Этап 1, поиск аккаунтов и мониторинг с выбросами:
- [API-n8n] 19256, Steadyfetch (verified), 5.09.2026, 90 просмотров, бесплатно. Ежедневно читает посты заданных аккаунтов через Apify, убирает уже виденные, считает вовлечённость (лайки плюс комментарии) и сравнивает с медианой этого же аккаунта; при превышении множителя помечает как вирусный, пишет в Sheets и Slack. Нужны Apify, LLM (Groq), Sheets, Slack. Ограничения: метрика без просмотров, анализ только подписи, список аккаунтов задаётся руками; автор похож на продавца Apify-актора — [n8n.io/workflows/19256](https://n8n.io/workflows/19256)
- [API-n8n] 20808, LanceAPI, 12.10.2026, 59 просмотров, бесплатно. Каждый день в 09:00 берёт список конкурентов из Sheets, тянет последние Reels через Apify, получает транскрипт, анализирует LLM в строгий JSON, пишет в Sheets; реестр в Data Table пропускает обработанное и повторяет сбои до 3 раз. По описанию 10 коротких Reels стоят около $0,05. Ограничения: анализ только по транскрипту, нет расчёта выбросов — [n8n.io/workflows/20808](https://n8n.io/workflows/20808)
- [API-n8n] 22049, Matt Michels (verified), 29.10.2026, 30 просмотров. Ежедневный сбор Reels через Apify с опросом статуса, дедупликация, оценка правилами плюс OpenAI, одобрение в Slack, недельный отчёт, оповещение об ошибках. Пороги статические (minPlays, minComments) — [n8n.io/workflows/22049](https://n8n.io/workflows/22049)
- [API-n8n] 5795, Eugene Green, 8.07.2025 (возможно устарело), 12 879 просмотров. Apify, Gemini, Notion; «detects early hot content», формула в описании не раскрыта — [n8n.io/workflows/5795](https://n8n.io/workflows/5795)
- [API-n8n] 2903, Leonardo Grigorio, 14.02.2025 (возможно устарело), 8 933 просмотра. Детектор выбросов для YouTube: история в Postgres, порог «в 2 раза выше среднего по каналу за две недели». Формулу легко перенести на Reels — [n8n.io/workflows/2903](https://n8n.io/workflows/2903)
- [API-n8n] 11411, Țugui Dragoș, 1.12.2025 (возможно устарело), 3 061 просмотр. Поиск по ключевым словам и хэштегам в TikTok и Instagram через Apify, фильтр по вовлечённости, росту и свежести, GPT-4 Vision — [n8n.io/workflows/11411](https://n8n.io/workflows/11411)

Этап 2, анализ ролика моделью с пониманием видео:
- [API-n8n] 6104, Lucas Walter (verified), 17.07.2025 (возможно устарело), 5 237 просмотров. По ссылке на Reel скачивает видео, переводит в base64 и отдаёт Gemini 2.5 Pro, получает покадровый разбор. Запуск вручную через форму. Тот же автор держит набор на GitHub (1 708 звёзд, обновлён 2.03.2026) — [n8n.io/workflows/6104](https://n8n.io/workflows/6104); [GitHub](https://github.com/lucaswalter/n8n-ai-automations)
- [API-n8n] 9863, Aditya Malur, 18.10.2025 (возможно устарело), 1 288 просмотров. Скачивание Reel, анализ Gemini 2.0 Flash (по описанию 1 кадр в секунду), пересоздание через Replicate с опросом и ретраями; генерация занимает 2–5 минут на ролик — [n8n.io/workflows/9863](https://n8n.io/workflows/9863)
- [API-n8n] 2993, Mark Shcherbakov, 24.02.2025 (возможно устарело), 12 412 просмотров. Airtable со списком авторов, анализ самых просматриваемых Reels через Gemini — [n8n.io/workflows/2993](https://n8n.io/workflows/2993)

Этап 3, идеи и сценарии:
- [API-n8n] 12045, Neal Mcleod, 23.12.2025 (возможно устарело), 755 просмотров: вирусные Reels через Apify, транскрипт, ресёрч в Perplexity, свой сценарий, Sheets — [n8n.io/workflows/12045](https://n8n.io/workflows/12045)
- [API-n8n] 10303, Nitin Dixit, 30.10.2025 (возможно устарело), 2 687 просмотров: фильтр «1000+ лайков за 7 дней», сценарии GPT-4 — [n8n.io/workflows/10303](https://n8n.io/workflows/10303)
- [API-n8n] 18695, Juan Carlos Cavero Gracia, 25.08.2026, 434 просмотра: петля самообучения. Читает аналитику прошлых постов, хранит «Agent Skill» в Sheets и учитывает его в следующем плане. Сделан для TikTok-каруселей, автор связан с Upload-Post — [n8n.io/workflows/18695](https://n8n.io/workflows/18695)

Этап 4, генерация видео:
- [API-n8n] 14266, Jay Emp0, 23.03.2026 (возможно устарело), 1 315 просмотров. Ежедневно по расписанию: тема из Sheets, сценарий на 30 секунд, HeyGen, опрос каждые 50 секунд до 20 раз (около 16 минут), публикация в Instagram и Facebook через upload-post, журнал в Sheets — [n8n.io/workflows/14266](https://n8n.io/workflows/14266)
- [API-n8n] 8918, Automate With Marc, 25.09.2025 (возможно устарело), 2 452 просмотра. Сценарий, аватар-клон в HeyGen (avatar_id, voice_id), субтитры Submagic, публикация Reels через Blotato. Запуск из чата. Автор сам советует добавить оповещения и ретраи — [n8n.io/workflows/8918](https://n8n.io/workflows/8918)
- [API-n8n] 13149, Meelioo, 1.02.2026 (возможно устарело), 1 084 просмотра. Шесть узлов: расписание, Gemini пишет промпт, Veo генерирует, community-нода Instagram публикует. Самый короткий рабочий скелет — [n8n.io/workflows/13149](https://n8n.io/workflows/13149)
- [API-n8n] 21767, Andy, 26.10.2026, $5, 4 просмотра. Очередь в Sheets, Seedance и музыка через fal.ai, рендер Creatomate. Состояние в Data Table: намерение запроса сохраняется до HTTP, хранятся ID задач провайдера, один шаг за запуск, проверка MP4 и SHA-256, отдельный workflow ревью. Автор пишет, что платная генерация, реальная публикация и Cloud не тестировались — [n8n.io/workflows/21767](https://n8n.io/workflows/21767)
- [API-n8n] 13676, Adam Goodyer, 24.02.2026 (возможно устарело), 1 607 просмотров: под-workflow с аватаром HeyGen, B-roll через Replicate и композицией Creatomate — [n8n.io/workflows/13676](https://n8n.io/workflows/13676)
- [API-n8n] Самые просматриваемые: 5338 Seedance плюс Blotato, 353 882 просмотра (25.06.2025); 8642 Veo 3 в TikTok, 315 590 (16.09.2025); 4110 клон вирусных TikTok с аватаром, 137 765 (16.05.2025); 3121 Flux, Kling, ElevenLabs, 121 460 (10.03.2025). Все возможно устарели; первые три от одного автора (Dr. Firas), у которого десятки шаблонов с Blotato — [5338](https://n8n.io/workflows/5338); [8642](https://n8n.io/workflows/8642); [4110](https://n8n.io/workflows/4110); [3121](https://n8n.io/workflows/3121)
- [API-n8n] ffmpeg в Code-узле (нужен self-host с ffmpeg в образе): 18486 караоке-субтитры и 18485 склейка клипов, оба Nam Trung Studio, 20.08.2026 — [18486](https://n8n.io/workflows/18486); [18485](https://n8n.io/workflows/18485)
- [gh] No-Code Architects Toolkit: 2 359 звёзд, GPL-2.0, последние содержательные коммиты 11.11.2025, обновление репозитория 2.01.2026 (возможно устарело). В библиотеке n8n шаблонов с ним по названию не нашлось — [GitHub](https://github.com/stephengpope/no-code-architects-toolkit)

Этап 5, публикация:
- [API-n8n] 19738, Ujjawal Solanki, 19.09.2026, 232 просмотра. Каждые 5 минут берёт из Sheets строку PENDING с наступившим временем, создаёт контейнер Reels, ждёт 30 секунд, проверяет статус, публикует, ставит POSTED. Нужны приложение Meta, профессиональный аккаунт Instagram, страница Facebook, публичный URL видео — [n8n.io/workflows/19738](https://n8n.io/workflows/19738)
- [API-n8n] 4498, Lakshit Ukani, 29.05.2025 (возможно устарело), 7 915 просмотров: все типы контента Instagram через Graph API — [n8n.io/workflows/4498](https://n8n.io/workflows/4498)
- [API-n8n] 13759, Emel, 27.02.2026 (возможно устарело), 648 просмотров. Автор на форуме сообщает о 2,84 млн просмотров за 90 дней и около 10 тыс. подписчиков на реальном аккаунте, публикация раз в 24 часа (данные со слов автора) — [n8n.io/workflows/13759](https://n8n.io/workflows/13759); [форум](https://community.n8n.io/t/i-built-a-working-content-machine-that-grew-a-real-account-using-these-n8n-workflows/301927)
- [docs] Лимиты Meta: 100 публикаций через API за скользящие 24 часа; статус контейнера проверять раз в минуту не дольше 5 минут; `video_url` должен быть публичным; нужен профессиональный аккаунт — [Meta docs](https://developers.facebook.com/docs/instagram-platform/content-publishing); на форуме называют 50 в сутки и срок жизни контейнера 24 часа — [форум](https://community.n8n.io/t/feedback-on-my-n8n-architecture-for-automated-instagram-posting/307416)

Этап 6, результаты:
- [API-n8n] Google Sheets используется почти во всех шаблонах выше; Data Tables упоминаются в 147 шаблонах и служат реестром состояния в 20808 и 21767 — [templates API](https://api.n8n.io/api/templates/search?search=data%20tables)

### Inferences
- Быстрее всего сшить: 19256 (выбросы по медиане) + 20808 (реестр и ретраи) + приём анализа видео из 6104 через встроенный узел Gemini + 14266 (HeyGen, опрос, журнал) + 19738 (очередь публикации). Для роликов без клона взять 13149.
- Счётчики просмотров отражают возраст шаблона и аудиторию автора, а не качество: лучшие по надёжности шаблоны осени 2026 имеют десятки просмотров.
- Шаблоны вендоров (Shotstack, Steadyfetch, LanceAPI, Upload-Post, Blotato-ориентированные) рекламируют свой сервис; логику брать можно, сервис выбирать отдельно.

### Gaps
- Не найден шаблон автоматического поиска новых аккаунтов в нише (отели, путешествия, сёрф): везде список аккаунтов или ключевые слова задаются руками.
- Не найден шаблон страницы результатов; везде Sheets, Notion или Airtable.
- Не проверено: работают ли старые шаблоны на 3.x без правок; связи авторов с сервисами определены по косвенным признакам.

## 3. Community- и verified-ноды: зрелость и поддержка

### Takeaway
Почти для всех нужных сервисов есть проверенная нода от самого вендора, но на практике шаблоны вызывают HeyGen, fal, kie.ai и Submagic через обычный HTTP Request. Надёжно поддерживаются Apify, upload-post и Shotstack; у Blotato, fal и ElevenLabs последний релиз был 8–10 месяцев назад.

### Cited Findings
- [API-CN] В каталоге проверенных нод 2 647 записей; среди них Blotato, Apify, Upload Post, Postiz, Zernio/LATE, Shotstack, HeyGen, Creatomate, fal.ai, JSON2Video, ElevenLabs, FFmpeg Micro, Very Good FFmpeg, Cloudinary, Buffer, Instagram — [каталог](https://api.n8n.io/api/community-nodes)
- [npm] `@apify/n8n-nodes-apify` v0.9.1 от 20.11.2026, 272 785 скачиваний в месяц, репозиторий обновлён 2.12.2026 — [npm](https://www.npmjs.com/package/@apify/n8n-nodes-apify)
- [npm] `@elevenlabs/n8n-nodes-elevenlabs` v0.2.4 от 31.03.2026, 922 326 скачиваний в месяц — [npm](https://www.npmjs.com/package/@elevenlabs/n8n-nodes-elevenlabs)
- [npm] `@blotato/n8n-nodes-blotato` v1.0.10 от 29.01.2026, 2 422 скачивания в месяц — [npm](https://www.npmjs.com/package/@blotato/n8n-nodes-blotato)
- [npm] `n8n-nodes-upload-post` v0.14.1 от 1.12.2026, 3 721 скачивание в месяц; в каталоге проверенных значится v0.8.0, то есть проверенная версия отстаёт — [npm](https://www.npmjs.com/package/n8n-nodes-upload-post)
- [npm] `@fal-ai/n8n-nodes-fal` v1.0.1 от 30.01.2026, 648 скачиваний в месяц; непроверенный `@gladiator1st/n8n-nodes-fal` v1.0.3 от 20.08.2026 — [npm](https://www.npmjs.com/package/@fal-ai/n8n-nodes-fal)
- [npm] `@heygenofficial/n8n-nodes-heygen-official` v0.1.9 от 23.07.2026, 481 скачивание в месяц — [npm](https://www.npmjs.com/package/@heygenofficial/n8n-nodes-heygen-official)
- [npm] `@creatomate/n8n-nodes-creatomate` v1.0.1 от 19.09.2026; `n8n-nodes-json2video` v1.0.1 от 10.08.2026; `@shotstack/n8n-nodes-shotstack` v0.3.0 от 16.11.2026 — [Creatomate](https://www.npmjs.com/package/@creatomate/n8n-nodes-creatomate); [JSON2Video](https://www.npmjs.com/package/n8n-nodes-json2video); [Shotstack](https://www.npmjs.com/package/@shotstack/n8n-nodes-shotstack)
- [npm] `n8n-nodes-postiz` v0.2.17 от 7.10.2025 (возможно устарело); `n8n-nodes-zernio` v0.7.1 от 14.05.2026 — [Postiz](https://www.npmjs.com/package/n8n-nodes-postiz); [Zernio](https://www.npmjs.com/package/n8n-nodes-zernio)
- [npm] ffmpeg локально (все непроверенные): `n8n-nodes-ffmpeg` v0.1.4 от 2.02.2025, `n8n-nodes-ffmpeg-wasm` v1.4.0 от 13.03.2026, `n8n-nodes-mediafx` v1.5.0 от 30.11.2025; проверенные ffmpeg-ноды являются обёртками над платными API — [npm](https://www.npmjs.com/package/n8n-nodes-ffmpeg-wasm)
- [npm] Instagram напрямую: `@mookielianhd/n8n-nodes-instagram` v3.4.0 от 17.03.2026 (в каталоге проверенных), `n8n-nodes-instagram-publisher` v1.0.11 от 27.10.2026 — [npm](https://www.npmjs.com/package/@mookielianhd/n8n-nodes-instagram)
- [npm] Для kie.ai и Replicate проверенных нод в каталоге не нашлось; для Submagic и ZapCap нод нет вообще — [npm, kie](https://www.npmjs.com/package/n8n-nodes-kie)
- [gh] Загрузка файлов в Gemini закрыта встроенным узлом (Upload Media File, Analyze Video) — [docs repo](https://github.com/n8n-io/n8n-docs/blob/main/docs/integrations/builtin/app-nodes/n8n-nodes-langchain.googlegemini.md)
- [gh] Проверенные ноды ставятся из панели узлов владельцем инстанса; на Cloud их показ управляется в настройках инстанса — [n8n docs](https://docs.n8n.io/integrations/community-nodes/installation-and-management/install-verified-community-nodes)
- [API-n8n] Примеры состава: в 4110 двадцать узлов HTTP Request; в 8918 HeyGen и Submagic через HTTP, Blotato через ноду — [4110](https://n8n.io/workflows/4110); [8918](https://n8n.io/workflows/8918)

### Inferences
- Практичное правило: Apify и публикацию брать нодой, генерацию видео и аватар делать через HTTP Request плюс опрос. Так меньше зависимость от редко обновляемых пакетов и от политики 3.x по непроверенным нодам.

### Gaps
- Не проверено: полнота операций нод HeyGen и fal (поддержка своих аватаров, клонированного голоса), поведение нод на 3.x.

## 4. Болевые точки n8n в видео-конвейерах и кто куда мигрирует

### Takeaway
Главные проблемы: большие файлы в памяти, долгие асинхронные задачи, идемпотентность платных вызовов и слабые средства ревью и тестов в бесплатной редакции. Рабочий приём один: n8n гоняет ссылки и статусы, а не сами файлы, и хранит состояние задач в таблице. Документированных случаев ухода именно видео-конвейеров с n8n в код я не нашёл.

### Cited Findings
- [gh] Документация: n8n не ограничивает объём данных узла; расход памяти растёт от размера бинарных данных, Code-узлов и ручных запусков — [Fix memory issues](https://docs.n8n.io/deploy/host-n8n/configure-n8n/scaling/fix-memory-issues)
- [forum] 17.02.2026: узел AWS S3 падает по памяти на больших файлах даже в файловом режиме; участник сообщества объясняет, что узел целиком грузит файл в память; обход через CLI. Сотрудники n8n не отвечали — [форум](https://community.n8n.io/t/n8n-default-binary-data-mode-filesystem-doesnt-work-for-aws-s3-large-file-downloads/266417)
- [forum] Май 2025 (возможно устарело): чтение видео от 1 ГБ с диска роняет инстанс, тред не решён — [форум](https://community.n8n.io/t/handling-large-video-files-in-n8n-workflow/121280)
- [forum] Август–сентябрь 2026, совет от сотрудника хостинга: «n8n is an orchestration tool, not a media engine», «Don't route the video through n8n — route references to it»; монтаж отдавать отдельному воркеру или сервису с обратным вызовом — [форум](https://community.n8n.io/t/workflow-para-crear-videos-automaticamente-con-ia/308077)
- [gh] Открытый баг от 4.11.2026 о переполнении памяти при работе с файлом (16 комментариев) — [issue #43049](https://github.com/n8n-io/n8n/issues/43049)
- [gh] Wait-узел выгружает данные выполнения в базу и умеет продолжать по вебхуку (`$execution.resumeUrl`) — [Wait](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.wait)
- [gh] Cloud: сверх лимита выполнения встают в очередь FIFO, повторить поставленное в очередь нельзя; лимит действует только на боевые запуски — [Cloud concurrency](https://docs.n8n.io/deploy/use-n8n-cloud/understand-concurrency)
- [forum] Публикация в Instagram: видео обрабатывается дольше картинок; участник применяет три прохода по cron (подготовить, опубликовать, повторить) вместо ожидания внутри запуска; первым делом чинить истечение токена; нужен уникальный ID контента и проверка идемпотентности; ссылка Google Drive не годится как `video_url` — [форум](https://community.n8n.io/t/feedback-on-my-n8n-architecture-for-automated-instagram-posting/307416)
- [forum] Тихие сбои: пустой ответ 200 пропускает последующие шаги без данных; переименование узла сломало боевой workflow — [форум](https://community.n8n.io/t/describe-your-n8n-workflow-in-one-line-ill-tell-you-where-it-can-fail-silently/331257); [форум](https://community.n8n.io/t/after-breaking-a-production-workflow-with-a-node-rename-i-built-a-tool-to-check-what-references-a-node-first/327154)
- [forum] 16.11.2026, автор компилятора workflow в TypeScript называет причины ухода в код: высокая конкурентность, diff в Git, юнит-тесты, задержки, память — [форум](https://community.n8n.io/t/open-source-aot-compiler-n8n-workflow-json-to-standalone-fastify-typescript-microservice-client-side-playground/329081)
- [forum] Обратное движение: 30.11.2026 пост о миграции с Pipedream на n8n, по словам автора Pipedream Workflows закрывается 31.03.2027 — [форум](https://community.n8n.io/t/pipedream-n8n-migration-gotchas-what-s-omitted-from-the-export-how-to-catch-silent-behavioral-drift/331940)
- [docs] Статья на DEV (14.09.2025, возможно устарело, мнение автора без ссылок на первоисточники): n8n хорош для быстрых побед, сложная логика возвращает к коду — [DEV](https://dev.to/amirrk2025/the-art-of-automation-custom-coding-vs-n8n-a-comprehensive-comparative-analysis-39mg)

### Inferences
- Для скелета на 3–5 роликов файлы почти не нужно пропускать через n8n: Apify, HeyGen, fal и рендер-сервисы отдают URL, Graph API принимает URL. Исключения: анализ видео в Gemini (короткий Reel проходит на self-host) и монтаж ffmpeg.
- Надёжность даёт таблица задач со статусами и ID задач провайдера плюс запуск по расписанию «продвинь один шаг» (как в 21767), а не длинное выполнение с ожиданиями.
- Версионирование без платной редакции: экспорт JSON в Git руками или через сторонние инструменты.

### Gaps
- Не найдено: документированные случаи переноса видео-конвейеров с n8n в код и обратно. Reddit, YouTube, X не покрыты.
- Не проверено: дата закрытия Pipedream по первоисточнику.

## 5. Сборка workflow ИИ-агентами

### Takeaway
Связка Claude Code + n8n-mcp + n8n-skills сейчас основной и активно поддерживаемый способ; она хорошо собирает и валидирует каркас, но по телеметрии самого автора агенты почти не ставят обработку ошибок и предпочитают Code и HTTP. Нужны ревью, тестовые запуски и запрет на активацию без подтверждения.

### Cited Findings
- [gh] n8n-mcp: 23 335 звёзд, MIT, релиз v2.104.2 от 27.11.2026; знание 3 815 узлов и 2 352 шаблонов; валидация, автоисправление, частичные правки, тестовый запуск, разбор упавших выполнений, снимки и откат версий; в README указана проверка на n8n 2.49.6 — [GitHub](https://github.com/czlonkowski/n8n-mcp)
- [gh] Из README: встроенному MCP-серверу n8n для большинства операций нужна настройка workflow «Available in MCP» (по умолчанию выключена), он не создаёт учётные данные; n8n-mcp умеет и может работать поверх встроенного — [GitHub](https://github.com/czlonkowski/n8n-mcp)
- [gh] n8n-skills: 6 749 звёзд, MIT, обновлён 18.11.2026; 14 навыков для Claude Code плюс хуки — [GitHub](https://github.com/czlonkowski/n8n-skills)
- [gh] n8n-as-code: 1 678 звёзд, MIT, создан 3.01.2026, обновлён 2.12.2026; workflow в файлах TypeScript, синхронизация как в Git, расширение VS Code; плагин для Claude Code в статусе «Beta / Pending Review»; проект независимый — [GitHub](https://github.com/EtienneLescot/n8n-as-code)
- [docs] Телеметрия автора n8n-mcp (он же продаёт услуги, окно 9–15.11.2026): Code-узел в 70% собранных агентами workflow (76% в октябре), HTTP Request в 63% — [AiAdvisors index](https://aiadvisors.pl/en/n8n-ai-index/code-vs-nodes)
- [docs] Там же (гайд от 11.09.2026): Error Trigger есть в 2% таких workflow; 43% проверок подключения к API n8n неуспешны; за созданием следует около 9 правок. Рекомендации: сначала режим «только документация», цикл «валидировать, создать, проверить, тест, прочитать выполнение, исправить», отдельный ключ API, отключать действующие узлы на тестах, обязательный error-workflow, активация только после подтверждения. Цитата: «I built it because agents promised to build automations on their own and in practice they guessed.» — [AiAdvisors guide](https://aiadvisors.pl/en/guides/claude-code-n8n-mcp)
- [forum] 28.09.2026: пользователь Cloud израсходовал кредиты Assistant за несколько часов на 5 из 12 workflow; советуют строить через Claude и MCP; с 1.10.2026 кредиты можно докупать — [форум](https://community.n8n.io/t/new-to-building-workflows-used-up-all-ai-credits-in-a-few-hours-use-claude-instead/317313)
- [forum] 7.11.2026: агенты пропускают ссылки на узлы, спрятанные внутри Code-узла — [форум](https://community.n8n.io/t/cutting-n8n-context-for-ai-agents-a-read-only-mcp-server-that-returns-a-few-lines-instead-of-the-whole-workflow-json/327372)

### Inferences
- «Claude Code пишет и выкатывает workflow» надёжен для каркаса и связей, ненадёжен в обработке ошибок, идемпотентности и особенностях внешних API. Эти требования надо прописывать в задании агенту явно.
- Для оценки «как инженер работает с ИИ» это сильная сторона n8n-трека: JSON workflow в Git, отчёты валидации, тестовые выполнения.

### Gaps
- Не проверено: совместимость n8n-mcp, n8n-skills и n8n-as-code с 3.x; независимых замеров надёжности не нашёл, цифры только от автора инструмента.

## 6. Альтернативы того же класса

### Takeaway
Независимых рекомендаций практиков собрать не удалось (лимит поиска), есть только цены, зрелость и вендорские сравнения. По фактам для небольшого скелета подходят два простых варианта кроме n8n: код с лёгким оркестратором (Trigger.dev или Inngest на бесплатном тарифе) либо обычный cron и таблица задач.

### Cited Findings
- [gh] Звёзды на 2.12.2026: n8n 212 826; LangGraph 45 705; Kestra 30 424; Activepieces 25 839; Temporal 24 840; Prefect 24 273; Windmill 18 810; Trigger.dev 16 863; Pipedream 11 806; Inngest 6 096 — [n8n](https://github.com/n8n-io/n8n); [Trigger.dev](https://github.com/triggerdotdev/trigger.dev); [Windmill](https://github.com/windmill-labs/windmill)
- [docs] Trigger.dev: бесплатно с $5 кредитов в месяц, 20 одновременных запусков, 10 расписаний; Hobby $10; «Runs have no maximum duration» — [Trigger.dev pricing](https://trigger.dev/pricing)
- [docs] Inngest: бесплатно 50 тыс. выполнений в месяц; Pro от $99; срок жизни запуска до 30 дней на бесплатном — [Inngest pricing](https://www.inngest.com/pricing)
- [docs] Windmill: бесплатная self-host редакция без лимита выполнений, Enterprise от $120/мес — [Windmill pricing](https://www.windmill.dev/pricing)
- [docs] Activepieces: бесплатно 1 000 кредитов в месяц, Plus $20; Make: бесплатно 1 000 кредитов — [Activepieces](https://www.activepieces.com/pricing); [Make](https://www.make.com/en/pricing)
- [docs] Claude Code без человека: `claude -p`, флаг `--permission-prompts none` для запусков по расписанию, вывод JSON со стоимостью — [Claude Code docs](https://code.claude.com/docs/en/headless)
- [docs] Облачные задачи Claude Code по расписанию: research preview; триггеры по расписанию, API и событиям GitHub; до 100 запусков в час; расходуют лимиты подписки — [Claude Code docs](https://code.claude.com/docs/en/routines)
- [docs] MindStudio (17.03.2026, продаёт свой продукт): Claude Code для инженерных задач, n8n для процессов по расписанию и связки сервисов, «They can complement each other.» — [MindStudio](https://www.mindstudio.ai/blog/claude-code-vs-n8n-agentic-workflows-comparison)

### Inferences
- Temporal, Kestra, Prefect избыточны для 5 шагов и одного инженера. Pipedream не брать (сообщение о закрытии). Агент по расписанию (Claude) хорош как надстройка для анализа, но как основной конвейер менее предсказуем и стоит дороже за запуск.

### Gaps
- Не найдено: рекомендации практиков из Reddit, HN, X. Не проверено: лицензии Activepieces и Windmill.

## 7. Три трека: чертежи, сроки, деньги, рекомендация

### Takeaway
Для теста, где оценивают автономность, качество, скорость, простоту и работу с ИИ, лучше всего подходит n8n на self-host, собранный через Claude Code, с состоянием в таблице и опциональным маленьким воркером для ffmpeg. Полный код стоит показать как план второй фазы с понятными условиями перехода.

### Cited Findings
- [docs] Apify Instagram Reel Scraper: от $1 за 1 000 роликов, в README $2,60 за 1 000 на бесплатном тарифе; ссылки на видео живут 3 дня; 31 604 пользователя в месяц — [Apify](https://apify.com/apify/instagram-reel-scraper)
- [docs] fal.ai: Veo 3.1 Fast $0,15 за секунду, Kling v3 Pro $0,14, Kling v2.5 Turbo Pro $0,07, Wan 3.0 $0,05 — [fal.ai pricing](https://fal.ai/pricing)
- [docs] Creatomate: Essential $45/мес, пробные 50 кредитов без карты — [Creatomate](https://creatomate.com/pricing)
- [docs] Blotato: Solo $29/мес, API входит в платные тарифы, пробный период API не включает, файл до 400 МБ — [Blotato](https://www.blotato.com/pricing)
- [docs] upload-post: бесплатно 10 загрузок в месяц и 2 профиля с доступом к API; Basic $24/мес — [upload-post](https://www.upload-post.com/pricing)
- [docs] Публикация через Graph API бесплатна, лимит 100 постов за 24 часа — [Meta docs](https://developers.facebook.com/docs/instagram-platform/content-publishing)

### Inferences
Трек A, прототип на n8n (оценка: 1 день на рабочий путь, ещё 1–1,5 дня на надёжность и страницу):
- Среда: n8n в Docker на VPS с закреплённым тегом, Postgres, проверенные ноды Apify и upload-post или Blotato.
- WF1 «Радар» (расписание раз в сутки): Apify по списку аккаунтов и хэштегам, дедупликация, порог по медиане аккаунта (из 19256), запись в Data Table или Postgres.
- WF2 «Разбор»: для выбросов узел Gemini Analyze Video плюс транскрипт, строгий JSON «почему взлетел» (приёмы из 6104 и 20808).
- WF3 «Сценарии»: LLM пишет 3–5 сценариев под отель, один помечен «клон».
- WF4 «Производство»: клон через HeyGen по HTTP с опросом (14266); остальные через Veo, Kling или Seedance и рендер; одна задача продвигается на шаг за запуск (21767).
- WF5 «Публикация» (каждые 5–10 минут): очередь, контейнер Graph API, проверка статуса, публикация (19738), либо upload-post.
- WF6 «Ошибки и итоги»: error-workflow с оповещением; страница результатов через Webhook с HTML или общий вид NocoDB.
- Руками остаётся: создание аватара и голоса, приложение Meta и токены, стартовый список аккаунтов, ключи.
- Деньги (моя оценка): VPS €5–10, Apify до $5 на тест, генерация $10–30 разово, публикация бесплатно; итого примерно $30–80 за тестовый месяц без подписок на рендер. С Creatomate и Blotato плюс $74.
- Плюсы: быстро, наглядно, расписания и журнал выполнений из коробки. Минусы: ревью и тесты слабее, монтаж вне n8n, свежий мажорный релиз.

Трек B, полный код (оценка: 3–5 дней с Claude Code):
- Python или TypeScript; Postgres с таблицей задач (статусы, ключи идемпотентности, ID задач провайдеров); планировщик cron либо Trigger.dev или Inngest; модули collector, analyzer, scripter, producer с ffmpeg в контейнере, publisher; хранилище S3-совместимое; страница на FastAPI или Next.js; тесты и CI.
- Деньги: VPS €5–20 плюс те же API, без подписок на рендер и публикацию.
- Плюсы: тесты, Git, большие файлы, точный контроль ретраев. Минусы: дольше до первого демо, заказчику сложнее увидеть и поправить.

Трек C, гибрид (оценка: 2–3 дня):
- n8n держит расписание, статусы, одобрения, оповещения; один сервис-воркер (FastAPI плюс ffmpeg) делает скачивание, склейку, субтитры и кладёт файл в хранилище; n8n передаёт только ссылки. Состояние в Postgres, страница читает ту же базу.

Рекомендация: сдавать трек A с заделом под C (состояние в таблице, файлы только ссылками, воркер добавляется без переделки), workflow хранить JSON-файлами в Git и собирать через Claude Code с n8n-mcp. Трек B описать как вторую фазу: переходить при росте объёма, длинных роликах с монтажом, требовании тестов и ревью.

### Gaps
- Не проверено: цены и возможности API HeyGen (свой аватар и голос), Submagic, ElevenLabs, стоимость анализа видео в Gemini; цена VPS взята как допущение.
- Не проверено: нужен ли app review Meta для публикации в собственный тестовый аккаунт и срок жизни токена; риск блокировки аккаунта при автопубликации.
- Не проверено: работа связки на 3.4.x целиком; оценки сроков мои и опытом из источников не подтверждены.
- Открытые вопросы: кто оценивает тест (технарь или владелец), допустимы ли платные подписки, нужен ли шаг одобрения перед публикацией.
