# 03. Генерация видео, изображений и музыки для вертикальных Reels бутик-отеля на Бали

Дата среза: 2 декабря 2026. Аватары и клонирование голоса сюда не входят (их ведёт другой исследователь).

Как читать заметки:

- Метка метода стоит в начале каждого факта: **[LB]** лидерборды и каталоги, **[DOC]** документация и первичные страницы вендоров, **[WS]** веб-поиск (новости, блоги), **[COM]** сообщество (YouTube-сравнения, обзоры авторов, GitHub issues), **[GH]** GitHub CLI.
- У каждого ключевого факта указана дата публикации или обновления. Пометка «(возможно устарело)» значит, что источнику больше 6 месяцев (раньше июня 2026).
- Цены в долларах США, «/с» значит за секунду готового видео.
- Лидерборды и часть страниц читались через WebFetch, то есть страницу пересказывала малая модель. Перед оплатой цифры стоит сверить на самой странице.

Какой метод что дал:

- **[LB]** Artificial Analysis (T2V, I2V, Video Editing, T2I, Image Editing), Arena (бывший LMArena), прайс fal.ai. Именно лидерборды показали, что рынок за полгода сменился: Sora закрыта, Veo 3.1 внизу таблиц, наверху Wan 3.0, MiniMax H3, Seedance 2.5, Kling 4.0, Gemini Omni Flash, MAGI-2.
- **[DOC]** Google AI Studio (цены, Omni), Meta for Developers (Audio API, changelog), Runway API pricing, ElevenLabs (цены и условия), Alibaba Cloud, Pexels, fal llms.txt. Отсюда точные параметры, цены и ограничения.
- **[WS]** Закрытие Sora, дело GEMA против Suno, расследование Skift про фейковые ИИ-видео отелей, правила Meta, высказывания Mosseri.
- **[COM]** Сравнение Tao Prompts (YouTube), обзор Moe Lueker, тест отельного маркетолога Hotelemarketer, issue в Postiz про `is_ai_generated`.
- **[GH]** Открытые веса (LTX-2.5, Wan 2.2, HunyuanVideo 1.5, MAGI-2 Preview, MiniMax H3, SeedVR2, FlashVSR, RIFE): звёзды, лицензии, даты, требования к железу.
- Не сработало: Reddit (поисковый инструмент не ходит на reddit.com), The Verge (не открывается), страницы справки Instagram и Kling (отдаются пустыми).

## 1. Видео-модели text-to-video и image-to-video с API: рейтинги, параметры, цены, провайдеры

### Takeaway

К декабрю 2026 для нашей задачи (оживить реальные фото отеля в 9:16, шоты по 3–5 секунд, запуск без человека) реальный выбор идёт между Kling 4.0, MiniMax H3, Gemini Omni 1.2 Flash, Wan 3.0 и Seedance 2.5: все пять поддерживают 9:16, нативный звук и image-to-video, цена от $0.07 до $1.16 за секунду. Sora закрыта, Veo 3.1 в Gemini API отключена 22 октября 2026, у Midjourney Video официального API нет, два лидерборда расходятся в оценке Gemini Omni.

### Cited Findings

**Рейтинги**

- [LB] Artificial Analysis, text-to-video со звуком (AA-Video-T2V v2.1, снято 2 дек 2026; Elo, релиз, цена за минуту на API вендора): 1) Utopai X 1175 (сен 2026, API нет); 2) Wan 3.0 1175 (авг 2026, $12.00); 3) MiniMax H3 768p 1164 (июл 2026, $4.80); 4) Hyperflow H3 1159 (сен 2026, API «coming soon»); 5) Seedance 2.5 1154 (июл 2026, $34.12); 6) Gemini Omni Flash 1.2 1153 (ноя 2026, $6.26); 7) FLUX 3 Max (fal) 1152 (окт 2026, $8.70); 8) MAGI-2 1151 (ноя 2026, $4.80); 9) HeyGen Video 1 1150 (окт 2026, $2.40); 10) MiniMax H3 Max (fal) 1148 ($9.60); 11) Kling 4.0 1146 (окт 2026, $12.60); 12) FLUX 3 1138 ($14.40); 13) Seedance 2.0 1137 (мар 2026, $22.45); 17) Pika H3 Flex 1123 (окт 2026, $2.10); 18) Seedance 2.5 Flash 720p 1123 (ноя 2026, $9.00); 20) Grok Imagine Video 1.5 1052 (май 2026, $15.00); 27) Kling 3.0 Pro 1000 (якорь); 30) Veo 3.1 966 (янв 2026, $24.00); 33–35) LTX-2.5 Fast/Pro 939/933 (авг 2026). Доверительный интервал у верхних строк ±12–14, то есть места 1–11 статистически близки — [Artificial Analysis T2V](https://artificialanalysis.ai/video/leaderboard/text-to-video)
- [LB] Artificial Analysis, image-to-video со звуком (AA-Video-I2V v2.1, снято 2 дек 2026): 1) MAGI-2 1163; 2) Seedance 2.5 1161; 3) Utopai X 1149; 4) Boreal-H3 (Creatify) 1142 (окт 2026, $2.42/мин); 5) Seedance 2.0 1141; 6) Kling 4.0 1136; 7) MiniMax H3 768p 1135; 8) Seedance 2.5 Flash 1131; 9) HiDream-O1-Video-1.1 1127; 14) Pika H3 Flex 1117; 16) Wan 3.0 1110; 19) Gemini Omni Flash 1.2 1086; 20) FLUX 3 1068; 23) Grok Imagine Video 1.5 1048; 32) Veo 3.1 950; 37–38) LTX-2.5 916/912. Страница пишет, что за 30 дней добавлено 11 моделей — [Artificial Analysis I2V](https://artificialanalysis.ai/video/leaderboard/image-to-video)
- [LB] Тот же сайт, image-to-video без звука (AA-Video-I2V-Silent v2.1, топ-5 из FAQ страницы): MAGI-2 1153, Utopai X 1149, Kling 4.0 1132, HiDream-O1-Video-1.1 1130, Seedance 2.5 1127 — [Artificial Analysis I2V](https://artificialanalysis.ai/video/leaderboard/image-to-video)
- [LB] Arena (бывший LMArena, lmarena.ai теперь перенаправляет на arena.ai), text-to-video, дата на странице 1 дек 2026, 983 988 голосов, 51 модель: 1) Gemini Omni 1.2 Flash 1541; 2) Gemini Omni 1.1 Flash 1514; 4) kling-4.0-20261103 1505; 5) Grok Imagine Video 1.5 1487; 6) Seedance 2.5 720p 1487; 7) Seedance 2.0 1480; 8) Wan 3.0 1476; 9) Muse Video (Meta) 1458; 11) MiniMax H3 1456; 12) FLUX 3 Video 1456; 14) Sora 2 Pro 1368; 15) Veo 3.1 1364 — [Arena T2V](https://arena.ai/leaderboard/text-to-video)
- [LB] Arena, image-to-video, 1 дек 2026, 2 699 223 голоса: 1) Gemini Omni 1.2 Flash 1510; 2) kling-4.0 1498; 3) MiniMax H3 1495; 4) Seedance 2.5 720p 1495; 5) Gemini Omni 1.1 Flash 1488; 6) Wan 3.0 1483; 7) Seedance 2.0 1479; 11) Grok Imagine Video 1.5 1453; 12) FLUX 3 Video 1451 — [Arena I2V](https://arena.ai/leaderboard/image-to-video)
- **Конфликт источников.** Gemini Omni 1.2 Flash первая на Arena в обеих таблицах, но на Artificial Analysis она 6-я в T2V и 19-я в I2V. Grok Imagine Video 1.5 пятая на Arena T2V и 20-я на AA. Kling 4.0, MiniMax H3 и Seedance 2.5 высоко стоят в обеих системах — [Arena I2V](https://arena.ai/leaderboard/image-to-video); [Artificial Analysis I2V](https://artificialanalysis.ai/video/leaderboard/image-to-video)

**Кандидат: Kling 4.0 (Kuaishou).** URL: [kling.ai](https://kling.ai), API на fal: [kling/v4/image-to-video](https://fal.ai/models/kling/v4/image-to-video/llms.txt)

- [DOC] Что умеет: оживляет стартовый кадр в видео 3–30 с, 720p, 1080p или нативный 4K, опционально 10-bit HDR; `start_image_url` (до 30 МБ, от 300×300, соотношение сторон входа 0.40–2.50), `end_image_url`, до 8 промежуточных ключевых кадров `middle_image_urls`, по-шотовые промпты `multi_prompt` (длительность равна сумме шотов), выход MP4 — [fal llms.txt Kling 4.0 I2V](https://fal.ai/models/kling/v4/image-to-video/llms.txt)
- [DOC] Цена на fal: $0.157/с (720p), $0.235/с (1080p), $0.549/с (4K), HDR +$0.047/с и +$0.078/с — [fal llms.txt Kling 4.0 I2V](https://fal.ai/models/kling/v4/image-to-video/llms.txt)
- [DOC] Цена на Runway API: Kling 4.0 $0.157/с (720p) и $0.235/с (1080p), скидка 20% действовала до 30 ноя 2026; Kling 4.0 Flash $0.094/с (720p) — [Runway API pricing](https://docs.dev.runwayml.com/guides/pricing/)
- [WS] Референсы и редактирование: элементы собираются из одного фронтального кадра и до трёх ракурсов, reference-to-video принимает до 15 ассетов; Video Editing стоит $0.141/с (1080p) и $0.094/с (720p) — [fal: How To Use Kling 4.0](https://fal.ai/learn/tools/how-to-use-kling-4-0)
- [WS] 9:16 есть в списке соотношений (вместе с 16:9, 1:1, 21:9), звук стерео и включён по умолчанию; это сторонние обзоры, не документация Kling — [imageat: Kling 4.0](https://imageat.com/kling-4); [aireiter: Kling 4.0 on fal](https://aireiter.com/blog/kling-4-0-api-pricing-fal-cost-vs-seedance-vidu)
- [WS] Свежесть: релиз 15 окт 2026 по странице реселлера; API на fal открыт с 24 окт 2026. Обзор Moe Lueker от 21 окт 2026 называет этот день днём запуска, то есть дата релиза расходится на неделю — [unifically: Kling 4.0](https://unifically.com/models/kling-4.0); [aireiter](https://aireiter.com/blog/kling-4-0-api-pricing-fal-cost-vs-seedance-vidu); [Moe Lueker](https://moelueker.com/blog/kling-4-review)
- [COM] Реальное использование: обзор Moe Lueker (21 окт 2026, тест спонсирован Artlist): Kling 4.0 удержал лицо и надпись на шлеме в тесте с референсами, скопировал траекторию камеры с реального видео, сделал 15-секундную рекламу из пяти шотов за одну генерацию. Цитата: «Kling 4.0 is not the most realistic AI video model you can use today» — [Moe Lueker](https://moelueker.com/blog/kling-4-review)
- [COM] Когда референсы и текст противоречат друг другу, Kling 4.0 следует картинкам, а Seedance и Wan следуют словам — [Atlas Cloud: Kling 4 vs Seedance 2.5 vs Wan 3](https://www.atlascloud.ai/blog/tips/kling-4-vs-seedance-2-5-vs-wan-3-halloween-fight-test)
- [COM] Риски по сравнению Tao Prompts (25 окт 2026): «восковая, пластиковая» кожа, ошибка масштаба (персонаж неправдоподобно мал при падении в воду), сброс кадрирования на фронтальный вид, лишние объекты и размытые текстуры — [Oakgen: пересказ Tao Prompts](https://oakgen.ai/youtube-summaries/kling-4-0-vs-seedance-2-5-vs-wan-3-0-full-ai-video-model-comparison-9Y784B8T4to)
- [WS] Водяной знак: по сниппету страницы Kling «An imperceptible watermark and metadata are embedded in images and videos, remaining traceable through compression, editing, and resharing»; саму страницу открыть не удалось — [Kling: AI Content Detection](https://kling.ai/docs/ai-content-detection)

**Кандидат: Gemini Omni 1.2 Flash (Google).** URL: [aistudio.google.com/docs/omni](https://aistudio.google.com/docs/omni)

- [DOC] Что умеет: модель `gemini-omni-1.2-flash`; соотношения только `9:16` и `16:9`; 360p, 720p (по умолчанию), 1080p и 4K через апскейл; длина 3–15 с целыми секундами; «synchronized video and native audio»; image-to-video из одного изображения; интерполяция первый/последний кадр (3–10 с); до 6 референс-изображений; до 3 референс-видео; продление на 3–10 с за ход до 30 с суммарно; многоходовое редактирование — [Google AI Studio: Omni](https://aistudio.google.com/docs/omni)
- [DOC] Цена: видео-выход $12.00 за 1 млн токенов, около $0.07/с при 720p, $0.023/с при 360p, $0.104/с при 1080p (апскейл), $0.209/с при 4K (апскейл); бесплатного уровня нет — [Google AI Studio: Pricing](https://aistudio.google.com/docs/pricing)
- [DOC] Свежесть: `gemini-omni-1.1-flash` ($17.50 за 1 млн токенов, около $0.10/с) с 3 декабря 2026 перенаправляется на 1.2 и тарифицируется по ценам 1.2 — [Google AI Studio: Pricing](https://aistudio.google.com/docs/pricing)
- [DOC] Veo 3.1: preview-модели `veo-3.1-generate-preview`, `veo-3.1-fast-generate-preview`, `veo-3.1-lite-generate-preview` отключены в Gemini API 22 октября 2026; страница советует переходить на Omni Flash или на GA-модели Gemini Enterprise Agent Platform — [Google AI Studio: Video](https://aistudio.google.com/docs/video)
- [DOC] Водяной знак: «All generated videos include SynthID watermarking, which is invisible to viewers but can be detected programmatically for provenance verification» — [Google AI Studio: Omni](https://aistudio.google.com/docs/omni)
- [DOC] Ограничения по людям и регионам: «Uploading and editing images containing certain recognizable people is not supported»; загрузка и редактирование изображений с несовершеннолетними не поддерживается в ЕЭЗ, Швейцарии и Великобритании; загрузка и редактирование своих видео недоступны в ЕЭЗ, Швейцарии и Великобритании; фильтры безопасности применяются к промптам и к результату и зависят от региона; negative prompt, temperature и system instructions не поддерживаются — [Google AI Studio: Omni](https://aistudio.google.com/docs/omni)

**Кандидат: MiniMax H3, она же Hailuo 3.0.** URL: [github.com/MiniMax-AI/MiniMax-H3](https://github.com/MiniMax-AI/MiniMax-H3), на fal: [fal.ai/minimax-h3](https://fal.ai/minimax-h3)

- [GH] Что умеет (README репозитория, последний push 28 окт 2026): видео с нативным стереозвуком 32 кГц, длина 4–15 с, соотношения сторон включая 21:9, 16:9, 4:3, 1:1, 3:4 и 9:16; по умолчанию короткая сторона 768 px, 2K получается через модуль H3-Regenerate-2K, который пока не открыт и доступен через API; режим референсов: до 9 изображений, до 3 видео и до 3 аудио, всего до 12 файлов; есть режим первый/последний кадр — [MiniMax-AI/MiniMax-H3](https://github.com/MiniMax-AI/MiniMax-H3)
- [GH] Репозиторий создан 30 июл 2026, 12 415 звёзд; README ссылается на «MiniMax H3 Community License» и предупреждает об автоматической модерации входов — [MiniMax-AI/MiniMax-H3](https://github.com/MiniMax-AI/MiniMax-H3)
- [WS] Свежесть: представлена на WAIC 17 июля 2026, публичный запуск 31 июля 2026; веса H3-Base вышли 2–3 августа 2026 (источники расходятся на день) — [llm-stats: MiniMax H3 launch](https://llm-stats.com/blog/research/minimax-h3-launch); [videogenapi: H3 open weights](https://videogenapi.com/blog/minimax-h3-open-weights)
- [WS] Лицензия на веса ограничивает локальный запуск в США, ЕС, Великобритании и Южной Корее, но не ограничивает использование hosted API; это пересказ сторонних блогов, текст лицензии я не читал — [videogenapi: H3 open weights](https://videogenapi.com/blog/minimax-h3-open-weights)
- [WS] Цена у MiniMax (по стороннему разбору прайса за август 2026): $0.08/с за 768p, $0.13/с за 2K, $0.14/с reference-to-video. Совпадает с $4.80/мин на Artificial Analysis — [Atlas Cloud: H3 API pricing](https://www.atlascloud.ai/blog/guides/minimax-h3-api-pricing); [Artificial Analysis T2V](https://artificialanalysis.ai/video/leaderboard/text-to-video)
- [DOC] На Alibaba Cloud MiniMax-H3 тарифицируется CNY 0.50/с за 768P и CNY 0.80/с за 2K — [Alibaba Model Studio: MiniMax-H3](https://help.aliyun.com/en/model-studio/minimax-h3)
- [DOC] fal: H3 Max это дообученный fal вариант на 768p, «5-секундный клип рендерится меньше чем за 3 секунды», страница заявляет, что контент из fal API можно использовать коммерчески — [fal.ai/minimax-h3](https://fal.ai/minimax-h3)
- [LB] Прайс fal: MiniMax H3 Max $0.05/с, H3 Max Turbo $0.025/с. **Конфликт:** Artificial Analysis даёт для «MiniMax H3 Max (Fal)» $9.60/мин, то есть $0.16/с — [fal pricing](https://fal.ai/pricing); [Artificial Analysis T2V](https://artificialanalysis.ai/video/leaderboard/text-to-video)

**Кандидат: Wan 3.0 (Alibaba).** URL: [блог Alibaba Cloud](https://www.alibabacloud.com/blog/wan3-0-30-second-ai-video-generation-from-any-input_603452)

- [DOC] Анонс 13 августа 2026: «up to 30 seconds of video in a single pass», 480P/720P/1080P, входы: текст, изображение, аудио, видео и документы; reference-to-video; правка визуала, сюжета и диалога без полной перегенерации; цена $0.05/с (480P), $0.10/с (720P), $0.20/с (1080P). Alibaba сама пишет, что текстура звука и точность текста в кадре ещё дорабатываются — [Alibaba Cloud blog](https://www.alibabacloud.com/blog/wan3-0-30-second-ai-video-generation-from-any-input_603452)
- [DOC] Параметры в гайде Model Studio (по сниппету поиска): resolution 480P/720P/1080P, ratio 21:9/16:9/4:3/1:1/3:4/9:16, duration 2–30 с или -1 (умная длительность) — [Alibaba Model Studio: Wan3.0 guide](https://help.aliyun.com/en/model-studio/wan3-video-generation-guide)
- [DOC] На Runway API: Wan 3.0 $0.05/$0.10/$0.20 за секунду (480p/720p/1080p), Wan 3.0 Prime $0.068/$0.14/$0.28 — [Runway API pricing](https://docs.dev.runwayml.com/guides/pricing/)
- [WS] Веса закрыты, модель только hosted; есть сообщение о промо-цене $0.14/с за 1080p — [AlphaSignal](https://alphasignal.ai/news/alibaba-s-wan-3-0-generates-30-second-video-and-audio-through-one-api)
- [COM] Риски (Tao Prompts, 25 окт 2026): сломанная непрерывность окружения (лодки на фоне прыгают, причалы исчезают между склейками), не справилась с подъёмом камеры наверх, плоская монотонная речь; сильна в VFX и релайтинге — [Oakgen: пересказ Tao Prompts](https://oakgen.ai/youtube-summaries/kling-4-0-vs-seedance-2-5-vs-wan-3-0-full-ai-video-model-comparison-9Y784B8T4to)

**Кандидат: Seedance 2.5 (ByteDance).** URL: [fal.ai/seedance-2.5](https://fal.ai/seedance-2.5)

- [DOC] Страница fal обновлена 25 ноя 2026: text-, image- и reference-to-video, 4–30 с за дубль или `auto`; 480p, 720p (по умолчанию), 1080p, 4K; соотношения auto, 21:9, 16:9, 4:3, 1:1, 3:4, 9:16; звук включён по умолчанию без доплаты и отключается `generate_audio`; до 50 референсов (30 изображений, 10 видео, 10 аудио); черновой режим 480p с доведением до 1080p/4K в течение 14 дней; веса закрыты — [fal.ai/seedance-2.5](https://fal.ai/seedance-2.5)
- [DOC] Цена на fal: $0.2205/с (480p), $0.4730/с (720p), $1.164/с (1080p), $1.840/с (4K); Seedance 2.5 Flash (вышла 12 ноя 2026, только 480p и 720p) $0.1345/с и $0.3024/с; с видео-референсом цена умножается на 0.6 — [fal.ai/seedance-2.5](https://fal.ai/seedance-2.5)
- [DOC] Цена на Runway API: $0.20/$0.30/$0.68/$1.10 за секунду (480p/720p/1080p/4K), Flash $0.13/$0.20 — [Runway API pricing](https://docs.dev.runwayml.com/guides/pricing/)
- [WS] На BytePlus ModelArk цена около половины fal (пример: 5 с 720p стоят $1.156 против примерно $2.31), но нужен предоплаченный пакет; это данные сторонних трекеров цен за август–ноябрь 2026, с первичной страницей не сверено — [useapi.net: Seedance pricing](https://useapi.net/docs/articles/seedance-2-api-pricing); [beatapi: Seedance 2.5 pricing](https://beatapi.io/blog/seedance-2-5-api-pricing)
- [WS] Ограничение по лицам: по пересказам документации BytePlus Seedance 2.5 и 2.0 не принимают загруженные референсы с реальными человеческими лицами (ошибка `InputImageSensitiveContentDetected.PrivacyInformation`); классификатор срабатывает и на синтетические лица, если они выглядят реальными. fal пишет мягче: «Faces and additional IP permissions may require separate approval» — [vidcella: Seedance 2.5 face restrictions](https://vidcella.ai/posts/seedance-2-5-face-restrictions); [seedrouter: real person error](https://seedrouter.ai/blog/seedance-real-person-error); [fal.ai/seedance-2.5](https://fal.ai/seedance-2.5)
- [COM] Tao Prompts (25 окт 2026): общий лидер качества (мягкий свет, кожа менее искусственная, лучше всех держит траекторию камеры и непрерывность между склейками), но «premium operational cost» и строгие фильтры — [Oakgen: пересказ Tao Prompts](https://oakgen.ai/youtube-summaries/kling-4-0-vs-seedance-2-5-vs-wan-3-0-full-ai-video-model-comparison-9Y784B8T4to)

**Кандидат: MAGI-2 (Sand.ai).** URL: [github.com/SandAI-org/MAGI-2-preview](https://github.com/SandAI-org/MAGI-2-preview)

- [LB] Первая в image-to-video на Artificial Analysis и со звуком (1163), и без (1153); релиз ноябрь 2026, $4.80/мин — [Artificial Analysis I2V](https://artificialanalysis.ai/video/leaderboard/image-to-video)
- [GH] MAGI-2 Preview: открытые веса под Apache 2.0, репозиторий создан 4 авг 2026, 936 звёзд; README: 114 млрд параметров, клипы по 10 секунд, для запуска нужно 8 GPU NVIDIA Hopper, веса около 300 ГБ — [SandAI-org/MAGI-2-preview](https://github.com/SandAI-org/MAGI-2-preview)
- [WS] Официальную цену hosted API Sand.ai поиск не нашёл; реселлер Pixazo продаёт «Magi 2.0» по $0.10/с за 720p — [Pixazo: Magi](https://www.pixazo.ai/models/magi)

**Второй эшелон и выбывшие**

- [WS] FLUX 3 Video (Black Forest Labs): анонс 23 июля 2026, до 20 с при 24 fps с опциональным синхронным звуком, оценки шли на 720p, сначала ограниченный доступ, позже общая доступность через BFL API и партнёров; открытых весов нет, FLUX 3 Dev обещан позже — [VentureBeat](https://venturebeat.com/ai/black-forest-labs-launches-flux-3-capable-of-generating-images-and-20-second-video-with-audio-but-in-limited-release-to-start/); [The Decoder](https://the-decoder.com/black-forest-labs-makes-flux-3-video-generally-available-and-claims-it-beats-seedance-2-0/)
- [LB] Цена FLUX 3 расходится: fal FLUX 3 Max $0.085/с, OpenRouter от $0.17/с, Artificial Analysis $14.40/мин ($0.24/с) для FLUX 3 и $8.70/мин ($0.145/с) для FLUX 3 Max — [fal pricing](https://fal.ai/pricing); [OpenRouter: FLUX 3 Video](https://openrouter.ai/black-forest-labs/flux-3-video/api); [Artificial Analysis T2V](https://artificialanalysis.ai/video/leaderboard/text-to-video)
- [DOC] Runway: Gen-4.5 $0.12/с, Gen-4 Turbo $0.05/с, Aleph 2.0 (video-to-video) $0.28/с, Enhance Frame Rate $0.005/с. Через тот же API Runway продаёт Kling 4.0, Seedance 2.5, Wan 3.0, Grok Imagine Video 1.5, Veo 3.1, Nano Banana 2.1 и GPT Image 2 — [Runway API pricing](https://docs.dev.runwayml.com/guides/pricing/)
- [COM] Runway Gen-4.5 в тесте отельного маркетолога от 18 апр 2026 (возможно устарело): самая кинематографичная картинка, но единственная без нативного звука — [Hotelemarketer](https://hotelemarketer.com/2026/04/18/the-2026-ai-video-shootout-a-towel-swan-a-rubber-arm-and-five-models-walk-into-a-hotel/)
- [DOC] Grok Imagine Video 1.5 (май 2026) на Runway API: $0.10/$0.16/$0.29 за секунду (480p/720p/1080p); версия Lite $0.02/$0.03/$0.14 — [Runway API pricing](https://docs.dev.runwayml.com/guides/pricing/)
- [LB] Pika H3 Flex (окт 2026): AA T2V 1123, I2V 1117, $2.10/мин; судя по названию, производная от MiniMax H3 — [Artificial Analysis I2V](https://artificialanalysis.ai/video/leaderboard/image-to-video)
- [WS] Luma Ray3 / Ray3.14 / Ray 3.2: официальный биллинг блоками по 5 секунд, цена зависит от типа запроса и HDR; сторонние цифры расходятся от $0.10/с до $0.69/с. В таблицах AA со звуком Luma нет — [Luma API pricing](https://lumalabs.ai/api/pricing); [wavespeed: Luma pricing](https://wavespeed.ai/blog/cost-and-billing/luma-ai-pricing/)
- [GH] LTX-2.5 (Lightricks): репозиторий LTX-2 под Apache 2.0, 10 480 звёзд, релиз v1.6.3 от 24 ноя 2026, веса `Lightricks/LTX-2.5` на Hugging Face. На AA места 33–38 — [Lightricks/LTX-2](https://github.com/Lightricks/LTX-2); [Artificial Analysis T2V](https://artificialanalysis.ai/video/leaderboard/text-to-video)
- [GH] Wan 2.2 (открытые веса, Apache 2.0, 19 104 звезды, создан 28 июл 2025, возможно устарело) и HunyuanVideo 1.5 (4 627 звёзд, создан 20 ноя 2025, последний push 10 апр 2026, своя лицензия, возможно устарело) — [Wan-Video/Wan2.2](https://github.com/Wan-Video/Wan2.2); [Tencent-Hunyuan/HunyuanVideo-1.5](https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5)
- [WS] Sora: 24 марта 2026 OpenAI объявила, что закрывает Sora в приложении и в API; по одному источнику API закрывается 24 сентября 2026 (возможно устарело, дата закрытия из одного источника) — [Axios](https://www.axios.com/2026/03/24/openai-discontinue-sora-video-app); [DeepLearning.AI The Batch](https://www.deeplearning.ai/the-batch/openai-announced-it-would-shut-down-sora-its-once-state-of-the-art-video-model)
- [WS] Midjourney Video: официального API поиск не нашёл, доступ продают только реселлеры (Apiframe: $0.48 за клип, заявляет V8.2 по умолчанию с июля 2026) — [Apiframe: Midjourney Video](https://apiframe.ai/models/midjourney-video/pricing)

**Провайдеры, лимиты, условия**

- [DOC] fal.ai: у нового аккаунта лимит 2 одновременных запроса, он растёт с покупкой кредитов до 40 на самообслуживании; запросы сверх лимита встают в очередь, а не отклоняются — [fal: concurrency limits](https://fal.ai/docs/documentation/model-apis/concurrency-limits)
- [DOC] fal.ai: оплата предоплаченными кредитами, за ошибки сервера и ожидание в очереди не списывают; актуальная цена каждой модели лежит по адресу `fal.ai/models/<endpoint-id>/llms.txt` — [fal pricing](https://fal.ai/pricing)
- [WS] Replicate: по Wan 3.0 источники расходятся ($0.025/с или $0.05/с за 480p, $0.20/с за 1080p); цен на Kling 4.0 и Seedance 2.5 на Replicate поиск не нашёл — [developersdigest: Replicate](https://www.developersdigest.tech/models/video-generation/replicate)
- [WS] kie.ai: Kling 4.0 стоит 15 кредитов/с за 1080p и 10 кредитов/с за 720p (статья от 16 окт 2026, курс кредита к доллару на странице не указан) — [kie.ai: Kling 4.0 vs Seedance 2.5](https://kie.ai/blog/kling-4-0-vs-seedance-2-5)
- [WS] Runware: FLUX 3 Video доступна; в документации Runware для Wan 3.0 указан статус «coming-soon» — [Runware: FLUX 3 Video](https://runware.ai/flux-3-video); [Runware: Wan 3.0](https://runware.ai/docs/models/alibaba-wan3-0.md)

### Inferences

- Для связки «реальное фото отеля → 3–5 секунд движения» важнее рейтинг image-to-video, чем text-to-video. В обеих системах голосования в I2V стабильно наверху Kling 4.0, MiniMax H3 и Seedance 2.5. Gemini Omni 1.2 Flash первая на Arena, но 19-я на AA, поэтому перед выбором её надо проверить на своих фото.
- Kling 4.0 подходит под «идею взять, место не исказить» лучше других по набору управления: стартовый, конечный и до 8 промежуточных кадров, по-шотовые промпты и склонность следовать картинке, а не тексту.
- В image-to-video у Kling 4.0 соотношение сторон берётся из входного кадра. Значит, в 9:16 кадр надо привести до генерации (вертикальное фото или кроп), и это отдельный шаг пайплайна.
- MiniMax H3 даёт лучшее соотношение цены и места в рейтингах ($0.08/с при местах 3 и 7 на AA и 3 на Arena I2V). Ограничение в 15 секунд нам не мешает, потому что шоты короткие.
- Seedance 2.5 не годится как основной движок: она в 3–5 раз дороже и отклоняет входные кадры с реальными лицами, а на фото отеля часто есть гости и персонал.
- Один ключ на всё проще всего получить двумя способами: fal (Kling 4.0, H3, Wan 3.0, Seedance, апскейлеры, изображения, музыка) или Runway API (Kling 4.0, Seedance 2.5, Wan 3.0, Grok, Nano Banana 2.1). Ключ Google закрывает видео, картинки и музыку сразу (Omni, Nano Banana 2.1, Lyria 3.5).
- Лимит fal в 2 одновременных запроса для нового аккаунта задаёт скорость демо: 60–75 клипов придётся гнать очередью, это надо заложить в оценку времени.

### Gaps

- Не проверены по первичным документам Kling: официальная цена API, политика по реальным людям, наличие видимого водяного знака в API-выдаче. Страница kling.ai отдаётся пустой.
- Не найдены лимиты запросов (RPM/RPD) для Gemini Omni Flash и коммерческие условия Omni; страница документации обрезалась на 100 000 знаков.
- Не найдены данные о водяных знаках и метаданных (C2PA, SynthID-подобные) в выдаче Seedance 2.5, Wan 3.0 и MiniMax H3.
- Зрелость hosted API у MAGI-2 не подтверждена: есть цена на Artificial Analysis и реселлер, официальной страницы цен Sand.ai не нашёл.
- Higgsfield API: источников не нашёл.
- Время генерации одного клипа по моделям не измерял и надёжных цифр не нашёл, кроме заявления fal про H3 Max.
- Минимальная первая покупка кредитов Runway ($10) и минимальный пакет BytePlus ($32) упоминаются только в сторонних гайдах, первичных подтверждений нет.
- Сообщение «Cloudflare купила Replicate» встретилось в одном стороннем сравнении, не проверял.

## 2. Модели изображений для ключевых кадров и узнаваемости места

### Takeaway

Для подготовки вертикальных ключевых кадров из реальных фото отеля хватает Nano Banana 2.1 ($0.034–0.05 за кадр, до 14 референсов, правка «меняю только описанное»); по качеству редактирования выше стоят MAI-Image-2.7 и GPT Image 2.6. Главный риск не в качестве, а в подмене: отрасль уже получила скандал с ИИ-видео отелей с несуществующими удобствами, и рабочее правило брендов звучит как «начинай с реального фото и проверяй, узнает ли гость место по приезде».

### Cited Findings

**Рейтинги и цены**

- [LB] Artificial Analysis, редактирование изображений (снято 2 дек 2026; Elo, цена за 1000 изображений): 1) MAI-Image-2.7 (Microsoft, ноя 2026) 1218, $34.82; 2) GPT Image 2.6 Sunburst max (ноя 2026) 1212, $210.72; 6) Kling Image 4.0 (ноя 2026) 1184, $66; 7) MAI-Image-2.7-Flash 1180, $10.24; 8) Seedream 5.5 (ноя 2026) 1159, $28; 9) Krea 3 Ultra 1155, $100; 10) Nano Banana 2.1 (окт 2026) 1153, $33.60; 17) Muse Image (Meta) 1131, $10; 22) FLUX 3 Image (окт 2026) 1121, $48; 25) Nano Banana Pro (ноя 2025) 1113, $134; 28) Qwen-Image-3.0-Pro (июл 2026) 1093, $40 — [Artificial Analysis Image Editing](https://artificialanalysis.ai/image/leaderboard/editing)
- [LB] Artificial Analysis, text-to-image (снято 2 дек 2026): 1) GPT Image 2.6 Sunburst max 1266; 4) MAI-Image-2.7 1215; 7) Kling Image 4.0 1179; 8) Nano Banana 2.1 1172; 9) Grok Imagine Image 2.0 1168; 14) Seedream 5.5 1133, $20; 21) FLUX 3 Image 1114; 25) Qwen-Image-3.0-Pro 1091; 42) Ideogram 4.0 Quality 1024, $100; 71) Ideogram 4.6 High (ноя 2026) 983 — [Artificial Analysis T2I](https://artificialanalysis.ai/image/leaderboard/text-to-image)
- [DOC] Цены Google: `gemini-nano-banana-2.1` $0.0336 за кадр 1K, $0.0504 за 2K, $0.113 за 4K, в Batch вдвое дешевле; `gemini-3.1-flash-image` (Nano Banana 2) $0.067 за 1K; `gemini-3-pro-image` (Nano Banana Pro) $0.134 за 1K/2K; `gemini-2.5-flash-image` будет отключена 15 марта 2027; бесплатного уровня нет — [Google AI Studio: Pricing](https://aistudio.google.com/docs/pricing)
- [DOC] На Runway API: Nano Banana 2.1 $0.04/$0.06/$0.12 (1K/2K/4K), GPT Image 2 $0.01/$0.05/$0.20 (low/medium/high) — [Runway API pricing](https://docs.dev.runwayml.com/guides/pricing/)
- [LB] На fal: Nano Banana 2 $0.08 за изображение, Nano Banana Pro $0.15, FLUX 3 Image edit $0.048, Seedream V4.5 $0.04, Seedream 5.0 Pro $0.0675 — [fal pricing](https://fal.ai/pricing)

**Кандидат: Nano Banana 2.1 (Google).** URL: [fal.ai/nano-banana-2.1](https://fal.ai/nano-banana-2.1)

- [WS] Вышла 6 октября 2026; до 14 референс-изображений на запрос, согласованность до четырёх персонажей и десяти объектов; выход 1K по умолчанию, есть 2K и 4K; ID в Gemini API `gemini-nano-banana-2.1` (ID подтверждён прайсом Google, остальное из сторонних гайдов) — [kju.ai: Nano Banana 2.1](https://kju.ai/story/google-releases-nano-banana-2-1-at-lower-prices); [fal.ai/nano-banana-2.1](https://fal.ai/nano-banana-2.1); [Google AI Studio: Pricing](https://aistudio.google.com/docs/pricing)
- [DOC] Рекомендация из гайда Runware: оформлять запрос как правку референса, а не как новый промпт, и явно писать, что должно остаться неизменным; с одним референсом модель меняет описанную часть и оставляет остальное фото как было; при этом мелкие детали, позы, текст, отражения и пространственные отношения всё равно могут измениться; референс лучше от 1024 px — [Runware: subject consistency](https://runware.ai/docs/models/google-nano-banana-2-1/guides/subject-consistency)
- [COM] Свидетельство использования в отрасли: в тесте отельного маркетолога от 18 апр 2026 (возможно устарело) стартовый кадр для image-to-video делали в Nano Banana 2, её выбрали из четырёх генераторов — [Hotelemarketer](https://hotelemarketer.com/2026/04/18/the-2026-ai-video-shootout-a-towel-swan-a-rubber-arm-and-five-models-walk-into-a-hotel/)

**Реальные фото как честный вход и риск подмены**

- [WS] Skift, 31 августа 2026: ИИ-видео и ИИ-инфлюенсеры продвигают отели через TikTok Go и часто показывают номера, пейзажи и удобства, которых нет; главный пример Ambiente Sedona, ролик набрал больше 315 000 просмотров; владельцы отелей говорят, что у них нет простого способа пожаловаться на такой контент; TikTok ответил, что требует ИИ-метки на реалистичных сценах и лишает комиссии за вводящий в заблуждение ИИ-контент — [Skift](https://skift.com/2026/08/31/ai-generated-tiktok-go-hotel-videos/)
- [WS] Skift, 4 сентября 2026: в роликах были несуществующие удобства, авторы выглядели сгенерированными; вывод редакции: «trust is becoming a central issue in how travel is marketed and sold» — [Skift podcast](https://skift.com/2026/09/04/fake-ai-hotel-videos-are-coming-for-travel/)
- [WS] Hawaii News Now, 27 октября 2026: в нескольких примерах ИИ-видео не совпадало с официальным листингом и другими фото объекта; к коммерческому контенту с существенно вводящим в заблуждение утверждением применимо обычное потребительское и рекламное право — [Hawaii News Now](https://www.hawaiinewsnow.com/2026/10/27/we-compared-ai-travel-videos-with-real-listings-heres-what-we-found/)
- [WS] Hospitality Net, 18 ноября 2026 (обновлено 25 ноября), агентство Influence Society: «Arrival Test»: «would a guest who booked because of this image recognize the place on arrival?»; сезон, погоду, свет, стайлинг и людей можно переосмыслять, если работа начинается с реального референса; нельзя менять размер номера или убирать видимые объекты из вида; «Guests are not refusing imagination. They are refusing to be misled about what they will find» — [Hospitality Net](https://www.hospitalitynet.org/opinion/4135541/when-anyone-can-generate-the-image-what-you-choose-to-show-becomes-your-brand)
- [WS] Данные из той же статьи: исследование ABCD и ContentGuard.me (2026) по 25 550 фото 700 отелей нашло признаки ИИ-генерации или правки примерно у 19% (метод не отличает полностью сгенерированное от улучшенного); опрос Clutch (401 потребитель США, 2025, возможно устарело): 82% принимают ИИ-изображения хотя бы в части контекстов, но только 27%, когда ИИ изображает уже существующий продукт — [Hospitality Net](https://www.hospitalitynet.org/opinion/4135541/when-anyone-can-generate-the-image-what-you-choose-to-show-becomes-your-brand)
- [COM] Hotelemarketer, 18 апр 2026 (возможно устарело), автор руководит коммерцией 1400 отелей Marriott в EMEA: «Be transparent about what's AI-generated», «in hospitality, trust is the product»; ИИ-видео советует для b-roll, соцсетей и концептов — [Hotelemarketer](https://hotelemarketer.com/2026/04/18/the-2026-ai-video-shootout-a-towel-swan-a-rubber-arm-and-five-models-walk-into-a-hotel/)
- [WS] Регулирование: правила прозрачности EU AI Act применяются со 2 августа 2026, реалистичное ИИ-изображение реального места может требовать видимого раскрытия; в Пенсильвании AI Deceptive Advertising Act (Act 99 of 2026) подписан 22 октября 2026 и вступает в силу 21 декабря 2026, он про рекламу, создающую ложное впечатление, а не про сплошную маркировку — [Influence Society: EU AI Act](https://www.influence-society.com/insights/the-eu-ai-act-is-changing-how-hotels-present-themselves); [M:7 Agency: Pennsylvania](https://m7.agency/pennsylvanias-new-ai-advertising-law-what-it-means-for-your-business)
- [WS] Аналог из недвижимости (ноя 2026, тест вендора из пяти попыток): реальное фото ставят первым кадром, и модель «анимирует фото, а не перерисовывает комнату»; Kling 3.0 сохранил фон, свет и форму во всех пяти попытках; совет отдельного блога: движение медленное и простое, как увидел бы покупатель — [Aliteq](https://aliteq.com/best-ai-video-generator-for-real-estate); [Monomousumi](https://monomousumi.com/best-image-to-video-ai-for-real-estate-listings/)

### Inferences

- Честная схема для отеля: реальное фото как первый кадр, модель только добавляет движение (вода, пальмы, занавески, плавный наезд камеры). Генерация кадра «с нуля» по тексту для сцен в отеле недопустима, потому что любая выдуманная деталь становится обещанием гостю.
- Самое опасное место пайплайна это приведение горизонтального фото к 9:16 через дорисовку (outpaint): модель достроит небо, сад или продолжение бассейна, которых нет. Безопаснее кроп или изначально вертикальные фото, а дорисовку разрешать только для неба и воды.
- В скелет стоит встроить автоматическую проверку «Arrival Test»: мультимодальная модель сравнивает исходное фото с первым и последним кадром клипа и бракует клип, если появились новые объекты, изменилась архитектура или вид.
- Общие кадры Бали и Улувату (скалы, сёрф, закат) можно генерировать или брать со стоков свободнее, но их нельзя подавать как территорию отеля: чужой бассейн из стока вводит гостя в заблуждение так же, как сгенерированный.
- Nano Banana 2.1 нужна не для «красоты», а для служебных правок: кроп и выравнивание, смена времени суток, уборка мусора из кадра. Дорогие GPT Image 2.6 и MAI-Image-2.7 имеет смысл держать только для обложек с текстом.

### Gaps

- Imagen в верхних 118 строках T2I-таблицы AA не встретился; судьбу семейства Imagen в 2026 году не проверял.
- Открытость весов и лицензия Qwen-Image-3.0 и Qwen-Image-Edit не проверены.
- Не нашёл независимого бенчмарка, который мерил бы «галлюцинации объектов» при оживлении реальных интерьеров; есть только тест вендора из пяти попыток.
- Не проверял, есть ли SynthID в изображениях Nano Banana 2.1 и влияет ли он на автоматическую метку Instagram.
- Требования индонезийского права к ИИ-контенту в рекламе не исследовал.

## 3. Реализм для travel и hospitality b-roll: что выглядит наименее «слопово», типовые провалы, апскейл

### Takeaway

По сообществу самая реалистичная картинка сейчас у Seedance 2.5 (свет, кожа, физика), Kling 4.0 сильнее в движении и управлении, но даёт «пластик» и ошибки масштаба; прямых тестов сёрфинга на моделях ноября 2026 почти нет. Надёжнее всего короткие шоты из реальных фото с медленной камерой, а текст в кадре лучше накладывать кодом, а не генерировать.

### Cited Findings

- [COM] Tao Prompts, 25 окт 2026, одинаковые промпты и референсы: Seedance 2.5 даёт мягкий свет золотого часа и менее искусственную кожу, лучше держит траекторию камеры и непрерывность; Kling 4.0 резкая, с восковой кожей, сильная в динамической физике, но с ошибкой масштаба в воде; Wan 3.0 даёт жёсткий свет и ломает непрерывность окружения — [Oakgen: пересказ Tao Prompts](https://oakgen.ai/youtube-summaries/kling-4-0-vs-seedance-2-5-vs-wan-3-0-full-ai-video-model-comparison-9Y784B8T4to)
- [COM] Moe Lueker, 21 окт 2026: в text-only тестах (скейтер на закате, сёрфинг на больших волнах, крупные планы лиц) Seedance 2.0 выглядела реальнее Kling 4.0; Kling выигрывает, когда есть референсы, ключевые кадры и нужен multi-shot — [Moe Lueker](https://moelueker.com/blog/kling-4-review)
- [COM] Оценка «water physics» в 30-секундном тесте Atlas Cloud: Kling 4.0 8.5, Seedance 2.5 9.0, Wan 3.0 8.5 (блог провайдера, продающего доступ к моделям) — [Atlas Cloud](https://www.atlascloud.ai/blog/tips/kling-4-vs-seedance-2-5-vs-wan-3-halloween-fight-test)
- [WS] Бенчмарк megaton: Seedance 2.5 опережает Wan 3.0 по физике на 12.4 пункта и по точности текста на 10.8 пункта; длинный или движущийся текст всё равно требует ручной проверки — [megaton: Seedance 2.5 vs Wan 3.0](https://megaton.ai/compare/seedance-2-5-vs-wan-3-0)
- [COM] Руки: в тесте с ремейком мемов Kling дал преувеличенно большие руки и широкий рот, Seedance была сдержаннее — [FASHN: Seedance vs Kling vs Wan](https://fashn.ai/blog/seedance-vs-kling-vs-wan)
- [COM] Отельный тест от 18 апр 2026 (возможно устарело, модели прошлого поколения): в сцене «дрон над океаном, скала, инфинити-бассейн, вход в резорт» у Kling 3.0 Pro была лучшая вода (волны о скалы убедительны), но камера пошла боком и 5 секунд не хватило; у Wan 2.6 архитектура плыла при движении камеры вперёд; у Seedance 2.0 дрожала камера и текстуры были плоскими; Veo 3.1 лучше всех следовала промпту, но резала сцену склейками и пересыщала цвет; у Runway Gen-4.5 гости на террасе выглядели недоделанными — [Hotelemarketer](https://hotelemarketer.com/2026/04/18/the-2026-ai-video-shootout-a-towel-swan-a-rubber-arm-and-five-models-walk-into-a-hotel/)
- [WS] Признаки «слопа» и как их убирать: пластиковая кожа, плоский ровный свет, всё слишком резкое и чистое; лечится тем, что в промпте сначала называют источник света и износ материалов, а зерно и мягкость оптики добавляют в конце — [Flick: realistic AI videos](https://flick.art/blog/how-to-make-realistic-ai-videos)
- [WS] Слова «cinematic», «8K», «ultra realistic» сами по себе слабы, а быстрое движение даёт размытие, искажения и нестабильные детали — [seedance2pro: prompt tips](https://www.seedance2pro.net/blog/seedance-2-prompt-tips)
- [WS] Перед публикацией советуют проверять руки, физику и текст в кадре, генерировать несколько дублей и публиковать лучший; опираться на утверждённые референсы локаций и перегенерировать шот, который их нарушает. Это советы блогов вендоров, точное распределение цитат по страницам из сводки поиска не видно — [Kompozy: AI slop](https://kompozy.io/guides/ai-slop-video-content-trend); [Arcloop: avoid AI slop](https://arcloop.ai/handbook/en-US/how-to-avoid-ai-slop-in-ai-videos)
- [DOC] Alibaba сама признаёт у Wan 3.0 слабые места: текстура звука и точность текста в кадре — [Alibaba Cloud blog](https://www.alibabacloud.com/blog/wan3-0-30-second-ai-video-generation-from-any-input_603452)

**Апскейл и интерполяция кадров**

- [WS] Цены на fal по гайду самого fal (2026): Topaz Starlight Precise 2.6 около $1.20 за 10 секунд до 1080p и $2.60 до 4K; Topaz Proteus $0.20 за 10 секунд на 1080p; FlashVSR $0.0005 за мегапиксель; SeedVR2 $0.001 за мегапиксель — [fal: video upscalers](https://fal.ai/learn/tools/video-to-video-upscalers)
- [WS] Topaz Starlight Fast 2: $0.60 и $1.30 за 10 секунд (1080p и 4K); оценка стороннего сайта для 15-секундного клипа: FlashVSR около $1.87, SeedVR2 около $3.73 — [The AI Rankings](https://theairankings.com/best-ai-video-upscalers/)
- [GH] Открытые апскейлеры: ByteDance-Seed/SeedVR (Apache 2.0, 1 477 звёзд), официальный узел ComfyUI для SeedVR2 (3 021 звезда, push 26 ноя 2026), OpenImagingLab/FlashVSR (Apache 2.0, 1 987 звёзд, push 16 окт 2026), FlashVSR_Plus (создан 14 окт 2026) — [ByteDance-Seed/SeedVR](https://github.com/ByteDance-Seed/SeedVR); [OpenImagingLab/FlashVSR](https://github.com/OpenImagingLab/FlashVSR)
- [GH] Интерполяция кадров: hzwer/Practical-RIFE под MIT, 1 059 звёзд, push 27 авг 2026 — [hzwer/Practical-RIFE](https://github.com/hzwer/Practical-RIFE)
- [LB] Интерполяция по API: FILM на fal $0.0013 за секунду; Runway Enhance Frame Rate $0.005/с; Magnific Video Upscaler Creative через Runway $0.21/$0.27/$0.36 за секунду (720p-1K/2K/4K) — [fal pricing](https://fal.ai/pricing); [Runway API pricing](https://docs.dev.runwayml.com/guides/pricing/)

### Inferences

- Сёрфинг и ломающиеся волны остаются зоной риска: в единственном свежем тесте с сёрфингом Kling 4.0 проиграла в реализме, а ошибки масштаба у неё проявились именно в воде. Кадры с сёрфером лучше брать из реальной съёмки или стока, а генерацией оживлять спокойную воду (бассейн, гладь океана на общем плане).
- Набор правил против «слопа» для скелета: шот 3–5 секунд, одно простое движение камеры, вход из реального фото, никакого текста и рук крупным планом в генерации, 2–3 дубля на шот с автоматическим отбором, лёгкое зерно и единая цветокоррекция на склейке через ffmpeg.
- Генерация в 720p и апскейл до 1080×1920 через SeedVR2 дешевле нативных 1080p у Kling 4.0: кадр 1080×1920 это около 2.07 Мп, 20 секунд при 24 fps это около 995 Мп, то есть около $1 за ролик по $0.001/Мп (моя арифметика по цене fal, не замер).
- Для Reels критичен первый кадр и первые 1–2 секунды, поэтому на них стоит тратить лучший дубль или реальную съёмку, а генерацию ставить в середину ролика.

### Gaps

- Reddit (r/aivideo, r/StableDiffusion, r/singularity) недоступен поисковому инструменту, поэтому тредов сообщества за последние 3 месяца в заметках нет; сообщество представлено YouTube-сравнением и блогами авторов.
- Нет свежего (осень 2026) теста на отельных и туристических сценах: единственный отельный тест сделан в апреле 2026 на моделях прошлого поколения.
- Нет независимых данных о том, как зрители Reels распознают ИИ-видео и как это влияет на вовлечённость.
- Gemini Omni 1.2 Flash и MiniMax H3 в найденных сравнениях по воде и рукам не участвовали.

## 4. Монтажные и трансформирующие возможности: restyle, первый и последний кадр, камера, референсы, multi-shot

### Takeaway

Управление первым и последним кадром есть у всех пяти основных кандидатов, самое богатое у Kling 4.0 (до 10 ключевых кадров и по-шотовые промпты в одной генерации). Для правки готового видео по инструкции лидируют Wan 3.0 и Gemini Omni 1.2 Flash, Runway Aleph 2.0 заметно отстаёт и стоит дороже.

### Cited Findings

- [LB] Artificial Analysis, Video Editing v1.2 (правка видео по текстовой инструкции с сохранением исходного звука; снято 2 дек 2026): 1) Wan 3.0 1216; 2) Gemini Omni Flash 1.2 1176; 3) Hyperflow H3 1166; 4) Seedance 2.5 1165; 5) Gemini Omni Flash 1.1 1159; 6) MiniMax H3 768p 1146; 9) Pika H3 Flex 1074; 11) Runway Aleph 2.0 (май 2026) 1015; 12) Kling 3.0 Omni 1000 (якорь) — [Artificial Analysis Video Editing](https://artificialanalysis.ai/video/leaderboard/video-editing)
- [DOC] Kling 4.0: `start_image_url`, `end_image_url`, до 8 `middle_image_urls`, `multi_prompt` с суммой длительностей шотов, 3–30 с — [fal llms.txt Kling 4.0 I2V](https://fal.ai/models/kling/v4/image-to-video/llms.txt)
- [COM] Kling 4.0 принимает стартовый, средний и конечный кадр, а Seedance 2.0 и 2.5 только стартовый и конечный; Kling копирует траекторию камеры с реального видео-референса — [Moe Lueker](https://moelueker.com/blog/kling-4-review)
- [DOC] Gemini Omni 1.2 Flash: интерполяция первый/последний кадр на 3–10 с, до 6 референс-изображений, продление клипа до 30 с, многоходовое редактирование через `previous_interaction_id`; редактирование загруженных видео недоступно в ЕЭЗ, Швейцарии и Великобритании — [Google AI Studio: Omni](https://aistudio.google.com/docs/omni)
- [GH] MiniMax H3: чекпойнт FL2VA (текст плюс первый, последний или оба кадра) и чекпойнт Ref2VA (референсы: изображения, видео, аудио) — [MiniMax-AI/MiniMax-H3](https://github.com/MiniMax-AI/MiniMax-H3)
- [DOC] Seedance 2.5: reference-to-video с тегами вида `@Image1` в промпте, до 50 референсов, продление исходного клипа (до 120 с, модель продолжает с последних 30.2 с), опция вернуть последний кадр — [fal.ai/seedance-2.5](https://fal.ai/seedance-2.5)
- [DOC] Wan 3.0: правка визуала, сюжета и диалога «without full regeneration», reference-to-video для согласованности персонажей, реквизита, пространства и стиля — [Alibaba Cloud blog](https://www.alibabacloud.com/blog/wan3-0-30-second-ai-video-generation-from-any-input_603452)
- [DOC] Runway Aleph 2.0 (video-to-video): $0.28/с, минимум 56 кредитов за генерацию — [Runway API pricing](https://docs.dev.runwayml.com/guides/pricing/)
- [WS] У Kling есть Static Brush, который фиксирует выбранные области кадра; источник — блог про недвижимость, про доступность в API не сказано — [Monomousumi](https://monomousumi.com/best-image-to-video-ai-for-real-estate-listings/)

### Inferences

- Для скелета достаточно двух приёмов: «первый кадр = реальное фото» и «первый и последний кадр = два реальных фото одного места» (например, вид из номера днём и на закате). Второй приём даёт переход без выдуманных объектов.
- Multi-shot в одной генерации (Kling 4.0) экономит вызовы, но ухудшает контроль качества: брак в одном шоте заставляет перегенерировать весь блок. Для автономного пайплайна проще генерировать шоты по одному и склеивать в ffmpeg.
- Video-to-video restyle чужого вирусного ролика использовать нельзя по условиям задачи («идея, а не копия»). Правка видео по инструкции полезна только для собственных клипов: убрать артефакт, сменить время суток.
- Управление камерой текстом ненадёжно у всех моделей (сбросы кадрирования у Kling, проваленный подъём у Wan). Надёжнее задавать движение парой кадров начало/конец.

### Gaps

- Нет первичной документации Kling 4.0 по управлению камерой и Static Brush в API.
- Не проверял отдельно эндпойнты reference-to-video у Wan 3.0 на fal: страница fal.ai/wan-3.0 отдаёт 404.
- Не нашёл цену и API-доступность Luma Ray3 Modify.

## 5. Музыка и звук: библиотека Instagram через API, ИИ-музыка, библиотеки, SFX, правовой статус

### Takeaway

С 1 июня 2026 у Instagram есть официальный Audio API: звук можно найти и прикрепить к Reel при публикации, но только в продукте с Facebook Login и только из каталога, разрешённого для сторонних приложений. Самый простой и предсказуемый путь для скелета — вшить в файл инструментал из ИИ-генератора с понятной лицензией (Eleven Music $0.15/мин или Lyria 3.5 $0.08 за трек); Suno и Udio для автоматического пайплайна не годятся.

### Cited Findings

**Instagram Audio API**

- [DOC] Changelog Instagram Platform, запись от 1 июня 2026: новый Audio API для приложений с Facebook Login позволяет искать и получать аудио, включая оригинальные звуки из Reels и royalty-free музыку Sound Collection, и прикреплять его к Reels при создании; эндпойнты `GET /ig_audio` (поиск или трендовое аудио) и `GET /{ig_audio_id}`; новое поле `media_audio_type` (`MUSIC` или `ORIGINAL_SOUND`) — [Instagram Platform changelog](https://developers.facebook.com/documentation/instagram-platform/changelog/)
- [DOC] Документация Audio API: параметр `audio_configuration` в `POST /{ig-user-id}/media`, поля `audio_id` (обязательное), `audio_volume` и `video_volume` (1–100, по умолчанию 100), пример `audio_configuration={"audio_id":"587784541076604","audio_volume":80,"video_volume":50}`; без поискового запроса возвращается трендовое аудио; возвращается только аудио «authorized for third party use»; «the available selection may vary from what appears in the native app»; предпросмотр Reel с прикреплённым аудио не поддерживается; нужен бизнес- или creator-аккаунт, связанный со страницей Facebook, и права `instagram_basic` и `instagram_content_publish`; не поддерживается в Instagram API with Instagram Login — [Instagram Audio API](https://developers.facebook.com/docs/instagram-platform/content-publishing/audio-api/)
- [DOC] Ayrshare подтверждает: аккаунты, подключённые через Instagram Login, «cannot search, look up, or attach audio»; `music` покрывает лицензированные коммерческие треки, `original_sound` покрывает аудио из чужих Reels; «Licensed music is frequently unavailable for ads even when it is available for an organic Reel» — [Ayrshare: search Instagram audio](https://www.ayrshare.com/docs/apis/media/search-instagram-audio.md)
- **Конфликт источников.** Changelog говорит про оригинальные звуки и Sound Collection, а Ayrshare описывает тип `music` как лицензированные коммерческие треки. Какой каталог реально доступен бизнес-аккаунту через API, из документов не ясно — [Instagram Platform changelog](https://developers.facebook.com/documentation/instagram-platform/changelog/); [Ayrshare](https://www.ayrshare.com/docs/apis/media/search-instagram-audio.md)
- [DOC] Changelog, запись от 30 июля 2026: поле `media_url` не возвращается, если в видео есть защищённое или лицензированное аудио, включая треки из аудиотеки Instagram; приложение должно считать `media_url` необязательным — [Instagram Platform changelog](https://developers.facebook.com/documentation/instagram-platform/changelog/)
- [WS] Meta Sound Collection: royalty-free лицензия для коммерческого и некоммерческого использования, но только в контенте на продуктах Meta; основная встроенная библиотека лицензирована для личного некоммерческого использования и для бизнес-аккаунтов ограничена. Это вторичные источники, часть из них продаёт музыку — [Third Chair: Meta Sound Collection](https://usethirdchair.com/blog/meta-sound-collection-what-it-means-for-music-licensing); [Epidemic Sound: brands and music](https://www.epidemicsound.com/blog/brands-using-music-on-social-media/)

**ИИ-музыка с API**

- [DOC] Eleven Music (ElevenLabs): API $0.15 за минуту, максимум 5 минут на трек; включённые минуты по планам: Free 3, Starter 40, Creator 147, Pro 660; на странице цен написано «Commercial use licensing on Starter+ plans» — [ElevenLabs API pricing](https://elevenlabs.io/pricing/api)
- [DOC] Eleven Music Model Specific Terms, обновлены 9 октября 2026, таблица прав: коммерческое использование онлайн и офлайн разрешено, кроме кино, ТВ, радио и «Studio Games»; API-доступ со Starter; планы Free, Starter, Creator и Pro только для физических лиц, Scale для компаний до 10 сотрудников, Business до 50; в промптах запрещены «any artist's real name or stage name, whether living or deceased», названия песен, альбомов и лейблов, а также узнаваемые фрагменты текстов песен; «you retain any and all rights in and to your Input and Output» — [Eleven Music terms](https://elevenlabs.io/eleven-music-model-specific-terms)
- **Конфликт источников.** Страница цен даёт коммерческую лицензию со Starter, а таблица в условиях показывает коммерческое использование и для Free; более старые условия от 25 ноября 2025 запрещали индивидуальным тарифам платную рекламу и спонсорский контент (возможно устарело) — [ElevenLabs API pricing](https://elevenlabs.io/pricing/api); [Eleven Music terms](https://elevenlabs.io/eleven-music-model-specific-terms); [Eleven Music v1 terms](https://elevenlabs.io/eleven-music-v1-terms)
- [DOC] Lyria 3.5 (Google): `lyria-3.5` $0.08 за песню, бесплатного уровня нет; старые `lyria-3-clip-preview` $0.04 за 30 секунд и `lyria-3-pro-preview` $0.08 за песню — [Google AI Studio: Pricing](https://aistudio.google.com/docs/pricing)
- [WS] Lyria 3.5: в публичном preview в Gemini API с 3–4 сентября 2026; полноразмерные песни на несколько минут, вокал или инструментал; SynthID встраивается в каждое сгенерированное аудио; карточка модели опубликована 29 июля 2026 — [The Next Web](https://thenextweb.com/news/google-lyria-3-5-gemini-app-api-music-generation-gema-suno-munich-ruling-deezer-uploads); [DeepMind: Lyria 3.5 model card](https://deepmind.google/models/model-cards/lyria-3-5/)
- [WS] Коммерческие права на Lyria 3.5 не прописаны отдельно: Google не претендует на владение результатом по условиям Gemini API, но раздел 5(e) Google APIs Terms ограничивает распространение возвращённого контента; тред на форуме разработчиков без ответа — [Google AI Developers Forum](https://discuss.ai.google.dev/t/can-music-generated-with-lyria-3-5-gemini-api-gemini-app-be-distributed-to-streaming-services-through-a-distributor-like-distrokid/191171)
- [WS] Suno: официального публичного API нет; 3 июля 2026 Suno объявила, что начинает изучать developer API с отобранной группой партнёров, сроков нет; доступ через сторонние обёртки неофициальный — [Digital Music News](https://www.digitalmusicnews.com/2026/07/03/suno-is-opening-an-api-partner-program/); [Music Business Worldwide](https://musicbusinessworldwide.com/suno-explores-developer-api-seeking-apps-that-unlock-experiences-generative-music-makes-possible-for-the-first-time)
- [WS] Udio: после соглашения с UMG (октябрь 2025, возможно устарело) лицензированная платформа работает как «walled garden», созданный контент нельзя выносить за пределы платформы. Факт взят из сводки поиска по вторичным обзорам, конкретную страницу я не открывал; об API Udio поиск ничего не нашёл — [AI Vortex: Suno/Udio timeline](https://www.aivortex.io/legal/ai-case-law/suno-udio-music-ai/); [Undetectr: Suno & Udio deals](https://undetectr.com/blog/suno-udio-licensing-deals-explained)
- [WS] Stable Audio 2.5: цена за генерацию расходится (8 кредитов, то есть около $0.08, по сниппету официального прайса, и 20 кредитов, около $0.20, по остальным источникам; Venice продаёт по $0.19); по вторичным обзорам организациям с выручкой выше $1 млн в год нужна enterprise-лицензия (какой именно обзор это утверждает, из сводки поиска не видно) — [Stability AI pricing](https://docs.stability.ai/pricing); [The Rundown: Stable Audio 2.5](https://www.therundown.ai/tools/stable-audio-2-5); [Kompozy: Stable Audio review](https://kompozy.io/reviews/stable-audio)
- [WS] Mureka: есть официальный API; по пересказу FAQ платные API-вызовы дают коммерческое разрешение на продукты, дистрибуцию, рекламу и видео; цена за трек публично не найдена, enterprise по договору — [invideo: Mureka](https://invideo.io/blog/mureka-ai-music-generator/)
- [WS] MiniMax Music 2.6 / 3.0: около $0.15 за генерацию до пяти минут по одному из вторичных обзоров; коммерческие условия в обзорах противоречат друг другу (от «условий в документации нет» до «открытые веса Music 3.0 разрешают коммерцию с атрибуцией»). Какой обзор что утверждает, из сводки поиска не видно — [Unifically: MiniMax Music 3 vs Suno](https://unifically.com/blogs/minimax-music-3-vs-suno); [aireiter: MiniMax Music 3.0](https://aireiter.com/blog/minimax-music-3-0-review-api-pricing-local-setup)
- [LB] Дешёвые варианты в прайсе fal: Lyria 3 Pro $0.08 за аудио, Minimax Music v2 $0.03 за генерацию, cassetteai music generator $0.02 за минуту, Sonilo V1.1 text-to-music $0.0025/с, ACE Step $0.0002/с — [fal pricing](https://fal.ai/pricing)

**SFX и стоковая музыка**

- [DOC] ElevenLabs Sound Effects API: $0.12 за минуту, результаты описаны как «Royalty-free» — [ElevenLabs API pricing](https://elevenlabs.io/pricing/api)
- [DOC] Нативный звук (шум, фоли, эмбиент) генерируют сами видео-модели: Omni 1.2 Flash («synchronized video and native audio»), MiniMax H3 (стерео 32 кГц), Seedance 2.5 (звук включён по умолчанию без доплаты), Kling 4.0 (звук в том же проходе, включается и выключается) — [Google AI Studio: Omni](https://aistudio.google.com/docs/omni); [MiniMax-AI/MiniMax-H3](https://github.com/MiniMax-AI/MiniMax-H3); [fal.ai/seedance-2.5](https://fal.ai/seedance-2.5); [Moe Lueker](https://moelueker.com/blog/kling-4-review)
- [WS] Epidemic Sound API: бесплатный уровень только для прототипов, без коммерческой лицензии и без права запускаться; уровень Scale с коммерческой лицензией по индивидуальной цене — [Epidemic Sound Developers](https://developers.epidemicsound.com/); [Epidemic Sound: free API tier](https://www.epidemicsound.com/blog/free-api/)

**Правовой статус и риск «похоже на хит»**

- [WS] GEMA против Suno: Земельный суд Мюнхена I 31 июля 2026 (дело 42 O 763/25) признал нарушение; суд отклонил защиту через исключение для text-and-data-mining, установил, что шесть песен из репертуара GEMA были запомнены и воспроизведены, и что существенно похожая музыка получается из сравнительно простых промптов; решение не окончательное, размер ущерба не определён — [The Next Web](https://thenextweb.com/news/german-court-suno-ai-music-copyright-gema); [Bristows](https://inquisitiveminds.bristows.com/post/102ngsl/gema-v-suno-munich-court-finds-ai-music-training-and-outputs-infringe-copyright)
- [WS] Лейблы: Warner урегулировала спор с Suno в ноябре 2025; UMG с Suno не договорилась (апрель 2026, переговоры в тупике); по трекеру на 20 августа 2026 Sony не урегулировала споры ни с Suno, ни с Udio и в июле 2026 подала второй иск к Udio; более ранний гайд (март 2026) писал о предварительных соглашениях Sony, то есть источники расходятся — [HappyCapy: Suno/UMG/Sony](https://happycapyguide.com/blog/suno-umg-sony-licensing-stalemate-ai-music-copyright-2026); [Chartlex: lawsuits tracker](https://www.chartlex.com/blog/business/music-industry-ai-lawsuits-tracker-2026)

### Inferences

- Ответ на вопрос «можно ли через официальный API взять музыку из библиотеки Instagram»: да, с 1 июня 2026, но с четырьмя условиями (Facebook Login, каталог для сторонних приложений, нет предпросмотра, выбор отличается от приложения). Если скелет публикует через Instagram Login, звук обязан быть вшит в файл.
- Вшитый ИИ-инструментал проще и предсказуемее для автономного запуска: один вызов, файл у нас, результат не зависит от региона и каталога. Audio API стоит оставить как улучшение второй очереди.
- Риск «похоже на хит» снимается дисциплиной промпта: из вирусного ролика берём только темп, настроение, жанр и инструменты; имя артиста и название трека в промпт не попадают (у ElevenLabs это прямо запрещено условиями). Промпт и ID генерации стоит писать в лог как доказательство происхождения.
- Suno через неофициальную обёртку даёт сразу три риска: нарушение условий сервиса, незавершённые иски лейблов и мюнхенское решение о запоминании песен. Для отеля это неоправданно.
- Для продакшена у отеля важна применимость тарифа: планы ElevenLabs до Pro только для физлиц, компании до 10 сотрудников нужен Scale, до 50 — Business. Для тестового задания на тестовом аккаунте это не блокер, но в отчёте стоит назвать.
- Звук прибоя и птиц дешевле всего взять из нативного аудио видео-модели и подмешать под музыку на уровне 20–30% громкости.

### Gaps

- Не установил, какой именно каталог (`music` против Sound Collection) Audio API отдаёт бизнес-аккаунту и в каких регионах; нужен тестовый вызов на реальном аккаунте.
- Первичный текст условий Sound Collection не читал.
- Не нашёл источников о том, несёт ли пользователь генератора ответственность за трек, похожий на существующий; найденные материалы касаются ответственности провайдера.
- Официальные API и цены Uppbeat, Soundstripe, Artlist и Pixabay Music не нашёл.
- Цена подписки ElevenLabs Starter на декабрь 2026 не проверена.
- Исход американского решения о fair use для ИИ-музыки, ожидавшегося летом 2026, в найденных источниках не отражён.

## 6. Стоковое видео как альтернатива или дополнение

### Takeaway

Pexels закрывает «видовую» часть (около 4.7 тысячи видео по запросу «uluwatu», есть фильтр вертикальных, коммерческое использование в соцсетях разрешено, API бесплатный с лимитом 200 запросов в час). Сток годится для кадров места, а не отеля, и у него свои риски: узнаваемые люди, чужая собственность, чужие бассейны.

### Cited Findings

- [DOC] Pexels, поиск «uluwatu» (снято 2 дек 2026): 4.7K видео и 4.6K фото; фильтр ориентации Any / Horizontal / Vertical / Square; в выдаче в основном аэросъёмка скал и волн, храм Улувату, закаты, пляж Ньянг-Ньянг, есть клип с сёрфером — [Pexels: uluwatu videos](https://www.pexels.com/search/videos/uluwatu/)
- [DOC] Лицензия Pexels: «All photos and videos on Pexels are free to use», «Attribution is not required», можно изменять; в разрешённых примерах есть продвижение продукта и публикация в соцсетях; нельзя показывать узнаваемых людей в дурном свете, создавать впечатление, что люди или бренды из кадра рекомендуют ваш продукт, продавать неизменённые копии и перепродавать на других стоках — [Pexels License](https://www.pexels.com/license/)
- [DOC] Pexels API: лимит по умолчанию 200 запросов в час и 20 000 в месяц, снятие лимита бесплатно по заявке; при использовании API просят показывать заметную ссылку на Pexels; обход лимитов ведёт к отключению — [Pexels API documentation](https://www.pexels.com/api/documentation/)
- [DOC] Справка Pexels: контент с товарными знаками, логотипами и брендами нельзя использовать коммерчески в связи с товарами и услугами; при коммерческом использовании для узнаваемых людей и объектов, вероятно, нужно согласие или лицензия — [Pexels Help](https://help.pexels.com/hc/en-us/articles/900005852323)
- [DOC] Pixabay: запрос «uluwatu» на странице видео показал результаты для «uluabat» (2 видео, оба про озеро в Турции), то есть покрытие Улувату проверить не удалось — [Pixabay: videos search](https://pixabay.com/videos/search/uluwatu/)
- [WS] Storyblocks: подписка, индивидуальный план около $16.80 в месяц при годовой оплате; три вида лицензии (Individual, Small Business до 50 сотрудников, Business с компенсацией до $1 млн); доступ к API через отдел продаж, цены API публично нет — [Storyblocks pricing](https://www.storyblocks.com/pricing?site=video); [Storyblocks license comparison](https://www.storyblocks.com/license-comparison)

### Inferences

- Реальный сток Улувату честнее сгенерированного «Улувату»: это настоящее место, и ИИ-метка для таких шотов не нужна. Но в сток попадают чужие виллы и бассейны, поэтому каждый стоковый шот в ролике должен читаться как «район», а не «наш отель».
- Требование «показывать ссылку на Pexels» относится к приложениям на API, а лицензия атрибуции не требует. Для скелета достаточно хранить ID клипа, автора и URL в логе и упомянуть источник в README.
- Автоматический отбор стока должен отсеивать клипы с крупными лицами и логотипами (проверка мультимодальной моделью по кадрам), иначе всплывёт вопрос согласия людей.
- Нулевой по цене и самый быстрый запасной стек — реальные фото отеля с медленным наездом через ffmpeg плюс вертикальные клипы Pexels плюс ИИ-музыка. Он же пригодится как страховка, если генерация упала.

### Gaps

- Не считал, сколько из 4.7K клипов Pexels вертикальные и сколько из них реально про сёрфинг.
- Artgrid: API и условия не нашёл.
- Покрытие Улувату на Pixabay и Storyblocks не подтверждено.
- Не проверял, есть ли у клипов Pexels релизы моделей и собственности; Pexels их не гарантирует.

## 7. Оценка стоимости 5 рилсов по 15–30 секунд

### Takeaway

Пять рилсов с тремя дублями на шот это около 300 секунд сгенерированного видео; на среднем стеке (Kling 4.0) выходит $50–75, на бюджетном (Omni 1.2 Flash, MiniMax H3 или Wan 3.0 в 720p) $24–33, на премиальном (Seedance 2.5 в 1080p) $220–370. Изображения и музыка на среднем и бюджетном стеке добавляют меньше $5.

### Cited Findings

Единичные цены, на которых построен расчёт:

- [DOC] Kling 4.0: $0.157/с (720p), $0.235/с (1080p) — [fal llms.txt Kling 4.0 I2V](https://fal.ai/models/kling/v4/image-to-video/llms.txt)
- [DOC] Gemini Omni 1.2 Flash: $0.07/с (720p), $0.104/с (1080p, апскейл) — [Google AI Studio: Pricing](https://aistudio.google.com/docs/pricing)
- [WS] MiniMax H3: $0.08/с (768p), $0.13/с (2K) — [Atlas Cloud: H3 API pricing](https://www.atlascloud.ai/blog/guides/minimax-h3-api-pricing)
- [DOC] Wan 3.0: $0.10/с (720p), $0.20/с (1080p) — [Alibaba Cloud blog](https://www.alibabacloud.com/blog/wan3-0-30-second-ai-video-generation-from-any-input_603452)
- [DOC] Seedance 2.5: на fal $0.473/с (720p) и $1.164/с (1080p); на Runway API $0.30/с и $0.68/с — [fal.ai/seedance-2.5](https://fal.ai/seedance-2.5); [Runway API pricing](https://docs.dev.runwayml.com/guides/pricing/)
- [DOC] Nano Banana 2.1: $0.0336 (1K), $0.0504 (2K) за кадр; Lyria 3.5: $0.08 за песню — [Google AI Studio: Pricing](https://aistudio.google.com/docs/pricing)
- [DOC] Eleven Music: $0.15 за минуту; Sound Effects: $0.12 за минуту — [ElevenLabs API pricing](https://elevenlabs.io/pricing/api)
- [LB] GPT Image 2.6 на максимальном качестве: $210.72 за 1000 изображений, то есть около $0.21 за кадр — [Artificial Analysis T2I](https://artificialanalysis.ai/image/leaderboard/text-to-image)
- [WS] SeedVR2 на fal: $0.001 за мегапиксель; FILM: $0.0013 за секунду — [fal: video upscalers](https://fal.ai/learn/tools/video-to-video-upscalers); [fal pricing](https://fal.ai/pricing)
- [COM] Цена на подписочной площадке для сравнения (Artlist, 10 секунд со звуком): Kling 4.0 около $0.91 (720p) и $1.43 (1080p), Seedance 2.5 около $2.60 и $5.21 — [Moe Lueker](https://moelueker.com/blog/kling-4-review)

### Inferences

Допущения расчёта (мои): 5 рилсов; средний рилс 20 секунд из 5 шотов по 4 секунды; на каждый шот 3 дубля; итого 60 секунд генерации на рилс и 300 секунд на демо. Для рилсов по 15 секунд будет 225 секунд, по 30 секунд будет 450 секунд. Ключевых кадров 75 (5 шотов × 3 варианта × 5 рилсов). Музыка: 10 треков по 30 секунд (2 варианта на рилс).

| Стек | Видео (300 с) | Кадры (75 шт.) | Музыка (10 треков) | Итого | Диапазон 225–450 с |
|---|---|---|---|---|---|
| А. Средний, рекомендуемый: Kling 4.0 720p + Nano Banana 2.1 2K + Eleven Music | $47.10 | $3.78 | $0.75 | около $52 | $40–75 |
| А+. То же в 1080p | $70.50 | $3.78 | $0.75 | около $75 | $57–110 |
| Б1. Бюджет Google: Omni 1.2 Flash 720p + Nano Banana 2.1 1K + Lyria 3.5 | $21.00 | $2.52 | $0.80 | около $24 | $19–35 |
| Б2. Бюджет: MiniMax H3 768p + те же кадры и музыка | $24.00 | $2.52 | $0.80 | около $27 | $21–39 |
| Б3. Бюджет: Wan 3.0 720p + те же кадры и музыка | $30.00 | $2.52 | $0.80 | около $33 | $26–48 |
| В. Премиум: Seedance 2.5 1080p (fal) + GPT Image 2.6 + Eleven Music | $349.20 | $15.80 | $0.75 | около $366 | $278–540 |
| В'. Премиум через Runway API: Seedance 2.5 1080p | $204.00 | $15.80 | $0.75 | около $221 | $169–323 |
| Г. Без генерации видео: реальные фото и видео + Pexels + ИИ-музыка | $0 | $0–3.78 | $0.75 | $1–5 | то же |

- Опции сверху: апскейл 720p → 1080×1920 через SeedVR2 около $1 на 20-секундный рилс ($5 на демо); интерполяция FILM меньше $0.05 на рилс; SFX от ElevenLabs меньше $1 на демо.
- Гибрид, который я считаю реалистичным для демо: 60% шотов из реальных фото через Kling 4.0 720p (180 с, $28), 20% дешёвого b-roll через Omni 1.2 Flash или H3 (60 с, $4–5), 20% реальной съёмки и Pexels ($0), кадры и музыка $5, апскейл $5. Итого около $40–45, с запасом на брак и отказы фильтров до $80.
- Потолок бюджета на демо стоит ставить $100: он покрывает стек А+ целиком или стек А с двойным запасом дублей.
- Сверх цен за секунду есть входные пороги: fal работает на предоплаченных кредитах, ElevenLabs требует подписку для API-доступа к музыке (Starter и выше), у Runway и BytePlus есть минимальные покупки (не проверено по первичным страницам).
- По времени: при лимите fal в 2 одновременных запроса 75 клипов уйдут очередью; если клип занимает 1–3 минуты (оценка, не замер), генерация демо займёт 40–110 минут. Параллелить можно, разнеся шоты между fal и Gemini API.

### Gaps

- Реальный процент брака и отказов фильтров неизвестен; коэффициент «3 дубля на шот» взят как рабочее допущение.
- Время генерации по моделям не измерено.
- Цены BytePlus и Kling на собственных API не подтверждены первичными страницами, поэтому в расчёте использованы цены fal и Runway.
- Не учтены затраты на LLM для анализа вирусных рилсов и проверки кадров (это другая часть системы).

## 8. Правила Meta и Instagram для ИИ-контента в 2026 году

### Takeaway

Метку «AI info» можно ставить из API: с 22 июня 2026 в Content Publishing API есть параметр `is_ai_generated`, он работает в обоих продуктах логина и по умолчанию выключен. Meta может требовать метку для фотореалистичного видео и реалистичного звука и «может применять санкции», но размер санкций не раскрывает; Mosseri говорит, что охват ИИ-контента не режут за сам факт ИИ, но признаёт, что ранжируется он, «вероятно», хуже.

### Cited Findings

- [DOC] Changelog Instagram Platform, 22 июня 2026, «AI Info Label»: авторы могут сами раскрыть ИИ-контент при публикации; `is_ai_generated=true` при создании медиа-контейнера ставит ИИ-метку; доступно и в Instagram API with Facebook Login, и в Instagram API with Instagram Login; «For carousels, set `is_ai_generated` on the carousel container only»; поле читается на эндпойнте IG Media — [Instagram Platform changelog](https://developers.facebook.com/documentation/instagram-platform/changelog/)
- [DOC] Ayrshare: если параметр не передан, пост публикуется без метки; нестрогие булевы значения вроде "yes" или 1 не роняют запрос, но дают предупреждение — [Ayrshare: Instagram API](https://www.ayrshare.com/docs/apis/post/social-networks/instagram)
- [COM] Метку нельзя добавить или убрать через API после публикации, поэтому планировщик или автоматизация не могут исправить пропущенную метку позже; это вторичные источники и запрос на фичу в Postiz, первичного подтверждения в changelog нет — [Inrō: AI content disclosure](https://www.inro.social/glossary/ai-content-disclosure); [Postiz issue #1749](https://github.com/gitroomhq/postiz-app/issues/1749)
- [DOC] Справка Meta (по сниппету поиска, полная страница не открылась): Meta может требовать ИИ-метку, когда контент содержит фотореалистичное видео или реалистично звучащее аудио, созданное или изменённое цифровыми средствами, включая ИИ; на изображения требование не распространяется; за контент без метки, когда она обязательна, возможны санкции — [Meta Help Center: AI content](https://www.meta.com/help/artificial-intelligence/1783222608822690/)
- [DOC] Transparency Center (обновлено 19 февраля 2025, возможно устарело): метки «AI Info» ставятся, когда Meta обнаруживает «industry standard AI image indicators» или когда люди сами раскрывают ИИ-контент; «Our labeling methodology is still evolving» — [Meta Transparency Center](https://transparency.meta.com/governance/tracking-impact/labeling-ai-content)
- [DOC] Анонс Meta от февраля 2024 (возможно устарело): Meta читает поля «AI generated» в стандартах C2PA и IPTC и разрабатывает классификаторы для контента без маркеров — [Meta Newsroom, февраль 2024](https://about.fb.com/news/2024/02/labeling-ai-generated-images-on-facebook-instagram-and-threads/)
- [WS] Перекодирование убирает сигналы: полностью сгенерированное видео после транскодирования приходит без манифеста C2PA и без DigitalSourceType; Meta не публиковала, какие сторонние невидимые водяные знаки она читает. Это утверждения блогов, часть из которых продаёт удаление меток, проверенных тестов нет — [Junibloom: what triggers AI labels](https://www.junibloom.com/blog/instagram-ai-labels-what-triggers-them); [Kompozy: AI detection and labeling](https://kompozy.io/guides/instagram-ai-content-detection-and-labeling)
- [DOC] 28 июля 2026 Meta сообщила, что подписывает Кодекс практики EU AI Act по прозрачности ИИ-контента; пишет, что работает через C2PA и Partnership on AI, и предупреждает против «a growing array of different labels and disclosures» — [Meta Newsroom, июль 2026](https://about.fb.com/news/2026/07/meta-is-signing-the-eu-ai-act-code-of-practice-on-transparency-of-ai-generated-content/)
- [WS] 31 августа 2026 Instagram переименовал метку «AI creator» в «AI-generated profile» и начал ограничивать охват аккаунтов, которые показывают сгенерированных людей без метки; метка нужна, когда субъект профиля сгенерирован ИИ; использование ИИ для правки фото, подписей и графики метки не требует; авторов с меткой не наказывают — [TechCrunch](https://techcrunch.com/2026/08/31/instagram-puts-new-limits-on-undisclosed-ai-profiles/)
- [WS] Такие аккаунты без метки теряют место в рекомендациях; восстановить можно, поставив метку — [Android Headlines](https://www.androidheadlines.com/2026/08/instagram-demotes-ai-influencers-label-penalty.html); [TechRepublic](https://techrepublic.com/article/news-instagram-ai-generated-profile-label-recommendations/)
- [WS] Mosseri, 19 октября 2026 (еженедельные ответы на вопросы): «We do not throttle the reach of AI content just for being AI content»; «We do want you to know that something was AI if it was generated with AI»; Instagram планирует больше ИИ-меток и хочет поощрять добровольную маркировку — [Social Media Today](https://www.socialmediatoday.com/news/instagram-chief-says-stronger-ai-slop-prevention-is-needed/833416/)
- [WS] Mosseri в подкасте Colin and Samir, по пересказу The Verge от 28 октября 2026: «There's a lot of great AI content out there, there's also a lot of AI slop»; «Do we rank AI content as well as we rank non-AI content? Probably not»; Instagram «now starting to require AI accounts to label themselves». Сам материал The Verge открыть не удалось, цитаты взяты из вторичного пересказа — [explainx.ai](https://explainx.ai/blog/adam-mosseri-ai-negativity-going-to-get-worse-instagram-slop-labels-ranking-what-he-said-2026); [The Verge](https://www.theverge.com/ai-artificial-intelligence/1021644/adam-mosseri-instagram-ai-negativity)
- [WS] Блоги расходятся в названии метки на посте: одни пишут «AI info», другие утверждают, что её переименовали в «AI content» — [Kompozy](https://kompozy.io/guides/instagram-ai-content-detection-and-labeling); [Junibloom](https://www.junibloom.com/blog/instagram-ai-labels-what-triggers-them)

### Inferences

- Клип, полученный оживлением реального фото, это всё равно фотореалистичное видео, созданное ИИ. Скелет должен ставить `is_ai_generated=true` на каждый рилс, где есть хотя бы один сгенерированный шот. Это одна строка в запросе, и она снимает главный риск санкций.
- Метку надо решать до публикации: после неё через API её уже не поменять (по вторичным источникам). Значит, признак «в ролике есть генерация» должен жить в манифесте рилса с момента сборки.
- На автоматическую метку рассчитывать нельзя: сборка через ffmpeg почти наверняка сотрёт метаданные C2PA, а читает ли Meta SynthID или водяной знак Kling, неизвестно. Но и прятать происхождение не нужно, потому что невидимые водяные знаки переживают перекодирование.
- Прямого «штрафа за ИИ» в ранжировании нет, по словам Mosseri. Слова «probably not» скорее означают, что ИИ-контент в среднем слабее удерживает зрителя. Для оценки «качество рилсов» это довод в пользу реальной съёмки отеля в первых секундах.
- Рилс с цифровым клоном человека из отеля может подпасть под логику метки «AI-generated profile», если клон станет лицом аккаунта. Это вопрос к исследователю аватаров, но на уровне публикации безопасный ход тот же: метка на посте.
- Для гостей из ЕС действует EU AI Act (правила прозрачности с 2 августа 2026), поэтому подпись вида «создано с помощью ИИ на основе реальных фото отеля» в описании рилса полезна и юридически, и репутационно.

### Gaps

- Не нашёл первичного текста Meta о том, какие именно санкции грозят за отсутствие метки и как долго они действуют; цифра «48 часов сниженного охвата» встречается в одном блоге и к Meta явно не привязана.
- Не подтверждено первичным источником, можно ли поменять метку после публикации в приложении.
- Не ясно, требуется ли метка для рилса из реальной съёмки с ИИ-музыкой (формулировка «реалистично звучащее аудио» скорее про голос).
- Нет данных Meta о том, какие сторонние водяные знаки (SynthID, Kling) она распознаёт на видео.
- Страницы справки Instagram о метке в приложении отдаются пустыми, шаги в интерфейсе не проверены.
- Требования Индонезии к маркировке ИИ-контента не исследованы.

## 9. Итог: шортлисты, рекомендуемый стек, стоимость демо, открытые вопросы

### Takeaway

Для скелета за несколько дней: реальные фото отеля → Nano Banana 2.1 (только кроп и свет) → Kling 4.0 image-to-video через fal → склейка в ffmpeg с инструменталом Eleven Music → публикация с `is_ai_generated=true`. Запасной вариант на одном ключе Google (Omni 1.2 Flash + Nano Banana 2.1 + Lyria 3.5) втрое дешевле, а аварийный вообще без генерации видео.

### Cited Findings

Опорные факты для выбора (подробности и остальные источники в разделах 1–8):

- [LB] Kling 4.0, MiniMax H3 и Seedance 2.5 стоят в верхней части image-to-video сразу в двух независимых системах голосования — [Artificial Analysis I2V](https://artificialanalysis.ai/video/leaderboard/image-to-video); [Arena I2V](https://arena.ai/leaderboard/image-to-video)
- [DOC] Kling 4.0 принимает стартовый кадр, конечный кадр и до 8 промежуточных, цена $0.157/с за 720p — [fal llms.txt Kling 4.0 I2V](https://fal.ai/models/kling/v4/image-to-video/llms.txt)
- [DOC] Один ключ Google даёт видео по $0.07/с, кадры по $0.0336 и музыку по $0.08 за трек — [Google AI Studio: Pricing](https://aistudio.google.com/docs/pricing)
- [DOC] Метка ИИ ставится параметром `is_ai_generated` при публикации, Audio API работает только с Facebook Login — [Instagram Platform changelog](https://developers.facebook.com/documentation/instagram-platform/changelog/); [Instagram Audio API](https://developers.facebook.com/docs/instagram-platform/content-publishing/audio-api/)
- [WS] Отрасль уже обожглась на ИИ-видео отелей с несуществующими удобствами — [Skift](https://skift.com/2026/08/31/ai-generated-tiktok-go-hotel-videos/)

### Inferences

**Шортлист видео (по убыванию пригодности для нашей задачи)**

1. **Kling 4.0** — основной. Лучшее управление кадрами, высоко в обоих рейтингах, средняя цена. Риски: пластиковая кожа, ошибки масштаба в воде.
2. **MiniMax H3 (Hailuo 3.0)** — дешёвый основной или запасной. $0.08/с, высоко в обоих рейтингах, первый и последний кадр, 9:16. Риски: максимум 15 секунд, 2K только через API.
3. **Gemini Omni 1.2 Flash** — самый дешёвый и самый простой по интеграции, SynthID. Риски: расхождение рейтингов в I2V, только 9:16 и 16:9, 1080p апскейлом, отказ по узнаваемым людям.
4. **Seedance 2.5** — только для одного-двух «героических» шотов. Лучшая картинка и физика, но в 3–5 раз дороже и не принимает реальные лица во входе.
5. **Wan 3.0** — для правки готового клипа по инструкции и длинных проходов до 30 секунд. Риски: ломает непрерывность окружения.
6. **MAGI-2** — наблюдать: первая в I2V на AA и дешёвая, но зрелость API не подтверждена.

Не брать: Sora (закрыта), Veo 3.1 (в Gemini API отключена), Midjourney Video (нет официального API), LTX-2.5 и HunyuanVideo 1.5 (низко в рейтингах, нужен свой GPU), Suno и Udio для музыки.

**Шортлист изображений**

1. **Nano Banana 2.1** — основной: $0.034–0.05, до 14 референсов, правка с сохранением остального кадра.
2. **MAI-Image-2.7** — первая в редактировании на AA при $0.035; маршрут API-доступа надо проверить.
3. **Seedream 5.5** — дешёвая альтернатива ($0.02–0.028).
4. **GPT Image 2.6** — только для обложек с текстом, $0.21 за кадр на максимуме.
5. **FLUX 3 Image** и **Kling Image 4.0** — запасные.

**Шортлист музыки и звука**

1. **Eleven Music** — официальный API, $0.15/мин, внятная таблица прав, запрет имён артистов в промпте.
2. **Lyria 3.5** — $0.08 за трек, тот же ключ Google, SynthID; коммерческие условия прописаны слабо.
3. **Instagram Audio API** (Sound Collection и оригинальные звуки) — бесплатно и лицензионно чисто внутри Meta, но только с Facebook Login и без предпросмотра.
4. **Stable Audio 2.5** или **Mureka** — запасные.
5. SFX: нативный звук видео-модели, при нехватке ElevenLabs Sound Effects ($0.12/мин).

**Рекомендуемый стек для скелета**

- Вход: папка реальных фото и видео отеля (желательно вертикальных) и бриф из анализа вирусных рилсов (берём структуру, темп, хук, но не кадры и не звук).
- Кадры: Nano Banana 2.1 только для кропа в 9:16, выравнивания, света и уборки мусора. В промпте жёсткий запрет на новые объекты.
- Проверка «Arrival Test»: мультимодальная модель сравнивает исходник с первым и последним кадром клипа; при новых объектах или изменённой архитектуре клип бракуется.
- Видео: Kling 4.0 image-to-video через fal, 720p, шоты 3–5 секунд, по одному шоту на вызов, 2–3 дубля, автоматический отбор.
- Кадры места (скалы, сёрф, закат): Pexels API, с отсевом лиц и логотипов; не выдавать за территорию отеля.
- Звук: инструментал Eleven Music по описанию темпа и настроения, вшит в файл; под ним эмбиент из нативного звука клипов.
- Сборка: ffmpeg (склейка, единая цветокоррекция, зерно, титры кодом, 1080×1920); по желанию апскейл SeedVR2.
- Публикация: Content Publishing API с `is_ai_generated=true` для рилсов с генерацией; манифест рилса хранит источники каждого шота, промпты и ID генераций.

**Запасные варианты**

- Fallback 1 (если fal или Kling недоступны, или мало денег): всё на ключе Google — Nano Banana 2.1 → Gemini Omni 1.2 Flash → Lyria 3.5. Около $24 за демо.
- Fallback 2 (если генерация видео упала целиком): реальные фото с медленным наездом в ffmpeg + Pexels + ИИ-музыка. $1–5 за демо, метка ИИ не нужна, кроме случая с музыкой (не ясно).
- Переключение между движками стоит сделать конфигом: интерфейс «кадр + промпт + длительность → mp4» одинаков у Kling, H3, Omni и Wan.

**Стоимость демо**

- Ожидаемо $40–55 на рекомендуемом стеке в 720p, $75 в 1080p; потолок с запасом $100. Бюджетный стек около $25. Детали в разделе 7.

### Gaps

Открытые вопросы и утверждения, которые не удалось проверить:

- **Расхождение рейтингов по Gemini Omni 1.2 Flash** (1-е место Arena против 19-го на AA в I2V): какая оценка ближе к нашим сценам, покажет только тест на фото отеля.
- **Kling 4.0**: официальная цена и документация API, политика по реальным людям, видимый водяной знак в API-выдаче не проверены по первичным страницам; дата релиза расходится (15 или 21 октября 2026).
- **Сёрфинг и волны** на моделях ноября 2026 никем из найденных источников системно не тестировались.
- **Каталог Instagram Audio API** для бизнес-аккаунта (лицензионная музыка или только Sound Collection) не установлен.
- **Санкции Meta** за отсутствие ИИ-метки и возможность сменить метку после публикации не подтверждены первичными источниками.
- **Распознаёт ли Meta SynthID и водяной знак Kling** на видео, неизвестно; утверждение, что перекодирование стирает C2PA, взято из блогов.
- **Лицензия Lyria 3.5** на коммерческое использование в соцсетях не прописана явно; у ElevenLabs страница цен и таблица условий расходятся по тарифу Free.
- **Конфликты цен**: MiniMax H3 Max на fal ($0.05/с в прайсе против $0.16/с на AA), FLUX 3 Video ($0.085–0.24/с), Luma Ray3 ($0.10–0.69/с), Stable Audio 2.5 ($0.08 или $0.20).
- **MAGI-2**: есть ли стабильный hosted API с документацией.
- **Sora**: дата закрытия API (24 сентября 2026) взята из одного источника; Arena всё ещё показывает Sora 2 Pro в таблице.
- **Лицензия MiniMax H3** с региональными ограничениями пересказана по блогам, текст лицензии не читал (в репозитории на GitHub файла LICENSE нет, README ссылается на Hugging Face).
- **Reddit и The Verge** были недоступны инструментам; мнение сообщества представлено YouTube и блогами, часть которых спонсирована площадками (Artlist, Atlas Cloud).
- **Право Индонезии** по ИИ-контенту в рекламе и по музыке не исследовано.
- **Скорость генерации** и реальный процент брака не измерены; оценки времени и коэффициент «3 дубля на шот» являются допущениями.
