# GitHub-обзор: open source для конвейера «найти вирусные Reels, разобрать, сделать свои, опубликовать»

Срез на 2 декабря 2026. Звёзды и даты push взяты из GitHub API (GraphQL `repository`) в 11:59 UTC 02.12.2026, одним запросом на все репозитории таблицы. Где дата последнего коммита в основной ветке отличается от push, это указано отдельно. Веб-поиск не работал (общий лимит сессии исчерпан), поэтому всё ниже получено только через `gh`.

## 0. Метод и что нашёл каждый способ поиска

### Takeaway
80 поисковых запросов через `gh api graphql` (поиск репозиториев) дали 1 413 уникальных репозиториев. Самые полезные находки дали topic-запросы и запросы по свежим репозиториям. Ключевые слова хорошо нашли только нишевые вещи (outlier-skills). Якоря и awesome-списки дали то, что поиск пропустил: Remotion, Postiz, instaloader, video-use, claude-video.

### Cited Findings
- Ключевые слова (25 запросов: viral reels, reels automation, faceless video, instagram scraper, outlier finder, talking head, lip sync, voice cloning, instagram publish, instagram mcp и другие) нашли: [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill), [ScrapeCreators/social-media-research-skills](https://github.com/ScrapeCreators/social-media-research-skills), [w-avw/instagram-viral-reels-research-claude-skill](https://github.com/w-avw/instagram-viral-reels-research-claude-skill), [disit-tech/viral-scout](https://github.com/disit-tech/viral-scout), [mutonby/openshorts](https://github.com/mutonby/openshorts), [trypostit/trypost](https://github.com/trypostit/trypost), [adelaidasofia/instagram-mcp](https://github.com/adelaidasofia/instagram-mcp), [bytedance/LatentSync](https://github.com/bytedance/LatentSync), [OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM), [index-tts/index-tts](https://github.com/index-tts/index-tts). OpenMotion всплыл по запросу `instagram mcp`: [nexu-io/openmotion](https://github.com/nexu-io/openmotion).
- Topic-запросы (23 запроса: short-video, reels, instagram-automation, tiktok-automation, faceless-video, content-automation, social-media-automation, remotion, video-generation, ai-video, talking-head, lip-sync, voice-cloning, tts, n8n-workflows, claude-skills, agent-skills, mcp-server) нашли: [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes), [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage), [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo), [hypit-ai/hypit](https://github.com/hypit-ai/hypit), [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video), [ZJU-REAL/Easel](https://github.com/ZJU-REAL/Easel), [subzeroid/instagrapi](https://github.com/subzeroid/instagrapi), [digitalsamba/agent-video-toolkit](https://github.com/digitalsamba/agent-video-toolkit), [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill), [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills), [mikusnuz/meta-mcp](https://github.com/mikusnuz/meta-mcp).
- Свежие репозитории (16 запросов с `created:>2026-06-01`, сортировка по звёздам) подтвердили hypit, rea-video, Easel и добавили [openfilm/openfilm](https://github.com/openfilm/openfilm), [jub0t/Concat](https://github.com/jub0t/Concat), [storytold/filmcraft](https://github.com/storytold/filmcraft), [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft).
- Awesome-списки дали: [gitroomhq/postiz-content-skills](https://github.com/gitroomhq/postiz-content-skills), [cclank/lanshu-create-ai-presenter-video](https://github.com/cclank/lanshu-create-ai-presenter-video), [heygen-com/skills](https://github.com/heygen-com/skills) (все три из [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills)); [gitroomhq/postiz-agent](https://github.com/gitroomhq/postiz-agent) и [dreammis/social-auto-upload](https://github.com/dreammis/social-auto-upload) (из [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills)).
- Якоря и соседи: поиск не вернул [remotion-dev/remotion](https://github.com/remotion-dev/remotion), [remotion-dev/skills](https://github.com/remotion-dev/skills), [gitroomhq/postiz-app](https://github.com/gitroomhq/postiz-app), [instaloader/instaloader](https://github.com/instaloader/instaloader), [browser-use/video-use](https://github.com/browser-use/video-use), [MeiGen-AI/InfiniteTalk](https://github.com/MeiGen-AI/InfiniteTalk), [resemble-ai/chatterbox](https://github.com/resemble-ai/chatterbox), [m-bain/whisperX](https://github.com/m-bain/whisperX), [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp). Их дал список якорей. [bradautomates/claude-video](https://github.com/bradautomates/claude-video) нашёлся только как сосед: его упоминает README [Hainrixz/matriz-viralidad](https://github.com/Hainrixz/matriz-viralidad) («skill watch»).
- Три якоря переехали: `SamurAIGPT/AI-Youtube-Shorts-Generator` теперь [Anil-matcha/AI-Youtube-Shorts-Generator](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator), `AIDC-AI/Pixelle-Video` теперь [ATH-MaaS/Pixelle-Video](https://github.com/ATH-MaaS/Pixelle-Video), `calesthio/OpenMontage` теперь [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage).

### Inferences
- Поиск GitHub по ключевым словам плохо находит большие проекты, у которых в описании нет слов reels или instagram. Для таких работает только topic или прямое имя.
- Запросы про субтитры («tiktok captions», «animated captions») и про поиск похожих аккаунтов вернули почти пусто. Субтитры закрыты внутри Remotion, HyperFrames, hypit и video-use. Готового открытого инструмента для автопоиска аккаунтов по нише я не нашёл.

### Gaps
- Историю звёзд по датам посчитать не удалось: `repos/{repo}/stargazers` отдаёт 404 для этого токена, GraphQL `stargazers` возвращает пусто. Рост оценён по дате создания и по одному стороннему снимку (см. раздел 3).
- Веб-поиск не выполнялся. Репозитории, которых нет в поиске GitHub и в прочитанных списках, могли остаться ненайденными.

## 1. End-to-end репозитории

### Takeaway
Живых end-to-end проектов много, но почти все делают faceless-ролики из стоков или из нарезки длинных видео и не публикуют в Instagram. Для отеля их стоит читать ради архитектуры, а не ставить как зависимость. Ближе всего к нашему заданию маленький [gitroomhq/postiz-content-skills](https://github.com/gitroomhq/postiz-content-skills): сценарий, b-roll, ведущий-двойник, монтаж, подписи, расписание.

### Cited Findings
- [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo): 147 214 звёзд, push 2026-12-01, MIT, релиз v1.3.11 от 2026-11-23. По README: тема или ключевые слова, дальше сценарий через LLM, материал из Pexels, Pixabay, Coverr или свои локальные фото и видео, озвучка (Edge TTS бесплатно, ElevenLabs, Chatterbox, Kokoro, VoxCPM с клоном голоса по образцу), субтитры по таймкодам TTS или локальным Whisper, форматы 9:16, 16:9, 1:1. Есть режимы «AI Agent, WebUI, API и CLI». Упоминаний публикации в Instagram в README я не нашёл.
- [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage): 85 017 звёзд, push 2026-12-01, AGPL-3.0, релизов нет. По README: агент ведёт ролик по одному из пайплайнов из `pipeline_defs/`, рендер выбирается между Remotion и HyperFrames, бесплатный путь: Piper TTS плюс стоки (Pexels, Pixabay, Unsplash) и открытые архивы (Archive.org, NASA, Wikimedia). Может стартовать от ссылки на «YouTube video, Short, Reel, TikTok, or local clip». Публикации нет.
- [ATH-MaaS/Pixelle-Video](https://github.com/ATH-MaaS/Pixelle-Video): 30 671 звезда, push 2026-06-14, Apache-2.0, последний релиз v0.1.15 от 2026-01-27, 150 открытых issues. По README: ComfyUI или RunningHub, Edge-TTS и Index-TTS, с 2026-01-14 есть пайплайн «数字人口播» (говорящий цифровой человек). Почти полгода без push.
- [gyoridavid/short-video-maker](https://github.com/gyoridavid/short-video-maker): 1 535 звёзд, MIT, архив. README начинается с «This repository is archived, feel free to fork it!». Архитектура: TTS, автосубтитры, фоновые видео, музыка, сервер с MCP и REST, примеры n8n.
- [RayVentura/ShortGPT](https://github.com/RayVentura/ShortGPT): 8 235 звёзд, последний push 2025-02-10, MIT. Заброшен.
- [eddieoz/reels-clips-automator](https://github.com/eddieoz/reels-clips-automator): 237 звёзд, последний push 2023-09-23. Мёртв.
- [Anil-matcha/AI-Youtube-Shorts-Generator](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator): 6 680 звёзд, push 2026-11-30, MIT, 41 коммит. Это нарезка длинных видео в шортсы («alternative to Opus Clip»), а не создание с нуля.
- [mutonby/openshorts](https://github.com/mutonby/openshorts): 10 177 звёзд, push 2026-12-02, MIT. По README три инструмента: Clip Generator, AI Shorts (UGC с AI-актёрами), YouTube Studio. Свои ключи Gemini, ElevenLabs, fal.ai. Автопостинг в self-host версии: «With your own Upload-Post account».
- [linyqh/NarratoAI](https://github.com/linyqh/NarratoAI): 12 001 звезда, push 2026-10-24, MIT. Закадровый пересказ и автомонтаж готовых фильмов и сериалов. К нашему заданию не относится.
- [FujiwaraChoki/MoneyPrinterV2](https://github.com/FujiwaraChoki/MoneyPrinterV2): 32 652 звезды, push 2026-09-15, AGPL-3.0, релизов нет.
- [gitroomhq/postiz-content-skills](https://github.com/gitroomhq/postiz-content-skills): 91 звезда, создан и запушен 2026-11-24, MIT, 1 коммит, автор указан как основатель Postiz. Skill `/video-shorts` по README: «Script (gate), b-roll (gate), HeyGen presenter, Remotion split screens, ffmpeg edit, captions, ElevenLabs music, SEO description, final review (gate), then Postiz scheduling at your next free slot». Цена ролика по README: «~8 stills + ~8 Seedance clips (about $16) + HeyGen credits for ~30 s + one ElevenLabs track».
- [digitalsamba/agent-video-toolkit](https://github.com/digitalsamba/agent-video-toolkit) (бывший claude-code-video-toolkit): 2 931 звезда, push 2026-12-01, MIT, релиз v0.31.0 от 2026-11-29. По README: skills для Remotion, озвучка (ElevenLabs, Qwen3-TTS), подписи, вертикальные версии, публикация на YouTube. Открытые модели запускаются на своём облачном GPU (Modal или RunPod), 90-секундный ролик о самом тулките стоил «$0.33, measured».
- [ZJU-REAL/Easel](https://github.com/ZJU-REAL/Easel): 5 071 звезда, создан 2026-08-28, push 2026-11-29, Apache-2.0. Агент для соцсетей с пятью шагами: находка трендов, план, создание, публикация, разбор результатов. Публикует в десять площадок (小红书, 抖音, 快手, 知乎, B 站, 微信视频号, 微信公众号, X, 掘金, 今日头条) через Playwright под залогиненным аккаунтом. Instagram в списке нет.
- [darkzOGx/youtube-automation-agent](https://github.com/darkzOGx/youtube-automation-agent): 5 473 звезды, push 2026-11-29, MIT. Только YouTube: outlier-темы, сценарий, озвучка, сборка MP4 через FFmpeg, стоки Pexels и Pixabay.
- [alsk1992/instagram-ai-agent](https://github.com/alsk1992/instagram-ai-agent): 83 звезды, push 2026-04-21, MIT. Единственный найденный автономный агент именно для Instagram. Работает через логин и пароль или cookie jar. README прямо описывает цену такого пути: «Fresh u/p from a datacenter IP triggers `challenge_required` ... almost every time in 2026», нужен резидентный или мобильный прокси и прогрев («waits ~7 days before posting, then slowly increases activity over 14 days»).

### Inferences
- Переиспользовать код из больших end-to-end проектов для отеля невыгодно: они заточены под стоки и закадровый голос, а отелю нужны свои съёмки и человек в кадре. Полезны их идеи: стадии конвейера как файлы на диске (OpenMontage), контрольные точки перед платными шагами (postiz-content-skills), субтитры от таймкодов TTS (MoneyPrinterTurbo).
- MoneyPrinterTurbo годится как готовая зависимость ровно для одного типа ролика: нарезка своих клипов отеля под закадровый текст.
- Ни один большой end-to-end проект не закрывает публикацию в Instagram официальным API. Этот шаг в любом случае свой.

### Gaps
- Качество выходных роликов не проверял: код не запускал по условиям задания. Оценки качества выше сделаны только по README.
- Не проверено, умеет ли MoneyPrinterTurbo публиковать куда-либо: в прочитанной части README этого нет.

## 2. Компоненты по этапам

### Takeaway
Для каждого этапа есть живой открытый компонент, кроме двух: автопоиск аккаунтов по нише и безопасное чтение чужих Reels. Сбор данных без бан-риска идёт либо через официальный Graph API, либо через платные скрейпинг-сервисы. Библиотеки на приватном API сами предупреждают о блокировках.

### Cited Findings

Сбор данных и поиск аккаунтов
- [instaloader/instaloader](https://github.com/instaloader/instaloader): 14 046 звёзд, push 2026-12-01, MIT, релиз v4.16.1 от 2026-11-29. Скачивает посты, reels и метаданные. В [docs/troubleshooting.rst](https://github.com/instaloader/instaloader/blob/master/docs/troubleshooting.rst) есть раздел «429 Too Many Requests» и фраза про «significantly stricter limits for anonymous access».
- [subzeroid/instagrapi](https://github.com/subzeroid/instagrapi): 7 221 звезда, push 2026-12-01, релиз 3.2.24 от 2026-11-30, лицензию API не распознал (NOASSERTION). README: «Private API automation is fragile in production because account trust, proxies, device state, challenges, and rate limits can change independently of the library» и «For account-owned business workflows, prefer official Instagram APIs where they cover your use case». В начале README сказано, что прежняя Telegram-группа проекта «has been restricted by Meta». Гайд [best-practices.md](https://github.com/subzeroid/instagrapi/blob/master/docs/usage-guide/best-practices.md) требует один стабильный прокси на аккаунт, прогрев и задержки.
- [apify/apify-mcp-server](https://github.com/apify/apify-mcp-server): 18 896 звёзд, push 2026-12-02, MIT. MCP-сервер к акторам Apify. Через Apify работают [disit-tech/viral-scout](https://github.com/disit-tech/viral-scout), [Hainrixz/matriz-viralidad](https://github.com/Hainrixz/matriz-viralidad) и [EvgenyPantela/ReelsFinder](https://github.com/EvgenyPantela/ReelsFinder) (актор `instagram-reel-scraper`).
- [everyinfra/everyinfra-agent-plugins](https://github.com/everyinfra/everyinfra-agent-plugins): 1 133 звезды, создан 2026-09-01, Apache-2.0. MCP и плагин к платному API скрейпинга (TikTok, Instagram и другие).
- [adelaidasofia/instagram-mcp](https://github.com/adelaidasofia/instagram-mcp): 22 звезды, MIT. Официальный Graph API. В списке инструментов есть «`business_discovery` (read any public Professional account by username)», `search_hashtag`, `get_hashtag_media`. Это легальный путь чтения чужих бизнес-аккаунтов.
- [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp): 212 315 звёзд, push 2026-12-02, Unlicense. Скачивание видео по ссылке.
- Готового открытого инструмента «найди похожие аккаунты по нише» поиск не дал: запросы `instagram similar accounts discovery` и `influencer discovery instagram open source` вернули 0 результатов ([поиск GitHub](https://github.com/search?q=instagram+similar+accounts+discovery&type=repositories)).

Outlier и анализ вирусности
- [ScrapeCreators/social-media-research-skills](https://github.com/ScrapeCreators/social-media-research-skills): 8 577 звёзд, создан 2026-06-06, push 2026-08-26, MIT, 7 коммитов. Нужен платный ключ `SCRAPECREATORS_API_KEY`. Формула в [outlier-post-finder/SKILL.md](https://github.com/ScrapeCreators/social-media-research-skills/blob/main/skills/outlier-post-finder/SKILL.md): брать минимум 20 постов, базу считать медианой («Use median instead of mean»), `view_lift = post_views / median_views`, пороги «Huge outlier: 5x+ baseline», «Strong outlier: 2x-5x», «Mild outlier: 1.5x-2x», площадки не смешивать.
- [w-avw/instagram-viral-reels-research-claude-skill](https://github.com/w-avw/instagram-viral-reels-research-claude-skill): 18 звёзд, MIT, 2 коммита. Два порога: «at least 700,000 views» и «at least 5x the followers». Дальше скачивает MP4, смотрит 6 кадров, транскрибирует faster-whisper и пишет карточку: дословный сценарий, формула, версия под бренд, подпись. Платных сервисов нет, Instagram читается через сессию пользователя.
- [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill): 11 165 звёзд, создан и запушен 2026-09-13, MIT, 2 коммита. 13 skills: `/ig-reel` (26 формул хуков в `hooks.json`, оценщик `hookscore.py`), `/ig-viral` (ранжирует «by multiple over each account's own median», скрипт `swipe.py`), `/ig-audit`. README: «These skills do not post to Instagram» и «`/ig-viral` reads, it does not scrape». Автор сам пишет, что регулярные выражения формул распознали только «8%» реальных хуков.
- [disit-tech/viral-scout](https://github.com/disit-tech/viral-scout): 7 звёзд, создан 2026-11-03, push 2026-12-02, MIT, 159 коммитов. YAML-профиль на бизнес, отчёт в Markdown и JSON. Правило: «Each post is compared with its creator's median post (or follower count). 3× or more is an outlier». Источники: Apify, YouTube API, хэштеги Instagram через Graph API. Локальный Whisper, кадры для чтения текста на экране, алерты в Telegram, дашборд, лимит расходов `APIFY_MAX_USD_PER_RUN` (по умолчанию 0,50 $).
- [Hainrixz/matriz-viralidad](https://github.com/Hainrixz/matriz-viralidad): 19 звёзд, MIT. Агент в Claude Code: берёт видео через Apify, считает медиану аккаунта (порог 1,5x), смотрит каждое видео, сводит в матрицу из 10 колонок и пишет пять сценариев.

Разбор видео
- [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video): 15 552 звезды, создан 2026-10-29, push 2026-12-02, Apache-2.0, релиз v0.1.0 от 2026-11-11. Режет видео на шоты, делит звук на голос, музыку и эффекты, для каждого шота решает: снято, сгенерировано или собрано кодом. Выдаёт `report.html` и `VIDEO.md`. Без ключей работает офлайн. По собственным замерам авторов границы шотов: «95% recall and 94% precision» на девяти размеченных клипах. README: «rea-video doesn't render a video».
- [bradautomates/claude-video](https://github.com/bradautomates/claude-video): 22 442 звезды, создан 2026-04-24, push 2026-09-25, MIT. Skill `/watch`: «a URL or local file becomes timestamped frames and a transcript».
- [m-bain/whisperX](https://github.com/m-bain/whisperX): 26 401 звезда, push 2026-11-21, BSD-2-Clause. Транскрипт с таймингами по словам. Его использует hypit для субтитров («WhisperX word alignment», [README hypit](https://github.com/hypit-ai/hypit)).
- [Breakthrough/PySceneDetect](https://github.com/Breakthrough/PySceneDetect): 5 724 звезды, push 2026-12-02, BSD-3-Clause. Поиск склеек.
- [guimatheus92/mcp-video-analyzer](https://github.com/guimatheus92/mcp-video-analyzer): 137 звёзд, push 2026-11-30, MIT. MCP-сервер разбора видео по ссылке, в описании указаны YouTube, Instagram, TikTok.

Рендер и монтаж
- [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes): 94 444 звезды, создан 2026-03-10, push 2026-12-02, Apache-2.0, релиз v0.10.9 от 2026-12-02. Подробно в разделе 4.
- [remotion-dev/remotion](https://github.com/remotion-dev/remotion): 77 196 звёзд, push 2026-12-02, релиз v4.0.548 от 2026-11-30. Лицензия своя ([LICENSE.md](https://github.com/remotion-dev/remotion/blob/main/LICENSE.md)): бесплатно для физлиц, некоммерческих организаций и компаний «with up to 3 employees», остальным нужна Company License.
- [browser-use/video-use](https://github.com/browser-use/video-use): 31 840 звёзд, создан 2026-04-12, push 2026-10-08, MIT, 23 коммита. Монтаж отснятого материала из папки: вырезает слова-паразиты и паузы, цветокор, фейды 30 мс, вжигает субтитры, делает оверлеи через HyperFrames, Remotion, Manim или PIL, проверяет результат на каждой склейке. Нужен ключ ElevenLabs.
- [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill): 13 552 звезды, создан 2026-09-03, push 2026-12-02, MIT, релиз v4.39.0. По описанию: 41 инструмент FFmpeg с машинным контрактом и MCP-сервером.
- [kurbaitaev/ghost-editor](https://github.com/kurbaitaev/ghost-editor): 1 032 звезды, создан 2026-09-24, MIT. Skill для Claude Code: сырой дубль говорящей головы превращает в reel, 19 стилей, рендер на Mac.
- [Zulko/moviepy](https://github.com/Zulko/moviepy): 15 250 звёзд, push 2026-08-26, MIT. [WyattBlue/auto-editor](https://github.com/WyattBlue/auto-editor): 6 264 звезды, push 2026-11-30, Unlicense.

Субтитры
- В [remotion-dev/skills](https://github.com/remotion-dev/skills) есть skill `/remotion-captions` с файлами `transcribe-captions.md`, `display-captions.md`, `import-srt-captions.md`. Шаблон [remotion-dev/template-tiktok](https://github.com/remotion-dev/template-tiktok) (310 звёзд, push 2026-11-24): «Generate TikTok-style captions with Whisper.cpp».
- В HyperFrames субтитры входят в основной skill и каталог блоков ([README](https://github.com/heygen-com/hyperframes)). Отдельные репозитории про субтитры поиск почти не дал: лучший результат [nicolaigaina/ai-video-captions](https://github.com/nicolaigaina/ai-video-captions), 77 звёзд.

Аватар и липсинк
- [MeiGen-AI/InfiniteTalk](https://github.com/MeiGen-AI/InfiniteTalk): 8 510 звёзд, push 2026-05-22, модели под Apache-2.0, релизов нет, 168 открытых issues. Говорящее видео без лимита длины, режимы video-to-video и image-to-video. В README та же команда анонсирует «LongCat-Video-Avatar-1.5» от 21 мая 2026: [meituan-longcat/LongCat-Video](https://github.com/meituan-longcat/LongCat-Video) (9 836 звёзд, push 2026-11-15, MIT).
- [bytedance/LatentSync](https://github.com/bytedance/LatentSync): 6 366 звёзд, последний push 2025-06-20, Apache-2.0, 215 открытых issues. 17 месяцев без изменений.
- [TMElyralab/MuseTalk](https://github.com/TMElyralab/MuseTalk): 7 109 звёзд, push 2026-11-30, MIT.
- [duixcom/Duix-Avatar](https://github.com/duixcom/Duix-Avatar): 16 530 звёзд, push 2026-04-21, лицензия своя (API не распознал), 411 открытых issues. Офлайн-клон внешности и голоса, Windows и Ubuntu 22.04, Docker.
- [lipku/LiveTalking](https://github.com/lipku/LiveTalking): 11 626 звёзд, push 2026-12-02, Apache-2.0. Цифровой человек в реальном времени, для стримов.
- Skills поверх платных провайдеров: [heygen-com/skills](https://github.com/heygen-com/skills) (581 звезда, push 2026-07-14, MIT, нужен ключ HeyGen), [cclank/lanshu-create-ai-presenter-video](https://github.com/cclank/lanshu-create-ai-presenter-video) (3 099 звёзд, push 2026-11-26, MIT: один разрешённый портрет, липсинк, синхронные подписи, 9:16 1080×1920, агент подтверждает «image rights, adult status, upload approval, and any voice-cloning authorization»), [Upload-Post/avatar-mix](https://github.com/Upload-Post/avatar-mix) (142 звезды: аватар HeyGen плюс фоны HyperFrames).

TTS и клон голоса
- [resemble-ai/chatterbox](https://github.com/resemble-ai/chatterbox): 28 347 звёзд, push 2026-11-04, MIT. В README: «The code stays public as an archive under the MIT license, with no support, updates, or paid tier». Актуальная модель по README: Chatterbox Multilingual V3.
- [OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM): 43 482 звезды, push 2026-11-09, Apache-2.0, релиз 2.0.3 от 2026-05-11.
- [k2-fsa/OmniVoice](https://github.com/k2-fsa/OmniVoice): 17 657 звёзд, создан 2026-03-31, push 2026-11-23, Apache-2.0.
- [QwenLM/Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS): 14 823 звезды, push 2026-03-17, Apache-2.0.
- [index-tts/index-tts](https://github.com/index-tts/index-tts): 25 385 звёзд, push 2026-09-29. Лицензия: «bilibili Model Use License Agreement».
- [SWivid/F5-TTS](https://github.com/SWivid/F5-TTS): 15 710 звёзд, push 2026-11-26. README: «Our code is released under MIT License. The pre-trained models are licensed under the CC-BY-NC license».
- [bilibili/GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS): 64 365 звёзд, push 2026-11-11, MIT. [jamiepine/voicebox](https://github.com/jamiepine/voicebox): 61 679 звёзд, MIT. [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio): 121 631 звезда, создан 2026-04-09, AGPL-3.0.
- [rany2/edge-tts](https://github.com/rany2/edge-tts): 12 697 звёзд, push 2026-12-01. Бесплатные голоса Microsoft Edge без клонирования.

Публикация и расписание
- [gitroomhq/postiz-app](https://github.com/gitroomhq/postiz-app): 42 867 звёзд, push 2026-12-02, AGPL-3.0, релиз v2.26.1 от 2026-12-01. В коде есть два провайдера Instagram: `instagram.provider.ts` и `instagram.standalone.provider.ts` ([поиск по коду](https://github.com/gitroomhq/postiz-app/tree/main/libraries/nestjs-libraries/src/integrations/social)). README про self-host: «You create your own developer apps on each platform and go through their approval (Meta, YouTube, TikTok can take weeks)». Есть публичный API, MCP и CLI [gitroomhq/postiz-agent](https://github.com/gitroomhq/postiz-agent) (603 звезды, push 2026-11-18).
- [trypostit/trypost](https://github.com/trypostit/trypost): 1 601 звезда, создан 2026-01-17, push 2026-12-02, AGPL-3.0. Планировщик с MCP (80+ инструментов) и REST API, «published natively through each network's official API», Instagram в списке.
- [brightbeanxyz/brightbean-studio](https://github.com/brightbeanxyz/brightbean-studio): 2 699 звёзд, AGPL-3.0. [inovector/mixpost](https://github.com/inovector/mixpost): 3 976 звёзд, push 2026-03-16, MIT.
- Тонкие обёртки над Graph API: [adelaidasofia/instagram-mcp](https://github.com/adelaidasofia/instagram-mcp) (`publish_reel`, `publishing_limit` «remaining 24h quota», контейнеры видео обрабатываются асинхронно, сервер их опрашивает; нужен Professional-аккаунт и долгоживущий токен с `instagram_content_publish`), [mikusnuz/meta-mcp](https://github.com/mikusnuz/meta-mcp) (38 звёзд, Graph API v26.0, 57 инструментов), [jlbadano/ig-mcp](https://github.com/jlbadano/ig-mcp) (210 звёзд, последний push 2026-02-09).
- Образец от Meta: [fbsamples/reels_publishing_apis](https://github.com/fbsamples/reels_publishing_apis) (79 звёзд, push 2026-10-31, пример приложения «Instagram Reels Publishing API Sample App», лицензия Meta Platform Policy).
- [dreammis/social-auto-upload](https://github.com/dreammis/social-auto-upload): 17 187 звёзд, push 2026-11-27, MIT. В таблице площадок есть Instagram («支持 Reels、单图与轮播»). Способ загрузки в Instagram я не читал в коде: не проверено. Для TikTok README указывает «Chrome 版实现», то есть браузер.
- Агрегаторы-сервисы с открытыми клиентами: [Upload-Post/n8n-nodes-upload-post](https://github.com/Upload-Post/n8n-nodes-upload-post), [taisly/agent](https://github.com/taisly/agent) (211 звёзд), [publora/skills](https://github.com/publora/skills) (76 звёзд). Сам сервис закрытый и платный.

Оркестрация и шаблоны n8n
- [n8n-io/n8n](https://github.com/n8n-io/n8n): 212 829 звёзд, push 2026-12-02, лицензия fair-code (API: NOASSERTION).
- [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows): 57 360 звёзд, push 2026-06-24, MIT. Свалка воркфлоу без отбора. [enescingoz/awesome-n8n-templates](https://github.com/enescingoz/awesome-n8n-templates): 26 668 звёзд, push 2026-09-12. По Instagram и видео там единичные шаблоны: «Upload to Instagram and Tiktok from Google Drive», «Publish one video natively to TikTok Instagram and YouTube with PostWire», «Generate Instagram Content from Top Trends with AI Image Generation».
- Запрос `n8n reels instagram workflow` вернул 27 репозиториев, лучший имеет 40 звёзд: [Peter-SB/n8n-ai-instagram-scraper](https://github.com/Peter-SB/n8n-ai-instagram-scraper). Узлы публикации: [ralphcrisostomo/n8n-nodes-meta-publisher](https://github.com/ralphcrisostomo/n8n-nodes-meta-publisher) (23 звезды), [bugraskl/n8n-instagram-reels-publisher](https://github.com/bugraskl/n8n-instagram-reels-publisher) (1 звезда).

Skills, плагины и MCP для Claude Code
- Каталог: [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills) (3 225 звёзд, создан 2026-09-27). Разделы: Frameworks & toolkits (104 репозитория), Promo & demos (110), Explainers (103), Editing (70), Shorts & social (81), Avatars (9), Scripts & learning (10).
- Тест из этого каталога от 2026-10-11: 16 skills делали один и тот же 15-секундный ролик в Claude Code. «All 16 rendered a film that passed all four checks ... and so did Claude Code with no skill, in 4.4 minutes». Время: от 2,0 до 23,5 минуты. По таблице: remotion-dev/skills 4,5 мин, hypit 6,5 мин, OpenMontage 8,6 мин, hyperframes 23,5 мин.
- [anthropics/skills](https://github.com/anthropics/skills): 203 463 звезды. [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills): 80 834 звезды, в нём есть «Instagram Automation» и «TikTok Automation». [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills): 37 718 звёзд. [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers): 98 728 звёзд.
- [sergebulaev/instagram-skills](https://github.com/sergebulaev/instagram-skills): 988 звёзд, создан 2026-07-02, push 2026-12-02, MIT. Подписи, карусели, хуки, хэштеги.

### Inferences
- Формулу outlier писать самому: это десять строк кода. Из открытых skills стоит взять два правила вместе: отношение к медиане аккаунта (ScrapeCreators, viral-scout, instagram-agent-skill) и отношение просмотров к подписчикам с нижним порогом просмотров (w-avw). Для ниши отеля порог 700 000 просмотров слишком высок, его надо снижать.
- Для публикации без бана подходит только официальный Graph API (свой вызов или через Postiz). Все найденные пути через приватный API, cookies или браузер сами описывают прогрев, прокси и блокировки.
- Для ролика с двойником в срок нескольких дней открытые модели липсинка рискованны: InfiniteTalk и LatentSync не обновляются, им нужен GPU. Открытые skills поверх HeyGen (postiz-content-skills, heygen-com/skills) короче. Выбор провайдера должны подтвердить исследователи вендоров.
- Тест 2026-10-11 говорит, что для простого моушн-ролика Claude Code справляется и без skills. Значит, skill нужен ради стиля и готовых блоков, а не ради самой возможности.

### Gaps
- Возвращает ли `business_discovery` число просмотров чужих Reels, не проверено. От этого зависит, хватит ли официального API для поиска вирусных роликов.
- Требования InfiniteTalk, MuseTalk и LongCat-Video-Avatar к видеопамяти и время рендера 30 секунд не проверены.
- Качество клона голоса на английском у Chatterbox V3, VoxCPM2 и OmniVoice не сравнивал: моделей не запускал.
- Содержимое Zie619/n8n-workflows и nusquama/n8nworkflows.xyz на тему reels не просматривал.

## 3. Что появилось или выросло в июне-декабре 2026

### Takeaway
Главный сдвиг второй половины 2026: видео собирают кодом (HTML или React), а управляет сборкой агент. Появились инструменты «разбери чужой ролик и пересобери под себя» (hypit, rea-video, OpenMotion) и пачка skills для outlier-анализа. Новых открытых моделей аватара с большим числом звёзд за этот период поиск не показал.

### Cited Findings
- Созданы после 2026-06-01 (звёзды на 02.12.2026):
  - [hypit-ai/hypit](https://github.com/hypit-ai/hypit): создан 2026-07-29, 32 109 звёзд.
  - [jub0t/Concat](https://github.com/jub0t/Concat): создан 2026-08-25, 24 062 звезды, AGPL-3.0, «open-source CapCut & Edits alternative».
  - [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft): создан 2026-07-19, 24 170 звёзд, Apache-2.0, промо-ролики на Remotion.
  - [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar): создан 2026-09-26, 23 950 звёзд.
  - [latent-spaces/brag](https://github.com/latent-spaces/brag): создан 2026-06-16, 23 121 звезда, MIT.
  - [storytold/filmcraft](https://github.com/storytold/filmcraft): создан 2026-09-30, 19 369 звёзд, Apache-2.0, видеоредактор на Rust.
  - [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video): создан 2026-10-29, 15 552 звезды.
  - [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill): создан 2026-09-03, 13 552 звезды.
  - [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill): создан 2026-09-13, 11 165 звёзд.
  - [openfilm/openfilm](https://github.com/openfilm/openfilm): создан 2026-10-04, 10 131 звезда, MIT.
  - [kaomei/stickman-video-director](https://github.com/kaomei/stickman-video-director): создан 2026-08-03, 9 567 звёзд, MIT.
  - [ScrapeCreators/social-media-research-skills](https://github.com/ScrapeCreators/social-media-research-skills): создан 2026-06-06, 8 577 звёзд.
  - [mromidev/claude-animated-shorts](https://github.com/mromidev/claude-animated-shorts): создан 2026-11-01, 5 921 звезда, 2 коммита.
  - [ZJU-REAL/Easel](https://github.com/ZJU-REAL/Easel): создан 2026-08-28, 5 071 звезда.
  - [3441293738/creatorhub](https://github.com/3441293738/creatorhub): создан 2026-07-03, 4 393 звезды, мониторинг и сбор контента с китайских площадок и TikTok.
  - [cclank/lanshu-create-ai-presenter-video](https://github.com/cclank/lanshu-create-ai-presenter-video): создан 2026-08-20, 3 099 звёзд.
  - [andyhuo520/digital-human-koubo](https://github.com/andyhuo520/digital-human-koubo): создан 2026-10-26, 2 301 звезда, 7 коммитов.
- [nexu-io/openmotion](https://github.com/nexu-io/openmotion) создан 2026-05-11, но первый релиз v0.1.0 вышел 2026-11-17, v0.2.1 вышел 2026-11-21 ([releases](https://github.com/nexu-io/openmotion/releases)). Сейчас 18 266 звёзд.
- Рост старых проектов между 2026-10-11 и 2026-12-02. Первая цифра из таблицы теста в [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills), вторая из API: hyperframes 60 291 → 94 444, OpenMontage 64 239 → 85 017, hypit 20 799 → 32 109, remotion-dev/skills 5 005 → 8 602, claude-code-video-toolkit (теперь agent-video-toolkit) 2 198 → 2 931.
- Созданы в первой половине 2026 и сейчас в числе самых крупных: [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) (2026-03-10), [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) (2026-03-29), [browser-use/video-use](https://github.com/browser-use/video-use) (2026-04-12), [bradautomates/claude-video](https://github.com/bradautomates/claude-video) (2026-04-24), [remotion-dev/skills](https://github.com/remotion-dev/skills) (2026-01-19).
- Аватары: запрос `avatar lip-sync created:>2026-06-01` вернул максимум 204 звезды, `talking avatar created:>2026-06-01` максимум 291 ([поиск GitHub](https://github.com/search?q=talking+avatar+created%3A%3E2026-06-01&type=repositories&s=stars)). Крупных новых открытых моделей говорящего аватара за период поиск не показал.
- Поддельные репозитории под известные бренды: в выдаче есть созданные 2026-11-28 «для Windows» клоны с 289-293 звёздами, например [long-craft-data/opus-clip-pro-2026](https://github.com/long-craft-data/opus-clip-pro-2026), [Sync-north/vidnoz-ai-pro](https://github.com/Sync-north/vidnoz-ai-pro), [tolgarogers391/veed-ai-pro](https://github.com/tolgarogers391/veed-ai-pro).

### Inferences
- Одинаковые 289-293 звезды и одна дата создания у «Windows»-клонов похожи на накрутку и на приманку с вредоносной загрузкой. Ничего оттуда не качать. Это предположение, содержимое не проверял.
- Репозитории с тысячами звёзд, 1-2 коммитами и push в день создания (instagram-agent-skill, claude-animated-shorts, youtube-agent-skill) это наборы промптов с вирусным продвижением. Звёзды там говорят об охвате автора, а не о зрелости кода.

### Gaps
- Сколько звёзд было у каждого проекта на 2026-06-01, не установлено: API звёзд по датам недоступен. Дата снимка в таблице каталога взята как 2026-10-11 по тексту над таблицей. Если таблицу обновляли позже, прирост занижен.
- Подлинность звёзд у крупных проектов (MoneyPrinterTurbo 147 214, VoiceStudio 121 631) не проверял.

## 4. Точечные проверки

### Takeaway
OpenMotion найден и совпадает с описанием из поста: Apache-2.0, «300+ Motion.md guides», «22 local agents». Он построен поверх HyperFrames. Зрелой открытой замены Sandcastles или Virlo нет: есть skills с формулами и несколько маленьких репозиториев.

### Cited Findings

OpenMotion
- Репозиторий: [nexu-io/openmotion](https://github.com/nexu-io/openmotion). 18 266 звёзд, 1 816 форков, создан 2026-05-11, push 2026-12-02, Apache-2.0, 936 коммитов, 53 открытых issues, последний релиз v0.2.1 от 2026-11-21.
- Описание: «The open-source Claude Motion & CapCut alternative». README: «Upload a reference video or paste a social video link to recreate it with your own brand kit and copy».
- Цифры из поста подтверждаются README: заголовок «300+ Motion.md guides for video recreation» и строка «22 local agents». Лицензия: «OpenMotion is licensed under Apache-2.0. Third-party code, templates, media and fonts retain their own licenses and attribution».
- Движок: в таблице зависимостей README стоит «Hyperframes: HTML-to-video composition, Studio and rendering foundations, pinned to 0.9.7». Рендер: «HTML render engine + Chromium -> FFmpeg / FFprobe».
- Подключение агента по умолчанию идёт через облако: «The Skill connects directly to the hosted Streamable HTTP `/mcp` endpoint via OAuth 2.1». Локальная установка названа «Legacy local source & npm installation (optional)».
- Публикации нет: в README OpusClip указан как «Product reference for distribution and external scheduling; no built-in connector».
- Озвучка в примерах: «Kokoro via fal.ai», платные модели подключаются своими ключами (BYOK).
- Коллизии имён не проверял отдельным поиском по слову openmotion: не проверено. Разработчик тот же, что у [nexu-io/open-design](https://github.com/nexu-io/open-design) (110 689 звёзд).

HyperFrames
- [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes): 94 444 звезды, 8 857 форков, 8 442 коммита, релиз v0.10.9 от 2026-12-02, Apache-2.0.
- README: «a free, open-source framework (Apache 2.0) for turning HTML, CSS, JavaScript, media and seekable animations into deterministic MP4 videos», «No React required», «Render locally or in Docker».
- Установка в агента: `npx skills add heygen-com/hyperframes`. «HyperFrames ships 9 skills». Среди них `/hyperframes-registry` («About 450 ready-made blocks and components»), `/media-use` (музыка, озвучка, аватар, транскрипты «with HeyGen or free local tools»), `/reverse-any-video` («Rebuilding any video file as an editable HyperFrames project ... checked frame by frame against the original»), `/remotion-to-hyperframes`.
- Сравнение с Remotion из README: «License: Apache 2.0» против «Source-available Remotion License», при этом у Remotion «mature cloud renderer».
- Платная часть: приложение Studio, «Pro ($25 a month)» с моделями HeyGen Video 1, Seedance 2.5 и другими.
- Соседи: [heygen-com/hyperframes-community-skills](https://github.com/heygen-com/hyperframes-community-skills) (315 звёзд), [KyaniteLabs/kinocut](https://github.com/KyaniteLabs/kinocut) (293 звезды, MCP для монтажа).

Remotion agent skills
- [remotion-dev/skills](https://github.com/remotion-dev/skills): 8 602 звезды, создан 2026-01-19, push 2026-11-30, 103 коммита, лицензия в API не указана.
- Установка: `npx remotion skills add`, `npx skills add remotion-dev/skills` или `gh skill install remotion-dev/skills`.
- Skills по README: `/remotion-best-practices`, `/remotion-create`, `/remotion-markup`, `/remotion-studio`, `/remotion-render`, `/remotion-maps`, `/remotion-elements`, `/remotion-captions`, `/remotion-saas`, `/remotion-license`.
- Сторонние: [haidrrrry/claude-remotion-skill](https://github.com/haidrrrry/claude-remotion-skill) (1 505 звёзд, 9 коммитов), [hassancs91/claude-faceless-shorts-creator](https://github.com/hassancs91/claude-faceless-shorts-creator) (420 звёзд), [Maartenlouis/remotion-ads](https://github.com/Maartenlouis/remotion-ads) (75 звёзд, Reels и карусели), [Remocn/remocn](https://github.com/Remocn/remocn) (2 070 звёзд, готовые анимации и переходы).

Открытый поиск вирусных Reels и замены Sandcastles и Virlo
- Запрос `sandcastles alternative` вернул 2 репозитория, по теме один: [mohanagsk/contentradar](https://github.com/mohanagsk/contentradar), 0 звёзд, последний push 2026-03-03.
- Запрос `sandcastles viral` добавил [aaronclashofclan1-lgtm/Outly](https://github.com/aaronclashofclan1-lgtm/Outly), 1 звезда.
- [EvgenyPantela/ReelsFinder](https://github.com/EvgenyPantela/ReelsFinder) («Reels Radar»): 5 звёзд, 128 коммитов, AGPL-3.0, последний push 2026-08-11. Self-hosted сервис: React плюс FastAPI и PostgreSQL, сбор через Apify `instagram-reel-scraper`, сценарии через OpenAI, Docker Compose.
- [disit-tech/viral-scout](https://github.com/disit-tech/viral-scout): 7 звёзд, описан в разделе 2. По функциям это самое близкое к Virlo из открытого.
- [MorningFlow/content-outlier](https://github.com/MorningFlow/content-outlier) (0 звёзд, 1 коммит), [jmanhype/viral-bench-local](https://github.com/jmanhype/viral-bench-local) (2 звезды), [bradford-marais/niche-outliers](https://github.com/bradford-marais/niche-outliers) (0 звёзд, Apify плюс Notion).
- Сам Virlo публикует тонкие клиенты к своему платному API: [Virlo-AI/Virlo-Agent-Plugin](https://github.com/Virlo-AI/Virlo-Agent-Plugin) (6 звёзд, push 2026-11-30, MIT), [Virlo-AI/social-media-skills](https://github.com/Virlo-AI/social-media-skills) (3 звезды).
- Для YouTube есть [pandich93/youtube-niche-finder](https://github.com/pandich93/youtube-niche-finder): 53 звезды, MIT, self-hosted, MCP и HTTP API.

### Inferences
- OpenMotion для скелета за несколько дней брать рано: первый релиз вышел две недели назад, основной путь требует облачной авторизации. Его шаблоны Motion.md полезны как справочник структур роликов.
- Раз OpenMotion построен на HyperFrames, а HyperFrames имеет собственный `/reverse-any-video`, базовым рендером логично брать HyperFrames или Remotion напрямую.
- Нишу Sandcastles и Virlo в open source закрывают не продукты, а skills с формулами плюс платный источник данных. Свой outlier-модуль проще написать, чем адаптировать чужой.

### Gaps
- Нет ли других репозиториев с именем OpenMotion, не проверял.
- Сколько из «300+» гайдов доступно офлайн в репозитории, а сколько только в онлайн-библиотеке, не проверено: README говорит «The online library brings reference videos and their motion guides».
- Работает ли `/reverse-any-video` на скачанных Reels с пережатием, не проверено.

## 5. Сводная таблица: топ-30

### Takeaway
Из 30 репозиториев зависимостью я бы брал 8-9, остальные читать ради идей или не трогать. Вердикт дан для скелета, который один инженер собирает за несколько дней.

### Cited Findings

Источник цифр: GitHub API, 02.12.2026 11:59 UTC. Ссылка в первом столбце ведёт на репозиторий.

| № | Репозиторий | Звёзды | Последний push | Лицензия | Этап | Что делает | Вердикт | Оговорки |
|---|---|---|---|---|---|---|---|---|
| 1 | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 94 444 | 2026-12-02 | Apache-2.0 | рендер | HTML в MP4, 9 skills, около 450 блоков, разбор чужого видео | зависимость | в тесте 2026-10-11 самый медленный (23,5 мин); аватар только через платный HeyGen |
| 2 | [remotion-dev/remotion](https://github.com/remotion-dev/remotion) | 77 196 | 2026-12-02 | Remotion License | рендер | React в видео, зрелый облачный рендер | зависимость (альтернатива № 1) | бесплатно физлицам и компаниям до 3 сотрудников, дальше платно |
| 3 | [remotion-dev/skills](https://github.com/remotion-dev/skills) | 8 602 | 2026-11-30 | не указана | skills | официальные skills Remotion, включая субтитры | зависимость вместе с № 2 | лицензия в репозитории не указана |
| 4 | [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 18 266 | 2026-12-02 | Apache-2.0 | пересборка по референсу | студия на HyperFrames 0.9.7, Motion.md, 300+ гайдов | идеи | первый релиз 2026-11-17; по умолчанию облачный MCP с OAuth; публикации нет |
| 5 | [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 32 109 | 2026-12-02 | своя (Hypit Open Source License) | клон формата | ролик разбирается в сценарий на языке SVML, рендер в Chromium, субтитры через WhisperX | идеи | лицензия нестандартная; примеры на платных моделях |
| 6 | [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) | 15 552 | 2026-12-02 | Apache-2.0 | разбор видео | покадровый разбор, VIDEO.md и report.html | зависимость или идеи | v0.1.0, создан 2026-10-29; точность по замерам авторов |
| 7 | [bradautomates/claude-video](https://github.com/bradautomates/claude-video) | 22 442 | 2026-09-25 | MIT | разбор видео | skill /watch: кадры с таймкодами и транскрипт | зависимость | 69 открытых issues; работа со ссылками Instagram не проверена |
| 8 | [m-bain/whisperX](https://github.com/m-bain/whisperX) | 26 401 | 2026-11-21 | BSD-2-Clause | транскрипт | тайминги по словам для субтитров и разбора | зависимость | скорость без GPU не проверена |
| 9 | [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) | 212 315 | 2026-12-02 | Unlicense | скачивание | качает видео по ссылке | зависимость | для Instagram могут понадобиться cookies: не проверено |
| 10 | [instaloader/instaloader](https://github.com/instaloader/instaloader) | 14 046 | 2026-12-01 | MIT | сбор данных | посты, reels, метаданные профилей | запасной вариант | жёсткие лимиты без логина (429); с логином риск для аккаунта |
| 11 | [subzeroid/instagrapi](https://github.com/subzeroid/instagrapi) | 7 221 | 2026-12-01 | не распознана | приватный API | чтение и публикация через приватный API | не брать для публикации | README сам советует официальный API; прокси, прогрев, блокировки |
| 12 | [apify/apify-mcp-server](https://github.com/apify/apify-mcp-server) | 18 896 | 2026-12-02 | MIT | сбор данных | MCP к акторам Apify | зависимость | платный сервис; акторы Instagram закрыты |
| 13 | [ScrapeCreators/social-media-research-skills](https://github.com/ScrapeCreators/social-media-research-skills) | 8 577 | 2026-08-26 | MIT | outlier | skills с формулой lift к медиане | идеи | 7 коммитов; нужен платный ключ |
| 14 | [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) | 11 165 | 2026-09-13 | MIT | хуки, outlier | 13 skills, 26 формул хуков, оценщик | идеи | 2 коммита, звёзды не показатель; не публикует и не собирает данные |
| 15 | [w-avw/instagram-viral-reels-research-claude-skill](https://github.com/w-avw/instagram-viral-reels-research-claude-skill) | 18 | 2026-08-19 | MIT | outlier и разбор | пороги 700k просмотров и 5x подписчиков, кадры, Whisper, карточка | идеи | читает Instagram через сессию пользователя |
| 16 | [disit-tech/viral-scout](https://github.com/disit-tech/viral-scout) | 7 | 2026-12-02 | MIT | outlier и студия | профиль бизнеса, 3x к медиане, Apify и Graph API, дашборд, лимиты расходов | изучить код | 7 звёзд, один автор, качество не проверено |
| 17 | [browser-use/video-use](https://github.com/browser-use/video-use) | 31 840 | 2026-10-08 | MIT | монтаж | чистит дубли, цветокор, субтитры, оверлеи, самопроверка | зависимость для роликов из съёмки | 23 коммита; нужен ключ ElevenLabs |
| 18 | [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | 13 552 | 2026-12-02 | MIT | монтаж | 41 инструмент FFmpeg и MCP | по желанию | README подробно не читал |
| 19 | [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | 147 214 | 2026-12-01 | MIT | end-to-end | тема, сценарий, стоки или свои файлы, TTS, субтитры, 9:16 | идеи; зависимость только для ролика из своих клипов | стоковый вид; публикации в Instagram не найдено |
| 20 | [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 85 017 | 2026-12-01 | AGPL-3.0 | end-to-end | агентные пайплайны, Remotion или HyperFrames | идеи | AGPL; релизов нет; публикации нет |
| 21 | [ATH-MaaS/Pixelle-Video](https://github.com/ATH-MaaS/Pixelle-Video) | 30 671 | 2026-06-14 | Apache-2.0 | end-to-end | ComfyUI, TTS, пайплайн цифрового человека | не брать | без push почти 6 месяцев, 150 issues |
| 22 | [gitroomhq/postiz-content-skills](https://github.com/gitroomhq/postiz-content-skills) | 91 | 2026-11-24 | MIT | end-to-end с двойником | сценарий, b-roll, HeyGen, Remotion, ffmpeg, Postiz | изучить первым | 1 коммит; платные HeyGen, Seedance (около 16 $ за ролик), ElevenLabs |
| 23 | [digitalsamba/agent-video-toolkit](https://github.com/digitalsamba/agent-video-toolkit) | 2 931 | 2026-12-01 | MIT | тулкит | Remotion, озвучка, подписи, вертикальные версии | идеи | модели на своём облачном GPU; Instagram нет |
| 24 | [MeiGen-AI/InfiniteTalk](https://github.com/MeiGen-AI/InfiniteTalk) | 8 510 | 2026-05-22 | Apache-2.0 | аватар | говорящее видео из видео или фото | только при наличии GPU и времени | без push с мая; 168 issues; требования не проверены |
| 25 | [bytedance/LatentSync](https://github.com/bytedance/LatentSync) | 6 366 | 2025-06-20 | Apache-2.0 | липсинк | липсинк поверх видео | не брать | без push 17 месяцев, 215 issues |
| 26 | [resemble-ai/chatterbox](https://github.com/resemble-ai/chatterbox) | 28 347 | 2026-11-04 | MIT | клон голоса | многоязычный TTS с клоном по образцу | кандидат | README: код оставлен как архив без поддержки |
| 27 | [OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM) | 43 482 | 2026-11-09 | Apache-2.0 | клон голоса | многоязычный TTS с клоном | кандидат | качество на английском не проверено |
| 28 | [gitroomhq/postiz-app](https://github.com/gitroomhq/postiz-app) | 42 867 | 2026-12-02 | AGPL-3.0 | публикация | планировщик с API, MCP и CLI, два провайдера Instagram | зависимость как отдельный сервис | AGPL; при self-host нужно своё приложение Meta и ревью |
| 29 | [adelaidasofia/instagram-mcp](https://github.com/adelaidasofia/instagram-mcp) | 22 | 2026-11-17 | MIT | публикация и чтение | Graph API: publish_reel, лимит публикаций, business_discovery | идеи или малая зависимость | 22 звезды; нужен Professional-аккаунт и токен |
| 30 | [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills) | 3 225 | 2026-12-02 | не распознана | каталог | сотни видео-skills по разделам и тест 16 из них | справочник | отбор делает модель по README, а не человек |

Второй эшелон (не вошли в 30): [gyoridavid/short-video-maker](https://github.com/gyoridavid/short-video-maker) (1 535, архив), [RayVentura/ShortGPT](https://github.com/RayVentura/ShortGPT) (8 235, заброшен с 2025-02-10), [mutonby/openshorts](https://github.com/mutonby/openshorts) (10 177, нарезка), [TMElyralab/MuseTalk](https://github.com/TMElyralab/MuseTalk) (7 109, MIT), [duixcom/Duix-Avatar](https://github.com/duixcom/Duix-Avatar) (16 530, своя лицензия), [index-tts/index-tts](https://github.com/index-tts/index-tts) (25 385, лицензия bilibili), [SWivid/F5-TTS](https://github.com/SWivid/F5-TTS) (15 710, модели CC-BY-NC), [trypostit/trypost](https://github.com/trypostit/trypost) (1 601, AGPL-3.0), [dreammis/social-auto-upload](https://github.com/dreammis/social-auto-upload) (17 187, MIT), [n8n-io/n8n](https://github.com/n8n-io/n8n) (212 829, fair-code), [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows) (57 360), [ZJU-REAL/Easel](https://github.com/ZJU-REAL/Easel) (5 071, Apache-2.0), [heygen-com/skills](https://github.com/heygen-com/skills) (581, MIT), [cclank/lanshu-create-ai-presenter-video](https://github.com/cclank/lanshu-create-ai-presenter-video) (3 099, MIT).

### Inferences
- Столбец «Вердикт» это моя оценка по README и метаданным, код не запускался.

### Gaps
- Лицензии с пометкой «не распознана» или «своя» надо прочитать в файле LICENSE перед использованием: instagrapi, hypit, Duix-Avatar, awesome-claude-video-skills.

## 6. Итог: что брать, что не брать, открытые вопросы

### Takeaway
Скелет собирается из 7 открытых вещей плюс свой код для outlier-формулы и вызова Graph API. Из мира open source не стоит тащить приватный API Instagram, тяжёлые end-to-end комбайны и локальные модели аватара.

### Cited Findings

Что стоит взять или изучить
1. [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) или связка [remotion-dev/remotion](https://github.com/remotion-dev/remotion) с [remotion-dev/skills](https://github.com/remotion-dev/skills). Рендер роликов кодом из Claude Code. HyperFrames под Apache-2.0 и с готовыми блоками. Remotion быстрее в тесте 2026-10-11 (4,5 мин против 23,5 мин) и имеет skill для субтитров, но лицензия ограничена размером компании.
2. [gitroomhq/postiz-content-skills](https://github.com/gitroomhq/postiz-content-skills). Единственный найденный открытый пример всей цепочки с двойником и расписанием. Читать как образец структуры skills и контрольных точек.
3. [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) и [bradautomates/claude-video](https://github.com/bradautomates/claude-video). Шаг «почему ролик взлетел»: кадры, транскрипт, разбор по шотам. Оба ставятся как skill или плагин в Claude Code.
4. [ScrapeCreators/social-media-research-skills](https://github.com/ScrapeCreators/social-media-research-skills) и [w-avw/instagram-viral-reels-research-claude-skill](https://github.com/w-avw/instagram-viral-reels-research-claude-skill). Две формулы outlier и формат карточки разбора. Берём формулы, код пишем свой.
5. [disit-tech/viral-scout](https://github.com/disit-tech/viral-scout). Маленький, но по устройству ближе всего к заданию: профиль бизнеса, отчёт, дашборд, лимиты расходов, запуски без присмотра.
6. [gitroomhq/postiz-app](https://github.com/gitroomhq/postiz-app) с [gitroomhq/postiz-agent](https://github.com/gitroomhq/postiz-agent) либо прямой вызов Graph API по образцу [adelaidasofia/instagram-mcp](https://github.com/adelaidasofia/instagram-mcp) и [fbsamples/reels_publishing_apis](https://github.com/fbsamples/reels_publishing_apis). Публикация официальным путём.
7. [browser-use/video-use](https://github.com/browser-use/video-use). Монтаж роликов из реальной съёмки отеля.
8. [m-bain/whisperX](https://github.com/m-bain/whisperX) и [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp). Базовые утилиты под разбор и субтитры.

Что не стоит брать
- Приватный API и браузерную автоматизацию для публикации: [subzeroid/instagrapi](https://github.com/subzeroid/instagrapi), [alsk1992/instagram-ai-agent](https://github.com/alsk1992/instagram-ai-agent), загрузку через браузер. Их собственные README описывают challenge, прокси и прогрев 7-14 дней. Это прямо против условия «без бана».
- Комбайны под faceless-контент целиком: [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) (AGPL-3.0, без релизов), [ATH-MaaS/Pixelle-Video](https://github.com/ATH-MaaS/Pixelle-Video) (не обновляется с 2026-06-14), [gyoridavid/short-video-maker](https://github.com/gyoridavid/short-video-maker) (архив), [RayVentura/ShortGPT](https://github.com/RayVentura/ShortGPT) (заброшен). Стоковый вид не подходит бутик-отелю.
- Локальные модели аватара в сжатый срок: [bytedance/LatentSync](https://github.com/bytedance/LatentSync) не обновляется 17 месяцев, [MeiGen-AI/InfiniteTalk](https://github.com/MeiGen-AI/InfiniteTalk) с мая 2026, обеим нужен GPU.
- TTS с некоммерческой или особой лицензией: [SWivid/F5-TTS](https://github.com/SWivid/F5-TTS) (модели CC-BY-NC), [index-tts/index-tts](https://github.com/index-tts/index-tts) (лицензия bilibili).
- Наборы промптов с вирусными звёздами как зависимость: [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) (2 коммита). Оттуда полезен только список формул хуков.
- Коллекции n8n под Reels: в [enescingoz/awesome-n8n-templates](https://github.com/enescingoz/awesome-n8n-templates) по теме единичные шаблоны, а репозитории по запросу `n8n reels instagram workflow` имеют до 40 звёзд. При работе через Claude Code n8n добавляет второй слой без выгоды.
- [nexu-io/openmotion](https://github.com/nexu-io/openmotion) как основа: первый релиз 2026-11-17, основной путь через облачную авторизацию.

### Inferences
- Самый короткий путь к работающему скелету: свой тонкий код для сбора и outlier-формулы, skill разбора видео, рендер на HyperFrames или Remotion, двойник у платного провайдера, публикация через Graph API. Открытые проекты дают для этого рендер, разбор и образцы структуры, но не дают готового сбора данных и готового двойника.
- Условие «проще» говорит против Postiz в self-host: отдельный сервис под AGPL и своё приложение Meta. Прямой вызов Graph API для одного тестового аккаунта короче. Выбор между ними зависит от того, как быстро Meta выдаёт доступ `instagram_content_publish` (это вопрос к исследователю вендоров).

### Gaps
Открытые вопросы и то, что проверить не удалось
- Отдаёт ли Graph API (`business_discovery`, хэштеги) просмотры чужих Reels. Не проверено.
- Сколько времени занимает получение прав на публикацию через своё приложение Meta для тестового аккаунта. В README Postiz есть только «can take weeks».
- Качество и скорость любых роликов и моделей: код не запускался.
- Рост звёзд по месяцам: API звёзд недоступен. Подлинность звёзд не проверялась.
- Требования к GPU у InfiniteTalk, MuseTalk, LongCat-Video-Avatar. Не проверено.
- Каким способом dreammis/social-auto-upload загружает в Instagram. Не проверено.
- Веб-поиск не выполнялся (лимит сессии исчерпан). Пост в Instagram про OpenMotion я не видел, сверял только с README.
- Содержимое шаблонов OpenMotion и раздела «Shorts & social» каталога zhuyansen просмотрено выборочно (первые 45 из 81 записи).
