# 14. Дешёвые альтернативы для image-to-video реальных фото отеля

Дата среза: 3 декабря 2026. Дополняет `03_video_generation.md`, факты оттуда не повторяю.
Задача: оживить реальные фото (номер, бассейн, океан, дорожка к пляжу) в клипы 3–5 с, 9:16, без выдуманных объектов. Объём теста 20–40 клипов.
Метки: **[DOC]** страница вендора, **[WS]** веб-поиск и блоги, **[COM]** тесты практиков. «(возможно устарело)» значит источник старше июня 2026. Часть страниц пересказана через WebFetch, цифры перед оплатой сверить вживую.

## 1. Конфликт цены MiniMax H3 на fal: разрешён

- [DOC] Страница fal `minimax/h3-max-turbo/image-to-video`: промо 35% до 31 окт 2026 ($0.026/с при 768p), промо 30% 1–15 ноя ($0.028/с), **с 16 ноя 2026 стандарт: $0.025/с 480p, $0.04/с 768p, $0.08/с 1080p** — [fal H3 Max Turbo I2V](https://fal.ai/models/minimax/h3-max-turbo/image-to-video)
- [WS] Там же по пересказу поиска: обычный H3 Max стоит вдвое дороже Turbo на каждом разрешении, то есть **$0.08/с 768p и $0.16/с 1080p** — [fal H3 Max](https://fal.ai/minimax-h3-max); [fal: H3 vs H3 Max](https://fal.ai/learn/devs/minimax-h3-vs-minimax-h3-max)
- Объяснение конфликта: $0.05/с и $0.025/с из `fal.ai/pricing` в заметке 03 это цены периода промо (или 480p), а $9.60/мин ($0.16/с) на Artificial Analysis совпадает со стандартной ценой H3 Max на 1080p. Оба числа были верны, но про разное. **Для бюджета брать: H3 Max $0.08/с (768p), H3 Max Turbo $0.04/с (768p).**
- [COM] Косвенная проверка: в тесте CreativeClaw (25 окт 2026) клип H3 Max на 6.6 с в 1928×1076 стоил $1.92 (через их кредиты с наценкой, около $0.29/с), то есть платформы-посредники берут кратно больше fal — [CreativeClaw](https://creativeclaw.co/benchmarks/real-estate-video-models/)

## 2. Тесты на интерьерах и недвижимости (верность исходнику)

- [COM] **CreativeClaw, 25 окт 2026**, контролируемый тест: одно фото гостиной первым кадром, промпт только про камеру, 6 с, 16:9, по одной генерации, разбор покадрово. Прошли: FLUX 3 Max ($0.87, плавный наезд с параллаксом, стены и мебель на месте), Seedance 2.5 ($3.21, самый ровный наезд), MiniMax H3 Max ($1.92, держит архитектуру и мебель даже при более широком движении к окну). Провалились: Kling 3.0 Omni (превратил наезд в панораму и добавил табурет), Gemini Omni Flash (за 1.5 с заменил белую стену на вторую стеклянную) — [CreativeClaw](https://creativeclaw.co/benchmarks/real-estate-video-models/). Kling 4.0 в тесте не было. Выборка по одному дублю, это снимок, а не статистика.
- [COM] Morphed, июль 2026: Veo 3.1, Kling V3, Seedance 2.0 на фото объявлений; главный риск называют редкие геометрические ошибки, которые внимательный покупатель заскринит — [Morphed](https://morphed.app/blog/ai-video-generator-for-real-estate)
- [WS] diyai.io, обзор «какие генераторы сохраняют объект» (дата не видна) — [diyai](https://diyai.io/ai-tools/video-generation/best-ai-real-estate-video-generators/)
- [WS] Kling 4.0: тестов именно на интерьерах не нашёл. Обзор MindStudio отмечает, что модель «сама дописывает сюжетные пробелы», для нас это риск галлюцинаций; Kittl пишет про короткие искажения на быстрых движениях камеры (версия не указана) — [MindStudio: Kling 4.0 first look](https://www.mindstudio.ai/blog/kling-4-0-first-look/); [Kittl](https://www.kittl.com/blogs/?p=23511)
- [WS] Wan 3.0 и Wan 2.2 в контролируемых тестах недвижимости не встретились. В отельном тесте от апр 2026 Wan 2.6 «плыл» архитектурой при наезде (возможно устарело, см. заметку 03).

## 3. Кандидаты подешевле: цены и заметки

| Модель / провайдер | Цена за секунду | Дата / источник | Заметки по качеству |
|---|---|---|---|
| Kling 4.0, fal (текущий план) | $0.157 (720p) | окт 2026, заметка 03 | следует картинке, но в интерьерах не проверен; Kling 3.0 добавлял объекты |
| Kling 4.0 Flash, fal | $0.094 (720p), 3–20 с | ноя 2026, только агрегаторы — [llmreference](https://www.llmreference.com/model/kling-4.0-flash/fal-api); [orcarouter](https://www.orcarouter.ai/blog/kling-4-0-flash-general-availability) | «быстрые черновики 720p» по fal; Cut.pro продаёт за $0.22/с — [cut.pro](https://cut.pro/en/models/kling-4-flash) |
| Kling 4.0 у реселлеров | Unifically $0.113 (720p), Segmind $0.249 (1080p), apiframe $0.20 (720p) | окт–ноя 2026 — [Segmind blog](https://blog.segmind.com/kling-4-0-api-on-segmind-text-image-reference-and-edit-with-real-costs/); [apiframe](https://apiframe.ai/models/kling-4.0/pricing); [unifically](https://unifically.com/de/blogs/kling-4.0) | дешевле fal только Unifically, надёжность неизвестна; kie.ai цену в долларах не публикует (кредиты, заметка 03) |
| **MiniMax H3 Max, fal** | **$0.08 (768p)**, $0.16 (1080p) | ноя 2026 — [fal](https://fal.ai/minimax-h3-max) | прошёл тест CreativeClaw на интерьере; 9:16 есть в README |
| **MiniMax H3 Max Turbo, fal** | **$0.04 (768p)**, $0.025 (480p) | с 16 ноя 2026 — [fal](https://fal.ai/models/minimax/h3-max-turbo/image-to-video) | отдельных тестов верности нет; «реалтайм» скорость — [MindStudio](https://www.mindstudio.ai/blog/minimax-h3-max-realtime-ai-video/) |
| Seedance 2.5 Flash | Segmind около $0.07 (480p); fal $0.13/$0.30 (480p/720p) | ноя 2026 — [Segmind](https://www.segmind.com/models/seedance-2.5-flash/pricing) | Seedance 2.5 прошла тест интерьера; фильтр лиц (заметка 03) |
| Seedance 2.5 у реселлеров | OpenRouter/Replicate от $0.103, Atlas Cloud $0.134 | ноя 2026 — [OpenRouter](https://openrouter.ai/compare/bytedance/seedance-2.5/x-ai/grok-imagine-video); [Atlas](https://ask.atlascloud.ai/seedance-2-5-image-to-video-api-provider-pricing) | в 3–4 раза дешевле fal 720p, источники цен вторичные |
| Grok Imagine 1.5 Lite | $0.02 (480p), $0.03 (720p) | окт 2026 — [developersdigest](https://www.developersdigest.tech/blog/image-video-generation-api-pricing-2026) | xAI сам расходится по 720p; тестов на интерьерах нет; Grok 1.5 низко в AA I2V |
| Wan 3.0 | $0.05 (480p), $0.10 (720p) | авг 2026, заметка 03 | ломает непрерывность окружения (Tao Prompts) |
| LTX-2.5 Fast, fal | $0.09 (720p), Pro $0.12 | ноя 2026 — [fal LTX-2.5](https://fal.ai/models/lightricks/ltx-2.5/image-to-video/fast/llms.txt) | места 33–38 на AA, не дешевле H3 Turbo, смысла нет |
| Wan 2.2 I2V, RunPod endpoint | $0.30 за 5 с ($0.06/с), 720p | 2026 — [RunPod](https://www.runpod.io/models/alibaba-wan-2-2-i2v-720p) | модель 2025 года (возможно устарело по качеству) |
| Wan 2.2 self-host, H100 RunPod | около $0.59–0.85 за 5 с клип | моя арифметика: 1 059 с на клип по бенчмарку RunPod × $1.99–2.89/ч — [RunPod GPU guide](https://www.runpod.io/articles/guides/best-gpu-for-ai-video); [RunPod pricing](https://runpod.io/pricing) | дороже API, плюс 30–60 мин настройки ComfyUI; для 30 клипов не окупается |
| Runware, BytePlus, PiAPI | точных цен на H3/Kling 4.0 не нашёл | | BytePlus для Seedance вдвое дешевле fal, но предоплата (заметка 03) |

Отзывы с Reddit и X поиск не вернул (Reddit инструменту недоступен), поэтому «качество от пользователей» здесь в основном блоги и один контролируемый тест.

## 4. Не генеративный вариант: Ken Burns и 2.5D параллакс

- [WS] **DepthFlow** (AGPL-3.0, Python): из одного фото строит карту глубины (Depth Anything V2) и рендерит 2.5D видео шейдером, быстро на потребительской GPU, работает и на CPU медленнее; позиционируется как бесплатная замена ImmersityAI (LeiaPix) — [DepthFlow GitHub](https://github.com/lloydjf/DepthFlow); [pypi depthflow](https://pypi.org/project/depthflow/0.7.1); [HF Space](https://huggingface.co/spaces/BrokenSource/DepthFlow/blob/main/README.md?code=true)
- [WS] Parallax-Maker: глубина MiDaS/DINOv2, нарезка на слои, дорисовка краёв — [socket: parallax-maker](https://socket.dev/pypi/package/parallax-maker)
- [WS] Классический Ken Burns в ffmpeg (`zoompan` по кропу 9:16) стоит ноль и ничего не выдумывает. Свой замер не делал.
- Сравнение для отельных Reels (мой вывод): параллакс 100% верен фото (выдумываются только края при сильном сдвиге, там видны растяжки), но вода, пальмы и занавески не двигаются, поэтому кадр выглядит «живой фотографией», а не видео. Для номера, дорожки, фасада это допустимо и даже безопаснее. Для бассейна и океана нужна генерация, движение воды и есть смысл ролика.
- Гибрид: параллакс на интерьерах и дорожке, H3 на воде и пальмах. Сокращает платные клипы примерно вдвое.

## 5. Inferences

- Самый сильный дешёвый кандидат по данным: MiniMax H3 Max на 768p ($0.08/с), он единственный из дешёвых прошёл независимый тест интерьера. Turbo ($0.04/с) брать как черновой проход, если брак не выше.
- Kling 4.0 Flash ($0.094/с) дешевле Kling 4.0 на 40%, но наследник Kling 3.0, который в тесте добавил табурет. Держать как второй вариант для сравнения, не как основной.
- H3 в 9:16 на 768p даёт примерно 768×1366 (короткая сторона 768). Для Reels нужен апскейл до 1080×1920 (SeedVR2/FlashVSR, копейки, заметка 03).
- Self-host не оправдан на 20–40 клипах: эндпоинты дешевле и без настройки.
- Реальная цена за годный клип = цена дубля / доля годных. При 2 дублях на клип бюджет удваивается.

## 6. Рекомендация

Расчёт на 30 клипов по 5 с = 150 с, один дубль; в скобках с двумя дублями.

| Сейчас | Дешевле | Стоимость 30 клипов | Что теряем | Вердикт |
|---|---|---|---|---|
| Kling 4.0 fal 720p, $0.157/с | (база) | $23.6 ($47) | | эталон для 5–10 клипов сравнения |
| Kling 4.0 | Kling 4.0 Flash fal, $0.094/с | $14.1 ($28) | качество черновика, цена из агрегаторов | запасной |
| Kling 4.0 | **MiniMax H3 Max fal 768p, $0.08/с** | **$12 ($24)** | 768p вместо 720p почти без разницы, нужен апскейл | **основной** |
| Kling 4.0 | MiniMax H3 Max Turbo 768p, $0.04/с | $6 ($12) | нет тестов верности, вероятно больше брака | черновики и отбор |
| Kling 4.0 | Seedance 2.5 Flash, $0.07–0.30/с | $10–45 | фильтр лиц, разброс цен | только без людей |
| Kling 4.0 | Grok Imagine 1.5 Lite, $0.03/с | $4.5 | низко в I2V рейтингах, нет тестов | не брать |
| Kling 4.0 | Wan 2.2 RunPod endpoint, $0.06/с | $9 | модель 2025, плавает архитектура | не брать |
| Kling 4.0 | Wan 2.2 self-host H100 | $18–25 + настройка | время, качество 2025 | не брать |
| Kling 4.0 | DepthFlow / ffmpeg Ken Burns | около $0 | нет движения воды и листвы | для интерьеров и дорожки |

Итоговый план: H3 Max 768p на всё, Kling 4.0 на 5 тех же фото для контроля, параллакс на интерьерах. Ожидаемо $15–25 на весь тест вместо $47.

## Gaps

- Kling 4.0 и H3 Turbo не проверены независимо на интерьерах; Wan 3.0 тоже.
- Цена Kling 4.0 Flash на fal только из агрегаторов, страницу fal не открывал.
- kie.ai, Runware, PiAPI, BytePlus: цен на H3 и Kling 4.0 в долларах не нашёл, отзывов о надёжности тоже.
- Reddit и X недоступны поиску, мнений пользователей из первых рук нет.
