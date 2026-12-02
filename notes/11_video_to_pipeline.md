# 11. Референсное видео на входе, рецепт или конвейер на выходе (состояние на 2 декабря 2026)

Рамка: что уже существует для цепочки «чужой вирусный Reel на входе, блюпринт на выходе, новое видео из своего материала», насколько это точно, какую схему взять и как проще всего собрать скелет. Соседние темы (модели генерации видео, код-видео фреймворки в целом, поиск вирусных аутлаеров, n8n) ведут другие исследователи, здесь они только упомянуты.

Как искал и что чем найдено:

1. GitHub через `gh` (поиск `gh search repos`, метаданные `gh api repos/OWNER/REPO`, README и отдельные файлы через contents API, issues). Поиском найдены: rea-video, nexu-io/openmotion, reelmimic, claude-real-video, OmniShotCut, ChatCut viral-video-cloner, petersindex/reel-remix, KOSENX, CattleZ/dance-video-to-prompt, HeyChengC/vibe-knowledge-film, coracoo/Slate, beat-synced-edit. Прямой проверкой подтверждены кандидаты из задания. По ссылкам из README (снежный ком) найдены Hypit, capsule-cinema, формат VIDEO.md, ChatCut.
2. Веб-поиск (4 запроса): шаблоны n8n, сторонние обзоры rea-video, треды о таймкодах Gemini, документация Creatify Ad Clone, правила оригинальности Instagram.
3. Прямое чтение документации и прайсов: Gemini video understanding, блог Google, страницы библиотеки n8n, Creatify, Sandcastles, Poppy, Arcads, ChatCut, Twelve Labs, Higgsfield, Runway API, Captions, Icon, справка OpenAI, CapCut, Instagram for Creators, copyright.gov, Meta Music Guidelines.
4. Сообщества: обсуждение датасета на Hugging Face, форум Google AI для разработчиков, issues на GitHub.

Ограничения. Бюджет веб-поиска на сессию закончился после четырёх запросов (лимит общий на всех агентов), поэтому Reddit, X и YouTube не искал совсем, а по хостинговым продуктам читал только официальные страницы. Код не клонировал и не запускал: всё про поведение инструментов взято из их README, SKILL.md и документации. Метаданные репозиториев (stars, pushed_at, лицензия) сняты через `gh api` 2 декабря 2026 примерно в 11:45–12:15 UTC и приведены как вернул API. Всё, что старше 2 июня 2026, помечено «возможно устарело».

## 1. Открытые репозитории: видео на входе, структура и рецепт на выходе

### Takeaway
За июль–ноябрь 2026 появился целый класс инструментов «референс в разбор и ремейк», и почти все они сделаны как навыки для Claude Code или Codex, а не как сервисы или узлы n8n. Лучший анализатор под нашу задачу это rea-video (разбор по шотам в открытый формат VIDEO.md плюс план ремейка); готовые «клонеры» (Hypit, HyperFrames `/reverse-any-video`, OpenMotion recreate, ChatCut) по умолчанию тянут к точной копии, включая чужой звук, и рассчитаны на генерацию или моушн-графику, а не на сборку из своей библиотеки отснятого материала.

### Cited Findings

#### A. Готовые цепочки «референс, разбор, ремейк»

**rea-video** (JuneYaooo/rea-video)
- Метаданные: stars 15551 (при повторном запросе через минуту 15552), forks 2248, open issues 9, pushed_at 2026-12-02T02:26:37Z, created_at 2026-10-29T16:15:01Z, лицензия Apache-2.0 — [GitHub API](https://github.com/JuneYaooo/rea-video)
- Что делает: «Reverse-engineer any video. Shot by shot: was it filmed, AI-generated or coded, and how to remake it»; на выходе отчёт для человека (`report.html` / PDF) и пакет VIDEO.md для агента — [README](https://github.com/JuneYaooo/rea-video)
- Что извлекает кроме способа производства: субтитры и стилизованный текст с началом и концом каждой строки (экспорт в SRT / ASS, цвет, обводка, способ появления), стикеры и картинка-в-картинке (где и сколько держатся), монтаж («where the cuts are, how fast, whether they hit the beat»), звук (голос человек или AI, музыка и её BPM, место каждого звукового эффекта), список материала, который придётся дать самому — [README](https://github.com/JuneYaooo/rea-video)
- Для живой съёмки сообщает крупность, высоту камеры, композицию, тип движения (handheld / gimbal / tripod, push, pull, pan, track, slow motion, speed ramps), свет (12 схем со списком оборудования), цвет, темп, джамп-каты и панч-ины, попадание склеек в бит, формат (talking head, tabletop, vlog) — [docs/en/what-it-detects.md](https://github.com/JuneYaooo/rea-video/blob/HEAD/docs/en/what-it-detects.md)
- Как устроено: 1) режет видео на шоты и делит звук на голос, музыку и эффекты; 2) собирает улики измерением, взглядом и слухом; 3) решает («hard evidence like AIGC tags and frame cadence beats "looks like". Conflicts get flagged for the agent to check visually»); 4) планирует ремейк под возможности целевой видеомодели — [README](https://github.com/JuneYaooo/rea-video)
- Цена: режим только инструментами офлайн и бесплатный; для пережатых платформами видео нужен видео-способный VLM (Gemini или Doubao) или агент, который видит картинки; платишь только провайдеру модели — [README, FAQ](https://github.com/JuneYaooo/rea-video)
- Установка: плагин для Claude Code (`claude plugin marketplace add JuneYaooo/rea-video`) и Codex; нужны ffmpeg и Python 3.10+; модели разделения звука (UVR MDX-Net, BandIt v2) скачиваются при первом запуске — [README](https://github.com/JuneYaooo/rea-video)
- Важное ограничение: сам видео не рендерит. «rea-video doesn't render a video. It works out shot by shot whether something was filmed, AI-generated or built in code, then gives a shooting plan, prompts or a code approach for each» — [README, FAQ](https://github.com/JuneYaooo/rea-video)
- Ремейк из своего материала описан как шаг агента: отправить отснятое и сказать «cut my footage in following the shot list»; агент обрезает каждый клип под позицию и длину соответствующего шота, собирает исходный таймлайн и отдаёт сравнение бок о бок; неотснятые шоты временно заменяются исходником — [docs/en/replicate.md](https://github.com/JuneYaooo/rea-video/blob/HEAD/docs/en/replicate.md)
- Свежесть: обновления 2026-11-11, 11-15, 11-17 («Better timing of cuts and moves»), 11-19, 11-21 — [README, Updates](https://github.com/JuneYaooo/rea-video)
- Следы реального использования: issues с заголовками «Remake submission:» (#69, #85, #91), запросы на разбор (#17, #43), баг-репорт по подсчёту пикселей в шотах (#94, закрыт 2026-11-29) — [issues](https://github.com/JuneYaooo/rea-video/issues)
- Позиция автора по копированию: «rea-video is for learning a video's structure, pacing and techniques, then remaking it with material you have the rights to. Don't reuse other people's footage, music, characters or likeness» — [README, FAQ](https://github.com/JuneYaooo/rea-video)
- Конфликт источников: сторонний обзор, найденный веб-поиском, называл 8K звёзд; API 2 декабря 2026 вернул 15551. Обзор устарел, верить API — [opensourcealternatives.to](https://www.opensourcealternatives.to/item/rea-video); [GitHub API](https://github.com/JuneYaooo/rea-video)

**capsule-cinema** (JuneYaooo/capsule-cinema), «рецепт ремейка» для rea-video
- Метаданные: stars 400, pushed_at 2026-11-30T02:24:02Z, created_at 2026-06-11T16:05:54Z, Apache-2.0 — [GitHub API](https://github.com/JuneYaooo/capsule-cinema)
- Что делает: «把视频做成模版，一次配方无限视频» (превращает видео в шаблон, один рецепт для многих роликов); хранит структуру рубрики, правила раскадровки, каналы генерации, ворота качества и опыт переделок как переносимый рецепт; по словам README лучше подходит китайскому сценарию коротких видео; каналы Seedream, Seedance, Agnes, MiniMax, озвучка Doubao и локальный FFmpeg — [README](https://github.com/JuneYaooo/capsule-cinema)
- Связка с rea-video: AI-шоты генерируются и ставятся обратно на исходный таймлайн автоматически, сначала бесплатный dry run, платные вызовы только после подтверждения — [rea-video README, FAQ](https://github.com/JuneYaooo/rea-video)

**Hypit** (hypit-ai/hypit)
- Метаданные: stars 32109, pushed_at 2026-12-02T07:40:17Z, created_at 2026-07-29T18:49:19Z, лицензия в API NOASSERTION — [GitHub API](https://github.com/hypit-ai/hypit)
- Что делает: «Drop in a video, and your agent clones it as a complete workflow: footage, captions, B-roll and effects, all anchored to words instead of seconds»; результат это редактируемая и перезапускаемая композиция на языке SVML, а не разовый рендер — [README](https://github.com/hypit-ai/hypit)
- Заявленные сценарии: «Viral clones: any TikTok, Reel, or Short becomes a template. Swap the host, the hook, the product, the language, the aspect ratio»; «One workflow, 100 variants» — [README](https://github.com/hypit-ai/hypit)
- Как читает референс: переходит между целым роликом и деталями, опираясь на транскрипт с таймингом слов и последовательности кадров, и пишет заметки о референсе в проект — [docs/guide/skill.md](https://github.com/hypit-ai/hypit/blob/HEAD/docs/guide/skill.md)
- Цена: сам Hypit бесплатный, платишь агенту и модельным сервисам; три примера в README стоили 1,15, 1,07 и 1,09 доллара за ролики по 18–26 секунд (Seedance 2 Mini 720p, GPT Image 2, WhisperX) — [README](https://github.com/hypit-ai/hypit)
- Лицензия: изменённая Apache 2.0. Нельзя без письменного разрешения строить мультитенантный сервис и перепродавать; использование для своей организации и для работы на клиентов разрешено; результаты принадлежат пользователю — [LICENSE](https://github.com/hypit-ai/hypit/blob/HEAD/LICENSE)
- Установка: `npx skills add hypit-ai/hypit -g`, Node 22.15+ — [README](https://github.com/hypit-ai/hypit)
- Оценка конкурента (автор rea-video): Hypit «doesn't ask how the original was made», «strongest on talking-head, podcast and interview videos that follow a script, and weaker on music-driven edits, product motion graphics and cinematic shorts», «no Kling or Veo ... no AI music (you bring your own)» — [rea-video README, FAQ](https://github.com/JuneYaooo/rea-video)
- Конфликт источников: rea-video пишет, что у Hypit нет Kling и Veo, а README самого Hypit называет партнёра HiAPI, который подключает «Seedance 2.0, Veo 3.1, Kling, Wan». Какая картина актуальна, не проверено — [Hypit README](https://github.com/hypit-ai/hypit); [rea-video README](https://github.com/JuneYaooo/rea-video)
- Следы использования: номера issues дошли до 494, есть баги по хостинговому HypiHub (#366, #367, сентябрь 2026) и чистой установке (#222) — [issues](https://github.com/hypit-ai/hypit/issues)

**HyperFrames, навык `/reverse-any-video`** (heygen-com/hyperframes)
- Метаданные: stars 94437, pushed_at 2026-12-02T11:41:50Z, Apache-2.0 — [GitHub API](https://github.com/heygen-com/hyperframes)
- Что делает: «Rebuilding any video file as an editable HyperFrames project (motion graphics, talking heads, live action, AI-generated footage), checked frame by frame against the original» — [README](https://github.com/heygen-com/hyperframes)
- Платность: «Reverse is a HyperFrames Pro feature»; Pro стоит 25 долларов в месяц и даёт 25 000 кредитов — [SKILL.md](https://github.com/heygen-com/hyperframes/blob/HEAD/skills/reverse-any-video/SKILL.md); [README](https://github.com/heygen-com/hyperframes)
- Поведение по умолчанию это точная копия: «Rebuild the video as it is; remix it only when the person asks»; «The sound is the original's ... play it as one `<audio src="<video>">` over the whole film»; под-ассеты (фото, клип, логотип) «cut from the original»; человека в кадре переснимают через HeyGen; есть оговорка «Reverse videos the person has the right to use» — [SKILL.md](https://github.com/heygen-com/hyperframes/blob/HEAD/skills/reverse-any-video/SKILL.md)
- Измерительные команды открытого CLI: `measure probe`, `measure cuts`, `measure events`, `measure frames`, `measure curve`, `measure look`, `measure extract`, а также energy, face, hands, ink, sync лежат в `packages/cli/src/commands/measure/`; `reverse` это отдельная команда — [дерево репозитория](https://github.com/heygen-com/hyperframes/tree/HEAD/packages/cli/src/commands/measure)
- Свежесть функции: добавлена 2026-10-29 (#6754), откатана 2026-10-30 (#6840), возвращена (#6833), мягкий запуск 2026-11-02 (#7006), в базовом наборе навыков с 2026-11-09 (#7445); всего 108 issues и PR упоминают reverse-any-video — [поиск по issues](https://github.com/heygen-com/hyperframes/issues?q=reverse-any-video)

**OpenMotion, анализ референса** (nexu-io/openmotion)
- Метаданные: stars 18265, forks 1816, open issues 146, pushed_at 2026-12-02T11:37:26Z, created_at 2026-05-11T09:40:38Z, Apache-2.0 — [GitHub API](https://github.com/nexu-io/openmotion)
- Что делает: «Upload a reference video or paste a social video link to recreate it with your own brand kit and copy»; «Your agent breaks down the reference, rebuilds its shots and transitions, and generates missing assets»; модель BYOA и BYOK, бесплатно — [README](https://github.com/nexu-io/openmotion)
- Навыки по теме: `openmotion-recreate` (референс в свой фильм), `openmotion-video-to-template` (референс в переиспользуемый шаблон с `TEMPLATE.md`), `openmotion-template-to-video` — [README](https://github.com/nexu-io/openmotion)
- Формат Motion.md: «a Markdown format for shot order, timing, transitions and the assets you can replace»; заявлено «300+ Motion.md guides for video recreation» — [README](https://github.com/nexu-io/openmotion)
- Как читает референс: через закреплённый CLI HyperFrames (`measure probe`, `measure cuts`, `measure events --map`, `measure frames --range --roi`, `measure curve`, `measure look`, `measure extract`); движок HyperFrames закреплён на версии 0.9.7 — [reference-video.md](https://github.com/nexu-io/openmotion/blob/HEAD/skills/openmotion-production/references/reference-video.md); [README, Acknowledgements](https://github.com/nexu-io/openmotion)
- Создание проекта не анализирует видео: «Creation records the source but does not analyze or recreate the video»; анализ делает агент — [video-to-template SKILL.md](https://github.com/nexu-io/openmotion/blob/HEAD/skills/openmotion-video-to-template/SKILL.md)
- Что переносит и чем заменяет: «Rebuild everything native code can carry: text, UI, charts, logos, captions, shapes, camera and layer motion»; портреты, предметная съёмка, живые и AI-шоты, диктор и музыка становятся медиа через генерацию или присланные файлы — [recreate SKILL.md](https://github.com/nexu-io/openmotion/blob/HEAD/skills/openmotion-recreate/SKILL.md)
- Звук по умолчанию чужой: «Keep the reference soundtrack by default (extract it as AAC `.m4a` and import it) and re-time it to the new cut» — [recreate SKILL.md](https://github.com/nexu-io/openmotion/blob/HEAD/skills/openmotion-recreate/SKILL.md)
- Правило против подмены: «placing the whole original video on the timeline is not a recreation, and an unrelated built-in template is not a substitute» — [recreate SKILL.md](https://github.com/nexu-io/openmotion/blob/HEAD/skills/openmotion-recreate/SKILL.md)
- Зрелость оценки: в таблице статуса напротив «Recreate and edit» стоит «More evaluated recreation cases and repeatable comparisons» (по контексту это то, что ещё предстоит сделать) — [README](https://github.com/nexu-io/openmotion)
- В благодарностях указан rea-video: «Reference analysis and case studies» — [README](https://github.com/nexu-io/openmotion)

**OpenMontage, старт от референса** (OpenMontageInc/OpenMontage)
- Метаданные: stars 85016, pushed_at 2026-12-01T18:05:51Z, AGPL-3.0. Запрос по `calesthio/OpenMontage` вернул каноническое имя `OpenMontageInc/OpenMontage`, а README всё ещё клонирует `calesthio/OpenMontage` — [GitHub API](https://github.com/OpenMontageInc/OpenMontage)
- Что делает: принимает «YouTube video, Short, Reel, TikTok, or local clip», агент анализирует «transcript, pacing, scenes, keyframes, and style» и возвращает 2–3 разных концепта, честный набор инструментов, оценку стоимости и сэмпл до полного производства — [README](https://github.com/OpenMontageInc/OpenMontage)
- Что оставляет и что меняет: «What it keeps from the reference: pacing, hook style, structure, tone. What it changes: topic, visual treatment, angle, narration approach» — [README](https://github.com/OpenMontageInc/OpenMontage)
- Жёсткое правило в навыке аналитика: «MANDATORY: The agent must NEVER propose a carbon copy. The reference is inspiration, not a template»; обязательный сэмпл 10–15 секунд (хук и одна средняя сцена) до полного производства — [video-reference-analyst.md](https://github.com/OpenMontageInc/OpenMontage/blob/HEAD/skills/meta/video-reference-analyst.md)
- Есть настоящая JSON-схема анализа `video_analysis_brief` (поля в разделе 4) и инструменты `tools/analysis/scene_detect.py`, `video_analyzer.py`, `frame_sampler.py`, `audio_energy.py`, `transcriber.py` — [схема](https://github.com/OpenMontageInc/OpenMontage/blob/HEAD/schemas/artifacts/video_analysis_brief.schema.json); [tools/analysis](https://github.com/OpenMontageInc/OpenMontage/tree/HEAD/tools/analysis)
- Пайплайны, близкие к нашему случаю: Hybrid («Source footage + AI-generated support visuals»), Documentary Montage («Thematic montage cut from a CLIP-indexed corpus of free stock footage and open archives»), Cinematic — [README](https://github.com/OpenMontageInc/OpenMontage)
- Обработка сбоев: нет субтитров, значит скачать и расшифровать Whisper локально; сбой детекции сцен, значит откат на равномерную выборку кадров — [video-reference-analyst.md](https://github.com/OpenMontageInc/OpenMontage/blob/HEAD/skills/meta/video-reference-analyst.md)

**ChatCut Viral Video Cloner** (ChatCut-Inc/viral-video-cloner), открытый навык поверх платного сервиса
- Метаданные: stars 2, pushed_at 2026-11-05T06:34:34Z, created_at 2026-10-30T09:29:20Z, Apache-2.0 — [GitHub API](https://github.com/ChatCut-Inc/viral-video-cloner)
- Что делает: «Keep the moves and camera. Swap in your face, product or world»; два режима: object swap (правит исходные кадры) и motion transfer (перегенерирует кадр по фото, сохраняя движение); 4–30 секунд на одно воссоздание — [README](https://github.com/ChatCut-Inc/viral-video-cloner); [docs/how-it-works.md](https://github.com/ChatCut-Inc/viral-video-cloner/blob/HEAD/docs/how-it-works.md)
- Режим под нашу задачу: «When you have footage and want it cut like a reference, the agent breaks the reference down (shot lengths and cut rhythm, transitions, caption and title styles, motion graphics, B-roll, music, color) and applies the same moves to your material in ChatCut» — [docs/how-it-works.md](https://github.com/ChatCut-Inc/viral-video-cloner/blob/HEAD/docs/how-it-works.md)
- Честные ограничения: «Fast cuts under about 0.3 seconds can drift»; крупный текст превращается в мусор при motion transfer; «The source audio is kept» — [docs/how-it-works.md](https://github.com/ChatCut-Inc/viral-video-cloner/blob/HEAD/docs/how-it-works.md)
- Предупреждение самих авторов: «A recreation keeps the source audio and follows its choreography and shots. If you publish it, make sure you may use them, or replace the audio» — [README](https://github.com/ChatCut-Inc/viral-video-cloner)

**reel-remix** (petersindex/reel-remix), ближе всех к нашей постановке, но совсем молодой
- Метаданные: stars 0, forks 0, pushed_at 2026-11-10T00:47:21Z, created_at 2026-11-09T22:52:34Z, MIT — [GitHub API](https://github.com/petersindex/reel-remix)
- Что делает: «5 Claude skills that turn reels you like into one in your brand: find, break down, rebrand, storyboard, build»; выходы `RANK.md`, `breakdown/<id>.md`, `brand.md`, `STORYBOARD.md`, `your-reel.mp4`; девиз «Borrow the moves, never the reel» — [README](https://github.com/petersindex/reel-remix)
- На чём стоит: измерения и рендер через HyperFrames, загрузка через yt-dlp, по желанию rea-video для глубокого разбора; «Everything runs on your computer. No API keys, nothing to pay beyond your Claude plan» — [README](https://github.com/petersindex/reel-remix)
- Статус: v0.2, собран и проверен на macOS; ранжирование по комментариям, лайкам и дате, потому что «Instagram does not expose view counts this way» — [README](https://github.com/petersindex/reel-remix)

**ReelMimic** (edenfunf/reelmimic)
- Метаданные: stars 2018, forks 122, open issues 35, pushed_at 2026-11-21T13:48:46Z, created_at 2026-09-28T19:14:59Z, MIT; счётчики звёзд обнулялись 20 октября 2026 — [GitHub API](https://github.com/edenfunf/reelmimic); [README](https://github.com/edenfunf/reelmimic)
- Что делает: клонирует стиль для 2D-анимации и моушн-графики; сначала разбирает «editing rhythm, shot lengths, transitions, framing, colors and camera moves», потом собирает план; «It doesn't carry over the original footage, characters or assets» — [README](https://github.com/edenfunf/reelmimic)

**HKUDS/VideoAgent**
- Метаданные: stars 2184, pushed_at 2026-11-27T14:32:02Z, MIT; в описании «[EMNLP2026] ... Video Understanding and Editing, and Remaking» — [GitHub API](https://github.com/HKUDS/VideoAgent)
- Что делает по теме: «Remaking Creative Videos» (мем-видео, музыкальные видео), «Beat-synced Edits»; Storyboard Agent сначала анализирует «pre-captioned video material banks», чтобы знать доступный материал — [README](https://github.com/HKUDS/VideoAgent)

#### B. Только разбор, video-to-prompt и навыки для агентов

- claude-real-video (HUANGCHIHHUNGLeo/claude-real-video): stars 2363, pushed_at 2026-11-20T02:28:31Z, MIT. Даёт LLM «посмотреть» видео: кадры по смене сцены с дедупликацией плюс транскрипт с таймкодами, локально. Платная версия crv Pro за 29 долларов разово добавляет «how it was shot (cut rhythm, camera moves)» — [GitHub API и README](https://github.com/HUANGCHIHHUNGLeo/claude-real-video)
- HeyChengC/vibe-knowledge-film: stars 1743, pushed_at 2026-10-13T06:12:35Z, лицензия NOASSERTION. По описанию: навык для познавательных роликов Douyin с глубоким разбором вирусных видео, повтором стиля и режиссёрской раскадровкой. README не читал — [GitHub API](https://github.com/HeyChengC/vibe-knowledge-film)
- CattleZ/dance-video-to-prompt: stars 151, pushed_at 2026-08-22T07:45:38Z, без лицензии. Локальный реверс короткого видео в промпты: выборка кадров, резкость, точки ритма, Agent Skill — [GitHub API](https://github.com/CattleZ/dance-video-to-prompt)
- imooooc/video-to-prompt: stars 27, pushed_at 2026-05-07T08:59:19Z (возможно устарело), MIT. «Reverse-engineer any video into a production-ready prompt for Veo, Sora, Seedance, Kling, and Runway. Powered by Google Gemini» — [GitHub API](https://github.com/imooooc/video-to-prompt)
- KOSENX/Platform-for-Batch-Generation-of-E-commerce-Videos: stars 12, pushed_at 2026-08-29T06:34:19Z, без лицензии. Вход «товар плюс вирусное видео», дальше разбор, варианты, промпты, Seedance 2.0, ffmpeg — [GitHub API](https://github.com/KOSENX/Platform-for-Batch-Generation-of-E-commerce-Videos)
- eli-verse/video-remake-pipeline: stars 3, pushed_at 2026-08-08T06:42:41Z, без лицензии. Навык Codex: видео в кадры, сгенерированные раскадровки, промпты image-to-video — [GitHub API](https://github.com/eli-verse/video-remake-pipeline)
- coracoo/Slate: stars 53, pushed_at 2026-10-07T07:42:26Z, MIT, в основном Windows. Локальный воркбенч: линия разбора фильма (деконструкция, OCR и ASR реплик, покадровое извлечение, объяснение шотов) и производство от единого JSON раскадровки — [GitHub API и README](https://github.com/coracoo/Slate)
- byjlw/video-analyzer: stars 1628, pushed_at 2026-04-19T19:29:05Z (возможно устарело), Apache-2.0. «Analyze videos using LLMs, Computer Vision and Automatic Speech Recognition» — [GitHub API](https://github.com/byjlw/video-analyzer)
- Мелкие навыки с 0–7 звёздами (WhQ-cc/Cinematic-Video-Reverse-Engineering-Skill, vh5od/reverse-engineer-video-prompts, evillollive/Analyze-Video-Skill) существуют, следов использования нет — [поиск GitHub](https://github.com/search?q=video+reverse+engineer+skill&type=repositories)

#### C. Кандидаты из списка, которые не делают разбор референса

- browser-use/video-use: stars 31839, pushed_at 2026-10-08T22:17:01Z, MIT. Монтирует твой сырой материал в Claude Code: транскрипт ElevenLabs Scribe с таймингом слов, EDL, рендер, самопроверка на каждой склейке. Разбора чужого референса нет — [GitHub API и README](https://github.com/browser-use/video-use)
- video-db/Director: stars 1597, pushed_at 2026-11-18T00:44:58Z, MIT. Фреймворк видео-агентов (поиск, монтаж, компиляция, генерация) поверх облака VideoDB; функции «клонировать референс» в README нет — [GitHub API и README](https://github.com/video-db/Director)
- HKUDS/ViMax: stars 13089, pushed_at 2026-11-27T15:05:01Z, MIT. Idea2Video, Script2Video, Novel2Video, AutoCameo; входа «референсное видео» нет — [GitHub API и README](https://github.com/HKUDS/ViMax)
- linyqh/NarratoAI: stars 12001, pushed_at 2026-10-24T17:22:04Z, MIT. «利用 AI 大模型，一键解说并剪辑视频» (закадровый пересказ и нарезка существующего видео) — [GitHub API](https://github.com/linyqh/NarratoAI)
- Pixelle-Video: запрос по `AIDC-AI/Pixelle-Video` вернул `ATH-MaaS/Pixelle-Video`; stars 30671, pushed_at 2026-06-14T12:40:58Z, Apache-2.0. «AI Fully Automated Short Video Engine» от темы, не от референса — [GitHub API](https://github.com/ATH-MaaS/Pixelle-Video)
- RayVentura/ShortGPT: stars 8235, pushed_at 2025-02-10T19:33:18Z (устарело, больше 21 месяца без пушей), MIT — [GitHub API](https://github.com/RayVentura/ShortGPT)
- modelscope/FunClip: stars 6664, pushed_at 2026-12-02T06:01:49Z, MIT. Транскрипция FunASR, субтитры, нарезка с помощью LLM — [GitHub API](https://github.com/modelscope/FunClip)
- WyattBlue/auto-editor: stars 6264, pushed_at 2026-11-30T23:28:34Z, Unlicense. «Effort free video editing!» — [GitHub API](https://github.com/WyattBlue/auto-editor)
- CapCutAPI: запрос по `sun-guannan/CapCutAPI` вернул `sun-guannan/VectCutAPI` (переименован); stars 2409, pushed_at 2026-12-01T09:52:16Z, Apache-2.0, описание «Open Cut API.». README не читал — [GitHub API](https://github.com/sun-guannan/VectCutAPI)
- harry0703/MoneyPrinterTurbo: stars 147212, pushed_at 2026-12-01T01:19:32Z, MIT. Генерация ролика от темы или ключевого слова, не от референса — [GitHub API](https://github.com/harry0703/MoneyPrinterTurbo)
- Примеры Twelve Labs на GitHub это небольшие демо одного автора (68–76 звёзд, в основном 2024–2025), готового «референс в рецепт» среди них нет — [поиск GitHub](https://github.com/search?q=twelvelabs&type=repositories)

#### D. Детерминированные кирпичи

- Breakthrough/PySceneDetect: stars 5724, pushed_at 2026-12-02T03:20:09Z, BSD-3-Clause; последний релиз v0.7.3 от 8 ноября 2026; `ContentDetector` для быстрых склеек, двухпроходный `AdaptiveDetector` «handles fast camera movement better», `ThresholdDetector` для фейдов; команды `split-video`, `save-images`, `list-scenes` — [GitHub API и README](https://github.com/Breakthrough/PySceneDetect)
- soCzech/TransNetV2: stars 1084, pushed_at 2023-12-04T20:06:15Z (репозиторий давно без пушей), MIT; F1 по перепроверке авторов: ClipShots 77.9, BBC Planet Earth 96.2, RAI 93.9; есть PyTorch-версия для инференса — [GitHub API и README](https://github.com/soCzech/TransNetV2)
- UVA-Computer-Vision-Lab/OmniShotCut: stars 358, pushed_at 2026-11-01T20:16:45Z, MIT, в описании «NeurIPS 2026»; находит резкие склейки и переходы с метками (dissolve, fade, wipe) на аниме, влогах, играх, шортсах, спорте, записи экрана; веса v1.5 «fewer false cuts on continuous camera motion / lighting changes and better dense fast-cut recall»; пункт «Release the benchmark» не закрыт; есть `pip install omnishotcut` — [GitHub API и README](https://github.com/UVA-Computer-Vision-Lab/OmniShotCut)
- Слова с таймкодами: openai/whisper (stars 113987, pushed_at 2026-08-31T17:19:19Z, MIT), m-bain/whisperX (26400, 2026-11-21T12:32:21Z, BSD-2-Clause, «Word-level Timestamps (& Diarization)»), SYSTRAN/faster-whisper (27181, 2026-11-25T18:03:50Z, MIT) — [whisper](https://github.com/openai/whisper); [whisperX](https://github.com/m-bain/whisperX); [faster-whisper](https://github.com/SYSTRAN/faster-whisper)
- Бит и темп: librosa/librosa (stars 9309, pushed_at 2026-12-02T11:48:06Z, ISC), CPJKU/beat_this (508, 2026-05-28T21:14:58Z, возможно устарело, MIT, «Accurate and general beat tracker») — [librosa](https://github.com/librosa/librosa); [beat_this](https://github.com/CPJKU/beat_this)
- OCR: RapidAI/RapidOCR (stars 8690, pushed_at 2026-12-01T13:06:23Z, Apache-2.0), PaddlePaddle/PaddleOCR (93614, 2026-09-16T03:31:50Z, Apache-2.0) — [RapidOCR](https://github.com/RapidAI/RapidOCR); [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)
- Обменный формат таймлайна: AcademySoftwareFoundation/OpenTimelineIO (stars 2132, pushed_at 2026-11-27T23:08:41Z, Apache-2.0) — [GitHub API](https://github.com/AcademySoftwareFoundation/OpenTimelineIO)
- Генерация с опорой на референсное видео: Wan-Video/Wan2.2 (stars 19105, pushed_at 2026-09-21T06:16:22Z, Apache-2.0), Wan-Video/Wan2.1 (17547, 2026-03-05T09:38:07Z, возможно устарело), ali-vilab/VACE (4083, 2025-10-17T05:46:57Z, устарело), kijai/ComfyUI-WanVideoWrapper (6845, 2026-11-13T01:07:15Z, Apache-2.0) — [Wan2.2](https://github.com/Wan-Video/Wan2.2); [Wan2.1](https://github.com/Wan-Video/Wan2.1); [VACE](https://github.com/ali-vilab/VACE); [WanVideoWrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper)
- Когда какой способ переноса движения брать (документация rea-video, ноябрь 2026): один человек в полный рост одним дублем это Kling motion control; несколько людей, движение камеры или склейки внутри сегмента это Seedance 2.5 omni-reference; локально это Wan Animate; персонаж с другими пропорциями это скелетное видео (DWPose плюс Wan VACE); шумный фон это глубинное видео — [docs/en/replicate.md](https://github.com/JuneYaooo/rea-video/blob/HEAD/docs/en/replicate.md)
- Сборка под бит из своего материала: ZiadAbdelkarim/beat-synced-edit (stars 15, pushed_at 2026-08-08T21:25:52Z): «feed it a song and raw footage, it analyzes beats, energy, and scenes, then cuts a ready-to-post edit. Pure Python» — [GitHub API](https://github.com/ZiadAbdelkarim/beat-synced-edit)

### Inferences

Пригодность и риски по кандидатам (моя оценка по прочитанным документам, без запуска):

| Кандидат | Пригодность для скелета отеля в Улувату | Риски |
|---|---|---|
| rea-video | Высокая как анализатор: шоты, темп, бит, текст на экране, звук, план ремейка, готовый открытый формат | Проекту 5 недель; тяжёлые зависимости для разделения звука; точность измерена автором на малых наборах; основная документация на китайском; поддержка Windows не проверена |
| Hypit | Средняя: полный цикл, но сильнее на говорящих головах со сценарием; тревел-ролики под музыку это его слабая зона по оценке конкурента | Лицензия с условиями; свой язык SVML надо учить; клонирует близко к оригиналу |
| HyperFrames reverse | Низкая для «идея, не копия»: цель это покадровое совпадение, звук и под-ассеты берутся из оригинала | Платно; функция появилась 29 октября 2026 и откатывалась; открытые команды `measure` при этом полезны отдельно |
| OpenMotion recreate | Средняя для роликов с текстовой анимацией и графикой; слабее для живой съёмки | По умолчанию сохраняет чужую звуковую дорожку; много незакрытых issues (146); оценка качества у самих авторов в планах |
| OpenMontage | Средняя: лучшая схема анализа и правило «не копия»; пайплайны Hybrid и Documentary Montage близки к сборке из своего материала | AGPL-3.0; очень большой проект (2285 файлов); за несколько дней трудно освоить целиком |
| ChatCut cloner | Средняя для одного демо: есть режим «свой материал под ритм референса» | Платный хостинг и закрытый рендер; сохраняет исходный звук; у навыка 2 звезды |
| reel-remix | Высокая как образец устройства навыков и правил «не копия»; как зависимость слабая | 0 звёзд, v0.2, проверен только на macOS; собирает ролик кодом (графика), а не из отснятого |
| ReelMimic, VideoAgent | Низкая: 2D-анимация и мем-ремиксы | Не тот жанр |
| video-use, auto-editor, FunClip | Полезны на этапе монтажа своего материала, не на этапе разбора | Нет понимания референса |
| ShortGPT, Pixelle, MoneyPrinterTurbo, ViMax, NarratoAI, Director | Не подходят под «референс в рецепт» | Другой вход (тема, сценарий) |

- Все готовые цепочки из группы A моложе пяти месяцев: Hypit создан 29 июля 2026, capsule-cinema 11 июня, ReelMimic 28 сентября, rea-video 29 октября, ChatCut cloner 30 октября, reel-remix 9 ноября, спецификация VIDEO.md 12 ноября 2026. Класс инструментов реальный, но незрелый, интерфейсы меняются каждую неделю.
- Количество звёзд у rea-video, Hypit и OpenMotion (15–32 тысячи за 1–5 месяцев) говорит о внимании, а не о проверенном качестве. Реальные следы использования есть только в issues (присланные ремейки, баги установки).
- Готовых ComfyUI-воркфлоу именно «видео в промпт» поиском по GitHub не нашлось; кирпичи для переноса движения (Wan VACE, Wan Animate) есть и поддерживаются.

### Gaps
- Не запускал ни один инструмент, поэтому всё о поведении взято из документации авторов.
- Не проверял rea-video и HyperFrames CLI на Windows и внутри n8n (Execute Command). Это первый риск для скелета.
- README у VectCutAPI, vibe-knowledge-film, auto-editor, NarratoAI и Pixelle-Video не читал, описания взяты из поля description.
- Reddit (r/comfyui, r/StableDiffusion, r/aivideo, r/n8n), X и YouTube не просмотрены: закончился бюджет веб-поиска. Мнения практиков о качестве клонеров остались неизвестны.
- Сайт reavideo.ai и сторонняя онлайн-версия rea-video.com (упомянута в issue #16) не открывались.

## 2. Хостинговые продукты «клонируй это вирусное видео или рекламу»

### Takeaway
Хостинговые продукты делятся на три типа: текстовые «ремиксы» (Sandcastles, Poppy дают сценарий и хук, видео не делают), клонеры рекламы под товар (Creatify Ad Clone с API) и перенос движения с подменой героя (ChatCut, Higgsfield, модели с видео-входом в Runway API). Ни один не решает «собери из нашей библиотеки съёмок отеля по паттерну референса», а Sora закрыта.

### Cited Findings
- Creatify Ad Clone: «By analyzing the structure, pacing, and style of the reference ad, Creatify generates a new ad tailored to your product»; вход это ссылка на товар (минимум одно изображение или видео) и `video_url` референса; эндпоинты `POST /api/links/`, `POST /api/ads_clone/`, `GET /api/ads_clone/{id}/`; цена 12 кредитов за каждые 5 секунд длины референса (30 секунд это 72 кредита); ограничений на референс и слов про права в документе нет — [docs.creatify.ai](https://docs.creatify.ai/api-documentation/ad-clone/ad-clone.md)
- Тарифы Creatify: приложение Standard 10 долларов в месяц при годовой оплате (55 кредитов), Pro 38 (280), Ultra 66 (730), Business 136 (1500–6100); API Starter 99 долларов в месяц (500 кредитов), API Pro 299 (2000) — [creatify.ai/pricing](https://www.creatify.ai/pricing)
- Конфликт источников по Creatify: сторонняя статья утверждает, что стоимость Ad Clone переменная и заранее не определяется, официальная документация даёт фиксированную ставку; в примере ответа из документации `credits_used: 15`, что со ставкой не сходится — [docs.creatify.ai](https://docs.creatify.ai/api-documentation/ad-clone/ad-clone.md); [usagepricing.com](https://usagepricing.com/blueprint/creatify)
- ChatCut: Starter 21 доллар в месяц (100 кредитов), Plus 38 (200), Pro 72 (400), Max 141 (800), цены со скидкой; «Editing through external agents like Claude Code or Codex uses no credits, but generating content still does» — [chatcut.io/pricing](https://chatcut.io/pricing)
- Расход ChatCut на клонирование: 8 секунд в 720p около 10 кредитов, в 1080p около 26 — [README навыка](https://github.com/ChatCut-Inc/viral-video-cloner)
- HyperFrames Pro: 25 долларов в месяц, 25 000 кредитов; функция reverse только в Pro — [README](https://github.com/heygen-com/hyperframes)
- Higgsfield: Shorts Studio умеет «recreate the ones already trending, with your character, voice, and style»; Genjutsu: «Take the motion and recast it with your characters, locations, and products», «One video, many versions»; публичного API на главной нет, доступ через Higgsfield MCP для Claude; цен на главной нет — [higgsfield.ai](https://higgsfield.ai/)
- Runway API: кредит стоит 0,01 доллара; `gen4_turbo` и `act_two` по 5 кредитов за секунду, `aleph2` 28 кредитов за секунду (минимум 56 на генерацию); вход видео тарифицируется у `kling_4`, `klingO3_*`, `seedance2_5` (суммарный вход до 30 секунд), `hailuo3` (референс до 15 секунд), `gemini_omni_flash` (до 10 секунд) — [docs.dev.runwayml.com](https://docs.dev.runwayml.com/guides/pricing/)
- Sora закрыта: «The Sora web and app experiences were discontinued on April 26, 2026», «The Sora API was discontinued on September 24, 2026». Вариант «Sora remix» отпадает — [help.openai.com](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation)
- Sandcastles: «research top channels, find viral outliers, and remix them into your own winning videos»; на деле это хуки, сценарии и транскрипты для Instagram, TikTok и YouTube; Pro 49 долларов в месяц (100 кредитов, есть MCP-коннектор), Visionary 99, Titan 499 (только здесь API) — [sandcastles.ai](https://www.sandcastles.ai/)
- Poppy AI: «analyzes the hooks, angles, structure, messaging, offer, audience and patterns behind high-performing content»; выдаёт сценарии; про визуальный разбор (шоты, монтаж, текст на экране) на странице ничего нет; Base 399 долларов в год, Creator 2268 в год, API только на Power User — [getpoppy.ai](https://www.getpoppy.ai/)
- Arcads: клонирования по референсу на главной нет; есть пресеты рекламы, 1000+ AI-актёров, в подвале «AI Video API» и «Lip Sync API»; цен на главной нет — [arcads.ai](https://www.arcads.ai/)
- Icon: продаёт «Human UGC Ads» (6 штук за 1000 долларов в месяц после трёх дней); клонирования рекламы по референсу в прочитанной части страницы нет — [icon.com](https://icon.com/)
- Captions (с ним слили Mirage Studio): AI Edit применяет готовый стиль из библиотеки («automatically cuts scenes, overlays B-roll and more»); копирования стиля с произвольного референса и API на странице нет — [captions.ai](https://www.captions.ai/)
- CapCut: страница шаблонов не описывает автоматическое создание шаблона из произвольного видео и публичный API; заявлен плагин для ChatGPT и Codex — [capcut.com/templates](https://www.capcut.com/templates)
- Twelve Labs: планы Free (0, 3 ГБ), Plus 29 долларов в месяц, Pro 99; поминутных ставок и версий моделей на странице нет, они на отдельной странице List Pricing — [twelvelabs.io/pricing](https://www.twelvelabs.io/pricing)
- Шаблон n8n №19399 «Rebuild product-focused reels shot by shot with Apify, Gemini, and fal.ai» (автор Muhammad Arsal Murad, обновлён около 3 месяцев назад): Apify качает ролик, актор детекции сцен находит жёсткие склейки и сохраняет по кадру на шот, Gemini Flash одним вызовом читает «framing, angle, movement and lighting» и пишет на каждый шот промпт картинки и промпт движения с подменой предмета на целевой товар, fal.ai генерирует кадр и анимирует его, каждый клип обрезается до длины заменяемого шота и склеивается в исходном порядке — [n8n.io/workflows/19399](https://n8n.io/workflows/19399)
- Стоимость по тому же шаблону: «a short reel costs roughly $0.03 to download and split»; генерация платная; «The costs scale with the number of cuts in the source reel, not its length» — [n8n.io/workflows/19399](https://n8n.io/workflows/19399)
- Шаблон n8n №6104 «Clone viral TikTok & Instagram reels with Apify and Gemini 2.5 Pro» (Lucas Walter, последнее обновление 9 месяцев назад, возможно устарело): Gemini делает «forensic analysis» и выдаёт «Generative Manifest» (носитель, цвет и свет, разбор по шотам «with precise timing», движение камеры, действие, среда); текст на экране и звук не упомянуты; нового видео не создаёт — [n8n.io/workflows/6104](https://n8n.io/workflows/6104-clone-viral-tiktok-and-instagram-reels-with-apify-and-gemini-25-pro/)
- Шаблон n8n №9863 «Recreate Instagram reels with Gemini 2.0 analysis & minimax video generation» (Aditya Malur, 9 месяцев назад, возможно устарело): описание от Gemini 2.0 Flash превращается в один текстовый промпт, Minimax Video-01 через Replicate даёт ролик до 6 секунд 720p; автор пишет «generate similar videos without copyright concerns» без обоснования — [n8n.io/workflows/9863](https://n8n.io/workflows/9863-recreate-instagram-reels-with-gemini-20-analysis-and-minimax-video-generation/)
- Ещё два шаблона известны только по выдаче поиска, страницы не открывал: №2993 «Copy viral reels with Gemini AI» (аналитика в Airtable) и №5471 (ссылка из WhatsApp, Gemini, генерация в Captions.ai) — [n8n.io/workflows/2993](https://n8n.io/workflows/2993-copy-viral-reels-with-gemini-ai/); [n8n.io/workflows/5471](https://n8n.io/workflows/5471-transform-viral-videos-into-new-content-with-ai-voice-cloning-and-multi-platform-publishing)

### Inferences
- По ставке API Starter (99 долларов за 500 кредитов) клон 30-секундного референса в Creatify стоит примерно 14 долларов (72 кредита). Это дорого для потока из 3–5 роликов в неделю и к тому же заточено под товарную рекламу, а не под отельный контент.
- Шаблон n8n №19399 это самый близкий готовый скелет на n8n: детерминированная нарезка, один вызов LLM, сборка «клип под длину шота». Его слабое место для нас: каждый шот воспроизводится один в один с подменой предмета, то есть получается почти копия по кадрам. Брать стоит каркас узлов, а не логику промптов.
- Шаблоны №6104 и №9863 показывают типовую ошибку: тайминг шотов просят у LLM, а ролик схлопывают в один промпт. Для монтажного паттерна это не годится.
- Утверждение автора шаблона №9863 «без проблем с авторским правом» ничем не подкреплено, использовать его как аргумент нельзя.

### Gaps
- Kling напрямую не проверен (ни документация, ни цены): сведения только косвенные, через прайс Runway и документацию rea-video.
- Цены Higgsfield и Arcads не получены (на главных страницах их нет).
- У Icon прочитаны первые 100 тысяч символов страницы из 125 тысяч.
- Не проверено, есть ли у CapCut функция «шаблон из любого видео» внутри приложения: на веб-странице её нет, а приложение я не открывал.
- Отзывы пользователей о качестве Creatify Ad Clone, Higgsfield Recreate и ChatCut не искал (нет бюджета поиска).

## 3. Точность: что умеют мультимодальные модели и как сочетать с детерминированными инструментами

### Takeaway
Таймкоды склеек и текста у мультимодальной модели брать нельзя: Gemini по умолчанию смотрит 1 кадр в секунду и отвечает в формате MM:SS, а в Reels шоты часто короче секунды. Рабочая схема одна и та же у всех серьёзных инструментов: время меряют детерминированные инструменты, модель только размечает смысл по готовым идентификаторам шотов, а всё выведенное помечается как выведенное.

### Cited Findings
- Gemini, статический режим: «Frames are extracted at 1 FPS and placed into context»; звук обрабатывается на 1 Kbps в один канал; свой fps задаётся в объекте `processing` (пример `{"type": "static", "fps": 0.5}`), диапазон (0, 24]; таймкоды в формате MM:SS; около 100 токенов на секунду видео при низком разрешении и около 300 при высоком — [aistudio.google.com/docs/video-understanding](https://aistudio.google.com/docs/video-understanding)
- Ограничение из той же страницы: «fast action sequences might lose detail due to the 1 FPS sampling rate»; для клипов короче 5 минут рекомендован статический режим; слой `transcript` советуют использовать, чтобы дёшево найти таймкоды, а потом смотреть этот отрезок слоем `frames` — [aistudio.google.com/docs/video-understanding](https://aistudio.google.com/docs/video-understanding)
- Агентный режим (анонс 1 сентября 2026): модель сама решает, что смотреть и с какой частотой; заявлено, что он может «Pinpoint split-second state changes and tight cut boundaries that are easily missed at 1 FPS» и пересэмплировать интересные окна на более высоком FPS; экономия до 88% токенов и до 7% точности на «standard video analysis benchmarks» без названий; включается `"processing": "agentic"`; отдельной платы нет — [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-agentic-video-in-gemini/)
- Расхождение по моделям: анонс называет Gemini 3.7 Flash, 3.6 Flash и 3.5 Flash-Lite, а страница документации 2 декабря 2026 перечисляет для агентного режима Gemini 4 Carbon, Argon, Neon, Hydrogen, 3.8 Flash, 3.6 Flash и 3.5 Flash Lite. Список моделей меняется, идентификаторы надо сверять перед кодом — [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-agentic-video-in-gemini/); [aistudio.google.com/docs/video-understanding](https://aistudio.google.com/docs/video-understanding)
- Расхождение по токенам: шаблон n8n №9863 пишет про 1 кадр в секунду и «roughly 300 tokens per second of video», текущая документация даёт около 100 токенов в секунду по умолчанию. Шаблон описывает старую версию API — [n8n.io/workflows/9863](https://n8n.io/workflows/9863-recreate-instagram-reels-with-gemini-20-analysis-and-minimax-video-generation/); [aistudio.google.com/docs/video-understanding](https://aistudio.google.com/docs/video-understanding)
- Жалоба разработчика (24 июля 2025, Gemini 2.5 Pro, возможно устарело): «the current timestamp accuracy for video understanding is on second (MM:SS) level», для монтажных приложений этого мало; модератор Google ответил, что передаст команде, решения в треде нет — [discuss.ai.google.dev](https://discuss.ai.google.dev/t/improve-timestamp-accuracy-on-video-understanding/95356)
- Опыт команды датасета FineVideo (сентябрь 2024, возможно устарело): таймкоды Gemini «often do not match the scenes or shot descriptions», «quality deteriorates the further you are from the beginning of the video»; лечили так: нашли границы шотов отдельным детектором и привязали сцены Gemini к ближайшей границе — [huggingface.co](https://huggingface.co/datasets/HuggingFaceFV/finevideo/discussions/13)
- Измерения rea-video (самоотчёт автора): границы шотов на девяти размеченных вручную клипах дают 95% recall и 94% precision; определение «как снято» только инструментами 98,3% на настроечном наборе из 15 видео и 99,6% / 98,9% на двух отложенных; на 10 пережатых WeChat видео 88,6%, с Gemini 99,6% — [README, Accuracy](https://github.com/JuneYaooo/rea-video)
- Там же честные слабые места: в первом прогоне на втором отложенном наборе определение реальных ассетов дало 75,6% (полосу субтитров принимали за фото или видео), потом правила поменяли и набор перестал быть независимым; звуковые эффекты по сигналу не отличаются от атак речи и музыки (точность около 0,2, как случайная), поэтому полный список эффектов отдан VLM; источник музыки угадан в 2 случаях из 5; BPM попал в 2 из 2 (110,0 и 112,3 при истинном 110,15) — [eval/RESULTS.md](https://github.com/JuneYaooo/rea-video/blob/HEAD/eval/RESULTS.md)
- Как rea-video меряет текст на экране: OCR на 2 кадрах в секунду, трекинг строк по позиции, потом уточнение начала и конца до примерно 0,1 секунды по серым кадрам на 10 fps; стиль текста (цвет, обводка, плашка, подсветка ключевого слова) меряется по пикселям; шрифт и содержание стикера пиксели не дают, это добирает VLM; полнота по стикерам «about half» — [docs/en/what-it-detects.md](https://github.com/JuneYaooo/rea-video/blob/HEAD/docs/en/what-it-detects.md)
- Привязка звуковых эффектов: каждый эффект привязывается к ближайшему визуальному событию (появление текста, стикера или склейка) в пределах ±0,2 секунды — [docs/en/what-it-detects.md](https://github.com/JuneYaooo/rea-video/blob/HEAD/docs/en/what-it-detects.md)
- HyperFrames о детекции склеек: `measure cuts` выдаёт каждую склейку с номером кадра, «including jump cuts and punch-ins inside one take, which ffmpeg's scene score misses»; листы кадров с шагом секунда или четверть секунды «miss 1–3-frame timing, which way things enter and leave, blurs and dissolves at cuts, and one-frame flashes»; время писать как кадр, делённый на fps, с округлением вниз — [SKILL.md](https://github.com/heygen-com/hyperframes/blob/HEAD/skills/reverse-any-video/SKILL.md)
- OpenMotion о том же: «A one-per-second or half-second overview is for navigation only and is never evidence of motion»; результат `measure cuts` это «a first draft of the segmentation; verify each candidate against adjacent source frames» — [reference-video.md](https://github.com/nexu-io/openmotion/blob/HEAD/skills/openmotion-production/references/reference-video.md)
- reel-remix о типовых ошибках: «a caption change or the start of a wipe can register as a cut», поэтому каждого кандидата сверяют с кадрами по обе стороны; «Whisper mishears names and keywords ... where they differ, the caption wins»; про звук агент пишет честно: «You cannot hear ... label every sound claim as inferred» — [skills/detective/SKILL.md](https://github.com/petersindex/reel-remix/blob/HEAD/skills/detective/SKILL.md)
- claude-real-video: на одном 58-секундном клипе фиксированная выборка 1 fps даёт 58 кадров, а выбор по смене сцены оставляет 26 действительно разных; при фиксированном интервале «fast cuts slip past» — [README](https://github.com/HUANGCHIHHUNGLeo/claude-real-video)
- video-use: LLM не смотрит видео, а читает транскрипт со словами и по запросу получает картинку с лентой кадров и волной; «Naive approach: 30,000 frames × 1,500 tokens = 45M tokens of noise. Video Use: 12KB text + a handful of PNGs» — [README](https://github.com/browser-use/video-use)
- ChatCut о пределе точности переноса: «Fast cuts under about 0.3 seconds can drift» — [docs/how-it-works.md](https://github.com/ChatCut-Inc/viral-video-cloner/blob/HEAD/docs/how-it-works.md)
- Детекторы: PySceneDetect v0.7.3 (8 ноября 2026) с тремя детекторами под разные случаи; TransNetV2 с F1 77.9 / 96.2 / 93.9; OmniShotCut заявляет SoTA, но бенчмарк не опубликован — [PySceneDetect](https://github.com/Breakthrough/PySceneDetect); [TransNetV2](https://github.com/soCzech/TransNetV2); [OmniShotCut](https://github.com/UVA-Computer-Vision-Lab/OmniShotCut)

### Inferences
- Практика, которая повторяется у rea-video, HyperFrames, OpenMotion, reel-remix, FineVideo и шаблона n8n №19399:
  1. Склейки меряет детектор (PySceneDetect, `hyperframes measure cuts`, TransNetV2 или OmniShotCut), кандидатов проверяют по соседним кадрам, смену субтитра и начало вайпа отсеивают.
  2. Слова берут из whisper с таймингом слов, спорные места сверяют с текстом на экране, приоритет у субтитра.
  3. Бит и темп считает librosa или beat_this, дальше считают долю склеек, попавших в бит.
  4. Текст на экране ловят OCR на 2 fps и уточняют границы на 10 fps.
  5. LLM получает лист кадров по шотам с напечатанным временем и идентификаторами шотов и отдаёт только смысл: роль шота в истории, тип хука, крупность, движение камеры, функцию текста, настроение звука. Таймкоды LLM не пишет, а если пишет, их привязывают к ближайшей измеренной границе.
  6. Измеренное и выведенное хранят раздельно, у выведенного есть уверенность и автор решения.
- Для Reel длиной 15–40 секунд разумно поднять fps Gemini до 5–10 (диапазон позволяет до 24). При 66 токенах на кадр и 10 fps это около 700 токенов в секунду, то есть примерно 21 тысяча токенов на 30 секунд. Цифра расчётная, цену я не проверял.
- Агентный режим Gemini рассчитан на длинные видео (рекомендация от 5–10 минут), для коротких Reels выигрыша ждать не стоит.
- Звук это самое слабое звено без модели, которая слышит: эффекты, жанр и настроение музыки надёжно даёт только VLM с аудио-входом (Gemini) или человек.

### Gaps
- Независимого бенчмарка «точность таймкодов склеек у VLM на коротких вертикальных видео» за 2026 год не нашёл. Все цифры либо самоотчёт инструмента на малых выборках, либо анекдоты 2024–2025 годов.
- Не нашёл сравнения PySceneDetect, TransNetV2 и OmniShotCut именно на Reels (быстрые склейки, вспышки, спид-рампы). У OmniShotCut бенчмарк не опубликован, утверждение о SoTA непроверяемо.
- Точность моделей Claude на листах кадров (без видео-входа) для разметки шотов не измерена нигде из найденного.
- Цены токенов Gemini на декабрь 2026 не проверял.

## 4. Схема: какие поля используют инструменты и как отделить переносимый паттерн от охраняемого выражения

### Takeaway
Реальных схем три типа: послойный пакет VIDEO.md (карточка, таймлайн по строке на шот, файлы шотов, измеренное отдельно от выведенного), JSON-бриф OpenMontage (сцены, темп, стиль, плюс явные поля «что повторить» и «чем отличаться») и Motion.md OpenMotion (таблица «время, какое решение сохранить, чем наполнить в нашей версии»). Разделение «паттерн против выражения» лучше всего сформулировано в reel-remix: берём структуру, темп, приёмы и абстрактный стиль упаковки, оставляем слова, людей, образ, звук и кадры.

### Cited Findings

**Пример 1. VIDEO.md (videomd/videomd, спецификация версии 1)**
- Метаданные: stars 23, pushed_at 2026-11-12T15:43:57Z, created_at 2026-11-12T03:27:46Z; спецификация под CC BY 4.0, код и схема под Apache-2.0; `pip install videomd`, команды `videomd check` и `videomd read`; единственный инструмент, который пишет пакеты, это rea-video — [GitHub API и README](https://github.com/videomd/videomd)
- Уровни: L0 карточка, L1 обзор и карта, L2 таймлайн и темы, L3 один шот, L4 сырые данные; карточка из шести обязательных полей; у каждого файла указан размер в токенах; «what was seen is kept apart from what was inferred» — [README](https://github.com/videomd/videomd)
- Карточка (front matter): `videomd`, `name`, `description`, `source.file`, `source.sha256`, `source.duration`, `shots`, `lang`; в пакетах rea-video ещё `made_mix`, `confidence`, `readers` — [README](https://github.com/videomd/videomd); [rea-video docs/en/videomd.md](https://github.com/JuneYaooo/rea-video/blob/HEAD/docs/en/videomd.md)
- Таймлайн, одна строка на шот, ключ с `~` значит выведено: `#01 0.0-7.0 | seen hand pours coffee into a glass | camera handheld | made~ filmed 92%`; ключи в пакете rea-video: `story` (роль в рассказе), `seen`, `act`, `camera`, `overlay`, `made~`, `material~`, `remake`, `flag` — [README](https://github.com/videomd/videomd); [rea-video docs/en/videomd.md](https://github.com/JuneYaooo/rea-video/blob/HEAD/docs/en/videomd.md)
- Тематические файлы пакета rea-video: `video/content.md`, `cast.md`, `sound.md` (голос, музыка, эффекты, бит), `rhythm.md` (склейки в минуту, длины шотов, кривая изменений по цифре на 0,5 секунды, время и длина склеек и переходов с номером кадра, ключевые кадры), `moments.md`, `look.md`, `packaging.md` (тайминг и стиль субтитров, текста, стикеров), `remake.md`, `shots/<id>.md` (поля `inferred`, `flags`, `keyframes`, `frames`), полные данные в `breakdown.json` — [rea-video docs/en/videomd.md](https://github.com/JuneYaooo/rea-video/blob/HEAD/docs/en/videomd.md)
- Размер: для 3-минутной говорящей головы обзор около 2 тысяч токенов, с таймлайном около 4 тысяч, полный `breakdown.json` около 190 тысяч — [rea-video docs/en/videomd.md](https://github.com/JuneYaooo/rea-video/blob/HEAD/docs/en/videomd.md)
- Словари: способы производства (`live_action`, `ai_video`, `avatar`, `cg_3d`, `code_render`, `screen_capture`, `still_motion`, `static_hold`, `anim_2d`, `stop_motion`, `film_footage`); опора камеры (`tripod`, `handheld`, `gimbal`, `dolly`, `crane`, `drone`, `fpv`, `vehicle`, ...); движения (`pan`, `tilt`, `push_in`, `pull_out`, `truck`, `orbit`, `follow`, `zoom_in`, `crash_zoom`, `whip_pan`, `handheld_drift`, ...) с `direction` и `speed`; переходы (`cut`, `jump_cut`, `match_cut`, `dissolve`, `fade_in`, `wipe`, `slide`, `whip`, `zoom`, `spin`, `mask`, `morph`, `flash`, `glitch`, `l_cut`, `j_cut`) — [docs/taxonomy.md](https://github.com/videomd/videomd/blob/HEAD/docs/taxonomy.md)

**Пример 2. `video_analysis_brief` (OpenMontage, JSON Schema)**
- Обязательные блоки: `source` (`type` из youtube / shorts / instagram / tiktok / local_file / other_url, `duration_seconds`, `platform_metadata` с `view_count` и `like_count`), `content_analysis` (`summary`, `topics`, `target_audience`, `tone`, `hook_technique`, `call_to_action`), `structure_analysis` — [схема](https://github.com/OpenMontageInc/OpenMontage/blob/HEAD/schemas/artifacts/video_analysis_brief.schema.json)
- `structure_analysis.scenes[]`: `scene_index`, `start_time`, `end_time`, `description`, `narration_text`, `visual_type` (talking_head, b_roll, screen_recording, animation, text_card, stock_footage, diagram, chart, product_shot, transition, other), `shot_language` (`shot_size`, `camera_movement`, `lighting_key`, `depth_of_field`), `dominant_colors`, `on_screen_text`, `energy_level` (low, medium, high, peak) — [схема](https://github.com/OpenMontageInc/OpenMontage/blob/HEAD/schemas/artifacts/video_analysis_brief.schema.json)
- `structure_analysis.pacing_profile`: `avg_scene_duration_seconds`, `shortest_scene_seconds`, `longest_scene_seconds`, `cuts_per_minute`, `pacing_style` (slow_contemplative, steady_educational, dynamic_social, rapid_fire, variable) — [схема](https://github.com/OpenMontageInc/OpenMontage/blob/HEAD/schemas/artifacts/video_analysis_brief.schema.json)
- `style_profile`: `color_palette`, `typography_observed`, `transition_types`, `music_style`, `narration_style` (`has_narration`, `speaker_count`, `delivery_style`, `words_per_minute`), `subtitle_style`, `production_quality` — [схема](https://github.com/OpenMontageInc/OpenMontage/blob/HEAD/schemas/artifacts/video_analysis_brief.schema.json)
- `replication_guidance`: `key_elements_to_replicate` («The 3-5 things that make this video work»), `elements_requiring_custom_work`, `estimated_complexity`, `motion_required`, `creative_differentiation_seeds` («3-5 ways the output should DIFFER from the reference to avoid being a copy») — [схема](https://github.com/OpenMontageInc/OpenMontage/blob/HEAD/schemas/artifacts/video_analysis_brief.schema.json)
- Шаблоны отличия из навыка аналитика: та же структура с другим предметом, тот же предмет под другим углом, тот же тон с другим визуальным решением, тот же контент под другую платформу — [video-reference-analyst.md](https://github.com/OpenMontageInc/OpenMontage/blob/HEAD/skills/meta/video-reference-analyst.md)

**Пример 3. Motion.md (OpenMotion)**
- Свободный Markdown с разделами «Reference and intent» и «Brand and timing»; в центре таблица из трёх колонок `Time | Keep this decision | Content in this cut`, например строка «0–1.5s | Zoom into one large number. Uncover the digits from left to right and hold the caption below. | `00:00:20` / Product Promo»; в примере прямо сказано «All the imagery and sound in this adaptation come from this project» — [examples/reference-reveal/MOTION.md](https://github.com/nexu-io/openmotion/blob/HEAD/examples/reference-reveal/MOTION.md)
- Таблица «изучить в референсе, пересобрать под свою историю»: хук и нарратив, структура шотов, движение и темп, типографика и идентичность, звук и ритм — [README](https://github.com/nexu-io/openmotion)

**Другие формы блюпринта**
- План ChatCut: `shots` (каждая склейка с началом и концом и что происходит), `subjects` или `targets` (кого или что заменяем, по роли), `scene`, `stays` (что нельзя менять), `constraints` (что должно выполняться в каждом кадре) — [docs/how-it-works.md](https://github.com/ChatCut-Inc/viral-video-cloner/blob/HEAD/docs/how-it-works.md)
- Разбор reel-remix: числа (длина, число шотов, средняя длина шота, склейки в минуту, формат); таблица шотов (время, раскладка, что на экране, текст плашки, слова, что картинка делает со словами); «грамматика» с таймкодами: Hook (кадр 0 и что обещано в первые 1,5 секунды), Words to pictures, Prop arc, Running example, World and proof, Host, Motion, Packaging (позиция, регистр, характер шрифта, плашка или простой текст, как входит, сколько слов в плашке), Sound, Call to action, Engine; отдельный раздел «Leave behind» — [skills/detective/SKILL.md](https://github.com/petersindex/reel-remix/blob/HEAD/skills/detective/SKILL.md)
- SVML у Hypit: XML-подобная разметка, где сценарий размечен событиями внутри слов (`@{trophy} ... @{/trophy}`), а видео, графика и субтитры привязаны к этим словам, а не к секундам — [examples/ranking-football/reference.svml](https://github.com/hypit-ai/hypit/blob/HEAD/examples/ranking-football/reference.svml)
- HyperFrames: таймлайн прямо в HTML через `data-start`, `data-duration`, `data-track-index`, `data-volume` — [README](https://github.com/heygen-com/hyperframes)

**Как инструменты разделяют переносимое и охраняемое**
- reel-remix, «Take»: структура (порядок битов, где хук, когда призыв), темп (длина шота, склейки в минуту, паузы), приёмы (сплит-экран, плашки, персонаж, разыгрывающий строку), стиль упаковки в абстракции (позиция, размер, тип входа субтитра) — [reference/not-a-copy.md](https://github.com/petersindex/reel-remix/blob/HEAD/reference/not-a-copy.md)
- reel-remix, «Rebuild with the person's own»: слова («No sentence from the reference transcript appears in the remix»), люди, образ, звук («music the person owns or licenses»), медиа («no frames, screenshots, footage or audio from the reference in the final video») — [reference/not-a-copy.md](https://github.com/petersindex/reel-remix/blob/HEAD/reference/not-a-copy.md)
- reel-remix, проверка: «compare its script with every reference `transcript.json`. Any run of six or more consecutive words in common gets rewritten» — [reference/not-a-copy.md](https://github.com/petersindex/reel-remix/blob/HEAD/reference/not-a-copy.md)
- OpenMontage: оставляем «pacing, hook style, structure, tone», меняем «topic, visual treatment, angle, narration approach» — [README](https://github.com/OpenMontageInc/OpenMontage)

### Inferences
- Удачные решения, которые стоит взять в нашу схему: из VIDEO.md разделение измеренного и выведенного плюс словари камеры и переходов; из OpenMontage JSON-структуру сцен, `pacing_profile`, `key_elements_to_replicate` и `creative_differentiation_seeds`; из Motion.md пару «какое решение сохраняем, чем наполняем у нас»; из reel-remix грамматику хука и упаковки, раздел «Leave behind» и проверку на шесть общих слов подряд.
- Ни одна найденная схема не хранит длительности в долях такта. Все пишут секунды. Для переноса на другую музыку этого мало: если наш трек с другим BPM, паттерн нужно хранить как «шот длится N битов и склейка стоит на сильной доле», иначе ритм развалится. Это доработка, которую придётся сделать самим.
- VIDEO.md удобен как формат хранения разбора (его уже пишет rea-video и читает `videomd.read`), но это описание чужого видео. Наш блюпринт должен быть отдельным, более абстрактным документом, в котором нет ни чужих слов, ни чужих кадров.
- Hypit решает ту же проблему растяжения иначе: привязывает всё к словам. Для роликов с диктором это сильнее секунд, для роликов под музыку без текста бесполезно.

### Gaps
- Полный текст спецификации VIDEO.md (docs/spec.md, 22 КБ) и спецификацию Motion Package v0.2 прочитал только по заголовкам и примерам.
- Формат `TEMPLATE.md` из OpenMotion video-to-template и схему `edit_decisions.schema.json` из OpenMontage не открывал.
- Не нашёл опубликованной общей «схемы формата Reel» от независимой стороны (например, от исследователей или платформ). Все схемы принадлежат конкретным инструментам и появились в 2026 году.

## 5. От блюпринта к новому видео: заполнение шаблона своим материалом

### Takeaway
Автоматическое заполнение шаблона собственной библиотекой съёмок с сохранением темпа никто не продаёт как готовую открытую функцию: в rea-video и ChatCut это шаг агента, в OpenMontage и VideoAgent есть поиск по размеченному корпусу, в шаблоне n8n №19399 недостающие шоты генерируются из картинки и обрезаются под длину слота. Доказательств качества мало, это в основном демо авторов.

### Cited Findings
- rea-video, живая съёмка: отчёт даёт съёмочный план (сцены, точки камеры, порядок, крупность, свет, список оборудования); после съёмки агент «trims each clip to the matching shot's position and length, assembles the original timeline, and outputs a side-by-side comparison so you can check the pacing»; неотснятое временно закрывается исходником — [docs/en/replicate.md](https://github.com/JuneYaooo/rea-video/blob/HEAD/docs/en/replicate.md)
- rea-video, фото с движением: «From one image and the measured zoom and pan speed, the agent generates the shot locally with no model call» — [docs/en/replicate.md](https://github.com/JuneYaooo/rea-video/blob/HEAD/docs/en/replicate.md)
- rea-video, звук тремя дорожками: закадровый текст через TTS или запись; музыку найти в библиотеке «by BPM, key and style» или сгенерировать в Suno; эффекты расставить по таблице тайминга — [docs/en/replicate.md](https://github.com/JuneYaooo/rea-video/blob/HEAD/docs/en/replicate.md)
- rea-video, планирование генерации: шоты группируются в «generation units» по возможностям целевой модели (максимальная длина клипа, мультишот, число референсных изображений) — [README](https://github.com/JuneYaooo/rea-video)
- Примеры ремейков rea-video: три ролика (12, 30 и 21 секунда) в двух версиях каждый с синхронным сравнением; сделаны на самостоятельно развёрнутом MiniMax H3 с исходным шотом как референсом движения и ключевыми кадрами с подменой элементов (gpt-image-2) — [README, Remakes](https://github.com/JuneYaooo/rea-video)
- ChatCut, свой материал: агент разбирает референс и применяет те же ходы к твоему материалу; ограничения motion transfer: новый предмет принимает силуэт и размер исходного («A lipstick held between two fingers becomes an odd loudspeaker»), текст портится, склейки короче 0,3 секунды плывут — [docs/how-it-works.md](https://github.com/ChatCut-Inc/viral-video-cloner/blob/HEAD/docs/how-it-works.md)
- OpenMontage: пайплайн Documentary Montage строит «CLIP-searchable corpus» из открытых источников и режет из него «actual motion footage»; Hybrid сочетает исходный материал с AI-поддержкой — [README](https://github.com/OpenMontageInc/OpenMontage)
- VideoAgent: Storyboard Agent превращает запрос в визуальные запросы после анализа «pre-captioned video material banks» — [README](https://github.com/HKUDS/VideoAgent)
- Шаблон n8n №19399: на каждый шот генерируется кадр и анимируется, «Each clip is trimmed to the length of the shot it replaces, then joined in original order» — [n8n.io/workflows/19399](https://n8n.io/workflows/19399)
- Hypit: «reuse the composition and existing material; generate the parts that change»; «Rewrite a line and the timing re-flows itself»; стоимость примеров около 1,1 доллара за ролик — [README](https://github.com/hypit-ai/hypit)
- video-use для своего сырого материала: транскрипт, упаковка, рассуждение LLM, EDL, рендер, самопроверка на каждой склейке с максимум тремя перерендерами; 30 мс аудио-фейды на каждой склейке — [README](https://github.com/browser-use/video-use)
- OpenMotion, проверка результата: запускать `measure cuts` и на референсе, и на рендере и сопоставлять каждую подтверждённую склейку; случайное сглаживание и ложные срабатывания детектора не принимать за задуманное — [reference-video.md](https://github.com/nexu-io/openmotion/blob/HEAD/skills/openmotion-production/references/reference-video.md)
- HyperFrames, проверка результата: `hyperframes diff <video> <out>` перечисляет склейки оригинала, которых нет в результате, лишние склейки, длительность, сдвиг звука и худшие моменты — [SKILL.md](https://github.com/heygen-com/hyperframes/blob/HEAD/skills/reverse-any-video/SKILL.md)
- beat-synced-edit: песня и сырой материал на входе, анализ битов, энергии и сцен, готовый монтаж на выходе, чистый Python — [GitHub API](https://github.com/ZiadAbdelkarim/beat-synced-edit)
- Хостинговая альтернатива для поиска по своей библиотеке: Twelve Labs (операции Analyze, Segment, Embed, Marengo Search; планы от 0 до 99 долларов в месяц) — [twelvelabs.io/pricing](https://www.twelvelabs.io/pricing)

### Inferences
- Рабочий способ заполнения для скелета, собранный из увиденных практик:
  1. Индексация своей библиотеки один раз: нарезать исходники на шоты тем же детектором, взять по 1–3 ключевых кадра, попросить Claude или Gemini проставить теги в том же словаре, что и блюпринт (крупность, движение камеры, тип сюжета, место, время суток, энергия), посчитать эмбеддинг описания или кадра (CLIP, SigLIP или эмбеддинги провайдера).
  2. Подбор: для каждого слота блюпринта жёсткие фильтры (вертикаль, длина исходника не короче слота, тип движения) и ранжирование по близости описания; один и тот же исходник не ставить дважды подряд.
  3. Дыры: либо фото отеля с панорамированием и зумом (без модели), либо image-to-video из реальной фотографии (это тема соседнего исследователя), либо строка в списке «доснять».
  4. Сборка: обрезать клип под слот, склейки поставить на сетку битов нашей лицензированной музыки, текст написать свой в том же стиле упаковки.
  5. Проверка: тем же детектором измерить результат и сравнить профиль темпа с блюпринтом.
- Для отеля реальный материал (свои съёмки, фото) должен быть основным источником, а генерация вспомогательной: это и дешевле, и снимает вопрос достоверности места. Вывод мой, из постановки задачи.
- Стоимость генеративного заполнения растёт с числом склеек, а не с длиной ролика (факт из шаблона n8n). Быстрые тревел-нарезки по 15–25 шотов дороги в генерации и дёшевы в сборке из библиотеки.

### Gaps
- Нет ни одного независимого измерения качества автоматического подбора шотов по описанию (доля удачных подстановок, оценка человеком). Только демо авторов.
- Не нашёл открытого инструмента, который берёт блюпринт и библиотеку b-roll и отдаёт EDL «из коробки». Ближайшие (OpenMontage Documentary Montage, VideoAgent) работают со своими корпусами, как их направить на чужую библиотеку, не проверял.
- Перенос ритма на трек с другим BPM (пересчёт слотов в биты) нигде не описан как готовая функция.
- Качество image-to-video по реальным фото места не оценивал, это зона соседнего исследователя.

## 6. Юридическая граница: ритм и формат против содержания

### Takeaway
Идеи, приёмы и форматы авторским правом не охраняются, охраняется конкретное выражение: чужие кадры, дословный текст, аудиодорожка, образ и голос автора. Правила оригинальности Instagram бьют по перезаливам и поверхностным правкам, а не по собственным роликам, снятым в популярном формате. Это разбор источников, а не юридическая консультация.

### Cited Findings
- Бюро авторского права США: «Copyright does not protect ideas, concepts, systems, or methods of doing something»; «Copyright does not protect facts, ideas, systems, or methods of operation»; «Copyright does not protect names, titles, slogans, or short phrases»; охраняется то, как это выражено («may protect the way these things are expressed») — [copyright.gov](https://www.copyright.gov/help/faq/faq-protect.html)
- Instagram, определение: «Original content is work that you wholly created or reflects your unique perspective»; примеры оригинального: фото и видео, которые ты снял, контент, который ты сделал сам, и чужой контент с существенной переработкой — [creators.instagram.com/original-content-guidelines](https://creators.instagram.com/original-content-guidelines/)
- Instagram, что неоригинально: контент, скопированный с другого аккаунта, и контент, «copied without material edits»; малозатратные правки («borders, watermarks, speed changes») не считаются; тест: если убрать твой вклад и контент останется практически тем же, в нём мало тебя — [creators.instagram.com/original-content-guidelines](https://creators.instagram.com/original-content-guidelines/)
- Instagram, последствия: аккаунт, который в основном публикует неоригинальное, «may not be seen in recommendations to new audiences»; на показ подписчикам это не влияет; право на рекомендации возвращается, когда значительная доля недавних публикаций оригинальна за скользящие 30 дней — [creators.instagram.com/original-content-guidelines](https://creators.instagram.com/original-content-guidelines/)
- Instagram отдельно оговаривает, что эти правила не заменяют правила об интеллектуальной собственности: «you are responsible for obtaining any necessary permissions before using someone else's work» — [creators.instagram.com/original-content-guidelines](https://creators.instagram.com/original-content-guidelines/)
- Обновление от 30 апреля 2026 (старше шести месяцев, но страница действующая): защита оригинальности, введённая для Reels в 2024 году, распространена на фото и карусели; цель: «content aggregators who primarily re-upload others' work»; «75% of recommendations in the US now coming from original posts»; недостаточно «just adding a border, watermark, subtitles, or a credit in the captions» — [creators.instagram.com/blog](https://creators.instagram.com/blog/rewarding-original-creators-on-instagram)
- Про тренды, воссоздания формата и использование звука официальные страницы Instagram прямо не говорят ничего — [creators.instagram.com/original-content-guidelines](https://creators.instagram.com/original-content-guidelines/)
- Музыка, правила Meta: использование музыки в коммерческих или иных неличных целях запрещено, если нет надлежащих лицензий; контент с неразрешённой музыкой может быть заблокирован, заглушён или удалён (страница отдалась на тайском, цитата в переводе инструмента чтения) — [facebook.com/legal/music_guidelines](https://www.facebook.com/legal/music_guidelines)
- Позиции самих инструментов:
  - rea-video: «Don't reuse other people's footage, music, characters or likeness. Follow platform rules and local AI-content labeling requirements when you publish» — [README, FAQ](https://github.com/JuneYaooo/rea-video)
  - ChatCut: «Only recast people who agreed», «No public figures», «Mind the source. A recreation keeps the source audio and follows its choreography and shots. If you publish it, make sure you may use them, or replace the audio», «Label AI content where your platform asks for it» — [README](https://github.com/ChatCut-Inc/viral-video-cloner)
  - HyperFrames: «Reverse videos the person has the right to use» — [SKILL.md](https://github.com/heygen-com/hyperframes/blob/HEAD/skills/reverse-any-video/SKILL.md)
  - OpenMontage: агент никогда не предлагает точную копию, каждая концепция обязана иметь явное творческое отличие — [video-reference-analyst.md](https://github.com/OpenMontageInc/OpenMontage/blob/HEAD/skills/meta/video-reference-analyst.md)
  - reel-remix: ни одной фразы из чужого сценария, ни кадра, ни звука из референса в финале, проверка на шесть общих слов подряд — [reference/not-a-copy.md](https://github.com/petersindex/reel-remix/blob/HEAD/reference/not-a-copy.md)
- Контрпример: шаблон n8n №9863 обещает «generate similar videos without copyright concerns» и ничем это не подтверждает — [n8n.io/workflows/9863](https://n8n.io/workflows/9863-recreate-instagram-reels-with-gemini-20-analysis-and-minimax-video-generation/)

### Inferences
- Что считать безопасным в рамках задания «взять идею, не копию»: порядок смысловых блоков (хук, раскрытие, доказательство, призыв), темп и длины шотов, тип хука, приёмы (плашки, сплит-экран, спид-рамп), абстрактный стиль размещения текста, настроение и темп музыки. Это уровень идей и методов.
- Что переносить нельзя: чужие кадры и скриншоты (включая использование референса как заглушки в опубликованной версии), дословные фразы сценария и подписи, саму аудиодорожку и оригинальный звук автора, лицо, голос и узнаваемого персонажа автора, логотипы. Нельзя также делать ролик, который можно принять за ролик автора или за коллаборацию с ним.
- Три практических следствия для скелета:
  1. Звук референса не попадает в результат никогда. Это надо зашить как правило сборки, потому что OpenMotion, HyperFrames reverse и ChatCut по умолчанию его сохраняют.
  2. Чужое видео скачивается только для анализа и хранится во временной папке, в рендер и в хранилище ассетов не попадает. В блюпринте нет ни кадров, ни транскрипта референса.
  3. В конвейере стоит автоматическая проверка: совпадение текста со сценарием референса (порог шесть слов подряд), отсутствие файлов референса среди источников рендера, отметка об AI-контенте там, где шоты сгенерированы.
- Ролик, собранный из своих съёмок отеля со своим текстом и лицензированной музыкой, подходит под определение оригинального контента Instagram независимо от того, что его формат подсмотрен. Вывод мой: правила говорят о перезаливах и поверхностных правках, а про формат молчат.
- Покадровое воспроизведение чужого ролика с подменой предмета (логика шаблона n8n №19399 и режима object swap) ближе к копии, чем к идее: повторяется не только ритм, но и композиция каждого кадра. Для нашей задачи безопаснее переносить паттерн на уровне ролей и длительностей слотов, а не содержания шотов.

### Gaps
- Не проверено по первоисточнику, какая музыка доступна бизнес-аккаунту Instagram (лицензионная библиотека или только Meta Sound Collection) и можно ли бизнесу использовать трендовый звук. Это критично для пункта «музыка» в задании.
- Не найдены и не прочитаны судебные решения и разъяснения о границе «формат против выражения» для коротких видео (в том числе о хореографии, «общем впечатлении», подражании, вводящем в заблуждение). Про недобросовестную конкуренцию и смешение источников ссылок нет.
- Право Индонезии (отель на Бали) и ЕС не проверялись. Все ссылки на право относятся к США.
- Не проверены условия использования Instagram о скачивании чужих Reels для анализа (скрейпинг) и условия Apify-акторов.
- Не проверены действующие требования Instagram к маркировке AI-контента.

## 7. Вердикт: есть ли готовый «референс в конвейер» или надо собирать из частей

### Takeaway
Готовые инструменты «референсное видео в конвейер» в декабре 2026 существуют (Hypit, HyperFrames reverse, OpenMotion recreate, ChatCut, rea-video с capsule-cinema, режим референса в OpenMontage), но все они молодые, живут внутри Claude Code или Codex, тянут к точной копии или к генерации и не собирают ролик из своей библиотеки съёмок под свою музыку. Для скелета разумно взять готовый анализатор (rea-video или минимальный свой), а абстрагирование в блюпринт, подбор своего материала и сборку сделать самим.

### Cited Findings
- Готовый анализ есть: rea-video отдаёт разбор по шотам, ритм, бит, текст на экране и план ремейка в открытом формате, бесплатно и офлайн в базовом режиме — [README](https://github.com/JuneYaooo/rea-video)
- Готовый рендер из разбора у него же отсутствует: «rea-video doesn't render a video» — [README, FAQ](https://github.com/JuneYaooo/rea-video)
- Полный цикл у Hypit есть, но сильная зона это сценарные говорящие головы, а не нарезки под музыку (оценка конкурента) — [rea-video README, FAQ](https://github.com/JuneYaooo/rea-video)
- HyperFrames reverse платный и строит покадровую копию со звуком оригинала — [SKILL.md](https://github.com/heygen-com/hyperframes/blob/HEAD/skills/reverse-any-video/SKILL.md)
- OpenMotion recreate бесплатный, но по умолчанию оставляет звуковую дорожку референса — [recreate SKILL.md](https://github.com/nexu-io/openmotion/blob/HEAD/skills/openmotion-recreate/SKILL.md)
- ChatCut умеет «свой материал под ритм референса», но это платный хостинг — [docs/how-it-works.md](https://github.com/ChatCut-Inc/viral-video-cloner/blob/HEAD/docs/how-it-works.md)
- На n8n есть готовый каркас «скачать, нарезать по сценам, один вызов Gemini, собрать под длины шотов» — [n8n.io/workflows/19399](https://n8n.io/workflows/19399)
- Таймкоды у LLM ненадёжны, у детекторов надёжны — [aistudio.google.com/docs/video-understanding](https://aistudio.google.com/docs/video-understanding); [huggingface.co](https://huggingface.co/datasets/HuggingFaceFV/finevideo/discussions/13)

### Inferences

#### Ранжированный шорт-лист

1. **rea-video плюс формат VIDEO.md**: анализатор референса. Даёт почти всё, что нужно для блюпринта, и уже разделяет измеренное и выведенное.
2. **Свой минимальный анализатор** (PySceneDetect, faster-whisper или WhisperX, librosa, RapidOCR, один вызов Gemini): запасной и одновременно самый понятный на защите тестового вариант.
3. **Схема `video_analysis_brief` и правила аналитика OpenMontage**: источник полей и принципа «что повторить, чем отличаться».
4. **reel-remix**: образец устройства пяти навыков под Reels и готовые правила «не копия». Читать и перенимать, не подключать.
5. **Открытые команды `hyperframes measure`**: альтернатива детектору склеек и событий без Python (Node), ими пользуются и OpenMotion, и reel-remix.
6. **Шаблон n8n №19399**: каркас узлов для оркестрации.
7. **Hypit**: если понадобится ветка «AI-варианты с ведущим», а не сборка из съёмок.
8. **OpenMotion (Motion.md, recreate)**: если референс в основном состоит из текстовой анимации и графики.
9. **ChatCut**: быстрый платный способ показать одно демо «свой материал под чужой ритм».
10. **Creatify Ad Clone API, Higgsfield**: только как упоминание альтернатив, под отель не подходят.

#### Рекомендуемая композиция скелета

1. **Вход.** n8n получает ссылку на Reel от поиска аутлаеров (соседний блок), скачивает файл и метаданные во временную папку.
2. **Измерение (без LLM).** Вариант А: `rea-video decompose ref.mp4 -o out/ref` в режиме только инструментами, получаем `breakdown.json`, `video/rhythm.md`, `video/sound.md`, `video/packaging.md`, `packaging/subtitles.srt`. Вариант Б (запасной): свой скрипт, который отдаёт список шотов, слова с таймкодами, сетку битов и BPM, интервалы текста на экране.
3. **Смысл (LLM).** Gemini получает видео с повышенным fps (5–10) и список шотов с идентификаторами либо Claude получает лист ключевых кадров с подписанным временем. Возвращает по каждому шоту роль, крупность, движение, тип сюжета в общих словах, функцию текста, а по ролику тип хука, структуру, настроение звука и три причины, почему работает. Таймкоды от LLM не принимаются.
4. **Абстрагирование.** Claude сворачивает разбор в `blueprint.json` по схеме ниже: только паттерн, раздел «не переносим», 3–5 способов отличиться. Длительности переводятся в биты.
5. **Заполнение.** Индекс своей библиотеки (шоты, теги, эмбеддинги), подбор под слоты, дыры закрываются фото с панорамой, image-to-video из реальных фото или списком «доснять».
6. **Сборка.** EDL в JSON, рендер через ffmpeg или код-видео фреймворк (выбор за соседним блоком), склейки по сетке битов своей лицензированной музыки, свой текст в том же стиле упаковки.
7. **Проверка.** Перемерить результат тем же детектором и сравнить темп с блюпринтом; проверить текст на совпадения с референсом; убедиться, что среди источников нет файлов референса; отправить человеку на утверждение.

Почему так: шаги 2 и 3 разделяют «когда» и «что», как делают все зрелые инструменты; шаг 4 это то место, где «идея» отделяется от «копии», и его нет ни в одном готовом клонере; шаги 5 и 6 используют реальный материал отеля, а не генерацию.

#### Запасной вариант

- Если rea-video не ставится на рабочую машину или в окружение n8n, используем свой минимальный анализатор (вариант Б). Он покрывает склейки, слова, бит и текст; не покрывает звуковые эффекты, свет и способ производства, но для блюпринта тревел-ролика они вторичны.
- Если не успеваем сделать подбор по эмбеддингам, подбираем по тегам простым фильтром и отдаём выбор человеку списком из трёх кандидатов на слот.
- Если нужно показать результат за день, один ролик можно собрать в ChatCut режимом «свой материал под ритм референса», заменив звук на свой, и честно назвать это ручным обходом.

#### Предлагаемая схема блюпринта (поля)

```json
{
  "blueprint_version": "0.1",
  "source": {
    "platform": "instagram", "url": "", "sha256": "", "retrieved_at": "",
    "duration_s": 0, "fps": "30000/1001", "aspect": "9:16",
    "metrics": {"views": null, "likes": 0, "comments": 0, "posted_at": ""}
  },
  "measured": {
    "tools": {"cuts": "pyscenedetect 0.7.3 | rea-video | hyperframes measure", "asr": "", "beats": "", "ocr": ""},
    "shots": [{"id": "s01", "start": 0.0, "end": 0.8, "frames": [0, 24], "transition_in": "cut", "confidence": 0.98}],
    "pacing": {"shot_count": 0, "avg_shot_s": 0, "min_shot_s": 0, "max_shot_s": 0, "cuts_per_minute": 0, "pacing_style": "rapid_fire"},
    "audio": {"has_voice": false, "has_music": true, "bpm": 0, "beat_grid_s": [], "downbeats_s": [], "sections": [], "cuts_on_beat_ratio": 0.0},
    "speech": {"language": "", "words_per_minute": 0, "word_count": 0},
    "on_screen_text": [{"start": 0.0, "end": 1.4, "bbox_norm": [0.1, 0.12, 0.8, 0.1], "lines": 1, "entrance": "scale_pop"}]
  },
  "interpreted": {
    "readers": ["gemini", "claude", "human"],
    "format_type": "beat_synced_montage",
    "hook": {"type": "", "first_frame": "", "promise": "", "ends_at_s": 1.5, "confidence": 0.0},
    "structure": [{"beat": "hook | setup | proof | reveal | payoff | cta", "shot_ids": ["s01"], "function": ""}],
    "shots": [{"id": "s01", "role": "hook", "shot_size": "wide", "camera": {"rig": "drone", "moves": [{"type": "push_in", "speed": "slow"}]},
               "subject_class": "", "setting_class": "", "energy_level": "high", "text_function": "promise", "confidence": 0.0}],
    "packaging": {"caption_position": "upper_third", "case": "upper", "words_per_chip": 3, "entrance": "scale_pop", "highlight": "keyword_color"},
    "audio_mood": {"role": "music_only | voiceover | trend_sound", "genre_class": "", "energy": "", "notes": ""},
    "cta": {"mechanic": "", "starts_at_s": 0},
    "key_elements_to_replicate": [],
    "why_it_works": []
  },
  "pattern": {
    "slots": [{"slot": 1, "role": "hook", "beats": 2, "share_of_total": 0.05, "shot_size": "wide", "camera_move": "push_in",
               "subject_requirement": "", "motion_level": "high", "transition_in": "cut", "on_beat": true,
               "text": {"function": "promise", "position": "upper_third", "max_chars": 28}}],
    "music_brief": {"bpm_range": [0, 0], "mood": "", "structure": ""},
    "caption_style": {}
  },
  "leave_behind": {
    "items": ["footage", "exact_script_lines", "audio_track", "creator_likeness_and_voice", "logos", "distinctive_characters"],
    "checks": {"max_shared_word_run": 5, "no_reference_frames_in_render": true, "no_reference_audio_in_render": true}
  },
  "creative_differentiation_seeds": [],
  "fill": {
    "slots": [{"slot": 1, "source": "library | still_pan_zoom | image_to_video | to_shoot", "asset_id": "", "in_s": 0, "out_s": 0, "match_score": 0.0}],
    "music": {"track_id": "", "license": "", "bpm": 0},
    "script": []
  },
  "qa": {"pacing_delta": null, "cuts_matched": null, "transcript_overlap_max_run": null, "ai_label_needed": false, "approved_by": ""}
}
```

Откуда взяты части: блоки `measured` и `interpreted` повторяют разделение «seen / inferred» из VIDEO.md; `shots`, `pacing`, `key_elements_to_replicate` и `creative_differentiation_seeds` взяты из `video_analysis_brief` OpenMontage; словари `camera.rig`, `camera.moves` и `transition_in` из таксономии VIDEO.md; `hook`, `packaging`, `cta` из грамматики reel-remix; `leave_behind` и порог общих слов из `not-a-copy.md`; пара `pattern` и `fill` повторяет колонки Motion.md «Keep this decision» и «Content in this cut». Поля `beats`, `share_of_total` и `on_beat` добавлены мной, в найденных схемах их нет.

### Gaps

Открытые вопросы и утверждения, которые не удалось проверить:

- Работает ли rea-video на Windows и в окружении n8n, сколько времени занимает разбор 30-секундного Reel и сколько весит установка. Проверяется одним запуском.
- Насколько хорош rea-video именно на тревел-нарезках (быстрые склейки, спид-рампы, вспышки, дрон). В его примерах таких роликов нет, а цифры точности получены автором на 9–16 своих видео.
- Правдива ли оценка «Hypit слаб на роликах под музыку»: это слова автора конкурирующего проекта.
- Какие модели Gemini актуальны и сколько стоит разбор: список моделей в документации и в анонсе расходится, цены не проверял.
- Музыка: что именно разрешено бизнес-аккаунту отеля в Instagram и можно ли использовать трендовый звук. Без этого пункт задания «музыка» закрыть нельзя.
- Юридические выводы опираются только на общие положения права США и правила Instagram. Судебная практика, право Индонезии, условия о скрейпинге Reels и требования к маркировке AI-контента не проверены.
- Качество автоматического подбора своих шотов под слоты никем не измерено. Для тестового это надо показать на своём примере и честно описать долю ручных замен.
- Мнения практиков на Reddit, X и YouTube о клонерах и о точности video-to-prompt не собраны: закончился бюджет веб-поиска. Если нужно, этот кусок стоит доисследовать отдельным заходом.
- Не подтверждено, что в CapCut и в Kling нет нужных функций: по обоим есть только косвенные или неполные данные.
- Звёзды у rea-video, Hypit и OpenMotion росли очень быстро. Отличить живой интерес от накрутки по доступным данным нельзя.
