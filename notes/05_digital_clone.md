# Цифровой клон для Reels: лицо и голос реального человека с его согласия (на 2 декабря 2026)

Как читать заметки.

- Метки методов поиска стоят у каждого факта: **[М1]** документация, прайсы и help-центры вендоров; **[М2]** лидерборды и каталоги моделей (Artificial Analysis, New Measure Avatar Arena, страницы моделей fal.ai, WaveSpeed, OpenRouter, публичный API Hugging Face); **[М3]** GitHub через `gh` (метаданные репозиториев и README, только чтение); **[М4]** независимые тесты, обзоры и сообщества (Stork, Segmind, VEED, DEV, Versely, форумы разработчиков Google и OpenAI); **[М5]** новости и разборы юрфирм.
- «возможно устарело»: источник или последнее обновление старше 6 месяцев (раньше июня 2026).
- «по выдаче»: факт взят из сводки поисковой выдачи, саму страницу я не открывал. Доверие ниже.
- Цена за 30 секунд везде мой расчёт из тарифа за секунду или минуту.
- Reddit для поискового инструмента закрыт (ошибка доступа к домену), поэтому r/HeyGen, r/aivideo, r/StableDiffusion, r/ElevenLabs напрямую не проверены. Это пробел, а не «мнений нет».
- Многие обзоры написаны продавцами (VEED, Stork, fal, HeyGen, Creatify). Где так, это помечено.
- «не проверено»: так считать всё, что стоит в разделах Gaps, и все пункты с пометкой «по выдаче». Работа остановлена по сигналу координатора 2 декабря 2026, часть атрибуций по поисковым сводкам осталась неуточнённой и помечена прямо в тексте.

## 1. Хостинговые платформы аватаров с API

### Takeaway
HeyGen сейчас единственный из проверенных, у кого сразу есть self-serve API без подписки, создание двойника по видео со встроенной проверкой согласия и первое место в слепой арене персональных аватаров (ноябрь 2026); 30 секунд на Avatar 6 стоят около $3, на Turbo около $1.50. У Synthesia персональные аватары в API не работают, у Arcads публичный API не найден, у Tavus, Argil, Captions, Creatify, Hedra API есть, но либо подписка, либо место в арене ниже, либо это уже не «двойник», а фото плюс аудио.

### Cited Findings

#### HeyGen (https://www.heygen.com, API: https://developers.heygen.com)

- API живёт отдельно от веб-подписок: кошелёк pay-as-you-go в долларах без плана, кредиты сгорают через 12 месяцев, бесплатных API-кредитов нет с февраля 2026, лимит 10 одновременных видео (20 у Enterprise), старые API-планы Pro и Scale закрыты для новых клиентов. Статья обновлена 9 ноября 2026. [М1] — [HeyGen Help Center, API pricing](https://help.heygen.com/en/articles/10060327-heygen-api-pricing-explained)
- Минимальное пополнение кошелька $5, "$5 minimum, with no monthly commitment" (обновлено 20 ноября 2026). [М1] — [HeyGen blog](https://www.heygen.com/blog/best-ai-avatar-talking-head-apis); противоречит обзору VEED (29 июля, правка 30 сентября 2026), где сказано "a minimum $100/month API plan" — [VEED](https://www.veed.io/learn/best-lipsync-api). По датам похоже, что VEED описывает уже закрытые планы.
- Прайс API из help-центра (9 ноября 2026): Avatar V Digital Twin $7.20/мин; Avatar IV Digital Twin $4.83/мин; Avatar IV Photo Avatar $2.31/мин; Avatar III Digital Twin $0.60/мин; создание Digital Twin $2.13 за вызов; создание Photo Avatar $1.32; HeyGen Voice (instant voice) $15 за 1M символов, Turbo $4 за 1M; lip-sync своего аудио на готовое видео ("Lipsync Audio mode") $0.84/мин Speed и $1.74/мин Precision. [М1] — [зеркало статьи help-центра](https://intercom.help/heygen/en/articles/10060327-new-heygen-api-plans)
- Конфликт внутри самого HeyGen: блог от 20 ноября 2026 в таблице даёт Avatar V Digital Twin $0.0667/с (то есть $4.00/мин) и Avatar III $0.0167/с, а в тексте и FAQ те же $7.20/мин и $0.60/мин. [М1] — [HeyGen blog](https://www.heygen.com/blog/best-ai-avatar-talking-head-apis)
- Avatar 6 и Avatar 6 Turbo вышли 17 ноября 2026. Тарифы self-serve API за секунду результата: Turbo 1080p $0.05, Turbo 2K $0.0875, Avatar 6 1080p $0.10, Avatar 6 2K $0.145. В таблице help-центра от 9 ноября Avatar 6 ещё нет. [М4] — [Digital Applied, 19 ноября 2026](https://www.digitalapplied.com/blog/heygen-avatar-6-turbo-2k-video-api); те же $0.10 и $0.05 у агрегаторов (по выдаче) [М2] — [AIMLAPI](https://aimlapi.com/models/heygen-avatar-6), [OpenRouter](https://openrouter.ai/heygen/heygen-avatar-6); измеренный счёт через Segmind чуть выше: $0.1058–0.1103/с на стандарте, $0.0529–0.0574/с на Turbo [М4] — [Segmind](https://blog.segmind.com/heygen-avatar-6-guide-real-api-tests-costs-and-gotchas/)
- Движки в API v3: `heygen-avatar-6` и `heygen-avatar-6-turbo` ("Newest avatar engine. Up to 2K."), `avatar_v` ("Highest fidelity. Opt-in per look."), `avatar_iv` (по умолчанию), `avatar_iii` (4K). Digital Twin поддерживают все четыре. Для Avatar 6 и Avatar V нужна проверка пригодности: поле `supported_api_engines` у look, иначе ответ 400. [М1] — [HeyGen docs: Models](https://developers.heygen.com/docs/models.md)
- Создание двойника по API: `POST /v3/avatars` с `"type": "digital_twin"` и файлом. Требования к видео: 15–600 секунд, рекомендация "About 2 minutes of natural talking"; длинная сторона 640–4096 px, рекомендовано 1080p; mp4 или webm; один человек лицом к камере, лицо в кадре от первого до последнего кадра; чистая речь, тихая комната, без музыки; по URL до 32 МБ, прямая загрузка до 200 МБ. Обучение "usually completes within a few minutes". В ответе приходит `default_voice_id`: голос, клонированный из той же записи. [М1] — [HeyGen docs: Avatar from video](https://developers.heygen.com/docs/avatar-from-video.md)
- Согласие обязательно только для `digital_twin`: "Before you can generate video with a digital twin, HeyGen needs proof that the person depicted agreed to be cloned." `POST /v3/avatars/{group_id}/consent` возвращает ссылку на страницу HeyGen, она живёт 24 часа. Человек сам записывает на веб-камеру короткое заявление с произносимым кодом (Level 1, доступно всем клиентам). Загрузка готового видео-согласия до 35 секунд (Level 2) и отказ от проверки (Level 3) только для Enterprise. Проверка "usually finishes within a few minutes", статусы `pending`, `accepted`, `rejected`, вебхука на согласие нет. [М1] — [HeyGen docs: Avatar consent](https://developers.heygen.com/docs/avatar-consent.md)
- Для фото-аватара проверки согласия нет вообще: HeyGen не проверяет и не хранит согласие, это ответственность пользователя. [М1] — [HeyGen docs: Avatar consent](https://developers.heygen.com/docs/avatar-consent.md)
- В веб-интерфейсе согласие записывает только сам человек, можно удалённо с телефона по QR, ролик короче 30 секунд, текст читается дословно, человек должен совпадать с тем, кто в обучающем видео. [М1] — [HeyGen Help: Recording your consent video](https://help.heygen.com/en/articles/12092609-recording-your-consent-video)
- Рендер: `POST /v3/videos` с `type: "avatar"`, `avatar_id` (id look), `engine.type`, `voice_id` и `script`; `resolution` 1080p или 2k; `aspect_ratio: "auto"` повторяет пропорции исходника; `motion_prompt` (Avatar 6 и V), `engine.motion_expressiveness` `default` или `less`; `callback_url` и вебхуки `avatar_video.success` / `avatar_video.fail`; субтитры через объект `caption` (SRT и вшитый вариант); скрипт или аудио до 30 минут; `service_tier: "fast"` даёт до 2.5× быстрее за двойной тариф. Ссылки на результат подписанные и протухают. [М1] — [HeyGen docs: Generate avatar video](https://developers.heygen.com/generate-avatar-video.md)
- Вместо скрипта можно подать своё аудио: Application API принимает look id плюс "a script with a voice ID, an audio URL, or an uploaded audio asset". [М4] — [Digital Applied](https://www.digitalapplied.com/blog/heygen-avatar-6-turbo-2k-video-api)
- Вертикаль 9:16: у Avatar V заявлены 16:9 и 9:16 [М4] — [Versely](https://www.versely.studio/blog/ugc-agencies-the-talking-still-is-not-a-heygen-twin); на Avatar 6 вертикальное фото 9:16 дало видео 1072×1920 без кропа [М4] — [Segmind](https://blog.segmind.com/heygen-avatar-6-guide-real-api-tests-costs-and-gotchas/)
- Реальное видео человека как `reference_video` в Model API Avatar 6 доступно только Enterprise; в тесте Segmind такой запрос отклонён, деньги не списаны. Путь для self-serve: look двойника плюс Application API. [М4] — [Unite.AI](https://www.unite.ai/?p=522488), [Segmind](https://blog.segmind.com/heygen-avatar-6-guide-real-api-tests-costs-and-gotchas/)
- Веб-планы (страница открыта 2 декабря 2026): Free $0, 3 видео в месяц до 1 минуты, 1 свой видео-аватар, водяной знак; Creator $29/мес, Avatar 6 Turbo, до 1080p; Pro $49/мес, Avatar 6 Pro и Turbo; Business $149/мес плюс $20 за место, 5 своих аватаров. API оплачивается отдельно. [М1] — [HeyGen pricing](https://www.heygen.com/pricing)
- Через fal.ai свой двойник не получить: эндпоинт `fal-ai/heygen/avatar5/digital-twin` ($0.10/с, 9:16 есть) берёт аватар по имени из готового списка. [М2] — [fal.ai](https://fal.ai/models/fal-ai/heygen/avatar5/digital-twin/llms.txt)
- Качество, внешняя арена: New Measure Avatar Arena (опубликовано 18 ноября 2026, голоса с 27 октября по 16 ноября, слепое сравнение пар, типичный скрипт 62 слова, в 97% сравнений ролики не длиннее 35 секунд). Персональные аватары: HeyGen Avatar 6 1197, Creatify Aurora 2.0 1053, VEED Lipsync 2.0 1000, Captions Avatar X 896, Runway GWM-1 Avatars 854. Типичное время рендера HeyGen 175.6 с. Число голосов и источник финансирования арены не раскрыты, голосуют сами пришедшие создатели. [М2] — [New Measure Avatar Arena](https://newmeasure.ai/avatar-arena)
- Качество, отчёт вендора (17 ноября 2026): "84.4% indistinguishable" это удвоенные 42.2% (114 из 270 решающих ответов, 20 внешних оценщиков). В тесте одиночных клипов Avatar 6 с родным голосом человека назвали настоящим 65.1%, с клонированным голосом HeyGen 56.5%, настоящую съёмку 78.9%. [М4] — [Digital Applied](https://www.digitalapplied.com/blog/heygen-avatar-6-turbo-2k-video-api)
- В тех же тестах HeyGen против других моделей: 50.1% против Wan 3.0 (ничья), 54.9% против Kling 4.0, 72.4% против Seedance 2.5. Типичный ролик персонального аватара рендерится около трёх минут, каждый десятый дольше 9.5 минуты. [М5] — [Unite.AI](https://www.unite.ai/?p=522488)
- Практический тест через API (20 ноября 2026, 9 рендеров, $18.76): 20 секунд вертикали стоили $2.21 на стандарте и $1.15 на Turbo, рендер 99–104 с; 48 секунд рендерились 293 с; выход H.264, 25 fps, до 30 Мбит/с (20 секунд весили 77 МБ). Сбои: счёт на пальцах сбивался во всех трёх рендерах, жест «вниз» сыгран как подъём руки, Turbo чаще пропускал жесты и не был быстрее. [М4] — [Segmind](https://blog.segmind.com/heygen-avatar-6-guide-real-api-tests-costs-and-gotchas/)
- Другие замечания по Avatar 6 (по выдаче, первоисточники не открыты, какая страница что именно говорит, не установлено): скрещённые руки «замораживали» аватар на весь клип, хлопок превращался в «молитвенные руки», версия-аватар выглядела «a bit softer and smoother than the real person»; в слепом онлайн-голосовании Avatar 6 обошёл Avatar V 69.7% против 23.2%. [М4] — [toris.kr](https://toris.kr/en/posts/heygen-avatar-6-84-percent-turing-test-review), [AI for Mortals](https://www.aiformortals.co/blog/heygen-avatar-6)
- Встроенный клон голоса HeyGen в слепой арене клонированных голосов: HeyGen Voice 3-е место (Elo 1191), HeyGen Voice Turbo 5-е (1185). [М2] — [Artificial Analysis, Controlled Voice Arena](https://artificialanalysis.ai/text-to-speech/leaderboard/controlled-voice)
- Советы HeyGen по съёмке (по выдаче): 1080p или 4K, 30 fps (60 fps не помогает), штатив, камера на уровне глаз, мягкий ровный свет без изменений; гайд по Avatar V говорит о 15-секундной записи, блог предупреждает, что запись 1–2 минуты может дать мерцание и сдвиги света. Это расходится с API-документацией («около 2 минут»). [М1] — [HeyGen: Avatar V best results](https://community.heygen.com/en/public/resources/how-to-get-the-best-results-with-avatar-v-in-heygen), [HeyGen blog: high quality digital twins](https://www.heygen.com/blog/how-to-create-high-quality-digital-twins)

#### Synthesia (https://www.synthesia.io)

- Video API начинается с плана Pro ($89/мес, Starter $19/мес), нужен Legacy (v2) ключ. Совместимы с API только Express-1 stock, Legacy stock и Custom Studio аватары; Express-2 и персональные аватары из фото или видео помечены как несовместимые. Проверено автором обзора 22 ноября 2026 (по выдаче, страницу и документацию Synthesia я не открывал). [М4] — [Magic Hour](https://magichour.ai/blog/synthesia-pricing-2026)
- Студийный Express-1 аватар это отдельный add-on $1,000 в год на годовых планах, изготовление 1–10 дней (по выдаче, источник конкурент). [М4] — [Creatify blog](https://creatify.ai/blog/synthesia-pricing-(2026)-plans-credits-and-what-you-ll-actually-pay)
- В арене готовых ведущих Synthesia EXPRESS-1 на 5-м месте (868). [М2] — [New Measure](https://newmeasure.ai/avatar-arena)

#### Tavus (https://www.tavus.io)

- На странице цен одновременно висят несколько версий тарифов. В версии с видео-генерацией: Starter $59/мес, 10 минут видео, 3 обучения реплики в месяц, доп. реплика $65, перерасход видео $1.00/мин; Growth $397/мес, перерасход $0.90/мин. Модель в сравнении фич Phoenix-4.5. [М1] — [Tavus pricing](https://www.tavus.io/pricing)
- Согласие: обучение реплики не пройдёт без устного заявления в начале обучающего видео, его произносит сам человек с полным именем (по выдаче). [М1] — [Tavus docs: consent statement](https://docs.tavus.io/sections/troubleshooting/consent-statement)
- В арене готовых ведущих Tavus Phoenix-4.5 на 3-м месте (920), в топ-5 персональных аватаров его нет. [М2] — [New Measure](https://newmeasure.ai/avatar-arena)
- Phoenix-4 запущен в феврале 2026 (возможно устарело, по выдаче). [М5] — [BusinessWire](https://www.businesswire.com/news/home/20260218278213/en)

#### Argil (https://www.argil.ai)

- API есть, прайс в документации противоречив: одна страница даёт видео 160 кредитов/мин и голос 20 кредитов/мин, другая 0.7 и 0.33 кредита/мин плюс $49 за обучение аватара (по выдаче). [М1] — [Argil docs: API pricing](https://docs.argil.ai/resources/api-pricings)
- На fal.ai эндпоинты Argil: text-to-video $0.0225 и audio-to-video $0.02 за секунду входа (по выдаче). [М2] — [fal.ai: Argil audio-to-video](https://fal.ai/models/argil/avatars/audio-to-video/llms.txt)

#### Captions / Mirage (https://captions.ai)

- API есть. Mirage Video 1 (фото плюс аудио в видео человека) $0.175 за секунду, шаг 6 секунд (по выдаче). [М1] — [Captions API pricing](https://captions.ai/help/docs/api/pricing)
- В арене персональных аватаров Captions Avatar X на 4-м месте (896) и самый медленный: 484 с на ролик. [М2] — [New Measure](https://newmeasure.ai/avatar-arena)

#### Creatify (https://creatify.ai)

- Aurora API: одно фото плюс аудио. Aurora 2.0 до 59.7 секунды, 480p / 720p / 1080p / 2k, 0.4 / 0.7 / 1.4 / 2.8 кредита за секунду; Aurora 1.0 до 5 минут, 720p, 1 кредит/с. Цены в долларах на странице нет. [М1] — [Creatify docs: Aurora](https://docs.creatify.ai/api-documentation/aurora/aurora.md)
- Aurora (первая версия) у перепродавцов: 480p 7¢/с, 720p 14¢/с (по выдаче). [М2] — [Hedra: Creatify Aurora](https://www.hedra.com/models/video/creatify/aurora)
- Aurora 2.0 вторая в арене персональных аватаров (1053) и вторая среди готовых ведущих (1088). [М2] — [New Measure](https://newmeasure.ai/avatar-arena)

#### Hedra (https://www.hedra.com)

- Character-3 по API: 540p 2.5¢/с, 720p 5¢/с, 1080p 6.25¢/с; предоплаченный баланс без подписки (по выдаче). [М1] — [Hedra Character-3](https://www.hedra.com/models/video/hedra/character-3), [Hedra pricing](https://www.hedra.com/pricing)
- Кредиты подписки Studio не оплачивают API-задачи (октябрь 2026, по выдаче). [М4] — [usagepricing.com](https://www.usagepricing.com/blueprint/activity/hedra-2026-10-22-api-pay-per-use-rates)

#### D-ID, Akool, Colossyan, Arcads, Higgsfield, Runway

- D-ID: цены API непрозрачны, сторонние обзоры расходятся (примерно $0.59 за минуту на Lite или "API Build" от $18), кастомные аватары по запросу (по выдаче, сводка нескольких обзоров, точная страница для каждой цифры не установлена). [М4] — [Activepieces](https://www.activepieces.com/blog/d-id-pricing-2026-every-plan-cost-and-limit), [ToolSurf](https://www.toolsurf.com/d-id-pricing-2026/). Качество «плывёт» после 60 секунд [М4] — [DEV, 13 июня 2026](https://dev.to/jondavis/lip-sync-tools-in-2026-a-developers-buyers-guide-with-benchmarks-trade-offs-4e4h)
- Akool: API на кредитах, говорящий аватар 1080p 5 кредитов за 10 секунд, цена кастомного аватара "Customized" (по выдаче). [М1] — [Akool API pricing](https://akool.com/en-us/api-pricing)
- Colossyan: instant-аватар создаётся одним запросом по ссылке на фото или видео, цена API не опубликована (по выдаче). [М1] — [Colossyan docs](https://docs.colossyan.com/avatar-creation/create-avatar)
- Arcads: подтверждений публичного API не найдено, страница цен отдаёт 404, тарифы только в кредитах (по выдаче, источник перепродавец). [М4] — [Atlas Cloud](https://www.atlascloud.ai/blog/tips/arcads-ai-alternatives)
- Higgsfield: API запущен в сентябре 2026, pay-as-you-go, это агрегатор 50+ видео- и фото-моделей; отдельного продукта «двойник по API» не найдено (по выдаче; дату запуска даёт сторонний гайд). [М4] — [Apiframe](https://apiframe.ai/guides/higgsfield-api-guide), [MindStudio](https://www.mindstudio.ai/blog/higgsfield-api-pricing-pay-per-use/), [Higgsfield API](https://higgsfield.ai/higgsfield-api)
- Runway Characters / GWM-1 Avatars: API разговорных персонажей реального времени по одному изображению, 2 кредита на старте и 2 кредита за каждые 6 секунд сессии (по выдаче) [М1] — [Runway Characters](https://runwayml.com/characters). В арене персональных аватаров 5-е место (854), зато самый быстрый: 60 с [М2] — [New Measure](https://newmeasure.ai/avatar-arena)

#### Цена 30 секунд говорящей головы у хостинговых платформ (расчёт)

| Вариант | Тариф | 30 с | Источник |
|---|---|---|---|
| HeyGen Avatar 6, 1080p | $0.10/с | $3.00 | [Digital Applied](https://www.digitalapplied.com/blog/heygen-avatar-6-turbo-2k-video-api) |
| HeyGen Avatar 6 Turbo, 1080p | $0.05/с | $1.50 | там же |
| HeyGen Avatar 6, 2K | $0.145/с | $4.35 | там же |
| HeyGen Avatar V Digital Twin | $7.20/мин (или $0.0667/с) | $3.60 (или $2.00) | [help](https://intercom.help/heygen/en/articles/10060327-new-heygen-api-plans), [blog](https://www.heygen.com/blog/best-ai-avatar-talking-head-apis) |
| HeyGen Avatar IV Digital Twin | $4.83/мин | $2.42 | [help](https://intercom.help/heygen/en/articles/10060327-new-heygen-api-plans) |
| HeyGen Avatar III Digital Twin | $0.60/мин | $0.30 | там же |
| HeyGen lip-sync аудио на видео, Precision | $1.74/мин | $0.87 | там же |
| Tavus, перерасход видео (нужен план $59) | $1.00/мин | $0.50 | [Tavus](https://www.tavus.io/pricing) |
| Hedra Character-3, 720p / 1080p | 5¢ / 6.25¢ за с | $1.50 / $1.88 | [Hedra](https://www.hedra.com/models/video/hedra/character-3) |
| Captions Mirage Video 1 | $0.175/с | $5.25 | [Captions](https://captions.ai/help/docs/api/pricing) |
| Argil через fal, audio-to-video | $0.02/с | $0.60 | [fal.ai](https://fal.ai/models/argil/avatars/audio-to-video/llms.txt) |

### Inferences

- Ответ на «какой план даёт API плюс свой аватар» у HeyGen: веб-подписка не нужна. Нужен API-кошелёк от $5, вызов создания двойника $2.13 и согласие через веб-камеру. Это следует из прайса (строка "Avatar Creation, Digital Twin, per call") и из того, что Level 1 согласия открыт всем клиентам.
- Запасной вход: создать двойника в веб-интерфейсе на Free или Creator и брать его look через `GET /v3/avatars/looks?avatar_type=digital_twin`. Документация показывает этот запрос как способ найти свой look, но прямо не говорит, что веб-аватары там видны. Нужно проверить одним вызовом.
- Для ролика 15–30 секунд условия арены New Measure (ролики до 35 секунд, скрипт около 62 слов) почти совпадают с нашей задачей, поэтому её рейтинг переносится на нас лучше, чем обычные обзоры.
- Слабое звено двойника HeyGen по его же отчёту это голос: с клонированным голосом доля «настоящий» падает с 65.1% до 56.5%. Значит голос стоит выбирать отдельно и на слух.
- Пригодность и риски по кандидатам:

| Кандидат | Годится для задачи | Главные риски |
|---|---|---|
| HeyGen (twin + Avatar 6) | Да, основной | Человек должен лично пройти согласие (ссылка 24 ч); жесты иногда ошибаются; рендер до 10 минут у каждого десятого ролика; не подтверждено, что look двойника на self-serve сразу получает Avatar 6 |
| Creatify Aurora 2.0 | Да, как подход «фото + аудио» | Лицо каждый раз выводится заново из кадра; цена в долларах не опубликована; проверки согласия нет |
| Tavus | Условно | Подписка $59; версии прайса противоречат друг другу; в арене персональных аватаров не виден |
| Captions | Слабо | Самый медленный рендер (8 минут), дороже, 4-е место |
| Argil | Не проверено | Прайс в документации противоречив, независимых тестов качества не найдено |
| Hedra Character-3 | Запасной дешёвый «фото + аудио» | В свежих аренах не представлен |
| Synthesia | Нет | Персональные аватары не работают через API |
| Arcads | Нет | API не найден |
| D-ID, Akool, Colossyan | Нет для этой задачи | Нет прозрачных цен и свежих доказательств качества |
| Runway GWM-1 Avatars | Нет | Продукт про живой диалог, последнее место в арене |
| Higgsfield | Нет | Агрегатор моделей, не продукт для двойника |

### Gaps

- Не подтверждено первичным источником, что look двойника, созданного на self-serve, сразу проходит проверку пригодности для Avatar 6 и Avatar V. В примере документации у look есть все четыре движка, но условий нет.
- Конфликт: таблица в блоге HeyGen помечает создание кастомного аватара по API как "Enterprise only", FAQ того же блога говорит «на некоторых планах, включая pay-as-you-go», старая страница документации говорила о 2× кредитах и только Enterprise. Прайс help-центра и документация по согласию говорят в пользу self-serve.
- Точное имя параметра для своего аудио в `POST /v3/videos` (audio URL или asset) в открытой странице документации не показано.
- Список языков HeyGen и качество его клона голоса на русском и индонезийском не проверены.
- Официальная страница API-цен HeyGen уводит в приложение за логином; цифры Avatar 6 взяты из вторичных источников (три независимых сходятся на $0.10 и $0.05).
- Для D-ID, Akool, Colossyan, Argil, Captions, Runway не найдено описания проверки согласия.
- Arcads и Higgsfield: только сторонние пересказы, официальные страницы не открывал.
- Нет независимого слепого теста «двойник против настоящей съёмки» на зрителях Instagram. Есть только отчёт самого HeyGen.

## 2. Модели через API (fal.ai, Replicate, WaveSpeed, first-party) и открытые модели

### Takeaway
«Фото плюс аудио» через API стоит $1.5–5 за 30 секунд (Kling Avatar v2, OmniHuman 1.5, VEED Fabric, Aurora, HeyGen Avatar 6 по фото), lip-sync на реальное видео $1.5–4 (Sync lipsync-2 / sync-3), а «генеративное лицо» у флагманов закрыто: Sora выключена с 24 сентября 2026, Veo и Seedance режут реальные лица. Открытые модели (InfiniteTalk, LongCat-Video-Avatar, MuseTalk, LatentSync) требуют GPU и настройки и в срок «дни силами одного инженера» не укладываются без причины.

### Cited Findings

#### Фото или клип плюс аудио (audio-driven talking video)

- Тест пяти API на одном фото и 20 секундах речи (прогон 13 ноября, публикация 14-го, правка 19 ноября 2026; автор продаёт один из API; один прогон на модель). Оценка SyncNet: VEED Fabric 1.0 8.11, OmniHuman 1.5 6.87, Stork Standard 6.85, Stork Pro 6.55, Kling AI Avatar v2 Standard 6.35. Время до готового 20-секундного ролика: Stork 96 с, VEED 135 с, OmniHuman 336 с, Kling 412 с. Движение: у Stork только голова и лицо, у Kling небольшие движения рук, у OmniHuman корпус и руки, у Fabric самые активные жесты. Hedra и HeyGen не тестировались. [М4] — [Stork.ai](https://www.stork.ai/blog/talking-head-api-pricing-2026)
- Цены на fal.ai: OmniHuman $0.14/с на странице модели (по выдаче) [М2] — [fal.ai OmniHuman](https://fal.ai/models/fal-ai/bytedance/omnihuman); в тестах Stork и VEED для OmniHuman 1.5 стоит $0.16/с (конфликт) — [Stork.ai](https://www.stork.ai/blog/talking-head-api-pricing-2026). Kling AI Avatar v2 Standard $0.0562/с, Pro $0.115/с (страницы fal по выдаче; $0.056 и $0.115 подтверждаются открытыми тестами Stork и VEED) [М2] — [fal.ai Kling Avatar v2 Standard](https://fal.ai/models/fal-ai/kling-video/ai-avatar/v2/standard), [Pro](https://fal.ai/models/fal-ai/kling-video/ai-avatar/v2/pro)
- VEED Fabric 1.0: фото плюс аудио, $0.08/с (480p) и $0.15/с (720p), потолок 720p. [М2] — [fal.ai: lip sync roundup, 16 ноября 2026](https://fal.ai/learn/tools/ai-lip-sync-generators)
- «H3 Max Lip Sync» (MiniMax Hailuo 3): фото плюс аудио, $0.05–0.32/с от 480P до 2K, множитель 1.2× для видео длиннее 15 секунд; в единственном тесте автора 5 смыканий губ из 5. [М2] — [fal.ai roundup](https://fal.ai/learn/tools/ai-lip-sync-generators)
- Обзор VEED (вендорский, 29 июля, правка 30 сентября 2026): Fabric $0.15/с и 63 с на генерацию, Kling V2 Pro $0.115/с и 139 с, HeyGen $0.10/с и 167 с, Creatify Aurora $0.14/с и 166 с, OmniHuman v1.5 $0.16/с и 118 с, Hedra 91 с и «примерно на 50% дешевле Fabric». Числовых оценок lip-sync нет, методика не описана. [М4] — [VEED](https://www.veed.io/learn/best-lipsync-api)
- HeyGen Avatar 6 по одному фото плюс аудио доступен всем API-аккаунтам «с разрешения человека» [М5] — [Unite.AI](https://www.unite.ai/?p=522488); модель есть и у агрегаторов (по выдаче) [М2] — [OpenRouter](https://openrouter.ai/heygen/heygen-avatar-6); фото-маршрут реально прогнан через Segmind [М4] — [Segmind](https://blog.segmind.com/heygen-avatar-6-guide-real-api-tests-costs-and-gotchas/)
- InfiniteTalk (MeiGen-AI): 8,510 звёзд, Apache-2.0, последний push 22 мая 2026 (возможно устарело), image-to-video и video-to-video без лимита длины, база Wan2.1-I2V-14B-480P, выход 480p и 720p, есть режим «very low VRAM». [М3] — [GitHub: MeiGen-AI/InfiniteTalk](https://github.com/MeiGen-AI/InfiniteTalk)
- InfiniteTalk у хостеров (все цены по выдаче): fal $0.2/с на базовом эндпоинте и $0.3/с на video-to-video (720p вдвое дороже), страницы fal расходятся [М2] — [fal.ai InfiniteTalk](https://fal.ai/models/fal-ai/infinitalk/llms.txt), [fal.ai video-to-video](https://fal.ai/models/fal-ai/infinitalk/video-to-video); WaveSpeed $0.03/с и $0.06/с за 720p, минимум 5 секунд [М2] — [WaveSpeed](https://wavespeed.ai/models/wavespeed-ai/infinitetalk); RunPod $0.25–0.50 за видео [М2] — [RunPod](https://docs.runpod.io/public-endpoints/models/infinitetalk)
- LongCat-Video-Avatar-1.6 (Meituan): на Hugging Face с 13 ноября 2026, веса MIT, речь плюс фото или продолжение видео, заявлены ролики длиннее 10 минут. В собственном исследовании авторов (33,051 голос) Elo 1068.1, второе место из шести: позади OmniHuman-2.0, впереди HeyGen, OmniHuman-1.5 и Kling Avatar 2.0. Примеры запуска на двух GPU, хостинговых провайдеров нет. [М2] — [Hugging Face](https://huggingface.co/meituan-longcat/LongCat-Video-Avatar-1.6)
- Прочие открытые модели, состояние репозиториев на 2 декабря 2026 [М3]: MultiTalk 3,047 звёзд, Apache-2.0, push 22 мая 2026 — [GitHub](https://github.com/MeiGen-AI/MultiTalk); HunyuanVideo-Avatar 2,233 звезды, push 16 декабря 2025 (возможно устарело), нестандартная лицензия — [GitHub](https://github.com/Tencent-Hunyuan/HunyuanVideo-Avatar); EchoMimicV3 1,144 звезды, Apache-2.0, push 18 марта 2026 (возможно устарело) — [GitHub](https://github.com/antgroup/echomimic_v3); EchoMimicV2 4,691 звезда, push 17 ноября 2026 — [GitHub](https://github.com/antgroup/echomimic_v2); Sonic 3,278 звёзд, push 8 января 2026 (возможно устарело), нестандартная лицензия — [GitHub](https://github.com/jixiaozhong/Sonic); Wan2.2 19,104 звезды, Apache-2.0, push 21 сентября 2026 — [GitHub](https://github.com/Wan-Video/Wan2.2)
- Wan 3.0 только по API: Alibaba Cloud $0.05/с (480P), $0.10/с (720P), $0.20/с (1080P), принимает референсное аудио; открытых весов нет, последняя открытая версия Wan 2.2. MiniMax H3: частично открытые веса (H3-Base с 3 августа 2026), на OpenRouter от $0.13/с (по выдаче, сторонние сравнения). [М4] — [jxp.com](https://www.jxp.com/wan/blog/wan-3-0-vs-minimax-h3), [MindStudio](https://www.mindstudio.ai/models/wan-3-0)

#### Lip-sync нового аудио на существующее реальное видео

- Sync.so, модели и цена за секунду результата при 25 fps: lipsync-2 $0.04–0.05 (область лица 512×512, сохраняет манеру речи); lipsync-2-pro $0.067–0.083 (супер-разрешение для зубов, бороды, деталей, в 1.5–2 раза медленнее); sync-3 $0.107–0.133 (обрабатывает кадр целиком, определяет перекрытия, держит сложные ракурсы, нативный 4K); react-1 $0.133–0.167 (эмоции). Ограничения lipsync-2 и 2-pro: человек должен активно говорить весь сегмент, плохо на профиле и на мелких лицах, не работают на стоп-кадрах. Длинные видео режутся на куски по 30–40 секунд. [М1] — [Sync.so docs](https://sync.so/docs/models/lipsync)
- Sync.so, планы: Hobbyist $5/мес (водяной знак, до 1 минуты), Creator $19/мес (без знака, до 5 минут, 10 параллельных), Growth $49, Scale $249; API на всех планах; поверх платы за план идёт оплата за секунды. [М1] — [Sync.so pricing](https://sync.so/pricing); противоречит странице Replicate, где для API назван план Scale и выше (по выдаче) — [Replicate](https://replicate.com/sync/lipsync-2-pro/readme)
- Сводка fal от 16 ноября 2026 (маркетинговая статья fal, один прогон автора, метрика «смыкания губ из 5»): sync-3 $8/мин, 3 из 5; Sync Lipsync 2 Pro $5/мин, 3 из 5; Sync React-1 $10/мин, 5 из 5, но лимит 15 секунд; HeyGen Lipsync Precision $0.10/с, 3 из 5, умеет править отрезок по таймкодам; VEED Lipsync $0.07/с, 3 из 5; Kling LipSync $0.014/с, 4 из 5, исходник только 2–10 секунд; PixVerse Lipsync $0.04/с, 3 из 5; LatentSync $0.20 за видео до 40 секунд, 1 из 5 и самая долгая очередь. [М2] — [fal.ai roundup](https://fal.ai/learn/tools/ai-lip-sync-generators)
- LatentSync (ByteDance): 6,366 звёзд, Apache-2.0, последний push 20 июня 2025 (возможно устарело), версия 1.5 от 14 марта 2025. [М3] — [GitHub: bytedance/LatentSync](https://github.com/bytedance/LatentSync). Оценка самостоятельного запуска: 16 ГБ VRAM рекомендовано, около 0.1× реального времени [М4] — [DEV, 13 июня 2026](https://dev.to/jondavis/lip-sync-tools-in-2026-a-developers-buyers-guide-with-benchmarks-trade-offs-4e4h)
- MuseTalk (TMElyralab): 7,109 звёзд, MIT, код и веса разрешены для коммерции, push 30 ноября 2026; на RTX 3050 Ti с 4 ГБ VRAM 8 секунд видео считаются около 5 минут в fp16. [М3] — [GitHub: TMElyralab/MuseTalk](https://github.com/TMElyralab/MuseTalk)
- Wav2Lip: 8 ГБ VRAM, около реального времени, заметные артефакты на неанфасных ракурсах. [М4] — [DEV](https://dev.to/jondavis/lip-sync-tools-in-2026-a-developers-buyers-guide-with-benchmarks-trade-offs-4e4h); репозиторий 13,301 звезда, push 22 июня 2025 (возможно устарело) [М3] — [GitHub](https://github.com/Rudrabha/Wav2Lip)
- Новый репозиторий ComplexSync (WACV 2027), lip-sync реального времени «в сложных сценах»: создан 24 сентября 2026, 503 звезды, Apache-2.0. Независимых тестов не найдено. [М3] — [GitHub: Playmate111/ComplexSync](https://github.com/Playmate111/ComplexSync)
- Чек-лист проверки lip-sync: пауза на губных p, b, m и на f, v в 1080p; прокрутка на 2× выявляет дрейф, на 0.5× швы; смотреть зубы, пятна кожи у рта, мерцание контура губ, сдвиг больше 200 мс. [М4] — [DEV](https://dev.to/jondavis/lip-sync-tools-in-2026-a-developers-buyers-guide-with-benchmarks-trade-offs-4e4h)

#### Сходство с реальным человеком у флагманских видеомоделей

- Sora: веб и приложение закрыты 26 апреля 2026, Videos API и модели sora-2 / sora-2-pro удалены 24 сентября 2026, замены OpenAI не назвал (по выдаче). [М1] — [OpenAI Help: Sora discontinuation](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation), [М4] — [DEV](https://dev.to/mr_manushukla/sora-2-and-the-videos-api-shut-down-on-24-september-2026-the-migration-and-the-real-cost-per-second-bek)
- Cameo в API Sora не было и до закрытия: форум цитирует раздел guardrails, где cameo не предлагается в API (2025, возможно устарело). [М4] — [OpenAI community](https://community.openai.com/t/sora-2-api-are-the-cameo-features-coming-to-the-api/1361267)
- Veo 3.1: разработчики сообщают о блокировке фильтром «realistic person likeness» при референсных изображениях людей, включая собственное лицо владельца аккаунта с согласием; обход только через заявку на allowlist. Это сообщения на форуме, не официальная политика; темы за первую половину 2026 (возможно устарело). [М4] — [Google AI forum: own likeness](https://discuss.ai.google.dev/t/request-allowlist-access-for-veo-3-1-image-to-video-with-the-account-owners-own-likeness-consented-adult-project-gen-lang-client-03168333/186494), [Google AI forum: avatar blocked](https://discuss.ai.google.dev/t/veo-3-1-blocking-images-of-our-own-ai-avatar-generated-using-nano-banana-pro/114368)
- Seedance 2.0: референсы с реальными человеческими лицами не принимаются, пользователи видят ошибку "Reference content can't include real human faces when using this model" (по выдаче). [М4] — [Adobe community](https://community.adobe.com/questions-404/reference-content-can-t-include-real-human-faces-when-using-seedance-2-0-and-seedance-2-0-fast-1631867); вторичная сводка правил [М4] — [aividpipeline](https://aividpipeline.com/blog/seedance-real-human-face-rules-2026)

#### Цена 30 секунд у моделей (расчёт)

| Вариант | Вход | Тариф | 30 с | Источник |
|---|---|---|---|---|
| Kling AI Avatar v2 Standard / Pro | фото + аудио | $0.0562 / $0.115 за с | $1.69 / $3.45 | [fal.ai](https://fal.ai/models/fal-ai/kling-video/ai-avatar/v2/standard) |
| OmniHuman 1.5 | фото + аудио | $0.14–0.16/с | $4.20–4.80 | [fal.ai](https://fal.ai/models/fal-ai/bytedance/omnihuman), [Stork](https://www.stork.ai/blog/talking-head-api-pricing-2026) |
| VEED Fabric 1.0, 480p / 720p | фото + аудио | $0.08 / $0.15 за с | $2.40 / $4.50 | [fal.ai roundup](https://fal.ai/learn/tools/ai-lip-sync-generators) |
| Creatify Aurora (v1), 720p | фото + аудио | $0.14/с | $4.20 | [VEED](https://www.veed.io/learn/best-lipsync-api) |
| H3 Max Lip Sync, 480P–2K | фото + аудио | $0.05–0.32/с, ×1.2 после 15 с | $1.80–11.52 | [fal.ai roundup](https://fal.ai/learn/tools/ai-lip-sync-generators) |
| InfiniteTalk на WaveSpeed, 480p / 720p | фото или видео + аудио | $0.03 / $0.06 за с | $0.90 / $1.80 | [WaveSpeed](https://wavespeed.ai/models/wavespeed-ai/infinitetalk) |
| Stork Standard / Pro | фото + аудио | $0.20 / $0.40 за мин | $0.10 / $0.20 | [Stork](https://www.stork.ai/blog/talking-head-api-pricing-2026) |
| Sync lipsync-2 | видео + аудио | $0.05/с | $1.50 | [Sync.so](https://sync.so/pricing) |
| Sync lipsync-2-pro | видео + аудио | $0.083/с | $2.50 | там же |
| Sync sync-3 | видео + аудио | $0.133/с | $4.00 | там же |
| Sync react-1 | видео + аудио | $0.167/с, лимит 15 с | $2.50 за 15 с | [Sync.so](https://sync.so/pricing), [fal.ai roundup](https://fal.ai/learn/tools/ai-lip-sync-generators) |
| HeyGen Lipsync Precision через fal | видео + аудио | $0.10/с | $3.00 | [fal.ai roundup](https://fal.ai/learn/tools/ai-lip-sync-generators) |
| VEED Lipsync | видео + аудио | $0.07/с | $2.10 | там же |
| Kling LipSync | видео + аудио | $0.014/с, клипы 2–10 с | $0.14 за 10 с | там же |
| LatentSync на fal | видео + аудио | $0.20 за видео до 40 с | $0.20 | там же |

### Inferences

- Свежих независимых арен именно для «фото плюс аудио» не нашлось. Лучшее приближение: New Measure (Avatar 6, Aurora 2.0, VEED Lipsync 2.0 впереди) и исследование авторов LongCat (OmniHuman-2.0 выше HeyGen, но это тест заинтересованной стороны и, судя по дате, до Avatar 6).
- По метрике SyncNet разница между моделями в тесте Stork небольшая, все в «хорошей» зоне. Выбор внутри подхода C определяется движением тела и потолком разрешения, а не точностью губ.
- Для вертикального Reels 720p это заметное ограничение: Fabric и Aurora v1 упираются в 720p, а HeyGen Avatar 6, Aurora 2.0, H3 Max и sync-3 дают 1080p и выше.
- Самостоятельный хостинг не окупается на 3–5 роликах: InfiniteTalk на WaveSpeed стоит $0.03/с, это дешевле часа GPU, а поднять 14B-модель с нуля это день работы без гарантии качества.
- Kling LipSync (клипы 2–10 секунд) и React-1 (лимит 15 секунд) для сегмента 15–30 секунд требуют нарезки на куски. Это совместимо с идеей коротких говорящих сегментов между перебивками.

### Gaps

- Runway Act-Two: ни цены API, ни политики по реальным людям не найдено.
- Kling 4.0 и Kling Avatar 2.0+, OmniHuman-2.0: упомянуты в чужих тестах, но страницы моделей, цены и правила по реальным лицам я не открывал.
- Требования к VRAM для InfiniteTalk, LongCat, HunyuanVideo-Avatar в прочитанных фрагментах README не указаны числом.
- Wan 2.2 S2V и Wan Animate как отдельные эндпоинты (цены, качество) не проверены.
- Официальная политика Google по реальным лицам в Veo не открыта, только форум.
- Нет ни одного сравнения lip-sync на реальном вертикальном видео с метрикой и несколькими прогонами. Тест fal это один прогон на одной сцене.
- Реальный статус пост-отключения Sora API взят из сторонних блогов.

## 3. Какой подход даёт самый правдоподобный ролик 15–30 секунд с наименьшими усилиями

### Takeaway
По имеющимся данным лучше всего подход A (двойник HeyGen на Avatar 6): он первый в слепой арене на роликах до 35 секунд, собирается за минуты и управляется одним API. Подход B (lip-sync на реальное видео) сохраняет настоящие движения и фон и остаётся лучшим запасным вариантом; C годится как быстрый резерв без участия человека; D сейчас практически закрыт.

### Cited Findings

- A, хостинговый двойник. Плюсы: одна и та же личность в каждом рендере ("consistency is the product"), человек записывается один раз, дальше скрипт или аудио. [М4] — [Versely, 24 августа 2026](https://www.versely.studio/blog/ugc-agencies-the-talking-still-is-not-a-heygen-twin). Первое место в арене персональных аватаров с отрывом 144 пункта Elo от второго. [М2] — [New Measure](https://newmeasure.ai/avatar-arena)
- A, пределы правдоподобия: Avatar 6 назвали настоящим 65.1% против 78.9% у реальной съёмки; с клонированным голосом 56.5%. [М4] — [Digital Applied](https://www.digitalapplied.com/blog/heygen-avatar-6-turbo-2k-video-api). Один из обзоров в выдаче: "realistic does not mean undetectable" (не проверено, какая именно страница это пишет) [М4] — [DIY AI](https://diyai.io/ai-tools/video-generation/reviews/heygen-review/)
- A, сбои: жесты не всегда попадают в слова (счёт на пальцах, направление), настройка `motion_expressiveness: less` почти не успокаивает движение (около 11%). Совет автора: спокойную позу задавать в `motion_prompt` («hands clasped, small nods only»). [М4] — [Segmind](https://blog.segmind.com/heygen-avatar-6-guide-real-api-tests-costs-and-gotchas/)
- B, lip-sync на реальное видео. Сводка fal советует sync-3 для готовой съёмки главного ролика кампании [М2] — [fal.ai roundup](https://fal.ai/learn/tools/ai-lip-sync-generators). По документации sync-3 обрабатывает кадр целиком, определяет перекрытия и отдаёт нативный 4K, а lipsync-2 работает с областью лица 512×512 и требует, чтобы человек говорил весь сегмент [М1] — [Sync.so docs](https://sync.so/docs/models/lipsync). Обзоры в выдаче называют sync-3 лучшим выбором для реальной съёмки (не проверено, страницы не открыты, атрибуция по сводке) [М4] — [eachlabs](https://www.eachlabs.ai/blog/best-ai-lip-sync-models-2026)
- B, результат единственного теста: sync-3, Lipsync 2 Pro, HeyGen Lipsync Precision и VEED Lipsync дали 3 смыкания губ из 5, React-1 дал 5 из 5, Kling LipSync 4 из 5. [М2] — [fal.ai roundup](https://fal.ai/learn/tools/ai-lip-sync-generators)
- B, довод со стороны права и доверия: правка реальной съёмки (субтитры, рефрейм, b-roll) «fabricates nothing about a person at all», правила сильнее всего бьют по полностью синтетическому аватару (по выдаче). [М4] — [Lumina Clippers](https://luminaclippers.com/blog/ai-ugc-vs-real-creator-ugc)
- C, фото плюс аудио: лицо и движение каждый раз выводятся заново из кадра, поэтому постоянство «приблизительное»; «the still is the wardrobe»; хорошо для разовых тестов и перебора хуков («пять лиц на три сценария это пятнадцать проходов lip-sync, а не пятнадцать регистраций»). [М4] — [Versely](https://www.versely.studio/blog/ugc-agencies-the-talking-still-is-not-a-heygen-twin)
- C в арене: Creatify Aurora 2.0 (фото плюс аудио) вторая среди персональных аватаров, VEED Lipsync 2.0 третий. [М2] — [New Measure](https://newmeasure.ai/avatar-arena)
- D, полностью генеративное сходство: Sora закрыта [М1] — [OpenAI Help](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation); Veo блокирует референсы с реальными людьми [М4] — [Google AI forum](https://discuss.ai.google.dev/t/request-allowlist-access-for-veo-3-1-image-to-video-with-the-account-owners-own-likeness-consented-adult-project-gen-lang-client-03168333/186494); Seedance не принимает реальные лица [М4] — [Adobe community](https://community.adobe.com/questions-404/reference-content-can-t-include-real-human-faces-when-using-seedance-2-0-and-seedance-2-0-fast-1631867)
- D внутри HeyGen: в прайсе API есть "Avatar Shots (Cinematic)" $7.30 за видео 720p и $17.67 за 1080p. [М1] — [HeyGen Help](https://intercom.help/heygen/en/articles/10060327-new-heygen-api-plans). Блог HeyGen пишет об интеграции Seedance 2.0 для кинематографичных сцен с двойником (по выдаче) — [HeyGen blog](https://www.heygen.com/blog/introducing-seedance-2-and-heygen)
- Что используют UGC-агентства (источники вендорские или околовендорские): Fabric для разовых проб, двойник HeyGen для основателя или названного автора, который ведёт канал постоянно. [М4] — [Versely](https://www.versely.studio/blog/ugc-agencies-the-talking-still-is-not-a-heygen-twin). «Arcads output looks like a real person; the HeyGen output looks like a polished avatar» и «AI talking-head UGC hit its realism ceiling sometime around late 2025» (мнение, по выдаче). [М4] — [Outfit.fm](https://outfit.fm/blog/best-ai-ugc-video-tools-2026). Runway советует ИИ-видео для демо, анбоксингов, POV и вариантов хуков, а отзыв клиента оставлять реальным (по выдаче). [М4] — [Runway](https://runway.com/articles/ai-ugc)
- Разделение ролей в ролике: ИИ-часть делает хук, реальная съёмка даёт доказательство; ИИ закрывает перебивки и реакции (по выдаче). [М4] — [Clipstitchr](https://clipstitchr.com/blog/ai-ugc-vs-real-ugc)
- Сводка отзывов Reddit из вторичного источника (не сам Reddit, по выдаче): хвалят реализм и мультиязычный lip-sync, ругают цену на объёме. В другом обзоре из той же выдачи (страница не установлена, не проверено): выражения лица иногда «more expressive than the voice». [М4] — [webisai](https://webisai.com/heygen-unveiled-a-comprehensive-reddit-community-analysis-of-ai-video-generation/)

### Inferences

- Сравнение подходов для нашего случая (человек даёт записи, но сам в пайплайне не участвует):

| Подход | Правдоподобие | Усилия | Автономность | Участие человека |
|---|---|---|---|---|
| A. Двойник HeyGen | Самое высокое из измеренных на роликах до 35 с | 0.5–1 день | Полная после регистрации | Один раз: согласие на веб-камеру (ссылка 24 ч) |
| B. Lip-sync на реальный клип | Реальные фон, свет, мимика выше рта; рот правится моделью | 0.5 дня | Полная | Не нужно, только записи |
| C. Фото + аудио | Среднее, лицо «переизобретается» | 1–2 часа | Полная | Не нужно |
| D. Генеративное сходство | Не проверить | Не определить | Нет доступа | Заявки и allowlist |

- У B есть скрытое ограничение: новый текст должен лечь на длину и ритм исходного клипа, а жесты и паузы оригинала могут не совпасть с новым смыслом. Чем короче сегмент (5–8 секунд), тем меньше это видно.
- У A главный организационный риск не качество, а согласие: без личной записи человека на странице HeyGen рендер двойника не запустится. Если он недоступен в нужные сутки, сроки сдвигаются.
- Для задания, где оценивают автономность и простоту, A выигрывает ещё и тем, что это один вендор и три вызова API (создать, согласовать, рендерить).
- Комбинация снижает риск: клон говорит 2–3 коротких сегмента, остальное время занято реальным b-roll отеля. Тогда зритель видит синтетическое лицо 10–15 секунд из 25.

### Gaps

- Прямого сравнения A против B на одном человеке и одном тексте не найдено.
- Мнение сообществ Reddit и X не проверено напрямую.
- Нет данных, как зрители Instagram реагируют на клон конкретного знакомого им лица (в тестах оценщики человека не знали). Подписчики отеля знают его мимику, порог обнаружения у них ниже.
- Данные о практике UGC-агентств за осень 2026 опираются на блоги продавцов инструментов.

## 4. Клонирование голоса

### Takeaway
Для задачи хватает мгновенного клона: ElevenLabs Eleven v4 (с 28 сентября 2026, 90+ языков, русский и индонезийский в списке, IVC по записи 1–2 минуты, план от $6/мес) либо встроенный голос двойника HeyGen, который в слепой арене клонированных голосов стоит даже выше Eleven v4. Открытые модели с сильным клонированием почти все под некоммерческими лицензиями, а коммерчески чистый Chatterbox не знает индонезийского.

### Cited Findings

#### Рейтинги

- Artificial Analysis, Controlled Voice Arena (все модели озвучивают одни и те же 8 клонированных голосов, 4 US и 4 UK; страница открыта 2 декабря 2026, самые свежие записи за октябрь 2026): 1. Seed TTS 3.0 (ByteDance) 1216, $20 за 1M символов; 2. Qwen-Audio-3.1-TTS-Plus (Alibaba) 1211, $27.59; 3. HeyGen Voice 1191, $30; 4. Simba 3.5 (Speechify) 1186, $6.58; 5. HeyGen Voice Turbo 1185, $4; 6. Qwen-Audio-3.1-TTS-Flash 1175; 7. Eleven v4 Turbo 1159, $40; 8. Eleven v4 1158, $80; 9. Cartesia Sonic 3.6 1155, $49; 10. Inworld Realtime TTS-2 1151, $20.83; 18. Eleven v3 1077, $100; 20. Fish Audio Drama 3 1072, $15. [М2] — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/controlled-voice)
- ElevenLabs заявляет Eleven v4 первым в другой арене, Provider Voice Arena (сентябрь 2026), и около 75% предпочтений в слепых тестах против Cartesia Sonic 3.6, Inworld TTS-2 и двух Gemini TTS. Это заявление вендора. [М1] — [ElevenLabs blog, 28 сентября, правка 23 ноября 2026](https://elevenlabs.io/blog/eleven-v4)
- Конфликт по цене HeyGen Voice: $30 за 1M символов в арене против $15 в прайсе API HeyGen. — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/controlled-voice); [HeyGen Help](https://intercom.help/heygen/en/articles/10060327-new-heygen-api-plans)
- Открытые веса по арене Artificial Analysis (сводка от 26 августа 2026, рейтинг по голосам провайдера): Breeze TTS 2 1215 (некоммерческая лицензия весов), Fish Audio S2 Pro 1125 (некоммерческая), Step Audio EditX 1102 (Apache-2.0, самая высокая из разрешённых к коммерции), Voxtral TTS 1082 (CC BY-NC, лучший открытый клонер на controlled-voice: 1010), Kokoro 1060 (без клонирования), Higgs Audio V3 1042 (некоммерческая), Chatterbox 1020 (MIT), Zonos-v0.1 1000. [М4] — [Pinggy](https://pinggy.io/blog/best_open_source_self_hosted_text_to_speech_models/)

#### ElevenLabs (https://elevenlabs.io)

- Планы (страница открыта 2 декабря 2026): Free $0, 10k кредитов, клонирования нет; Starter $6/мес ($1 первый месяц), 30k кредитов (около 30 минут речи), Instant Voice Cloning, коммерческая лицензия; Creator $22/мес ($11 первый месяц), 121k кредитов, 1 Professional Voice Clone; Pro $99/мес, 600k. Eleven v4, v3 и Multilingual v2 стоят 1 кредит за символ, Flash и Turbo по API 0.5. [М1] — [ElevenLabs pricing](https://elevenlabs.io/pricing)
- Eleven v4 и v4 Turbo вышли 28 сентября 2026: больше 90 языков (было 70 у v3), новые теги экспрессии, лучшее удержание голоса на длинных фрагментах, заявление «clone a voice with just 10 seconds of audio». [М5] — [TechCrunch](https://techcrunch.com/2026/09/28/elevenlabs-new-v4-speech-model-supports-more-expression-control-and-90-languages/)
- Документация v4: индонезийский (`id`) и русский (`ru`) в списке языков; для IVC рекомендована запись «generally one to two minutes», голос готов за секунды; обучающее аудио чистое и в одном стиле, потому что v4 воспроизводит источник вместе с дефектами; PVC на v4 требует дообучения и получает ползунок Clone Strength; ползунков Style и Speed нет, SSML не поддерживается; теги вроде `[whispering]`, `[laughing]` работают «not yet fully reliable». [М1] — [ElevenLabs docs: Eleven v4](https://elevenlabs.io/docs/overview/capabilities/text-to-speech/eleven-v4)
- Акцент между языками: если язык вывода совпадает с языком образца, акцент сохраняется; если отличается, v4 "generates fluent, natural-sounding speech in the target language", то есть родной акцент человека не переносится. Переключателя пока нет. [М1] — [ElevenLabs docs: Eleven v4](https://elevenlabs.io/docs/overview/capabilities/text-to-speech/eleven-v4)
- IVC против PVC: IVC работает от коротких образцов («Less than two minutes of audio can produce a usable clone»), доступен сразу, менее стабилен на сильных эмоциях; PVC требует около 30 минут качественного аудио и плана Creator и выше. Оба включают шаг верификации, который "uses voice-captcha technology to confirm that you are the person providing the voice samples". [М1] — [ElevenLabs docs: voice cloning](https://elevenlabs.io/docs/eleven-api/concepts/voice-cloning)
- PVC только своего голоса: "You can only create a Professional Voice Clone of your own voice. Even with their consent, you cannot clone someone else's voice." (по выдаче) [М1] — [ElevenLabs Help](https://elevenlabs.io/docs/help-center/product/voices/voice-cloning/can-i-create-a-professional-voice-clone-of-someone-elses-voice.md)

#### Другие хостинговые голоса

- Fish Audio: API pay-as-you-go без абонплаты ($0/мес), 5 параллельных запросов; `s3-pro` (рекомендован), `s2.1-pro`, `s2-pro` по $15 за 1M байт UTF-8; `drama-3` $50, акция $10 до 14 декабря 2026. [М1] — [Fish Audio docs](https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits.md). README открытой модели прошлого поколения: быстрое клонирование по 10–30 секундам образца, около ста языков; веса S2-Pro под Fish Audio Research License, репозиторий 33,962 звезды, push 14 ноября 2026. [М3] — [GitHub: fishaudio/fish-speech](https://github.com/fishaudio/fish-speech)
- MiniMax: $1.5 за клон голоса, образец от 10 секунд, голос удаляется, если за 7 дней его ни разу не использовали в синтезе. [М2] — [fal.ai: MiniMax voice clone](https://fal.ai/models/fal-ai/minimax/voice-clone/llms.txt). Проверки согласия в публичной документации не описано (сторонний блог, август 2026, по выдаче). [М4] — [invideo](https://invideo.io/blog/minimax-ai-voice-models/)
- Cartesia: актуальная модель Sonic 3.6, 44 языка, мгновенный клон по примерно 10 секундам с плана Pro, обучение профессионального клона бесплатно, речь 1 кредит за символ; в changelog добавлены готовые голоса на индонезийском (по выдаче). [М1] — [Cartesia pricing](https://cartesia.ai/pricing), [Cartesia changelog](https://docs.cartesia.ai/changelog)
- Hume Octave 2: клонирование зависит от тарифа, 10+ языков, при загрузке требуют права или согласие на образец (по выдаче). [М1] — [Hume docs](https://dev.hume.ai/docs/voice/voice-cloning)
- OpenAI custom voices: только для «eligible customers» через отдел продаж; нужны две записи одного человека: согласие с дословной фразой из API и образец; любое отклонение от фразы даёт отказ (по выдаче). [М1] — [OpenAI docs: custom voices](https://developers.openai.com/api/docs/guides/custom-voices)
- Inworld: клонирование по 5–15 секундам аудио через API (по выдаче). [М1] — [Inworld](https://inworld.ai/resources/best-tts-api-2026)
- Resemble AI больше не продаёт TTS и клонирование: "Resemble AI does not sell text-to-speech, voice cloning, or any other voice AI product"; код Chatterbox оставлен как архив под MIT без поддержки. [М3] — [GitHub: resemble-ai/chatterbox](https://github.com/resemble-ai/chatterbox)

#### Открытые модели

- Chatterbox (Resemble): 28,346 звёзд, MIT, push 4 ноября 2026; Multilingual V3 500M параметров, «23+» языков; Turbo 350M только английский с тегами вроде `[laugh]`. [М3] — [GitHub](https://github.com/resemble-ai/chatterbox). На странице языков 21 язык, русский есть, индонезийского и малайского нет; образец от 10 секунд; водяной знак PerTh в каждом выводе. [М1] — [Resemble](https://resemble.ai/introducing-chatterbox-multilingual-open-source-tts-for-23-languages)
- IndexTTS (bilibili): 25,385 звёзд, push 29 сентября 2026, актуальная версия IndexTTS-2.5, отдельный эмоциональный референс и вектор эмоций; лицензия "bilibili Model Use License Agreement", для коммерции просят писать на почту. [М3] — [GitHub: index-tts](https://github.com/index-tts/index-tts)
- Qwen3-TTS (Alibaba): 14,822 звезды, Apache-2.0, создан 21 января 2026, push 17 марта 2026 (возможно устарело); 10 языков, включая русский, без индонезийского; клон по 3 секундам образца. [М3] — [GitHub: QwenLM/Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS)
- VibeVoice (Microsoft): 57,669 звёзд, MIT, push 8 октября 2026; в README: "We do not recommend using VibeVoice in commercial or real-world applications without further testing and development." [М3] — [GitHub: microsoft/VibeVoice](https://github.com/microsoft/VibeVoice)
- Higgs Audio v3 (Boson): 8,397 звёзд, 100+ языков, zero-shot клонирование; "Research and Non-Commercial License", для продакшена нужна отдельная лицензия. [М3] — [GitHub: boson-ai/higgs-audio](https://github.com/boson-ai/higgs-audio)
- F5-TTS: 15,710 звёзд, код MIT, push 26 ноября 2026 [М3] — [GitHub: SWivid/F5-TTS](https://github.com/SWivid/F5-TTS). CosyVoice: 24,597 звёзд, Apache-2.0, push 25 мая 2026 (возможно устарело) [М3] — [GitHub: CosyVoice](https://github.com/FunAudioLLM/CosyVoice) (репозиторий теперь отдаётся как QwenAudio/CosyVoice). XTTS-v2: исходный репозиторий coqui-ai/TTS не обновлялся с 16 августа 2024 (устарело), живой форк idiap обновлён 1 декабря 2026 [М3] — [GitHub: idiap/coqui-ai-TTS](https://github.com/idiap/coqui-ai-TTS)
- OmniVoice (k2-fsa): 600+ языков, 0.6B параметров, код Apache-2.0, веса CC-BY-NC из-за обучающих данных. [М2] — [Hugging Face](https://huggingface.co/k2-fsa/OmniVoice)
- В трендах Hugging Face по text-to-speech на 2 декабря 2026 среди свежих: Zyphra/ZONOS3-Mini (9 ноября 2026, 275k загрузок), BreezeBlue/Breeze-TTS-2 (25 августа 2026), fishaudio/drama-3 (1 октября 2026), openbmb/VoxCPM2, k2-fsa/OmniVoice. [М2] — [Hugging Face: trending TTS](https://huggingface.co/models?pipeline_tag=text-to-speech&sort=trending)

### Inferences

- Стоимость голоса пренебрежимо мала: 30 секунд речи это около 450 символов. На Eleven v4 это 450 кредитов, то есть около $0.09 на плане Starter; на HeyGen Voice и Fish Audio меньше цента. Выбор определяют качество на слух, языки и процедура согласия, а не цена.
- Арена клонированных голосов построена на английских голосах US и UK. На русский и индонезийский её порядок переносить нельзя.
- Для англоязычных роликов самый простой путь: `default_voice_id` двойника HeyGen (никакой второй интеграции). Eleven v4 даёт больше контроля (теги эмоций, 90+ языков) и остаётся вариантом, если встроенный голос на слух хуже.
- Особенность v4 с акцентом важна для этого человека: если он говорит по-английски с характерным акцентом, образец на английском сохранит акцент в английских роликах. Но ролик на другом языке прозвучит «как носитель», то есть не как он. Образцы стоит просить на каждом языке, на котором планируются ролики.
- У Fish Audio тариф считается в байтах UTF-8, поэтому кириллица обходится вдвое дороже латиницы за символ. На наших объёмах это всё равно центы.
- PVC ElevenLabs под задачу не подходит: нужен его собственный аккаунт, верификация и 30 минут аудио, а IVC закрывает 15–30-секундные реплики.
- Самостоятельный запуск открытой модели здесь оправдан только при запрете отдавать голос третьим сторонам. Из коммерчески разрешённых с клонированием остаются Chatterbox (MIT, русский есть, индонезийского нет) и Step Audio EditX (Apache-2.0, китайский, английский, японский, корейский).

### Gaps

- Как именно ElevenLabs сейчас проверяет IVC чужого голоса с согласием: документация говорит о voice captcha для IVC и PVC, вторичные источники говорят о простом подтверждении прав. Фраза «every clone, instant or professional, requires verified consent from the voice's owner» встретилась только в поисковой сводке и не подтвердилась ни в блоге ElevenLabs, ни в TechCrunch.
- Качество клонов на русском и индонезийском: независимых сравнений не найдено.
- Fish Audio и MiniMax: поддержка индонезийского и процедура согласия по первичным страницам не подтверждены.
- TTS Arena V2 на Hugging Face: актуальную таблицу получить не удалось.
- Seed TTS 3.0 и Qwen-Audio-3.1 (первые места арены): доступность клонирования голоса через международный API и цены клонирования не проверены.
- Лицензии весов F5-TTS и XTTS-v2 не перепроверены (в метаданных GitHub только лицензия кода).

## 5. Согласие, право и правила платформ

### Takeaway
Клон реального человека с его согласия разрешён, но помечать ролик обязательно: Meta требует метку для фотореалистичного видео и реалистичного голоса, а с 22 июня 2026 её можно поставить программно параметром `is_ai_generated`; статья 50 EU AI Act действует со 2 августа 2026, распространяется на неевропейских авторов, чей контент смотрят в ЕС, и согласие изображённого человека обязанность раскрытия не снимает (исключения такого нет в изученных источниках). Проверку согласия у вендоров проходит только сам человек.

### Cited Findings

- Meta и Instagram: метка обязательна для контента с фотореалистичным видео или реалистично звучащим аудио, которые созданы или изменены цифровыми средствами, включая ИИ; для изображений требования нет; "There may be penalties if you do not label content as required"; пример из справки: ролик с реалистичной ИИ-озвучкой требует метки; если автор не пометил, а Meta распознала ИИ, метку поставят сами (по выдаче, прямое открытие страниц вернуло пустое тело). [М1] — [Instagram Help](https://help.instagram.com/761121959519495), [Meta Help](https://www.meta.com/help/artificial-intelligence/1783222608822690/)
- Метка через API: запись changelog от 22 июня 2026 "AI Info Label". Параметр `is_ai_generated=true` в `POST /{ig_user_id}/media` при создании контейнера ставит метку AI info; поле читается через `GET /{ig_media_id}?fields=is_ai_generated`; для каруселей ставится только на контейнер карусели; работает в обоих вариантах Instagram API. Типы медиа в записи не перечислены. [М1] — [Instagram Platform changelog](https://developers.facebook.com/documentation/instagram-platform/changelog)
- 31 августа 2026 Instagram переименовал метку профиля в "AI-generated profile" и режет охват профилям с ИИ-сгенерированным человеком без метки. Метка не нужна, если ИИ используется для правки фото, подписей, графики. Случай «реальный человек с ИИ-клоном самого себя» в материале не разобран. [М5] — [TechCrunch](https://techcrunch.com/2026/08/31/instagram-puts-new-limits-on-undisclosed-ai-profiles/)
- Meta применяет метки AI info по отраслевым сигналам и по самораскрытию автора; метаданные C2PA могут не пережить монтаж и перезаливку; падение охвата после раскрытия не доказывает, что причина в метке (обзор от 23 октября 2026). [М4] — [Magic Hour](https://magichour.ai/blog/instagram-ai-generated-content-labels)
- EU AI Act, статья 50: обязанности прозрачности применяются со 2 августа 2026; охватывают "providers and deployers outside the EU whose AI system's output is used within the EU"; штраф "up to €15m or 3% of global turnover, whichever is higher"; для систем, уже бывших на рынке, машинная маркировка провайдером обязательна со 2 декабря 2026. [М5] — [Macfarlanes, 5 августа 2026](https://www.macfarlanes.com/insights/102ng9f/show-me-the-ai-the-eu-ai-acts-transparency-obligations-now-apply)
- Статья 50(4): deployer (тот, кто использует систему под своей ответственностью не в личных целях) раскрывает, что дипфейк "has been artificially generated or manipulated". Дипфейк это изображение, аудио или видео, похожее на существующих людей, которое «would falsely appear to a person to be authentic or truthful». Раскрытие "at the latest at the time of first exposure", ясное и различимое; для видео Кодекс практики требует раскрытия в начале; титры в конце не подходят; значки Кодекса "AI GENERATED" и "AI MODIFIED" необязательны, но "the labelling requirements under Article 50 AI Act are not". Для явно художественных, сатирических, вымышленных работ режим мягче. [М5] — [Orrick, август 2026](https://www.orrick.com/en/Insights/2026/08/EU-AI-Act-Transparency-OBLIGATIONS-for-AI-Generated-Content-Article-50)
- Руководство Комиссии от 20 июля 2026: раскрытие должно быть «clear and perceivable», одной машинной маркировки недостаточно; исключения только художественный режим и правоохранительные цели; согласие изображённого лица как исключение не названо. [М5] — [McCann FitzGerald, 20 августа 2026](https://www.mccannfitzgerald.com/knowledge/data-privacy-and-cyber-risk/ai-transparency-european-commissions-guidelines-on-article-50-part-2-deployer-obligations)
- Deployer не может закрыть обязанность по 50(4), сославшись на машинную метку провайдера по 50(2) (по выдаче; не проверено, какая из юрфирм в результатах это пишет, ссылка на одну из них). [М5] — [CMS](https://cms.law/en/deu/legal-updates/eu-ai-act-transparency-real-world-examples)
- Финальный Кодекс практики по прозрачности ИИ-контента опубликован 10 июня 2026; Digital Omnibus принят Советом 29 июня 2026 и отложил часть обязанностей провайдеров (по выдаче; сводка по нескольким юрфирмам, не проверено, какая страница даёт каждую дату). [М5] — [Addleshaw Goddard, 18 июня 2026](https://www.addleshawgoddard.com/en/insights/insights-briefings/2026/technology/eu-ai-act-code-practice-marking-labelling-ai-generated-content/), [Paul Weiss](https://www.paulweiss.com/insights/client-memos/eu-finalises-transparency-rules-for-ai-generated-content)
- Нью-Йорк, закон о «synthetic performer» в рекламе действует с 9 июня 2026: штраф $1,000 за первое и $5,000 за повторные нарушения; «синтетический исполнитель» определён как созданный ИИ образ, который не узнаётся как конкретный реальный человек (по выдаче). [М5] — [Reed Smith](https://www.reedsmith.com/our-insights/blogs/viewpoints/102n129/fake-performer-real-penalty-what-advertisers-need-to-know-before-june-9/), [Cooley](https://www.cooley.com/news/insight/2026/2026-01-29-new-york-enacts-synthetic-performer-disclosure-law-for-advertisements-including-those-using-generative-ai)
- Индонезия: Komdigi на 17 октября 2026 всё ещё готовит министерский регламент об обязательной маркировке ИИ-контента (метаданные происхождения, метки или водяные знаки, удаление контента за нарушения); сфера действия, форма меток и дата вступления не определены; санкции закона ITE уже применимы к незаконному ИИ-контенту (по выдаче). [М5] — [MLex](https://www.mlex.com/mlex/articles/2539305), [Digital Policy Alert](https://digitalpolicyalert.org/event/44768-ministry-of-communication-and-digital-affairs-drafts-order-on-the-labelling-of-ai-generated-content)
- Проверка согласия у вендоров: HeyGen требует личную запись человека на веб-камеру с кодом для двойника и ничего не проверяет для фото-аватара [М1] — [HeyGen docs](https://developers.heygen.com/docs/avatar-consent.md); Tavus требует устное заявление в начале обучающего видео (по выдаче) [М1] — [Tavus docs](https://docs.tavus.io/sections/troubleshooting/consent-statement); ElevenLabs использует voice captcha, PVC только свой голос [М1] — [ElevenLabs docs](https://elevenlabs.io/docs/eleven-api/concepts/voice-cloning); OpenAI требует запись согласия с дословной фразой (по выдаче) [М1] — [OpenAI docs](https://developers.openai.com/api/docs/guides/custom-voices)
- Что должно быть в письменном согласии: "A twin's grant should specify face, voice, permitted uses, and takedown terms. A standard photo release for a shoot is not enough." Согласие нужно и для говорящего фото: синтез речи по фото «puts words in their mouth». [М4] — [Versely](https://www.versely.studio/blog/ugc-agencies-the-talking-still-is-not-a-heygen-twin)
- Контекст недоверия: в июле 2026 Meta убрала функцию генерации изображений после критики за использование лиц без явного согласия; расследования о сотнях ИИ-«врачей» и ИИ-инфлюенсерах. [М5] — [TechCrunch](https://techcrunch.com/2026/08/31/instagram-puts-new-limits-on-undisclosed-ai-profiles/)

### Inferences

- Двойник реального человека, читающий новый текст, почти наверняка подпадает под определение дипфейка в 50(4): он похож на существующего человека и выглядит подлинным. Отель в Бали формально вне ЕС, но его гости и подписчики из ЕС смотрят ролик, поэтому практичное решение одно: помечать всегда.
- Практический набор раскрытия для ролика-клона: 1) `is_ai_generated=true` при публикации; 2) видимая плашка в первых секундах («AI-generated» или «Создано с ИИ, с согласия …»); 3) строка в подписи. Плашка в кадре закрывает требование «при первом показе», которое платформенная метка в меню может не закрыть.
- Метка профиля "AI-generated profile" для аккаунта отеля, скорее всего, не нужна: лицо аккаунта реальный человек, а ИИ используется в отдельных роликах. Источник этот случай прямо не разбирает, риск остаётся.
- Закон Нью-Йорка, судя по определению, клон узнаваемого реального человека не охватывает. Это вывод из вторичных пересказов, не юридическая консультация.
- Минимальный состав письменного согласия (составлен по смыслу цитаты Versely и правил вендоров): кто даёт согласие; что копируется (лицо, голос); где и для чего используется (аккаунт, типы роликов, реклама или только органика); срок; право согласовать каждый сценарий или класс сценариев; запрет вкладывать в уста личные заявления, медицинские и финансовые обещания; порядок отзыва и удаления двойника и голоса у вендоров; обязательная пометка ИИ; кто владеет аккаунтами вендоров.
- Для честности перед гостями метка скорее плюс: вторичные источники единодушны, что претензии вызывает скрытый синтетический человек, а не помеченный.

### Gaps

- Полный текст правил Meta открыть не удалось (страницы справки отдают пустое тело), цитаты взяты из поисковых сводок. Конкретные санкции за отсутствие метки Meta не раскрывает.
- В changelog не сказано, для каких типов медиа работает `is_ai_generated` (REELS не назван явно).
- Ни один источник прямо не отвечает, снимает ли согласие изображённого лица обязанность по 50(4), и засчитывается ли платформенная метка как раскрытие deployer'а.
- Территориальный охват подтверждён одной юрфирмой (Macfarlanes); текст руководства Комиссии не открывал.
- Индонезийское право об изображении и персональных данных (UU PDP) применительно к клону не исследовано.
- Законы других штатов США и стран о цифровых репликах не проверены.

## 6. Практический рецепт: что известно о времени, стоимости, приёмах и исходниках

### Takeaway
Цепочка «LLM пишет скрипт, клон голоса озвучивает, двойник рендерит 2–3 коротких сегмента, монтаж закрывает остальное перебивками и субтитрами» собирается из документированных вызовов и стоит $2–6 за ролик; рендер одного сегмента занимает 1.5–3 минуты, изредка до 10. Главные приёмы против артефактов: короткие реплики, спокойные руки через `motion_prompt`, никакого счёта на пальцах, вертикальный исходник.

### Cited Findings

- Время: обучение двойника «usually completes within a few minutes» [М1] — [HeyGen docs](https://developers.heygen.com/docs/avatar-from-video.md); проверка согласия «usually finishes within a few minutes», ссылка живёт 24 часа [М1] — [HeyGen docs](https://developers.heygen.com/docs/avatar-consent.md); рендер 20 секунд около 100 с, 48 секунд около 293 с [М4] — [Segmind](https://blog.segmind.com/heygen-avatar-6-guide-real-api-tests-costs-and-gotchas/); типичный ролик около трёх минут, каждый десятый дольше 9.5 минуты [М5] — [Unite.AI](https://www.unite.ai/?p=522488)
- Параллельность: 10 видео одновременно на стандартном API-аккаунте HeyGen, сверх лимита HTTP 429 с Retry-After. [М1] — [HeyGen Help](https://help.heygen.com/en/articles/10060327-heygen-api-pricing-explained)
- Приёмы для Avatar 6: числа и порядковые шаги в тексте сбивают жесты, их лучше разносить или убирать; спокойного ведущего задавать в `motion_prompt` («hands clasped, small nods only»), а не настройкой expressiveness; черновики на Turbo 1080p, финал на стандарте; исход держит пропорции входа, поэтому кадр заранее обрезать под 9:16; оригиналы до 30 Мбит/с стоит перекодировать; для речи длиннее 30 секунд использовать асинхронный маршрут. [М4] — [Segmind](https://blog.segmind.com/heygen-avatar-6-guide-real-api-tests-costs-and-gotchas/)
- Длина: арена, где Avatar 6 первый, мерила ролики до 35 секунд и скрипты около 62 слов (лимит 500 символов). [М2] — [New Measure](https://newmeasure.ai/avatar-arena). В длинных форматах выражения повторяются: в обзоре Avatar IV «expressions got repetitive around minute 7» (по выдаче; не проверено, какой из обзоров это пишет) [М4] — [ezugc](https://www.ezugc.ai/blog/heygen-review)
- Субтитры: HeyGen отдаёт SRT и вшитый вариант через объект `caption`. [М1] — [HeyGen docs](https://developers.heygen.com/generate-avatar-video.md)
- Исходное видео для двойника: 15–600 секунд, около 2 минут естественной речи, 1080p (до 4K по длинной стороне), mp4, один человек лицом к камере, лицо в кадре всё время, чистая речь, тихо, без музыки. [М1] — [HeyGen docs](https://developers.heygen.com/docs/avatar-from-video.md). Съёмка: 1080p или 4K при 30 fps, штатив, уровень глаз, мягкий ровный свет без изменений; для разных ракурсов и света снимать отдельные looks (по выдаче). [М1] — [HeyGen: Avatar V best results](https://community.heygen.com/en/public/resources/how-to-get-the-best-results-with-avatar-v-in-heygen)
- Исходное аудио для голоса: 1–2 минуты чистой записи в одном стиле для IVC на Eleven v4; около 30 минут для PVC. [М1] — [ElevenLabs docs: Eleven v4](https://elevenlabs.io/docs/overview/capabilities/text-to-speech/eleven-v4), [ElevenLabs docs: voice cloning](https://elevenlabs.io/docs/eleven-api/concepts/voice-cloning)
- Для lip-sync на реальный клип: человек активно говорит весь сегмент, лицо не мелкое и не в профиль, в кадре один человек. [М1] — [Sync.so docs](https://sync.so/docs/models/lipsync)
- Единичные цены: создание двойника $2.13; Avatar 6 $0.10/с, Turbo $0.05/с; кошелёк от $5; ElevenLabs Starter $6/мес; Sync Creator $19/мес плюс $0.05–0.133/с. [М1] — [HeyGen Help](https://intercom.help/heygen/en/articles/10060327-new-heygen-api-plans), [HeyGen blog](https://www.heygen.com/blog/best-ai-avatar-talking-head-apis), [ElevenLabs pricing](https://elevenlabs.io/pricing), [Sync.so pricing](https://sync.so/pricing); [М4] — [Digital Applied](https://www.digitalapplied.com/blog/heygen-avatar-6-turbo-2k-video-api)
- Публикация с меткой: `is_ai_generated=true` при создании контейнера. [М1] — [Instagram Platform changelog](https://developers.facebook.com/documentation/instagram-platform/changelog)

### Inferences

- Скрипт под клона стоит ограничить 45–60 словами и резать на 2–3 реплики по 5–8 секунд. Каждая реплика это отдельный рендер, между ними b-roll. Так любой сбой жеста или губ живёт на экране несколько секунд, а перерендер одного сегмента стоит около $0.5–0.8.
- В промпт LLM для скрипта клона стоит добавить запреты: без числительных и перечислений «раз, два, три», без слов, требующих указательных жестов («вот здесь», «посмотрите вниз»), без длинных имён собственных, на которых TTS ошибается.
- Естественные паузы лучше делать монтажом (стык на перебивке), а не просить их у модели: паузы внутри реплики это место, где аватар «застывает».
- Контроль качества можно автоматизировать: проверить длительность, наличие лица в каждом кадре, расхождение аудио и видео. Но финальную оценку «не стыдно» автомат не даст, для неё достаточно одного человеческого просмотра перед первой публикацией двойника.
- Таймаут ожидания рендера стоит ставить не меньше 15 минут с одним повтором, раз каждый десятый ролик идёт дольше 9.5 минуты.

### Gaps

- Нет источника с измеренным эффектом перебивок на заметность артефактов. Приём основан на здравом смысле и на том, что все тесты качества сделаны на коротких клипах.
- Не проверено, как HeyGen ведёт себя с аудио от ElevenLabs с тегами эмоций (смех, шёпот) в части мимики.
- Не найдено требований Instagram к битрейту и fps для Reels в рамках этой темы (их покрывает соседний блок исследования о публикации).

## 7. Итог: шорт-лист, рецепт и запасной вариант, стоимость и срок, что запросить у клиента, открытые вопросы

### Takeaway
Рекомендация: двойник HeyGen по API на движке Avatar 6 с голосом из той же записи (или Eleven v4 IVC, если на слух лучше), 2–3 сегмента по 5–8 секунд между реальным b-roll, публикация с `is_ai_generated=true` и плашкой в кадре. Запасной путь без участия человека: lip-sync Sync.so на его реальный клип, затем HeyGen Avatar 6 по одному кадру.

### Cited Findings

- HeyGen Avatar 6 первый в слепой арене персональных аватаров на роликах до 35 секунд (1197 против 1053 у второго). [М2] — [New Measure, 18 ноября 2026](https://newmeasure.ai/avatar-arena)
- Создание двойника $2.13, рендер $0.10/с (Turbo $0.05/с), кошелёк от $5 без подписки. [М1] — [HeyGen Help](https://intercom.help/heygen/en/articles/10060327-new-heygen-api-plans), [HeyGen blog](https://www.heygen.com/blog/best-ai-avatar-talking-head-apis); [М4] — [Digital Applied](https://www.digitalapplied.com/blog/heygen-avatar-6-turbo-2k-video-api)
- Согласие для двойника записывает только сам человек, ссылка действует 24 часа. [М1] — [HeyGen docs](https://developers.heygen.com/docs/avatar-consent.md)
- С клонированным голосом доля «настоящий» у Avatar 6 ниже, чем с родным (56.5% против 65.1%). [М4] — [Digital Applied](https://www.digitalapplied.com/blog/heygen-avatar-6-turbo-2k-video-api)
- Eleven v4: русский и индонезийский в списке, IVC по 1–2 минутам, акцент между языками не переносится. [М1] — [ElevenLabs docs](https://elevenlabs.io/docs/overview/capabilities/text-to-speech/eleven-v4)
- Sync.so: API на всех планах, sync-3 $0.133/с, lipsync-2-pro $0.083/с, Creator $19/мес без водяного знака. [М1] — [Sync.so pricing](https://sync.so/pricing)
- Метка ИИ обязательна для реалистичного видео и голоса и ставится через API. [М1] — [Instagram Help](https://help.instagram.com/761121959519495), [Instagram Platform changelog](https://developers.facebook.com/documentation/instagram-platform/changelog)

### Inferences

#### Шорт-лист: лицо (по убыванию)

1. **HeyGen Digital Twin + Avatar 6** (подход A). Лучший измеренный результат, self-serve API, встроенное согласие, 9:16, до 2K. Риск: личное участие человека в согласии.
2. **Sync.so sync-3 или lipsync-2-pro на реальный клип** (подход B). Настоящие фон, свет и мимика, участие человека не нужно. Риск: текст привязан к длине клипа, губы в единственном тесте 3 из 5.
3. **HeyGen Avatar 6 по одному кадру плюс аудио** (подход C, через HeyGen Model API или агрегатор). Та же модель, что в арене, без регистрации двойника. Риск: вендор согласие не проверяет, вся ответственность на нас.
4. **Creatify Aurora 2.0** (подход C). Вторая в арене, до 59.7 секунды, до 2K. Риск: цена в долларах и условия API не подтверждены.
5. **Kling AI Avatar v2 Pro или VEED Fabric 1.0 через fal.ai** (подход C). Один ключ fal, предсказуемая цена. Риск: Fabric ограничен 720p, у Kling самый долгий рендер.

Не рассматривать: Sora (закрыта), Veo и Seedance (режут реальные лица), Synthesia (персональные аватары вне API), Arcads (нет API), самостоятельный хостинг открытых моделей (не укладывается в «дни»).

#### Шорт-лист: голос (по убыванию)

1. **Голос двойника HeyGen (`default_voice_id`)**. Ноль дополнительной интеграции, 3-е место в арене клонированных голосов. Риск: языки и качество вне английского не проверены.
2. **ElevenLabs Eleven v4, Instant Voice Clone**. 90+ языков с русским и индонезийским, теги эмоций, $6/мес. Риск: возможная voice captcha, которую должен пройти сам человек; акцент не переносится между языками.
3. **Fish Audio s3-pro / s2.1-pro**. Без абонплаты, клон по 10–30 секундам, около ста языков. Риск: процедура согласия и индонезийский не подтверждены.
4. **MiniMax voice clone через fal.ai**. $1.5 за клон, тот же ключ fal, что у видео-фолбэка. Риск: голос удаляется через 7 дней без использования, проверка согласия не описана.
5. **Chatterbox Multilingual V3 (самостоятельный запуск)**. MIT, русский есть. Риск: нет индонезийского, нужен GPU, проект переведён в архив.

#### Рецепт для скелета

1. Один раз: загрузить вертикальное видео человека, `POST /v3/avatars` (`type: digital_twin`); получить `avatar_item.id`, `avatar_group.id`, `default_voice_id`.
2. Один раз: `POST /v3/avatars/{group_id}/consent`, отправить человеку ссылку, опрашивать `GET /v3/avatars/{group_id}` до `consent_status: accepted`.
3. Один раз: `GET /v3/avatars/looks/{look_id}`, взять первый доступный движок из списка `heygen-avatar-6`, `avatar_v`, `avatar_iv`.
4. На каждый ролик: LLM пишет скрипт 45–60 слов из 2–3 реплик с запретами (без чисел, перечислений, указательных жестов).
5. Голос: либо `voice_id` плюс `script` прямо в HeyGen, либо Eleven v4 отдаёт mp3, и он уходит в HeyGen как аудио.
6. `POST /v3/videos` на каждую реплику: `resolution: 1080p`, `aspect_ratio: auto`, `motion_prompt` про спокойные руки и лёгкие кивки, `callback_url` или опрос с таймаутом 15 минут и одним повтором.
7. Монтаж ffmpeg: реплики клона, между ними реальный b-roll отеля и Улувату, вшитые субтитры, плашка «AI-generated» в первых секундах, перекодирование в 1080×1920, 30 fps, H.264.
8. Публикация через Instagram API с `is_ai_generated=true` и строкой о клоне в подписи.

#### Запасные варианты

- **Если человек не успевает пройти согласие или look не получает Avatar 6:** подход B. Взять его реальный клип 15–30 секунд с непрерывной речью, озвучить новый текст той же длины клонированным голосом, прогнать через Sync.so (`sync-3`, при бюджете `lipsync-2-pro`) либо через HeyGen "Lipsync Audio mode" ($1.74/мин).
- **Если нет подходящего клипа:** подход C. Кадр из его видео плюс аудио в HeyGen Avatar 6 (фото-маршрут) или в Kling AI Avatar v2 Pro на fal.ai.
- **Если встроенный голос звучит хуже:** Eleven v4 IVC; при проблемах с верификацией Fish Audio.
- Движок-фолбэк внутри HeyGen: `heygen-avatar-6` → `avatar_v` → `avatar_iv`. Параметр `motion_prompt` для `avatar_iv` нужно убирать, он его отклоняет.

#### Стоимость и срок (оценка)

| Статья | Сумма |
|---|---|
| Двойник HeyGen, разово | $2.13 |
| Говорящие сегменты на 1 ролик: 15–20 с × $0.10 | $1.5–2.0 (Turbo $0.75–1.0) |
| Перерендеры при отладке, 3–5 сегментов | $2–4 |
| Голос HeyGen или ElevenLabs Starter | центы или $6/мес |
| Фолбэк Sync.so (если понадобится) | $19/мес + $2.5–4 за 30 с |
| Итого на тестовое с запасом | $15–40 |

- Срок: 0.5–1 рабочий день на интеграцию HeyGen (создание, согласие, рендер, опрос), ещё 0.5 дня на голос, монтаж сегментов и метку. Ожидание человека с согласием от минут до суток, это единственная часть вне нашего контроля.
- Время пайплайна на один ролик-клон: 5–10 минут (2–3 параллельных рендера по 1.5–3 минуты плюс монтаж), в худшем случае до 15–20 минут.

#### Что запросить у клиента: материалы

- Одно вертикальное видео 9:16, 1080p или 4K, 30 fps, mp4, 1–2 минуты непрерывной естественной речи в камеру. Один человек, лицо в кадре от первого до последнего кадра, камера на штативе на уровне глаз, ровный мягкий свет без изменений, тихо, без музыки. Одежда и фон те, в которых клон будет «жить» в роликах.
- По желанию второе такое же видео в другой локации отеля (второй look).
- 3–5 реальных клипов по 15–30 секунд, где он говорит в камеру без пауз, лицо крупно, рот не перекрыт руками и микрофоном (для запасного подхода B).
- 1–2 минуты чистой речи отдельным аудиофайлом (WAV или MP3, без музыки и шума, один спокойный стиль) на языке будущих роликов. Если ролики нужны на нескольких языках, по образцу на каждый.
- Уточнить язык роликов и допустимый тон (как он обычно говорит с гостями), 5–10 его типичных фраз для промпта LLM.

#### Что запросить у клиента: согласия

- Письменное разрешение на цифровую копию лица и голоса: что копируется, для какого аккаунта и каких роликов, срок, порядок согласования сценариев, запрещённые темы, отзыв и удаление двойника и голоса, обязательная пометка ИИ, кто владеет аккаунтами вендоров.
- Личная запись согласия на странице HeyGen (до 30–35 секунд, с кодом, с веб-камеры или телефона) в течение 24 часов после отправки ссылки. Заранее договориться о времени.
- Готовность пройти голосовую проверку ElevenLabs, если она потребуется для клона.
- Подтверждение отеля, что ролик выйдет с меткой ИИ и плашкой в кадре.

### Gaps

#### Открытые вопросы

- Получит ли look двойника на self-serve аккаунте движок Avatar 6 сразу, и видны ли в API двойники, созданные в веб-интерфейсе. Проверяется одним вызовом `GET /v3/avatars/looks`.
- Как называется параметр своего аудио в `POST /v3/videos` и сохраняется ли качество мимики на внешнем аудио.
- Требует ли ElevenLabs voice captcha для IVC чужого голоса и можно ли пройти её дистанционно.
- На каком языке должны быть ролики и будет ли нужен русский или индонезийский.
- Работает ли `is_ai_generated` для `media_type=REELS` (в changelog тип не назван).
- Сможет ли человек лично пройти согласие в нужные сутки. Если нет, сразу идти в подход B.

#### Что не удалось проверить

- Официальную страницу API-цен HeyGen (за логином): тарифы Avatar 6 взяты из трёх вторичных источников.
- Полные тексты правил Meta об ИИ-метках и руководства Комиссии ЕС от 20 июля 2026: использованы справка в пересказе поисковой выдачи и разборы юрфирм.
- Обсуждения на Reddit и X: домен Reddit закрыт для инструмента, выводы о мнении сообщества опираются на блоги и форумы разработчиков.
- Отчёт HeyGen Research от 17 ноября 2026 в оригинале: цифры взяты из Digital Applied и Unite.AI.
- Финансирование и число голосов арены New Measure.
- Цены и условия API Creatify Aurora 2.0 в долларах, наличие API у Arcads, правила Runway Act-Two, Kling 4.0, OmniHuman-2.0.
- Поддержку индонезийского у Fish Audio, MiniMax, HeyGen Voice и качество любых клонов на русском и индонезийском.
- Требования к VRAM для InfiniteTalk и LongCat-Video-Avatar числом.
- Все пункты с пометкой «по выдаче» выше: они взяты из сводок поиска без открытия страницы.
