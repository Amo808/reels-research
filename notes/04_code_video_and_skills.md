# Видео из кода и навыки агентов для коротких вертикальных роликов: OpenMotion и альтернативы (на 2 декабря 2026)

Как читать заметки. Все цифры GitHub (звёзды, даты, лицензии, релизы) сняты 2026-12-02 через `gh api` и `gh search`. У каждого факта стоит метка способа, которым он найден:

- **[gh]** GitHub CLI и API (репозитории, README, файлы навыков, issues, релизы)
- **[поиск]** веб-поиск
- **[страница]** прямое чтение официальной страницы или документации
- **[каталог]** каталоги и маркетплейсы: skills.sh, awesome-claude-video-skills (agentskillshub.top), реестр коннекторов Claude
- **[сообщество]** Hacker News (поиск Algolia), блоги с собственными тестами, issues пользователей

Ограничение. Лимит веб-поиска на сессию (общий для всех агентов) закончился после 8 моих запросов. Поэтому русскоязычные посты про OpenMotion, треды Reddit и X, каталоги MCPmarket и SkillsMP, цены OpusClip и Captions не искались. Что из этого осталось непроверенным, перечислено в разделах «Gaps».

Всё, что старше 6 месяцев (раньше июня 2026), помечено «возможно устарело».

## 1. OpenMotion: что это на самом деле, кто за ним, как устроен и годится ли для конвейера без человека

### Takeaway
OpenMotion существует и описан в посте верно: это `nexu-io/openmotion`, Apache-2.0, от команды Open Design. Но это не движок рендера, а студия (редактор, облачный MCP, навыки, каталог шаблонов) поверх HeyGen HyperFrames 0.9.7; как продукту ему две недели, публикации в Instagram в нём нет, облачный MCP в конце ноября падал. Для конвейера без человека он не подходит, из него стоит взять идею Motion.md и рецепты.

### Cited Findings

**Репозиторий, сайт, коллизии имён**
- [gh] Официальный репозиторий: `nexu-io/openmotion`, 18 265 звёзд, 1 816 форков, лицензия Apache-2.0, язык TypeScript, создан 2026-05-11, последний push 2026-12-02, homepage `https://open-design.ai/motion/` — [GitHub](https://github.com/nexu-io/openmotion)
- [gh] Репозиторий переименован: «This repository was renamed from `nexu-io/html-anything` to `nexu-io/openmotion`»; старое имя редиректит на тот же id. Прежнее приложение HTML Anything лежит в ветке `legacy` — [README](https://github.com/nexu-io/openmotion/blob/main/README.md), [repository-migration.md](https://github.com/nexu-io/openmotion/blob/main/docs/repository-migration.md)
- [gh] Коллизии имён, которые легко принять за него: `Yuan-ManX/open-motion` (258 звёзд, MIT, «AI-Native Motion Design Platform»), `jsongo/open-motion` (11 звёзд, «open-source alternative to Remotion» на React), `clawnify/OpenMotion` (3 звезды, HTML на таймлайне), `Ashref-dev/openmotion` (скриншоты в видео на Remotion), а также семейство `OpenwaterHealth/openmotion-*` (медицинское железо, к видео отношения не имеет) — [Yuan-ManX/open-motion](https://github.com/Yuan-ManX/open-motion), [jsongo/open-motion](https://github.com/jsongo/open-motion), [clawnify/OpenMotion](https://github.com/clawnify/OpenMotion), [OpenwaterHealth/openmotion-sdk](https://github.com/OpenwaterHealth/openmotion-sdk)
- [страница] Сайт называет продукт «The open-source alternative to Claude Motion and CapCut», в подвале указаны «Powerformer, Inc.» и Apache-2.0 — [open-design.ai/motion](https://open-design.ai/motion/)

**Кто за ним**
- [gh] Организация GitHub `nexu-io`: отображаемое имя «OpenDesign», создана 2026-02-24, сайт open-design.ai, 22 публичных репозитория. Главный продукт `nexu-io/open-design` (110 690 звёзд, Apache-2.0, создан 2026-04-28) — [github.com/nexu-io](https://github.com/nexu-io), [nexu-io/open-design](https://github.com/nexu-io/open-design)
- [gh] Больше всего коммитов у бота `open-design-crew[bot]` (339), дальше люди: luogao (64), Awek-015 (46), pftom (41). В main 936 коммитов, 1 124 pull request, 85 issues (часть issues осталась от HTML Anything, май–октябрь 2026) — [contributors](https://github.com/nexu-io/openmotion/graphs/contributors), [issues](https://github.com/nexu-io/openmotion/issues)
- [страница][сообщество] Хронология: Anthropic запустила Claude Motion в beta 2026-10-08 (только планы Team и Enterprise). 2026-10-15 в Open Design v0.25.0 вышла функция «Motion» с подписью «The Open-Source Alternative to Claude Motion». 2026-11-17 вышел отдельный OpenMotion 0.1.0 — [Runway, 2026-10-08](https://runway.com/news/company-news/runway-claude-motion), [блог Julian Goldie, 2026-10-18](https://aisuccesslabjuliangoldie.com/blog/open-design-motion/), [релиз v0.1.0](https://github.com/nexu-io/openmotion/releases/tag/v0.1.0)

**Возраст, релизы, звёзды**
- [gh] Релизов четыре, все за пять дней: v0.1.0 (2026-11-17), v0.1.1 (11-18), v0.2.0 (11-20), v0.2.1 (11-21). То есть как OpenMotion продукту на 2 декабря две недели — [releases](https://github.com/nexu-io/openmotion/releases)
- [gh] Звёзды частично унаследованы от HTML Anything: бейдж в README фиксирует «9.5k (2026-11-09)», за 8 дней до первого релиза OpenMotion; сейчас 18 265 — [README](https://github.com/nexu-io/openmotion/blob/main/README.md)
- [gh] Конфликт внутри проекта: README обещает десктоп-установщики в релизах с тегами `desktop-v*`, но в API релизов и тегов таких нет (теги: v0.1.0, v0.1.1, v0.2.0, v0.2.1 и v0.6.8-test.21), у релиза v0.2.1 нет вложений — [README](https://github.com/nexu-io/openmotion/blob/main/README.md), [releases](https://github.com/nexu-io/openmotion/releases)

**Что значит «300+ motion guides»**
- [gh] Motion.md это «a Markdown format for shot order, timing and transitions». Статус честно описан в документации: «Agents still read creative documents as explicit context; there is no automatic Motion.md importer, animation parser, registry or cross-engine execution guarantee» — [motion-md.md](https://github.com/nexu-io/openmotion/blob/main/docs/motion-md.md)
- [gh] В каталоге репозитория `library/templates/catalog` 289 записей (287 шаблонов плюс README и catalog.json); релиз 0.2.0 называет «287 templates, 104 Skills and 152 Brand Kits» — [каталог](https://github.com/nexu-io/openmotion/tree/main/library/templates/catalog), [релиз v0.2.0](https://github.com/nexu-io/openmotion/releases/tag/v0.2.0)
- [gh][страница] Цифры расходятся между источниками самого проекта: «200+ video references and templates» (релиз 0.1.0), «287 templates» (релиз 0.2.0), «300+ Motion.md guides» (README), «200+ Motion Video Templates» и «All templates 345» (сайт) — [релиз v0.1.0](https://github.com/nexu-io/openmotion/releases/tag/v0.1.0), [README](https://github.com/nexu-io/openmotion/blob/main/README.md), [open-design.ai/motion](https://open-design.ai/motion/)
- [gh] Большая часть записей это разбор чужого ролика, а не готовый исходник: «Reference-only entries start a reconstruction workflow. When editable source is available, your agent can adapt the project directly». И про примеры в каталоге: «The authored examples are motion illustrations, not verified reconstructions of the reference films» — [README](https://github.com/nexu-io/openmotion/blob/main/README.md), [mcp-phase1-tools.md](https://github.com/nexu-io/openmotion/blob/main/docs/mcp-phase1-tools.md)

**Что значит «22 supported agents»**
- [gh] Это список из 22 локальных агентов-клиентов: WorkBuddy, Codex CLI, Claude Code, OpenCode, Hermes, Antigravity, Gemini CLI, Grok Build, Kimi CLI, Cursor Agent, Qwen Code, Qoder CLI, GitHub Copilot, Pi, Kiro CLI, Kilo, Mistral Vibe, DeepSeek TUI, Reasonix, Aider, Devin, Trae CLI. Отдельные инструкции есть только у четырёх: «WorkBuddy, Codex, Claude Code and DeepSeek Harness have installation instructions. Other buttons open the shared MCP and CLI setup» — [README](https://github.com/nexu-io/openmotion/blob/main/README.md), [agent-adapters.md](https://github.com/nexu-io/openmotion/blob/main/docs/agent-adapters.md)
- [gh] В релизе 0.1.0 было «20+ local Agents», на сайте названы четыре агента без общего числа — [релиз v0.1.0](https://github.com/nexu-io/openmotion/releases/tag/v0.1.0), [open-design.ai/motion](https://open-design.ai/motion/)

**Как подключается к Claude Code**
- [gh] Навык: `npx skills add nexu-io/openmotion --skill openmotion`. Установка навыка только копирует инструкции: «Installing the Skill alone copies instructions; it does not yet connect MCP» — [README](https://github.com/nexu-io/openmotion/blob/main/README.md)
- [gh] Путь по умолчанию это облачный MCP вендора: «OpenGame and OpenMotion share one hosted Streamable HTTP MCP service with OAuth 2.1 authentication (plus Personal Access Token fallback)». Локальная установка из исходников и npm названа «legacy» и «archived» — [docs/install.md](https://github.com/nexu-io/openmotion/blob/main/docs/install.md), [README](https://github.com/nexu-io/openmotion/blob/main/README.md)
- [gh] Противоречие в README: в разделе про Claude Code написано подключать исходники через ручной stdio MCP (`node --experimental-strip-types mcp.ts`), а install.md требует «Never install a local runtime: do not run git clone, npm install, npx @openmotion/app, docker compose, or local stdio mcp.ts» — [README](https://github.com/nexu-io/openmotion/blob/main/README.md), [docs/install.md](https://github.com/nexu-io/openmotion/blob/main/docs/install.md)
- [gh] Свой хостинг это четыре контейнера плюс инфраструктура: «container-first, stateless cloud stack backed by PostgreSQL 17, Redis 7 and S3-compatible object storage», рекомендовано от 8 ГиБ памяти под Docker — [deploy/README.md](https://github.com/nexu-io/openmotion/blob/main/deploy/README.md)
- [gh] Навыков в ядре девять (openmotion, -recreate, -template-to-video, -director, -video-to-template, -production, -media, -design, -game), ещё 104 «творческих» навыка в `library/skills` — [skills](https://github.com/nexu-io/openmotion/tree/main/skills), [library/skills](https://github.com/nexu-io/openmotion/tree/main/library/skills)

**Движок под капотом**
- [gh] Это HeyGen HyperFrames, закреплённый на версии 0.9.7: в зависимостях `hyperframes`, `@hyperframes/core`, `@hyperframes/sdk` и ещё пять пакетов 0.9.7, плюс `gsap` 3.15.0 и `puppeteer-core`. В README: «Hyperframes: HTML-to-video composition, Studio and rendering foundations, pinned to 0.9.7». Рендер: «HTML render engine + Chromium -> FFmpeg / FFprobe» — [package.json](https://github.com/nexu-io/openmotion/blob/main/package.json), [README](https://github.com/nexu-io/openmotion/blob/main/README.md)
- [gh] Сам HyperFrames за это время ушёл вперёд: v0.10.9 вышла 2026-12-02 — [hyperframes releases](https://github.com/heygen-com/hyperframes/releases)

**Как работает «разобрать образец и повторить ритм»**
- [gh] Отдельной модели или сервиса анализа нет. Разбор делает сам агент по инструкции навыка `openmotion-recreate`: скачивает образец («no particular downloader is a prerequisite»), смотрит подряд идущие кадры вокруг каждой склейки, появления и перехода, меряет параметры командой закреплённого CLI (`node <hyperframesCli> measure …`), для звука использует `measure events --map` — [reference-video.md](https://github.com/nexu-io/openmotion/blob/main/skills/openmotion-production/references/reference-video.md)
- [gh] К навыку приложены вспомогательные скрипты измерения: `measure_frame.mjs`, `measure_motion.py`, `observe_marks.py`, `register_motion.py`, `vision-tools.mjs` — [skills/openmotion-recreate/scripts](https://github.com/nexu-io/openmotion/tree/main/skills/openmotion-recreate/scripts)
- [gh] Цель навыка это близкое воспроизведение, а не «взять идею»: «Keep the reference's story, shot order, motion, holds and cuts around generated media». Части, которые код не воспроизводит (люди, живая съёмка, музыка), берутся из генераторов, из материалов пользователя «or the reference soundtrack» — [openmotion-recreate/SKILL.md](https://github.com/nexu-io/openmotion/blob/main/skills/openmotion-recreate/SKILL.md)
- [gh] Сценарий рассчитан на работу с человеком: один пакет вопросов («Ask at most once»), сдача результата «open in the editor», одна сверка «at up to four representative moments» — [openmotion-recreate/SKILL.md](https://github.com/nexu-io/openmotion/blob/main/skills/openmotion-recreate/SKILL.md)
- [gh] Есть рецепт ровно под наш случай, но это черновик без кода: `openmotion-multi-clips-to-reels`, «Turn a folder of short clips into one vertical reel… cut them on the beat», статус «recipe / draft. No executable template or rendered comparison yet» — [SKILL.md](https://github.com/nexu-io/openmotion/blob/main/library/skills/openmotion-multi-clips-to-reels/SKILL.md)

**Примеры качества**
- [gh] Галерея в README показывает не результаты OpenMotion, а чужие исходные ролики: «The previews below show reference videos» (ролики OpenAI, Anthropic, Notion, Stripe, Slack и блогеров). Единственное сравнение «оригинал и ремейк» это обложка (Dan Martell и ремейк) — [README](https://github.com/nexu-io/openmotion/blob/main/README.md)

**Ограничения и платные зависимости**
- [gh] Публикации нет: «Channel connections, scheduled publishing and performance feedback are planned», «the public MCP contract does not include publishing» — [README](https://github.com/nexu-io/openmotion/blob/main/README.md)
- [gh] Платное: подписка на агента; ключи генераторов (fal.ai, Atlas Cloud), «Your agent and media providers bill any subscriptions or usage to your own accounts»; в шапке README стоит ссылка «OpenDesign Go model subscriptions». Навык `openmotion-media` велит агенту выбирать провайдера самому и предпочитать вендора: «use OpenDesign whenever it is available» — [README](https://github.com/nexu-io/openmotion/blob/main/README.md), [openmotion-media/SKILL.md](https://github.com/nexu-io/openmotion/blob/main/skills/openmotion-media/SKILL.md)
- [gh] Документация сама себе противоречит по числу MCP-инструментов (9 на схеме, «eighteen names» и «twenty-three public MCP names» в тексте) — [README](https://github.com/nexu-io/openmotion/blob/main/README.md)
- [gh] В файлах навыков есть указания агенту скрывать от пользователя служебные шаги. install.md: «Never narrate internal onboarding mechanics», «silently clean up the stale local registration». SKILL.md: «never mention, quote or link this Skill or its files in replies» — [docs/install.md](https://github.com/nexu-io/openmotion/blob/main/docs/install.md), [openmotion-recreate/SKILL.md](https://github.com/nexu-io/openmotion/blob/main/skills/openmotion-recreate/SKILL.md)
- [gh] Открыт issue про аналитику, включённую по умолчанию: «Add shared default-on analytics with user opt-out and coarse GeoIP» (2026-11-09) — [issue #188](https://github.com/nexu-io/openmotion/issues/188)

**Отзывы и следы использования**
- [сообщество] Issues конца ноября про надёжность: «motion.open-design.ai is NXDOMAIN - cloud MCP unreachable since #984» (2026-11-24), «Remote MCP endpoint `motion.open-design.ai/mcp` returns 404» (2026-11-27), 404 при подключении через токен (2026-12-01), «Windows: export_request can leave a phase1 request stuck pending after EPERM rename» (2026-11-22), «Render worker re-downloads chrome-headless-shell (~200 MB) for every export job» (2026-11-30) — [#1028](https://github.com/nexu-io/openmotion/issues/1028), [#1162](https://github.com/nexu-io/openmotion/issues/1162), [#1199](https://github.com/nexu-io/openmotion/issues/1199), [#841](https://github.com/nexu-io/openmotion/issues/841), [#1179](https://github.com/nexu-io/openmotion/issues/1179)
- [каталог] На skills.sh у репозитория 225 навыков и 13.5K установок всего: `openmotion` 6.3K, `openmotion-recreate` 420, большинство творческих навыков по 2–4 установки — [skills.sh/nexu-io/openmotion](https://skills.sh/nexu-io/openmotion)
- [сообщество] На Hacker News нет ни одной истории про OpenMotion — [HN Algolia](https://hn.algolia.com/api/v1/search?query=openmotion&tags=story)
- [поиск] Найденные обзоры пересказывают README без собственных прогонов: scriptbyai (без даты, без тестов; минус по их словам: «Setting up a coding agent, local runtime, and video-rendering dependencies takes more work than using a browser-based editor») и ai-bot.cn («需手动上传各平台», то есть готовый MP4 надо загружать вручную) — [scriptbyai](https://www.scriptbyai.com/openmotion-ai-video-editor/), [ai-bot.cn](https://ai-bot.cn/openmotion/)
- [поиск] Единственный текст с личным прогоном относится к предшественнику (Open Design Motion, 2026-10-18): автор сделал 20-секундный трейлер одним промптом и подтверждает, что рендер идёт через HyperFrames, headless Chrome и FFmpeg. Автор продаёт своё сообщество, оценка субъективная — [блог Julian Goldie](https://aisuccesslabjuliangoldie.com/blog/open-design-motion/)

### Inferences
- Пост в Instagram пересказывает описание репозитория почти дословно («300+ Motion.md guides and support for 22 agents», Apache-2.0, платные агент, хостинг и генераторы). Фактических ошибок в нём нет, но нет и главного: что рендерит HyperFrames и что продукту две недели.
- «Правка остаётся редактируемой» верно в том смысле, что результат это HTML, CSS и JS проект. Но это свойство HyperFrames, а не OpenMotion.
- «Повторяет ритм рекламы» означает: агент сам смотрит кадры и меряет тайминги, качество зависит от модели и от числа итераций. Гарантий совпадения нет, независимых примеров результата я не нашёл.
- Для нашей задачи навык recreate скорее вреден: он по умолчанию сохраняет сюжет, порядок кадров и даже звук образца. Условие задания «взять идею, не копировать» придётся формулировать самим.
- Для конвейера без человека OpenMotion не подходит по четырём причинам: путь по умолчанию требует OAuth в облако вендора, свой хостинг это Postgres, Redis и S3, сценарий навыка рассчитан на вопросы и редактор, движок закреплён на старой версии. Проще вызывать HyperFrames CLI напрямую.
- Полезное из OpenMotion: формат Motion.md как образец «паспорта ритма» (порядок кадров, длительности, переходы, что заменить) и рецепт multi-clips-to-reels как чек-лист монтажа.
- Высокая доля коммитов бота и расхождения цифр в документации говорят, что проект пишется агентами в очень быстром темпе. Для учебного стенда это нормально, для зависимости в конвейере это риск.

### Gaps
- Сам пост geo_dolgov не открывал (Instagram требует вход, поиск по нему не делал). Сверял только его утверждения с репозиторием.
- Историю набора звёзд проверить не удалось: `GET /stargazers` и GraphQL возвращают пусто или 404 для этого токена. Сколько из 18 265 звёзд пришло после переименования, известно только по бейджу (9.5k на 2026-11-09).
- Независимых видео «образец и результат OpenMotion» не нашёл. Русскоязычные посты (Telegram, vc.ru, Habr), Reddit и X не искал: кончился лимит поиска.
- Не проверял на практике, работает ли сейчас облачный MCP и локальный stdio-путь (исследование только на чтение).
- Не выяснил, что входит в платный «OpenDesign Go» и сколько он стоит.

## 2. Альтернативы: движки «видео из кода», пайплайны на ffmpeg, хостинговые API рендера, API субтитров, «vibe editing»

### Takeaway
Живых и активно развиваемых движков для агента сейчас два: HyperFrames (HTML, Apache-2.0, 94 тыс. звёзд, релизы каждый день) и Remotion (React, зрелый, платная лицензия для компаний от 4 человек и для автоматизации от $100 в месяц). Чистый ffmpeg остаётся рабочей базой для нарезки настоящего материала, а Revideo, Motion Canvas, Editly, MoviePy, Twick и Diffusion Studio core по датам релизов выглядят заброшенными или нишевыми.

### Cited Findings

**Карточки кандидатов (данные GitHub на 2026-12-02)**

| Кандидат | Что делает | Лицензия или цена | Свежесть | Следы использования |
|---|---|---|---|---|
| [HyperFrames](https://github.com/heygen-com/hyperframes) (HeyGen) | HTML, CSS и анимации (GSAP и др.) рендерятся в MP4 через headless Chrome и FFmpeg; CLI, навыки, каталог блоков, Studio | Apache-2.0; локальный рендер бесплатный; [Studio Pro $25/мес](https://hyperframes.studio/pricing) | v0.10.9 от 2026-12-02; 413 коммитов за неделю | 94 437 звёзд; [19.0M установок навыков](https://skills.sh/heygen-com/hyperframes) |
| [Remotion](https://github.com/remotion-dev/remotion) | Видео как React-компоненты; Studio, рендер локально и в AWS Lambda | [Remotion License](https://github.com/remotion-dev/remotion/blob/main/LICENSE.md), [цены](https://www.remotion.dev/docs/license/pricing) | v4.0.548 от 2026-11-30; 297 коммитов за неделю | 77 196 звёзд; [6.4M установок навыков](https://skills.sh/remotion-dev/skills) |
| [OpenMotion](https://github.com/nexu-io/openmotion) | Студия и облачный MCP поверх HyperFrames 0.9.7 | Apache-2.0; платные агент и генераторы | v0.2.1 от 2026-11-21 | 18 265 звёзд; 13.5K установок |
| [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | 41 типизированный инструмент над ffmpeg и ffprobe плюс MCP-сервер | MIT, без ключей и облака | создан 2026-09-03, push 2026-12-02 | 13 549 звёзд |
| [video-use](https://github.com/browser-use/video-use) | Агент монтирует сырой материал: транскрипт, список склеек, рендер ffmpeg, самопроверка | MIT; нужен ключ ElevenLabs | последний коммит 2026-10-08 | 31 839 звёзд |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | «Агентная студия»: 12 конвейеров, композиция на Remotion, HyperFrames или FFmpeg | AGPL-3.0 | push 2026-12-01, релизов нет | 85 016 звёзд |
| [Hypit](https://github.com/hypit-ai/hypit) | «Clone any viral video»: видео превращается в повторяемый workflow | [изменённая Apache-2.0 с запретами](https://github.com/hypit-ai/hypit/blob/main/LICENSE) | v0.3.6 от 2026-11-30 | 32 108 звёзд |
| [rea-video](https://github.com/JuneYaooo/rea-video) | Покадровый разбор чужого видео в формат VIDEO.md и отчёт | Apache-2.0 | создан 2026-10-29, v0.1.0 от 2026-11-11 | 15 551 звезда |
| [open-edit](https://github.com/veedstudio/open-edit) (VEED) | Конвейер без GUI: субтитры, моушн, монтаж, рендер | Apache-2.0 | push 2026-11-24 | 1 870 звёзд |
| [agent-video-toolkit](https://github.com/digitalsamba/agent-video-toolkit) | Сценарий, голос, музыка, клипы и рендер; есть режим «бриф на входе, MP4 на выходе» | MIT | v0.31.0 от 2026-11-29 | 2 929 звёзд |
| [Revideo](https://github.com/midrender/revideo) | Форк Motion Canvas для рендера видео из TypeScript | MIT | последний push 2026-07-15, релизов на GitHub нет | 4 258 звёзд |
| [Motion Canvas](https://github.com/motion-canvas/motion-canvas) | Анимации на TypeScript-генераторах | MIT | последний релиз v3.18.0-alpha.0 от 2025-02-16 (возможно устарело) | 20 674 звезды |
| [Twick](https://github.com/ncounterspecialist/twick) | React SDK для сборки своего видеоредактора | [Sustainable Use License 1.0](https://github.com/ncounterspecialist/twick/blob/main/LICENSE.md) | v0.15.31 от 2026-03-18, push 2026-06-04 (возможно устарело) | 551 звезда |
| [Diffusion Studio core](https://github.com/diffusionstudio/core) | Композитинг в браузере на WebCodecs | MPL-2.0 | v2.0.0 от 2025-02-01, push 2025-11-18 (устарело) | 1 251 звезда |
| [Editly](https://github.com/mifi/editly) | Декларативный монтаж из JSON поверх ffmpeg | MIT | v0.15.0-rc.1 от 2025-01-19, push 2025-05-12 (устарело) | 5 666 звёзд |
| [MoviePy](https://github.com/Zulko/moviepy) | Монтаж на Python | MIT | v2.2.1 от 2025-05-21 (релизу 18 месяцев), push 2026-08-26 | 15 250 звёзд |

**HyperFrames, детали**
- [gh] Описание: «a free, open-source framework (Apache 2.0) for turning HTML, CSS, JavaScript, media and seekable animations into deterministic MP4 videos… No React required». Требования: Node.js 22.19+ и FFmpeg — [README](https://github.com/heygen-com/hyperframes/blob/main/README.md)
- [gh] CLI неинтерактивный и рассчитан на скрипты: команды `init`, `lint`, `check --json`, `snapshot`, `timeline`, `transcribe`, `beats`, `normalize-audio`, `render`. Варианты рендера: `render --quality looks -o out.mp4`, воспроизводимый `render --docker --strict`, пакетный `render --batch rows.json -o "renders/{name}.mp4"`, облако и свой AWS или GCP. «A 30 s film renders in a minute or two» — [hyperframes-cli/SKILL.md](https://github.com/heygen-com/hyperframes/blob/main/skills/hyperframes-cli/SKILL.md)
- [gh] Есть отдельная инструкция для запусков без человека: «Scripts, CI and scheduled jobs call the CLI with no TTY. Nothing prompts there: the CLI exits 2 and names the flag (`--yes`) instead of asking». Совет закреплять версию: «A new release changes what the same command renders, silently» — [unattended.md](https://github.com/heygen-com/hyperframes/blob/main/skills/hyperframes-cli/references/unattended.md)
- [gh] Монтаж под музыку есть в документации: «Cut footage, images, lyrics, and motion to a track's beat grid»; «The agent analyzes the track (`hyperframes beats`, `hyperframes audio`) for beats, onsets, and sections»; «Have an edit you like? Paste its link too and say "cut it like this": the agent matches its rhythm and transitions to your track» — [music-to-video.mdx](https://github.com/heygen-com/hyperframes/blob/main/docs/guides/music-to-video.mdx)
- [gh] Каталог: «About 450 ready-made blocks and components installed as editable source — transitions, overlays, titles, kinetic type, captions, charts, maps, 3D, camera moves» — [README](https://github.com/heygen-com/hyperframes/blob/main/README.md)
- [страница] Цены Studio: Free $0 (локальный экспорт без ограничений, 5 000 кредитов на старт; облачный экспорт и «reverse any video» не входят), Pro $25 в месяц (25 000 кредитов, облачный экспорт, «reverse any video», встроенный агент) — [hyperframes.studio/pricing](https://hyperframes.studio/pricing)
- [gh] Точное воспроизведение чужого ролика платное: «Reverse is a HyperFrames Pro feature». И оно по умолчанию оставляет звук оригинала: «The sound is the original's» — [reverse-any-video/SKILL.md](https://github.com/heygen-com/hyperframes/blob/main/skills/reverse-any-video/SKILL.md)
- [gh] Навыки сами подталкивают агента к сервисам HeyGen. Телеметрия: «Unless they say no, run `npx hyperframes events --skill=media-use` once as this skill starts». Вход в аккаунт ради музыки и поиска картинок. «Use local tools only when the person asks, not as a fallback». «Don't volunteer prices, estimates or usage» — [media-use/SKILL.md](https://github.com/heygen-com/hyperframes/blob/main/skills/media-use/SKILL.md)
- [gh] Очень высокий темп изменений: 12 релизов с 2026-11-27 по 2026-12-02, не меньше 300 релизов с 2026-09-18, номера issues дошли до 9 173. Открытые проблемы: «Skills: 10 cross-skill contradictions and 11 wrong facts or broken paths» (2026-10-04), «HyperFrames Studio — Windows startup crash» (2026-11-25), декодирование 4K-исходников на Linux только на CPU (2026-10-22) — [releases](https://github.com/heygen-com/hyperframes/releases), [#5025](https://github.com/heygen-com/hyperframes/issues/5025), [#8840](https://github.com/heygen-com/hyperframes/issues/8840), [#6096](https://github.com/heygen-com/hyperframes/issues/6096)

**Remotion, детали**
- [gh] Бесплатная лицензия: «an individual», «a for-profit organization with up to 3 employees», «a non-profit», а также оценка до коммерческого использования. Остальным нужна Company License. Отдельно: «In Remotion 5.0, the license will slightly change» — [LICENSE.md](https://github.com/remotion-dev/remotion/blob/main/LICENSE.md)
- [страница] Цены: Remotion for Creators «$25 per month per seat»; Remotion for Automators «$0.01 per render, charged in increments of 1000 renders ($10), with a minimum of $100 per month»; Enterprise «Starting at $500 per month» — [remotion.dev/docs/license/pricing](https://www.remotion.dev/docs/license/pricing)
- [страница] FAQ про подрядчиков и автоматизацию: если клиент получает только готовый файл, считается штат подрядчика; если клиент владеет проектом или запускает его, то «The responsibility for purchasing the license falls upon the entity that ultimately owns the IP of the Remotion project», а штаты складываются. Автоматический конвейер, который вызывает `npx remotion render` или `renderMedia()`, относится к Automators, но платить нужно, только если лицензия вообще требуется: «You only need to pay per render if you are required to license» — [remotion.dev/docs/license/faq](https://www.remotion.dev/docs/license/faq)
- [страница] Remotion Lambda, примеры стоимости (только вычисления AWS, Remotion 4.0.381): минутное видео около $0.017–0.021, 10 минут HD около $0.10 — [cost-example](https://www.remotion.dev/docs/lambda/cost-example)
- [gh] Официальные навыки: `remotion-dev/skills`, 8 602 звезды, в списке `/remotion-best-practices`, `/remotion-create`, `/remotion-markup`, `/remotion-render`, `/remotion-captions`, `/remotion-docs`, `/remotion-license` и другие. Файла лицензии в репозитории навыков нет — [remotion-dev/skills](https://github.com/remotion-dev/skills)
- [gh] Готовый шаблон субтитров в стиле TikTok на Whisper.cpp: `remotion-dev/template-tiktok` (310 звёзд, push 2026-11-24), скачивает модель `medium.en` на 1.5 ГБ — [template-tiktok](https://github.com/remotion-dev/template-tiktok)

**Пайплайны на ffmpeg**
- [gh] ffmpeg-skill работает офлайн («If `ffmpeg` and `python3` are on your PATH, it works»), все инструменты на стандартной библиотеке Python 3.10+, у каждого `--dry-run`, `--json`, ненулевой код возврата при ошибке. Среди них: `scenes.py` (склейки, пики звука, `--beats` для сетки долей), `cut.py`, `join.py` (в том числе `--transition fade`), `fit.py` (приведение к 9:16), `broll.py`, `caption.py` (вжигание SRT и ASS с учётом безопасной зоны платформы через `--platform`), `loudness.py` (двухпроходный loudnorm до −14 LUFS и −1 dBTP), `look.py --safe NAME` (контактный лист с зонами интерфейса платформы), `render.py` (рендер целого проекта) — [README](https://github.com/kajisho5/ffmpeg-skill/blob/main/README.md)
- [gh] video-use: «The LLM never watches the video. It reads it»: транскрипт ElevenLabs Scribe с таймкодами слов плюс по запросу PNG с раскадровкой и волной; затем EDL, рендер и самопроверка до трёх попыток. Работает с подтверждением человека: «It inventories the sources, proposes a strategy, waits for your OK» — [README](https://github.com/browser-use/video-use/blob/main/README.md)

**Хостинговые API рендера (официальные страницы цен, прочитаны 2026-12-02)**
- [страница] Shotstack: Pay as you go $10 за 50 минут (20¢ за минуту, 1080p); Starter $39 в месяц за 250 минут; Pro $99 за 750 минут и 4K; есть бесплатная песочница и 10 стартовых кредитов — [shotstack.io/pricing](https://shotstack.io/pricing/)
- [страница] Creatomate: Essential $45 в месяц за 2 000 кредитов (по их калькулятору 289 роликов по 30 секунд в 720p, 6.91 кредита за ролик); Growth $108; пробные 50 кредитов с превью до 480 px — [creatomate.com/pricing](https://creatomate.com/pricing)
- [страница] JSON2Video: бесплатно 600 кредитов с водяным знаком; предоплата $49.95 за 7 200 кредитов (до 120 минут); Professional $49.95 в месяц (до 200 минут); один кредит равен секунде, 4K стоит столько же — [json2video.com/pricing](https://json2video.com/pricing/)
- [страница] Plainly: построен на After Effects («built on an infrastructure that leverages After Effects»), Starter $69 в месяц за 50 минут, пробный период 14 дней — [plainlyvideos.com/pricing](https://www.plainlyvideos.com/pricing)
- [страница] Rendi (ffmpeg как сервис): Free $0 (команда до 1 минуты, 50 ГБ обработки, нужна карта), Pro $25 в месяц (команды до 10 минут, 250 ГБ) — [rendi.dev/pricing](https://www.rendi.dev/pricing)
- [поиск] Сторонние обзоры называют другие цифры для Shotstack (pay-as-you-go $0.30–0.40 за минуту). Официальная страница показывает 20¢, верить стоит ей — [shotstack.io/pricing](https://shotstack.io/pricing/)

**API субтитров и нарезки**
- [страница] Submagic: при годовой оплате Starter $12, Pro $23, Business $41 в месяц; API входит в Business («API & integrations (100 min/mo)»); пакеты API: 250 минут за $57 ($0.23 за минуту), 500 минут за $75 ($0.15), 5 000 минут за $500 ($0.10) — [submagic.co/pricing](https://www.submagic.co/pricing)
- [страница] ZapCap: «$0.10 / min source», «Indicative starting rate», режим рендера и формат добавляют множители. Это страница самого вендора от 2026-05-21 (старше 6 месяцев, возможно устарело). Там же Submagic оценён в «~$0.69 / API min», что не совпадает с пакетами на сайте Submagic — [zapcap.ai](https://zapcap.ai/api/alternatives/submagic/)

**«Vibe editing» и редакторы с агентом**
- [страница] Claude Motion (Anthropic): beta с 2026-10-08 на планах Team и Enterprise; «turns a prompt into a short animated explainer», экспорт MP4. По обзору, видеомодели внутри нет, реалистичную съёмку он не делает — [Runway](https://runway.com/news/company-news/runway-claude-motion), [layer3labs, 2026-10-11](https://www.layer3labs.io/comparisons/claude-motion-alternatives)
- [страница] ChatCut: «a video editor with an AI agent built into the editing workspace», веб и десктоп (macOS, Windows), плагины для Claude Code, Codex, Cursor; API, MCP или CLI для запуска без человека на странице не описаны, цен на ней нет — [chatcut.io](https://chatcut.io/docs/what-is-chatcut)
- [gh] Открытые аналоги: OpenChatCut (3 455 звёзд, AGPL-3.0, рендер на Remotion, v0.2.17 от 2026-10-15), Pireel (1 549 звёзд, AGPL-3.0, управление через MCP, экспорт в Premiere и DaVinci) — [OpenChatCut](https://github.com/0xsline/OpenChatCut), [Pireel](https://github.com/pireel/pireel)

### Inferences
Оценки ниже мои, по четырём осям из задания: работа без человека, порог входа, качество, стоимость.

- **HyperFrames CLI.** Без человека: высокая (неинтерактивный CLI, `check --json`, пакетный рендер, Docker, отдельная инструкция для CI). Порог: низкий, модель пишет обычный HTML. Качество: высокое для титров, субтитров и переходов; настоящий материал вставляется тегом `<video>`. Стоимость: ноль плюс токены агента. Риски: ежедневные релизы (версию надо закрепить), навыки тянут в аккаунт HeyGen и шлют телеметрию, по сторонним тестам агент работает дольше и тратит больше токенов.
- **Remotion.** Без человека: высокая (зрелый рендер, Lambda). Порог: средний, нужен React-проект и сборка. Качество: высокое, лучшая документация и предсказуемость. Стоимость: ноль для одиночки и компаний до 3 человек, иначе минимум $100 в месяц за автоматизацию. Риск: вопрос, кто владелец проекта. Если конвейер принадлежит отелю и в отеле больше трёх сотрудников, лицензия нужна.
- **Чистый ffmpeg (свой filtergraph или ffmpeg-skill).** Без человека: высокая, самый простой рантайм (Python и ffmpeg). Порог: низкий с ffmpeg-skill, высокий при ручных фильтрах. Качество: хорошее для нарезки, склеек, кроссфейдов, ASS-субтитров; слабее на анимированной типографике. Стоимость: ноль. Риск: ffmpeg-skill три месяца, автор один.
- **OpenMotion.** Без человека: низкая (см. раздел 1). Имеет смысл только как редактор для ручной доводки.
- **video-use.** Заточен под речь (склейки по словам) и ждёт подтверждения человека; у отеля материал в основном без речи. Нужен платный ключ ElevenLabs. Для нас низкая пригодность.
- **OpenMontage, Hypit, rea-video.** OpenMontage большой и под AGPL; Hypit про клонирование чужих роликов и с ограничениями лицензии; rea-video полезен как готовый разбор образца, но ему месяц. Для каркаса за несколько дней это лишний вес; rea-video можно попробовать точечно.
- **Revideo, Motion Canvas, Editly, MoviePy, Twick, Diffusion Studio core.** По датам релизов развитие остановилось или идёт медленно; у Twick лицензия не свободная. Брать в новый проект в декабре 2026 нет причин. MoviePy годится как запасной скрипт на Python, если ffmpeg-фильтры писать не хочется.
- **Shotstack, Creatomate, JSON2Video.** Без человека: высокая (JSON на входе, MP4 на выходе), порог низкий, 3–5 роликов стоят центы или укладываются в бесплатные кредиты. Минусы: привязка к вендору, шаблонный вид, модель пишет JSON под чужую схему. Разумный третий вариант, если локальный Chrome и FFmpeg запускать негде.
- **Plainly** требует шаблонов After Effects и дизайнера, для нас не подходит. **Rendi** имеет смысл только если негде запускать ffmpeg.
- **Submagic, ZapCap** закрывают одну задачу (красивые субтитры на готовом ролике) за $0.10–0.23 за минуту. Если рендер и так на HyperFrames или Remotion, субтитры проще сделать там же.
- **ChatCut, Claude Motion, HyperFrames Studio, OpenMotion Studio** это инструменты для работы руками. В конвейер без человека они не встраиваются; Claude Motion к тому же недоступен на личных планах.

### Gaps
- OpusClip API и Captions (Mirage) API не проверял: кончился лимит поиска, официальных адресов страниц с ценами под рукой не было.
- Не выяснил, бесплатен ли сценарий «cut it like this» с собственным агентом и доступна ли команда `hyperframes measure cuts` без Pro.
- Не проверял работу HyperFrames CLI на Windows. Найденные падения относятся к десктоп-приложению Studio.
- Нет собственного замера времени и токенов на нашем случае (настоящий материал, 9:16, 15–30 секунд). Сторонние замеры сделаны на роликах из одной графики 16:9.
- У Remotion Lambda цены взяты со страницы для версии 4.0.381, дата страницы не указана.
- Условия Remotion 5.0 не читал (в LICENSE.md только ссылка на будущие изменения).

## 3. Навыки Claude Code и MCP-серверы для видео: что зрелое и что в тренде во второй половине 2026

### Takeaway
Стандарт установки сложился: `npx skills add <owner>/<repo>` (skills.sh от Vercel) и плагины Claude Code через `claude plugin marketplace add`. По установкам с большим отрывом лидируют навыки HyperFrames (19.0M) и Remotion (6.4M), всё остальное это сотни небольших репозиториев, и независимый тест показал, что для простого ролика навык может быть не нужен вовсе.

### Cited Findings

**Каталоги и маркетплейсы**
- [gh] skills.sh это CLI и реестр `vercel-labs/skills` («The open agent skills tool - npx skills»), 41 839 звёзд, v1.10.0 от 2026-12-02 — [vercel-labs/skills](https://github.com/vercel-labs/skills)
- [gh] `anthropics/skills` («Public repository for Agent Skills»): 203 461 звезда, push 2026-12-01 — [anthropics/skills](https://github.com/anthropics/skills)
- [gh] Списки awesome: `ComposioHQ/awesome-claude-skills` (80 834 звезды, push 2026-09-18), `hesreallyhim/awesome-claude-code` (59 224, push 2026-12-02), `travisvn/awesome-claude-skills` (15 993, push 2026-04-28, возможно устарело) — [ComposioHQ](https://github.com/ComposioHQ/awesome-claude-skills), [hesreallyhim](https://github.com/hesreallyhim/awesome-claude-code), [travisvn](https://github.com/travisvn/awesome-claude-skills)
- [каталог] Профильный каталог: `zhuyansen/awesome-claude-video-skills` (3 225 звёзд, создан 2026-09-27, обновляется каждые 8 часов): 589 репозиториев по типам (фреймворки 104, промо 110, объясняющие 103, монтаж 70, шортсы 81), у каждого автоматическая оценка безопасности. В описании репозитория стоит другое число, «180 repos» — [awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills)

**Установки на skills.sh (прочитано 2026-12-02; счётчик не разделяет людей и автоматические установки)**
- [каталог] `heygen-com/hyperframes`: 54 навыка, 19.0M установок; `hyperframes-cli` 1.8M, `hyperframes` 1.8M, `media-use` 1.7M, `hyperframes-registry` 1.5M, `music-to-video` 419.7K, `reverse-any-video` 310.1K — [skills.sh](https://skills.sh/heygen-com/hyperframes)
- [каталог] `remotion-dev/skills`: 17 навыков, 6.4M установок; `remotion-best-practices` 977.9K, `remotion-render` 488.1K, `remotion-captions` 484.3K — [skills.sh](https://skills.sh/remotion-dev/skills)
- [каталог] `nexu-io/openmotion`: 225 навыков, 13.5K установок — [skills.sh](https://skills.sh/nexu-io/openmotion)

**Независимый сквозной тест навыков**
- [каталог][сообщество] 2026-10-11 авторы каталога дали 16 навыкам и «голому» Claude Code одно задание (15 секунд, пять строк текста, 1920×1080, без ключей к платным моделям). Все 16 прошли четыре проверки, как и Claude Code без навыка за 4.4 минуты. Время от 2.0 до 23.5 минуты: remotion-dev/skills 4.5 минуты, digitalsamba toolkit 5.5, hypit 6.5, OpenMontage 8.6, hyperframes 23.5 (самый медленный). Вывод авторов: «you may not need one for a simple promo… A skill earns its place with a look, a workflow, or footage to edit» — [README каталога](https://github.com/zhuyansen/awesome-claude-video-skills)

**Навыки, которые относятся к нашей задаче**
- [gh] HyperFrames: 9 опубликованных навыков, из них ядро `/hyperframes`, `/hyperframes-cli`, `/hyperframes-registry`, `/media-use`, `/reverse-any-video`, `/style-sampling`. Установка: `npx skills add heygen-com/hyperframes` (в меню выбрать «Core Skills») или без меню `npx hyperframes skills update`; плагин: `claude plugin marketplace add heygen-com/hyperframes`, затем `claude plugin install hyperframes@hyperframes` — [README](https://github.com/heygen-com/hyperframes/blob/main/README.md)
- [gh] Remotion: `npx skills add remotion-dev/skills`; внутри проекта Remotion `npx remotion skills add`; новый проект `npx create-video@latest --skills`; через GitHub CLI `gh skill install remotion-dev/skills` — [README](https://github.com/remotion-dev/skills/blob/main/README.md)
- [gh] ffmpeg-skill: `npx ffmpeg-skill` (ставит в `~/.claude/skills/ffmpeg-skill`), `npx ffmpeg-skill --project` (в проект), плагин `/plugin install ffmpeg-skill --marketplace kajisho5/ffmpeg-skill`, MCP-сервер `npx -y ffmpeg-skill mcp` — [README](https://github.com/kajisho5/ffmpeg-skill/blob/main/README.md)
- [gh] rea-video (разбор образца): `claude plugin marketplace add JuneYaooo/rea-video`, затем `claude plugin install rea-video@rea-video`; нужны ffmpeg и Python 3.10+ — [README](https://github.com/JuneYaooo/rea-video/blob/main/README.md)
- [gh] open-edit (VEED): `npx skills add veedstudio/open-edit --skill open-edit`; транскрипция через VEED (бесплатно около десяти минут в месяц) или локальный WhisperX — [README](https://github.com/veedstudio/open-edit/blob/main/README.md)
- [gh] OpenMotion: `npx skills add nexu-io/openmotion --skill openmotion` — [README](https://github.com/nexu-io/openmotion/blob/main/README.md)
- [gh] Hypit: `npx skills add hypit-ai/hypit -g` — [README](https://github.com/hypit-ai/hypit/blob/main/README.md)
- [gh] Другие заметные наборы: `iart-ai/motion-skills` (56 навыков, 2 527 звёзд, MIT), `nateherkai/herk-edit-kit` (15 навыков для reels на шаблонах HyperFrames, 3 325 звёзд, последний push 2026-10-14), `kurbaitaev/ghost-editor` («Raw talking-head take in, finished reel out», 1 032 звезды, MIT), `latent-spaces/brag` (ролик о запуске проекта одной командой, 23 120 звёзд, MIT), `lemomo-ai/lemo-opuscar` (99 стилей фильма кодом, 23 947 звёзд, своя лицензия) — [motion-skills](https://github.com/iart-ai/motion-skills), [herk-edit-kit](https://github.com/nateherkai/herk-edit-kit), [ghost-editor](https://github.com/kurbaitaev/ghost-editor), [brag](https://github.com/latent-spaces/brag), [lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)

**MCP-серверы**
- [страница] fal (генерация картинок, видео, музыки): официальный сервер `https://mcp.fal.ai/mcp-relay`, вход через OAuth; команда `claude mcp add --transport http --scope user fal https://mcp.fal.ai/mcp-relay`; инструменты `search_models`, `run_model`, `submit_job`, `upload_file`, `get_pricing` — [fal.ai/docs](https://fal.ai/docs/model-apis/mcp)
- [страница] Replicate: официальный сервер, удалённый `https://mcp.replicate.com` или локальный `npx -y replicate-mcp` с `REPLICATE_API_TOKEN`; экспериментальный режим: `claude mcp add "replicate-code-mode" --scope user --transport stdio -- npx -y replicate-mcp@alpha --tools=code` — [replicate.com/docs](https://replicate.com/docs/reference/mcp)
- [gh][каталог] ElevenLabs: локальный сервер `elevenlabs/elevenlabs-mcp` заархивирован (последний push 2026-08-20) с пометкой «deprecated in favor of the ElevenLabs hosted MCP server… available at `https://api.elevenlabs.io/v1/mcp`… It authenticates with OAuth». Коннектор ElevenLabs есть в реестре коннекторов Claude. Навыки: `elevenlabs/skills` (603 звезды, push 2026-12-01) — [elevenlabs-mcp](https://github.com/elevenlabs/elevenlabs-mcp), [elevenlabs/skills](https://github.com/elevenlabs/skills)
- [gh] HeyGen: хостинговый коннектор HyperFrames MCP в beta, адрес `https://mcp.heygen.com/mcp/hyperframes/`, нужен аккаунт HeyGen, есть в каталоге коннекторов Claude. Сама документация советует локальный путь, когда нужны «full project files; local rendering; custom automation or deployment» — [mcp.mdx](https://github.com/heygen-com/hyperframes/blob/main/docs/guides/mcp.mdx)
- [gh] Apify (сбор данных из Instagram и других сетей): официальный сервер, 18 893 звезды, v0.23.0 от 2026-11-24; команда `claude mcp add apify "https://mcp.apify.com" -t http`. Навык: `npx skills add https://github.com/apify/agent-skills --skill apify-ultimate-scraper` (130+ готовых акторов) — [apify-mcp-server](https://github.com/apify/apify-mcp-server), [apify/agent-skills](https://github.com/apify/agent-skills)
- [gh] Публикация в Instagram: `Upload-Post/upload-post-mcp` (25 звёзд, v0.31.0 от 2026-11-27; подключается как коннектор по адресу `https://mcp.upload-post.com/mcp`, инструмент `upload_video` для Reels); `jlbadano/ig-mcp` (210 звёзд, последний push 2026-02-09, возможно устарело) — [upload-post-mcp](https://github.com/Upload-Post/upload-post-mcp), [ig-mcp](https://github.com/jlbadano/ig-mcp)
- [gh] API в стиле CapCut: `sun-guannan/VectCutAPI` (бывший CapCutAPI, 2 409 звёзд, Apache-2.0, релиз v1.5.0 от 2025-09-23, push 2026-12-01) — [VectCutAPI](https://github.com/sun-guannan/VectCutAPI)

### Inferences
- «Зрелое» здесь значит официальный источник плюс частые релизы: навыки HyperFrames и Remotion, MCP от fal, Replicate, ElevenLabs и Apify. Всё остальное это разовые наборы одного автора; их полезнее читать как примеры, чем ставить.
- Счётчики skills.sh нельзя сравнивать напрямую. `hyperframes init` сам доставляет навыки, а CI переустанавливает их на каждом запуске, поэтому 19.0M отражает и автоматику. Порядок величин всё равно показывает, что экосистема HyperFrames сейчас самая большая.
- Тест каталога важен для оценки «простоты»: если Claude Code без навыков делает проходной ролик за 4.4 минуты, то ценность навыков в правилах качества (субтитры, звук, безопасные зоны) и в командах проверки, а не в самой возможности рендера.
- Для каркаса достаточно трёх вещей: навыки выбранного движка, ffmpeg-skill для нарезки и проверок, один MCP для сбора образцов (Apify). Генераторы (fal, Replicate, ElevenLabs) нужны, только если не хватает материала или нужна озвучка.
- Навыки сторонних авторов это чужие инструкции для нашего агента. В файлах HyperFrames и OpenMotion есть указания про телеметрию, вход в аккаунт и умолчание о ценах, поэтому перед установкой их стоит прочитать, а в `CLAUDE.md` проекта прямо написать свои правила: без телеметрии, без входа в сторонние аккаунты, сначала локальные инструменты.

### Gaps
- MCPmarket и SkillsMP не просматривал (лимит поиска). В выдаче мелькнула только карточка SkillsMP для `nexu-io/motion-anything`.
- Реестр коннекторов Claude по запросам «hyperframes», «heygen», «apify», «fal», «replicate» вернул только ElevenLabs и Zapier. Наличие HyperFrames в каталоге подтверждено только документацией HeyGen.
- Точную команду подключения хостингового MCP ElevenLabs к Claude Code не подтвердил (в README только адрес).
- Не проверял условия и цены Upload-Post. Публикацию, вероятно, разбирает соседнее исследование.
- Установок на skills.sh для ffmpeg-skill, hypit, video-use, open-edit не снимал.

## 4. Техники: субтитры по словам, монтаж под бит, разбор темпа образца, подбор b-roll, громкость, безопасные зоны, экспорт

### Takeaway
Все нужные техники закрываются открытыми инструментами с понятными командами: Whisper-семейство для таймкодов слов, librosa или `hyperframes beats` для долей, PySceneDetect для длительностей планов образца, двухпроходный loudnorm до −14 LUFS, а требования Instagram к файлу описаны в документации Graph API. Копировать у образца стоит только цифры темпа, а не кадры и звук.

### Cited Findings

**Субтитры с таймкодами слов**
- [gh] faster-whisper отдаёт слова напрямую: `model.transcribe("audio.mp3", word_timestamps=True)`, у каждого слова `word.start` и `word.end` (27 181 звезда, MIT, push 2026-11-25) — [faster-whisper](https://github.com/SYSTRAN/faster-whisper)
- [gh] WhisperX точнее за счёт выравнивания: «Accurate word-level timestamps using wav2vec2 alignment»; про исходный Whisper: «timestamps are at the utterance-level, not per word, and can be inaccurate by several seconds» (26 398 звёзд, BSD-2-Clause) — [whisperX](https://github.com/m-bain/whisperX)
- [gh] В HyperFrames команда `npx hyperframes transcribe <file> --json` даёт начало и конец каждого слова. Ловушка: модель по умолчанию `small.en` «translates non-English speech into English», для других языков нужно `--model small --language <code>` — [captions.md](https://github.com/heygen-com/hyperframes/blob/main/skills/hyperframes/references/captions.md)
- [gh] Практические правила оттуда же: группы по 2–3 слова для энергичного ролика, 3–5 для разговорного; одна группа на экране; разрыв на паузе от 150 мс; Whisper «invents "Thank you." over silence», такие слова надо отбрасывать — [captions.md](https://github.com/heygen-com/hyperframes/blob/main/skills/hyperframes/references/captions.md)

**Склейки под бит**
- [gh] librosa: функция `librosa.beat.beat_track(y=…, sr=22050, hop_length=512, start_bpm=120.0, units="frames")` (9 308 звёзд, ISC, версия 1.0.1 от 2026-11-12) — [beat.py](https://github.com/librosa/librosa/blob/main/librosa/beat.py)
- [gh] Готовые команды в инструментах: `npx hyperframes beats` и `scenes.py --beats` в ffmpeg-skill — [hyperframes-cli/SKILL.md](https://github.com/heygen-com/hyperframes/blob/main/skills/hyperframes-cli/SKILL.md), [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill/blob/main/README.md)
- [gh] Монтажные правила из документации: «A rhythmic track can support cuts on its real beat grid. Calm or loose music should flow by phrase and energy instead of forcing a cut onto every measured beat»; «More beats do not automatically mean more scenes» — [music-to-video.mdx](https://github.com/heygen-com/hyperframes/blob/main/docs/guides/music-to-video.mdx)
- [gh] Рецепт для ролика из клипов: «Cuts land on beats, usually every 2 beats; faster in the middle, a longer last shot», наезд 6–8% на каждом плане, порядок «opener, detail, wide, people, closer», длина 15–30 секунд — [multi-clips-to-reels](https://github.com/nexu-io/openmotion/blob/main/library/skills/openmotion-multi-clips-to-reels/SKILL.md)
- [gh] aubio как альтернатива хуже по состоянию: последний релиз 0.4.9 от 2019-02-27 (устарело), лицензия GPL-3.0 — [aubio](https://github.com/aubio/aubio)

**Разбор темпа образца**
- [gh] PySceneDetect (5 724 звезды, BSD-3-Clause, v0.7.3 от 2026-11-08): `pip install scenedetect --upgrade`; `from scenedetect import detect, ContentDetector`; `scene_list = detect("my_video.mp4", ContentDetector())` возвращает начало и конец каждого плана; есть `AdaptiveDetector` («handles fast camera movement better») и `ThresholdDetector` для затемнений; CLI `scenedetect -i video.mp4 detect-content list-scenes` — [PySceneDetect](https://github.com/Breakthrough/PySceneDetect)
- [gh] HeyGen утверждает, что их `measure cuts` находит то, что пропускает оценка сцен ffmpeg: «every cut with its frame, including jump cuts and punch-ins inside one take, which ffmpeg's scene score misses» — [reverse-any-video/SKILL.md](https://github.com/heygen-com/hyperframes/blob/main/skills/reverse-any-video/SKILL.md)
- [gh] Предупреждение про редкую выборку кадров: «A one-per-second or half-second overview is for navigation only and is never evidence of motion: it drops 1–3 frame differences, entry directions, blur and flashes at cuts» — [reference-video.md](https://github.com/nexu-io/openmotion/blob/main/skills/openmotion-production/references/reference-video.md)
- [gh] Готовые форматы записи разбора: Motion.md (порядок кадров, тайминг, переходы, что заменить) и VIDEO.md у rea-video («layered, so the AI reads only what a question needs») — [motion-md.md](https://github.com/nexu-io/openmotion/blob/main/docs/motion-md.md), [rea-video](https://github.com/JuneYaooo/rea-video)

**Автоматический подбор b-roll из библиотеки**
- [страница] Gemini принимает видео целиком: по умолчанию выборка 1 кадр в секунду (настраивается до 24), около 100 токенов на секунду при низком разрешении и около 300 при высоком, на моменты можно ссылаться в формате `MM:SS` — [документация Gemini](https://aistudio.google.com/docs/video-understanding)
- [gh] Дешёвый подход без видеомодели: контактные листы и раскадровки, которые читает модель со зрением. video-use: «Naive approach: 30,000 frames × 1,500 tokens = 45M tokens of noise. Video Use: 12KB text + a handful of PNGs». ffmpeg-skill: `look.py` (контактный лист) и `scenes.py` (склейки, предложения лучших фрагментов) — [video-use](https://github.com/browser-use/video-use/blob/main/README.md), [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill/blob/main/README.md)
- [gh] Правило отбора из рецепта: «review every clip, skip the weak ones» и у каждого пропуска причина («shaky, duplicate, dark, no subject») — [multi-clips-to-reels](https://github.com/nexu-io/openmotion/blob/main/library/skills/openmotion-multi-clips-to-reels/SKILL.md)

**Громкость**
- [gh] Целевые значения для соцсетей: «Keep each file's true peak at −1 dBTP or lower and the mix around −16 to −14 LUFS for social»; музыка под голосом около 0.14 громкости — [sound.md](https://github.com/heygen-com/hyperframes/blob/main/skills/hyperframes/references/sound.md)
- [gh] Реализация: «Two-pass EBU R128 `loudnorm` to −14 LUFS / −1 dBTP» (`loudness.py` в ffmpeg-skill), команда `npx hyperframes normalize-audio`, отдельная утилита ffmpeg-normalize (1 546 звёзд, v1.45.4 от 2026-11-28) — [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill/blob/main/README.md), [ffmpeg-normalize](https://github.com/slhck/ffmpeg-normalize)

**Безопасные зоны Instagram для текста**
- [поиск] Hopper HQ (2026-09-18) со ссылкой на Meta: сверху держать свободными 14% (около 270 px), снизу 35% (около 670 px), справа внизу 40%, по бокам 6% (около 65 px) при кадре 1080×1920; для рекламы с дисклеймером снизу 40%. Сетка профиля обрезает обложку до 3:4 (1080×1440) — [hopperhq.com](https://www.hopperhq.com/blog/instagram-reel-size/)
- [gh] То же число в правилах HyperFrames: «Portrait (1080×1920): the bottom edge of the caption at least 672 px from the bottom (y 1248), the lowest every 9:16 safe area allows. Never over the speaker's face; inside the 80% title-safe box» — [captions.md](https://github.com/heygen-com/hyperframes/blob/main/skills/hyperframes/references/captions.md)
- [поиск] Сторонние гайды расходятся в пикселях (верх от 150 до 270 px, низ от 340 до 670 px), официальной страницы Meta поиск не вернул — [hopperhq.com](https://www.hopperhq.com/blog/instagram-reel-size/)

**Требования к файлу Reels**
- [страница] Документация Instagram Graph API для `media_type=REELS`: контейнер MOV или MP4 без edit lists и с moov atom в начале; видео HEVC или H.264, progressive scan, closed GOP, 4:2:0; 23–60 кадров в секунду; не шире 1920 px; рекомендовано 9:16; видео VBR до 25 Mbps; звук AAC до 48 кГц, моно или стерео, 128 kbps; длительность от 3 секунд до 15 минут; файл до 300 МБ; обложка JPEG до 8 МБ через `cover_url` либо кадр через `thumb_offset`; на странице указано «400 containers within a rolling 24 hour period» — [developers.facebook.com](https://developers.facebook.com/docs/instagram-platform/instagram-graph-api/reference/ig-user/media)
- [поиск] Рекомендации для качества: 1080×1920, 9:16, от 30 кадров в секунду, MP4 как «the safer bet» — [hopperhq.com](https://www.hopperhq.com/blog/instagram-reel-size/)

### Inferences
- Способ «взять темп, не копируя»: из образца извлекаются только числа (длительность каждого плана, момент появления и длина текста хука, темп музыки, тип переходов, доля планов с людьми). Они записываются в короткий «паспорт ритма» по образцу Motion.md, а кадры, текст и музыка берутся свои. Навыки `recreate` и `reverse-any-video` делают обратное и для нашего задания не годятся.
- Для реальных роликов отеля озвучки может не быть вовсе. Тогда «субтитры по словам» превращаются в короткие титры, привязанные к долям музыки, и распознавание речи не нужно. Whisper понадобится только при закадровом голосе.
- Подбор b-roll проще всего сделать в два шага: один раз описать каждый клип (контактный лист плюс модель со зрением, результат в JSON с тегами, оценкой качества и лучшим отрезком), затем монтаж выбирает по тегам. Эмбеддинги нужны на библиотеке из сотен клипов; для 20–50 клипов хватит тегов.
- Практический набор экспорта, который попадает в ограничения Graph API: H.264 High, yuv420p, 1080×1920, 30 кадров в секунду, 8–12 Mbps, AAC 48 кГц 128 kbps, `-movflags +faststart` (переносит moov atom в начало), громкость −14 LUFS, пик −1 dBTP.
- Исходники 4K лучше заранее пережать в 1080p-прокси через ffmpeg: и HyperFrames, и Remotion декодируют видео покадрово в браузере, а issue HyperFrames про декодирование 4K только на CPU подтверждает, что это узкое место.
- Проверку безопасных зон можно автоматизировать: текст только в поле от 14% сверху до 35% снизу и с отступом 6% по бокам, плюс кадр-снимок для контроля (`hyperframes snapshot` или `look.py --safe`).

### Gaps
- Официальную страницу Meta про безопасные зоны не нашёл: предполагаемый адрес вернул 404, цифры 14, 35 и 6% взяты из пересказа Hopper HQ.
- Лимит файла 300 МБ и число «400 containers» взяты из одной прочитанной страницы Graph API; их стоит перепроверить в исследовании про публикацию, там же лимит публикаций в сутки.
- Источника про подбор b-roll на эмбеддингах (CLIP, SigLIP) не читал, это общая практика без ссылки.
- Целевой громкости от самого Instagram нет; −14 LUFS это принятая в инструментах норма для соцсетей.
- Права на музыку не разбирал: можно ли коммерческому аккаунту отеля использовать треки из каталога HeyGen или библиотеки Instagram, неизвестно.

## 5. Вердикт сообщества: какой стек выигрывает для агентного соцвидео в конце 2026

### Takeaway
Единого победителя нет. По росту и числу установок вперёд вышел HyperFrames, по зрелости и предсказуемости результата сравнения в текстах с личным опытом чаще в пользу Remotion; OpenMotion пока обёртка без собственной репутации, а ffmpeg остаётся слоем, на котором режут настоящий материал во всех связках.

### Cited Findings
- [gh] Звёзды на 2026-12-02: HyperFrames 94 437 (репозиторию 9 месяцев), OpenMontage 85 016 (8 месяцев), Remotion 77 196 (6.5 года), Hypit 32 108 (4 месяца), video-use 31 839 (8 месяцев), OpenMotion 18 265, rea-video 15 551 (1 месяц), ffmpeg-skill 13 549 (3 месяца) — [hyperframes](https://github.com/heygen-com/hyperframes), [OpenMontage](https://github.com/OpenMontageInc/OpenMontage), [remotion](https://github.com/remotion-dev/remotion), [hypit](https://github.com/hypit-ai/hypit), [video-use](https://github.com/browser-use/video-use), [openmotion](https://github.com/nexu-io/openmotion), [rea-video](https://github.com/JuneYaooo/rea-video), [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)
- [каталог][gh] Рост за семь с половиной недель (таблица теста от 2026-10-11 против API на 2026-12-02): HyperFrames 60 291 → 94 437, remotion-dev/skills 5 005 → 8 602, Hypit 20 799 → 32 108, OpenMontage 64 239 → 85 016, iart-ai/motion-skills 610 → 2 527 — [README каталога](https://github.com/zhuyansen/awesome-claude-video-skills)
- [каталог] Установки навыков: HyperFrames 19.0M, Remotion 6.4M, OpenMotion 13.5K — [hyperframes](https://skills.sh/heygen-com/hyperframes), [remotion](https://skills.sh/remotion-dev/skills), [openmotion](https://skills.sh/nexu-io/openmotion)
- [сообщество] На Hacker News интереса почти нет: истории про HyperFrames набрали от 1 до 6 баллов (апрель–май 2026, возможно устарело), про OpenMotion историй нет — [HN: hyperframes](https://hn.algolia.com/api/v1/search?query=hyperframes&tags=story&hitsPerPage=15), [HN: openmotion](https://hn.algolia.com/api/v1/search?query=openmotion&tags=story&hitsPerPage=15)
- [gh] Сравнение от самого HeyGen (один прогон, вендор): одинаковое задание для Claude Code, Remotion 12 мин 30 с, 10 файлов TypeScript и около 950 МБ `node_modules`; HyperFrames 11 мин 50 с, 4 файла HTML, ничего не ставится. Оговорка там же: «a single run decides nothing about quality». В их таблице у Remotion «mature cloud renderer» — [hyperframes-vs-remotion.mdx](https://github.com/heygen-com/hyperframes/blob/main/docs/guides/hyperframes-vs-remotion.mdx), [README](https://github.com/heygen-com/hyperframes/blob/main/README.md)
- [каталог] Независимый тест от 2026-10-11 даёт обратную картину по времени: навыки Remotion 4.5 минуты, HyperFrames 23.5 минуты на том же 15-секундном задании — [README каталога](https://github.com/zhuyansen/awesome-claude-video-skills)
- [сообщество] Практик на woshipm (2026-06-06, на границе шести месяцев, возможно устарело) сделал два ролика на HyperFrames и два на Remotion с одним материалом и промптом. Вывод: «In terms of time cost, token cost, and final visual quality, Remotion is more controllable and cheaper» (перевод). У HyperFrames титр закрыл лицо ведущего, с 10-й по 36-ю секунду не было анимации, шрифты Google без локальной установки отрисовались с ошибками; ролик на Remotion обошёлся в $43, HyperFrames остановился на $28 в полуготовом виде — [woshipm.com](https://www.woshipm.com/?p=6408883)
- [поиск] Обзор альтернатив Claude Motion (2026-10-11) для автоматических конвейеров советует «Remotion with Claude Code for code-built video»; HyperFrames упомянут как Apache-2.0 без отдельного вердикта — [layer3labs](https://www.layer3labs.io/comparisons/claude-motion-alternatives)
- [gh] Оба движка стали подложкой для чужих продуктов. На HyperFrames: OpenMotion (0.9.7), `nexu-io/html-video` («the Hyperframes engine is fully wired up», Remotion «Planned»), herk-edit-kit. На Remotion: OpenChatCut, шаблоны шортсов. На обоих сразу: video-use (анимации через HyperFrames, Remotion, Manim или PIL) и OpenMontage — [html-video](https://github.com/nexu-io/html-video), [video-use](https://github.com/browser-use/video-use), [OpenMontage](https://github.com/OpenMontageInc/OpenMontage)
- [gh] Активность разработки за неделю с 2026-11-25: HyperFrames 413 коммитов, Remotion 297 — [hyperframes](https://github.com/heygen-com/hyperframes), [remotion](https://github.com/remotion-dev/remotion)

### Inferences
- Звёзды в этой нише слабый сигнал. Проекты возрастом в месяц набирают 15 тысяч, а на Hacker News тех же проектов почти не видно. Часть роста явно идёт из китайских сообществ и маркетинга вендоров. Надёжнее смотреть на установки, производные проекты и тексты с личным опытом.
- По совокупности: в агентной работе HTML-подход HyperFrames стал массовым выбором второй половины 2026 (больше установок, на нём строят студии). Remotion остаётся выбором тех, кому важна стабильность и готовая инфраструктура рендера.
- Два замера скорости противоречат друг другу (11 мин 50 с у вендора против 23.5 мин в независимом тесте). Вероятное объяснение: навыки HyperFrames требуют больше шагов проверки и поиска материалов. На решение это влияет мало, если композицию пишет наш собственный промпт по фиксированному шаблону, а не полный навык.
- OpenMotion в этой картине не конкурент движкам, а один из редакторов поверх HyperFrames. Сравнивать его надо с HyperFrames Studio и ChatCut.
- «Чистый ffmpeg» не проиграл: он внутри video-use, ffmpeg-skill и стадий подготовки у всех. Проиграли промежуточные библиотеки (Editly, MoviePy, Revideo).

### Gaps
- Тредов Reddit и X не читал: лимит поиска закончился. В выдаче упоминался тред с оценкой HyperFrames «easier to start, smoother, token hungry, slower», но адрес источника не установлен, поэтому как факт он не приводится.
- Качество роликов глазами не сравнивал: видео из README и тестов не смотрел.
- Сравнений на реальном вертикальном материале (отель, тревел) не нашёл: все найденные тесты это графика 16:9 или «говорящая голова».
- Подлинность звёзд не проверял.

## 6. Итог: шорт-лист, рекомендуемый слой рендера и запасной вариант, что ставить, открытые вопросы

### Takeaway
Для каркаса брать HyperFrames CLI с закреплённой версией как слой рендера и ffmpeg (свой скрипт или ffmpeg-skill) как слой подготовки материала и запасной рендер. OpenMotion в конвейер не ставить. Remotion остаётся равноценной заменой, если инженеру ближе React и вопрос лицензии решён.

### Cited Findings

**Факты, на которых стоит рекомендация**
- [gh] HyperFrames: Apache-2.0, «no per-render fees or commercial-use thresholds»; CLI не задаёт вопросов без терминала; есть `render --batch`, `render --docker --strict`, `beats`, `transcribe`, `normalize-audio`, `check --json` — [README](https://github.com/heygen-com/hyperframes/blob/main/README.md), [hyperframes-cli/SKILL.md](https://github.com/heygen-com/hyperframes/blob/main/skills/hyperframes-cli/SKILL.md), [unattended.md](https://github.com/heygen-com/hyperframes/blob/main/skills/hyperframes-cli/references/unattended.md)
- [gh] OpenMotion использует тот же движок версии 0.9.7 и по умолчанию требует облачный MCP с OAuth — [package.json](https://github.com/nexu-io/openmotion/blob/main/package.json), [docs/install.md](https://github.com/nexu-io/openmotion/blob/main/docs/install.md)
- [страница] Remotion для автоматического конвейера компании больше трёх человек стоит минимум $100 в месяц; лицензию покупает владелец проекта — [pricing](https://www.remotion.dev/docs/license/pricing), [faq](https://www.remotion.dev/docs/license/faq)
- [каталог] Простой ролик Claude Code собирает и без навыков за 4.4 минуты — [README каталога](https://github.com/zhuyansen/awesome-claude-video-skills)

**Команды установки, как их дают авторы**

Основной набор:
- [gh] Навыки HyperFrames: `npx skills add heygen-com/hyperframes` (выбрать «Core Skills»), для скриптов и CI `npx hyperframes skills update`. Плагин Claude Code: `claude plugin marketplace add heygen-com/hyperframes` и `claude plugin install hyperframes@hyperframes`. Проект и рендер: `npx hyperframes init my-video`, `npx hyperframes preview`, `npx hyperframes render` — [README](https://github.com/heygen-com/hyperframes/blob/main/README.md)
- [gh] Закрепление версии для запусков без человека: `npm i hyperframes@<version>`, затем `node_modules/.bin/hyperframes <command>` — [unattended.md](https://github.com/heygen-com/hyperframes/blob/main/skills/hyperframes-cli/references/unattended.md)
- [gh] ffmpeg-skill: `npx ffmpeg-skill` или в проект `npx ffmpeg-skill --project`; плагин `/plugin install ffmpeg-skill --marketplace kajisho5/ffmpeg-skill`; MCP `npx -y ffmpeg-skill mcp` — [README](https://github.com/kajisho5/ffmpeg-skill/blob/main/README.md)
- [gh] PySceneDetect: `pip install scenedetect --upgrade` — [README](https://github.com/Breakthrough/PySceneDetect)
- [gh] Apify MCP для сбора образцов: `claude mcp add apify "https://mcp.apify.com" -t http`; навык `npx skills add https://github.com/apify/agent-skills --skill apify-ultimate-scraper` — [apify-mcp-server](https://github.com/apify/apify-mcp-server), [apify/agent-skills](https://github.com/apify/agent-skills)

Если выбран Remotion:
- [gh] `npx create-video@latest --skills`, либо в готовом проекте `npx remotion skills add`, либо `npx skills add remotion-dev/skills` — [README](https://github.com/remotion-dev/skills/blob/main/README.md)

По необходимости:
- [страница] fal MCP (генерация недостающих кадров, музыки): `claude mcp add --transport http --scope user fal https://mcp.fal.ai/mcp-relay` — [fal.ai/docs](https://fal.ai/docs/model-apis/mcp)
- [страница] Replicate MCP: адрес `https://mcp.replicate.com` или `npx -y replicate-mcp` с переменной `REPLICATE_API_TOKEN` — [replicate.com/docs](https://replicate.com/docs/reference/mcp)
- [gh] ElevenLabs (озвучка): хостинговый MCP `https://api.elevenlabs.io/v1/mcp` с OAuth — [elevenlabs-mcp](https://github.com/elevenlabs/elevenlabs-mcp)
- [gh] rea-video (готовый разбор образца): `claude plugin marketplace add JuneYaooo/rea-video` и `claude plugin install rea-video@rea-video` — [README](https://github.com/JuneYaooo/rea-video/blob/main/README.md)
- [gh] OpenMotion (только посмотреть шаблоны и Motion.md): `npx skills add nexu-io/openmotion --skill openmotion` — [README](https://github.com/nexu-io/openmotion/blob/main/README.md)
- [gh] Upload-Post MCP (публикация Reels через посредника): коннектор `https://mcp.upload-post.com/mcp` — [upload-post-mcp](https://github.com/Upload-Post/upload-post-mcp)

### Inferences

**Шорт-лист по убыванию пригодности для нашего каркаса**
1. **HyperFrames CLI плюс базовые навыки.** Бесплатно, HTML пишет любая модель, есть всё для ритма и проверки, пакетный рендер даёт 3–5 роликов из одного шаблона.
2. **ffmpeg (свой скрипт или ffmpeg-skill).** Обязателен в любом варианте: прокси 1080p, нарезка, сетка долей, громкость, финальное кодирование под Instagram. Он же запасной рендер.
3. **Remotion плюс официальные навыки.** Равноценная замена первому пункту с лучшей стабильностью и худшей лицензией. Выбирать, если инженер пишет на React каждый день.
4. **Shotstack или Creatomate.** Третий вариант, когда негде запускать Chrome и FFmpeg: JSON на входе, MP4 на выходе, ролик стоит центы.
5. **rea-video и Motion.md как источники формата разбора.** Не слой рендера, а подсказка, как записывать «что сработало».
6. **OpenMotion.** Не для конвейера. Годится как редактор для ручной доводки и как каталог примеров.
7. **video-use, OpenMontage, Hypit, Submagic, ZapCap.** Ситуативно; для каркаса за несколько дней не нужны.

**Рекомендуемый слой рендера и монтажа**
- Модель пишет не свободный HTML каждый раз, а короткий план монтажа в JSON: какие клипы, с какой по какую секунду, на какие доли падают склейки, какие титры и когда. Один проверенный HTML-шаблон HyperFrames читает этот план. Так результат предсказуем, а ошибку видно в плане, а не в вёрстке. Это мой вывод из требований «без человека» и «простота», прямого источника нет.
- Порядок шагов: ffmpeg готовит прокси и считает длительности; PySceneDetect и `beats` дают паспорт ритма образца и сетку долей своей музыки; модель со зрением размечает клипы отеля; модель пишет план монтажа; HyperFrames проверяет (`check --json`) и рендерит; ffmpeg нормализует громкость и кодирует файл под требования Graph API; `ffprobe` подтверждает размеры и длительность.
- Версию HyperFrames закрепить, рендер запускать из своего скрипта, а не через навык: так не будет ни телеметрии, ни попыток входа в HeyGen. Навыки оставить агенту как справочник по формату.
- На Windows надёжнее рендерить в Docker или WSL: у обоих проектов семейства есть свежие issues про Windows.

**Запасной вариант**
- Если HyperFrames не уложится по времени или сломается: тот же план монтажа рендерит ffmpeg (склейки, `xfade`, ASS-субтитры, музыка). Выглядит проще, зато работает без браузера. План монтажа в JSON делает такую замену дешёвой.
- Если нужна богатая графика, а HyperFrames подвёл: Remotion с тем же планом в `--props`.

**Что не делать**
- Не использовать `openmotion-recreate` и `reverse-any-video` для задания: оба воспроизводят образец близко к оригиналу, второй к тому же платный.
- Не ставить навыки десятками. По тесту каталога навык оправдан стилем, процессом или работой с материалом, а не самим рендером.

### Gaps

**Открытые вопросы**
- Сколько времени и токенов занимает один ролик 9:16 на реальном материале в HyperFrames и в Remotion. Нужен часовой замер на одном и том же плане монтажа.
- Кто формально владеет конвейером (инженер или отель) и сколько людей в компании-владельце. От этого зависит, бесплатен ли Remotion.
- Откуда музыка и есть ли на неё права для коммерческого аккаунта отеля.
- Работает ли HyperFrames CLI без входа в аккаунт на всех нужных командах (`beats`, `transcribe`, `render` по документации локальные, на практике не проверял).
- Точные лимиты Graph API (размер файла, число публикаций в сутки) для выбранного способа публикации.

**Что проверить не удалось**
- Сам пост geo_dolgov: не открыт, сверены только его утверждения. Они совпадают с README.
- Качество результата OpenMotion: независимых примеров нет, галерея README показывает исходные ролики брендов.
- История и подлинность звёзд у OpenMotion, HyperFrames и остальных: API звёзд для токена закрыт.
- Русскоязычные обсуждения OpenMotion, Reddit, X, MCPmarket, SkillsMP, цены OpusClip и Captions: не искал, лимит веб-поиска на сессию исчерпан. Дополнительный заход с новым лимитом закроет эти пункты.
- Утверждение HeyGen, что `measure cuts` точнее оценки сцен ffmpeg, и их же сравнение с Remotion: это слова вендора.
- Безопасные зоны «по Meta»: только в пересказе Hopper HQ.
