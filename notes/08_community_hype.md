# Сообщество и хайп: автоматические конвейеры Instagram Reels (вторая половина 2026)

Метод и ограничения (важно для автора отчёта). Дата сбора: 2 декабря 2026. Квота WebSearch на этот ход была исчерпана другими исследователями, ни один поисковый запрос не выполнен. Всё ниже собрано прямым чтением каналов: Hacker News через Algolia API, библиотека шаблонов n8n через api.n8n.io, Apify Store API, страницы каналов и роликов YouTube, блог Instagram для авторов, страницы цен сервисов, превью Telegram-канала. Reddit напрямую закрыт (403), есть только заголовки и первые 170 знаков постов из публичного архива (оценки и число комментариев там устаревшие). X/Twitter, Habr, vc.ru, Make.com, блог Apify не прочитаны: «не проверено». Сбор остановлен по команде координатора раньше плана. Цитаты заменены пересказом, названия постов и роликов оставлены в оригинале.

## 1. Какие эталонные архитектуры повторяются чаще всего и какие инструменты на каждом этапе

### Takeaway
Сообщество сходится на цепочке «Apify-скрейпер → транскрипт и LLM-разбор хука → таблица → генерация (видеомодель, аватар или видео кодом) → сервис постинга → цикл по метрикам». За осень 2026 центр тяжести сместился с n8n-шаблонов на Claude Code со skills и MCP: новые n8n-шаблоны почти никто не смотрит, а ролики про монтаж через Claude собирают сотни тысяч просмотров.

### Cited Findings
Архитектуры (канал, который их показал, указан в скобках):
- A1 «Радар виральности»: Apify → транскрипт → LLM оценивает и объясняет хук → Sheets/Notion → дайджест в Slack/Telegram/почту. Примеры (n8n): «Find high-performing Instagram Reels with Apify, OpenAI, Slack and Gmail», 2026-10-29 — [n8n 22049](https://n8n.io/workflows/22049); «Monitor viral competitor Instagram posts with Apify, Groq, Google Sheets and Slack» (сравнение с собственной базой аккаунта), 2026-09-05 — [n8n 19256](https://n8n.io/workflows/19256); «Build a Reels swipe file from Instagram…», 2026-09-04 — [n8n 19159](https://n8n.io/workflows/19159); «Analyze competitor Instagram Reels with Apify, DeepSeek, and Google Sheets», 2026-10-12 — [n8n 20808](https://n8n.io/workflows/20808)
- A1 на Reddit: «I built a viral content radar. Every morning it emails me what's going viral for MY business, and why each video blew up», r/n8n, 2026-07-02, оценка 42 (архивная) — [Reddit](https://www.reddit.com/r/n8n/comments/1ulyey7/)
- A2 «Идея → видеомодель → автопостинг»: Telegram/Sheets/расписание → LLM пишет промпт → Veo 3.1, Seedance 2.0/2.5 или Sora 2 через агрегатор (AtlasCloud, Kie.ai, Replicate, fal, Pollo) → Blotato/PostWire. Примеры: 2026-07-07 — [n8n 16898](https://n8n.io/workflows/16898); 2026-10-13 — [n8n 20836](https://n8n.io/workflows/20836). Самые просматриваемые шаблоны всей выборки этого типа, но они 2025 года (возможно устарели): 352 797 просмотров — [n8n 5338](https://n8n.io/workflows/5338), 292 417 — [n8n 5035](https://n8n.io/workflows/5035)
- A3 «Клон вирусного ролика с аватаром»: скрейп → переписанный сценарий → HeyGen → Blotato. «Clone Viral TikToks with AI Avatars & Auto-Post to 9 Platforms using Perplexity & Blotato», 84 076 просмотров, 2025-05-16 (возможно устарело) — [n8n 4110](https://n8n.io/workflows/4110); «I built a fully automated video pipeline that uses my own cloned avatar and voice (n8n + Claude + HeyGen + VidIQ)», r/automation, 2026-08-03 — [Reddit](https://www.reddit.com/r/automation/comments/1vejsqs/)
- A4 «UGC из фото продукта»: фото → vision-LLM → Nano Banana → Veo/Seedance/Sora → одобрение → пост. 2026-07-28 — [n8n 17593](https://n8n.io/workflows/17593); 2026-11-23 — [n8n 23460](https://n8n.io/workflows/23460); вариант с выбором или перегенерацией на каждом шаге, r/n8n, 2026-10-04 — [Reddit](https://www.reddit.com/r/n8n/comments/1wx2q9k/)
- A5 «Claude Code как студия»: агент + skills + видео кодом + MCP генерации и постинга. Chase AI: JavaScript рисует кадры, Playwright рендерит, FFmpeg склеивает, 238 272 просмотра, 2026-10-06 — [YouTube](https://youtu.be/rscb1DgJtNg); Jack Roberts, бесплатный skill плюс Higgsfield, 99 844, 2026-10-24 — [YouTube](https://youtu.be/KphrV76DJoI); Cole Medin, skill edit-video с Lessons.md и фирменными цветами, 19 355, 2026-11-18 — [YouTube](https://youtu.be/a90pZ1DSyls); HeyGen, пять skills (исследователь, сценарист, продюсер, монтажёр, публикатор) плюс HyperFrames, 2 614, 2026-10-31 — [YouTube](https://youtu.be/qX7UWf53SXs)
- A5 от продавца: основательница Blotato выложила репозиторий contentskills (сценарий, faceless-видео, монтаж, постинг из Claude Code), 73 295 просмотров, 2026-11-28 — [YouTube](https://youtu.be/PWAWVL4h5ac)
- A6 «Постоянно работающий агент на VPS»: Hermes Agent + подписка Claude + ElevenLabs + Atlas Cloud + Blotato MCP, ночная задача по расписанию, есть шаг проверки ролика, 2 040 просмотров, 2026-11-06 — [YouTube](https://youtu.be/c61m4q67Grc); Nate Herk, Grok Bot каждые два часа находит, монтирует и постит клипы и учится на статистике, 55 779, 2026-11-19 — [YouTube](https://youtu.be/aaTqimE1J9w)
- A7 «Sheets как календарь + прямой Graph API Meta» без посредника: 2026-09-19 — [n8n 19738](https://n8n.io/workflows/19738); 2026-10-04 — [n8n 20402](https://n8n.io/workflows/20402)
- A8 «Одобрение человеком перед постом»: Telegram, 2026-10-06 — [n8n 20504](https://n8n.io/workflows/20504); Slack, 2026-08-24 — [n8n 18634](https://n8n.io/workflows/18634); Sheets, 2026-10-26 — [n8n 21776](https://n8n.io/workflows/21776)
- A9 «Reverse engineering video» (Telegram): скрейп роликов-миллионников → агент смотрит и делает раскадровку → «креативная копия» кодом, 2026-11-25 — [t.me/cgevent/17523](https://t.me/cgevent/17523), [t.me/cgevent/17517](https://t.me/cgevent/17517)

Частота инструментов:
- Мой подсчёт по 144 уникальным шаблонам n8n, созданным с 2026-06-01 (18 запросов): OpenAI 70, Google Sheets 66, Telegram 39, Blotato 28, Apify 27, слова approve/approval 26/20, Notion 25, Gemini 24, Veo 22, Seedance 20, Slack 19, AtlasCloud 17, PostWire 15, Claude/Anthropic 12-13, Kling 9, fal 9, Nano Banana 8, ElevenLabs 5, прямой facebookGraphApi 4, HeyGen 3 — [api.n8n.io](https://api.n8n.io/api/templates/search?search=instagram%20reels)
- Всего шаблонов по запросам (и из них с июня 2026): blotato 82 (24), veo 99 (19), seedance 33 (15), apify instagram 39 (19), instagram reels 42 (16), faceless 20 (15), heygen 36 (3), postiz 12 (0), trial reel 1 (1) — [api.n8n.io](https://api.n8n.io/api/templates/search?search=blotato)
- Скрейпер по умолчанию: apify/instagram-reel-scraper, 214 083 пользователя всего, 31 628 за 30 дней, 25,0 млн запусков — [Apify Store API](https://api.apify.com/v2/store?search=instagram%20reel); актор отдаёт просмотры, лайки, комментарии, репосты, подписи, музыку и транскрипты без логина, Apify советует исключать закреплённые и trial-рилсы из базовой линии, 2026-10-10 — [YouTube Apify](https://youtu.be/AmPwi9TLxOk)
- Поиск рилсов по ключевому слову без логина: data-slayer/instagram-search-reels, 5 851 пользователь (1 612 за 30 дней) — [Apify Store API](https://api.apify.com/v2/store?search=instagram%20reel)
- Постинг: Blotato упоминается как посредник и на Reddit (обложка рилса задаётся полем coverImageUrl), 2026-06-01 — [Reddit](https://www.reddit.com/r/n8n/comments/1tu3sib/); автор сравнения шедулеров пишет, что интеграции запутаннее, чем ожидал, 2026-07-05 — [Reddit](https://www.reddit.com/r/n8n/comments/1uob19e/)

### Inferences
- Значительная часть свежих n8n-шаблонов написана продавцами (PostWire, автор с партнёрскими ссылками Blotato и AtlasCloud, Pollo, useapi, SocialRobot). Это маркетинг, а не независимое свидетельство.
- Новые шаблоны имеют 0-157 просмотров, лидеры 2025 года имели сотни тысяч. Вместе с постом «Is N8N dead?» (r/n8n, 2026-06-23) это говорит об оттоке внимания к Claude Code.
- Независимые авторы чаще строят радар и анализ (A1), продавцы чаще продают генерацию и постинг (A2, A4).

### Gaps
- Полные тексты и комментарии Reddit-постов не прочитаны: «не проверено».
- Счётчик totalViews в API n8n может считаться иначе, чем на сайте: «не проверено».
- Make.com, блог Apify, X/Twitter: «не проверено».

## 2. Какие темы хайпа последних 3-6 месяцев относятся к задаче, где реальная тяга, а где шум

### Takeaway
Главная тема осени 2026: видео кодом и монтаж через Claude (Opus 5.5, Claude Motion, HyperFrames, Remotion, OpenMotion, skills). У неё есть официальный релиз, сотни тысяч просмотров и запуски на HN. Видеомодели (Seedance 2.5, Kling 4.0) тоже реальны, но дороги и всё ещё узнаваемы как ИИ. ИИ-инфлюенсеры и постоянные агенты на VPS скорее шум для нашей задачи.

### Cited Findings
- Claude Motion: официальная функция Anthropic, 2026-10-08, бета на планах Team и Enterprise, команда /motion, Claude пишет код анимации, экспорт MP4, без сгенерированных кадров и ИИ-людей; длительность, 9:16, озвучка и API на странице не указаны — [claude.com](https://claude.com/resources/articles/dashboards-and-motion)
- Просмотры роликов про видео кодом: Futurepedia 481 783 (2026-10-19) — [YouTube](https://youtu.be/Ge1B-Ok1Pfk); RoboNuggets 269 153 (2026-10-15) — [YouTube](https://youtu.be/Eg08Lr3zqdw); Futurepedia про Claude Design 231 249 (2026-08-04) — [YouTube](https://youtu.be/97Y5cz7H8SM); Bart Slodyczka 156 516 (2026-09-25) — [YouTube](https://youtu.be/6Ij9-f2T2Ck); Matt Wolfe 124 950 (2026-11-04) — [YouTube](https://youtu.be/ep4psgAFOqc)
- HN подтверждает: автор ManimGX пишет, что видео кодом взлетело после релиза Opus 5.5, называет Remotion и HyperFrames, 2026-10-10 — [HN](https://news.ycombinator.com/item?id=50037852); Launch HN Kino AI (редактор на Remotion для агентов), 112 очков, 2026-11-04 — [HN](https://news.ycombinator.com/item?id=50368804)
- OpenMotion: открытая агентная видеостудия с рендером кодом от OpenDesign (nexu-io), Apache 2.0, около 10 тыс. звёзд по словам автора канала, 2026-11-17, 13,6 тыс. просмотров поста — [t.me/cgevent/17380](https://t.me/cgevent/17380); Dreamina выпустила аналог Motion Studio, 2026-11-16 — [t.me/cgevent/17366](https://t.me/cgevent/17366)
- HyperFrames принадлежит HeyGen (репозиторий heygen-com/hyperframes) — [YouTube HeyGen](https://youtu.be/qX7UWf53SXs)
- Seedance 2.5: 442 очка и 255 комментариев на HN, 2026-08-01 — [HN](https://news.ycombinator.com/item?id=49138302); сравнения Kling 4.0, Seedance 2.5, WAN 3.0 (91 тыс., около месяца назад), MAGI-2 — [YouTube Tao Prompts](https://www.youtube.com/@TaoPrompts/videos); слухи о Seedance 3.0, 2026-12-01 — [YouTube Theoretically Media](https://www.youtube.com/@TheoreticallyMedia/videos)
- HeyGen Video: модель общего назначения на базе MiniMax H3, клипы 5-30 с, есть 9:16, звук в том же вызове, только платные ключи API — [HeyGen docs](https://developers.heygen.com/docs/models/heygen-video); HeyGen Avatar 6 продвигается в ноябре 2026 (ролики канала вендора, 1-16 тыс. просмотров) — [YouTube HeyGen](https://www.youtube.com/@HeyGen_Official/videos)
- Открытые аватары: LongCat-Video-Avatar 1.6 от Meituan, говорящие аватары длиннее 10 минут, 2026-11-16 — [t.me/cgevent/17367](https://t.me/cgevent/17367)
- MCP для соцсетей есть у Blotato, PostWire (20+ инструментов), Upload-Post (70+), Apify, Sandcastles — [Blotato](https://www.blotato.com/pricing), [PostWire](https://postwire.io/), [Upload-Post](https://upload-post.com/); пост на Reddit утверждает, что прямые MCP надёжнее и дешевле моста через Zapier, 2026-07-29 — [Reddit](https://www.reddit.com/r/AI_Agents/comments/1va08fz/)
- Антислоп как отдельная тема: Greg Isenberg, «5 GitHub Repos: Kill AI Slop, Go Viral, Make Money», 273 180 просмотров, 2026-09-02 — [YouTube](https://youtu.be/9_SZFIW7tus)
- ИИ-инфлюенсеры: гайд с партнёрской ссылкой Higgsfield, 47 712 просмотров, 2026-10-12 — [YouTube](https://youtu.be/bt081ouSB_0)
- Higgsfield: условия использования переписаны дважды за неделю (23 и 26 июля 2026), в первой версии были бессрочная лицензия на результаты и неотзывная лицензия на лицо, 81 092 просмотра — [YouTube](https://youtu.be/7vGp40qEV4s); цены Starter $19, Plus $59, Ultra от $129 — [Higgsfield](https://higgsfield.ai/pricing.md)
- Trial reels: найден один шаблон, и тот от продавца, 2026-10-04 — [n8n 20396](https://n8n.io/workflows/20396)
- «Агентные студии» вместо ручного промптинга моделей, r/automation, 2026-07-06 — [Reddit](https://www.reddit.com/r/automation/comments/1upcp3w/)

### Inferences
- Реальная тяга: видео кодом, skills для монтажа, Seedance 2.5/Kling 4.0, Apify-радар, MCP постинга.
- Шум или маркетинг: Higgsfield как «центр всего» (почти везде партнёрские ссылки), ИИ-инфлюенсеры, постоянные агенты на VPS (у роликов 1-2 тыс. просмотров, кроме Nate Herk), trial reels в автоматизации.
- Claude Motion как продукт для конвейера не годится (бета для Team/Enterprise, API не подтверждён), но приём «анимация кодом» воспроизводится в Claude Code открытыми средствами.

### Gaps
- Что за «viral reverse engineering repo» из роликов Jack Roberts и Chase AI: «не проверено».
- Agentic Video в Gemini (HN, 2026-09-01) для этапа анализа: прочитан только заголовок, «не проверено».
- Звёзды и состояние репозиториев: зона другого исследователя.

## 3. Какие готовые SaaS уже закрывают большие части задачи и есть ли конвейер «в коробке»

### Takeaway
Готового конвейера под нашу задачу целиком нет. Ближе всех Revid, Creatify, Predis и Syllaby, но ни один не делает подбор нишевых аккаунтов, разбор причин виральности, личный клон и страницу результатов вместе. Разумнее собрать из частей: исследование (Sandcastles/Virlo или Apify), аватар (HeyGen), постинг (Blotato/PostWire/Upload-Post).

### Cited Findings
Цены сняты 2026-12-02. Цифры пользователей везде заявлены самими продавцами.
- Sandcastles: поиск выбросов, хуки, транскрипты, разбор виральности для Instagram, TikTok, Shorts; видео не делает и не постит; Pro $49, Visionary $99, Titan $499 в месяц; MCP с Pro, API только в Titan; заявляет 100k+ пользователей — [sandcastles.ai](https://www.sandcastles.ai/)
- Virlo: выбросы, тренды, отслеживание авторов, автоматизации в Sheets/Telegram/вебхуки; $49, $199, $499 в месяц; API на общих кредитах; платформы на странице не названы — [virlo.ai](https://virlo.ai/pricing)
- Poppy AI: доска для разбора чужого контента и сценариев; от $33 в месяц при оплате за год, API только в индивидуальном плане — [getpoppy.ai](https://getpoppy.ai/)
- Blotato: хостинговый API и MCP для постинга в 12 сетей, включая Instagram; $29, $97, $197 в месяц; API во всех платных планах, в пробном нет; собственные лимиты строже лимитов платформ; обновлено 2026-11-24 — [blotato.com](https://www.blotato.com/pricing)
- PostWire: постинг в 14 сетей, Instagram Reels для business/creator-аккаунтов, бесплатный план, далее $19-$299, n8n-нода и MCP; возраст компании не указан — [postwire.io](https://postwire.io/)
- Upload-Post: единый API на 22 сети, основан в январе 2025, бесплатно 10 загрузок в месяц, далее от $24; открытый MCP — [upload-post.com](https://upload-post.com/)
- HeyGen: Creator $29, Pro от $49, Business $149 плюс $20 за место; личный аватар, Avatar 6, Video Agent на всех уровнях; цены API не получены (страница уводит в приложение) — [heygen.com](https://www.heygen.com/pricing)
- Creatify: рекламный агент, клонирование рекламы по ссылке, свои аватары (3-10 по планам); $15-$195 в месяц; API $99 (500 кредитов) и $299 — [creatify.ai](https://creatify.ai/pricing)
- Arcads: 1000+ ИИ-актёров и свой аватар, цен на странице нет — [arcads.ai](https://www.arcads.ai/)
- Icon: начинал как ИИ-рекламщик, теперь продаёт только человеческий UGC, 6 роликов за $1000 — [icon.com](https://icon.com/)
- Revid: библиотека 3M+ вирусных роликов для ремикса, Auto-Mode, публикация в TikTok/IG/YouTube/X; $39-$199; про API/MCP страница противоречит сама себе — [revid.ai](https://www.revid.ai/pricing)
- Predis: генерация постов и рилсов, анализ конкурентов, автопостинг с плана Rise; акционные $19, $40, $212; API во всех — [predis.ai](https://predis.ai/pricing/)
- Syllaby: идеи, faceless и аватары, планировщик; $9-$153, «сделаем за вас» $699 в месяц — [syllaby.io](https://syllaby.io/pricing)
- AutoShorts: faceless-серии с автопостингом в TikTok/YouTube/Instagram; $19 (3 раза в неделю), $39 (ежедневно), $69 (дважды в день) — [autoshorts.ai](https://autoshorts.ai/)
- Faceless.video: то же, цены на странице не показаны — [faceless.video](https://faceless.video/)
- ReelFarm: слайдшоу и карусели (не видео), копирует удачные посты по ссылке; $19-$349; REST API и MCP — [reel.farm](https://reel.farm/)
- OpusClip: клиппинг; $15, $29; API, планировщик и MCP с Pro — [opus.pro](https://www.opus.pro/pricing)
- Submagic: субтитры, b-roll, клипы; $19-$69 помесячно; минуты API $0,10-$0,23 — [submagic.co](https://www.submagic.co/pricing)
- Captions: цифровые двойники в плане Max $29,99; API на странице нет — [captions.ai](https://www.captions.ai/pricing)
- Zebracat: $39-$199, MCP, публикация в TikTok/IG/YouTube, API только Enterprise — [zebracat.ai](https://www.zebracat.ai/pricing)
- Crayo: клиппинг, $29 и $129 — [crayo.ai](https://crayo.ai/)
- Vizard: клиппинг, Clipping API и MCP, цены не прочитались — [vizard.ai](https://vizard.ai/pricing)
- Product Hunt, категория шедулеров: за июнь-декабрь 2026 видны Fedica 2.0 (24 июля) и несколько LinkedIn-инструментов, ничего про конвейер рилсов — [Product Hunt](https://www.producthunt.com/categories/social-media-scheduling)

### Inferences
- Для скелета за несколько дней выгодны сервисы с API во входном плане: Blotato ($29), PostWire или Upload-Post (бесплатный уровень), Apify (оплата за событие).
- Риск всех «коробок»: они заточены под faceless и рекламу товаров, а не под бренд отеля со своими съёмками.

### Gaps
- Argil, Manus, Genspark: страницы не отдали данные, «не проверено».
- Цены API HeyGen и Seedance 2.5: «не проверено» (на HN называли около $15 за 30 с в Dreamina и рост цены API на 50% к Seedance 2, 2026-08).
- Каким API сервисы постинга ходят в Instagram (официальный Graph API или нет): «не проверено».

## 4. Что ломается: баны, падение охвата, «AI slop», позиция Instagram, авторские права, что реально работает

### Takeaway
Instagram в 2026 бьёт не по ИИ как таковому, а по неоригинальности и по ИИ-персонам без метки. Для нас опаснее всего три вещи: пересказ чужого ролика слово в слово (Meta тестирует сопоставление по речи), профиль с ИИ-человеком без метки и «ИИ-вид» контента, который снижает доверие к локальному бизнесу.

### Cited Findings
- 2026-08-31: метка «AI creator» переименована в «AI-generated profile»; профили, где показан ИИ-человек (в формулировке Instagram «feature an AI-generated person»), без метки теряют охват и рекомендации; авторам, которые просто используют ИИ-инструменты, метка не нужна; есть апелляция через Account Status — [Instagram](https://creators.instagram.com/blog/ai-generated-profile-label)
- Представитель Instagram сказал, что немаркированные аккаунты с ИИ-людьми «скоро» увидят ограничения; правило не про ИИ-контент вообще, 2026-08-31 — [Engadget](https://www.engadget.com/2246914/instagram-will-demote-ai-generated-influencers-if-they-dont-clearly-label-their-account/)
- Цифровой клон реального человека и бизнес с ИИ-роликами в правиле прямо не описаны — [Instagram](https://creators.instagram.com/blog/ai-generated-profile-label)
- 2026-11-17, content protection: поиск визуальных совпадений по технологии Rights Manager в Instagram и Facebook; автор может скрыть копию, добавить ссылку на оригинал или отпустить; тестируется сопоставление по произнесённым словам, даже если картинку заменил ИИ; Meta изучает ограничение охвата профилей, которые делают это ИИ-инструментами регулярно — [Instagram](https://creators.instagram.com/blog/introducing-content-protection/)
- 2026-04-30 (старше 6 месяцев, но действует): аккаунты, которые в основном постят неоригинальное, не показываются в рекомендациях; окно 30 дней; 75% рекомендаций в США приходится на оригинальные посты — [Instagram](https://creators.instagram.com/blog/rewarding-original-creators-on-instagram)
- Рамки, водяные знаки, смена скорости, субтитры и указание автора не считаются существенной правкой; нужен свой сюжет, закадр или графика с новой информацией; про ИИ в правилах ничего — [Instagram](https://creators.instagram.com/original-content-guidelines)
- Доверие: тред «Businesses with ugly AI menu redesigns», 381 очко, 2026-07-22; комментаторы пишут, что ИИ-оформление подрывает доверие к заведению, один ставит таким местам одну звезду — [HN](https://news.ycombinator.com/item?id=49005973)
- Качество: в треде про Seedance 2.5 пишут, что каждый кадр всё ещё выглядит как ИИ — [HN](https://news.ycombinator.com/item?id=49138302)
- Скрытые затраты: в треде Kino разработчик агентного видео говорит, что блогеры не показывают число правок, время и цену — [HN](https://news.ycombinator.com/item?id=50368804); конвейер 10-минутного фильма: около 2,5 часа и $200 за первый проход — [HN](https://news.ycombinator.com/item?id=48978961)
- Полная автономия ломается творчески: авторы SuperCMO ввели раскадровку до рендера, эталонные изображения и одобрение на каждом этапе, 2026-09-29 — [HN](https://news.ycombinator.com/item?id=49888905)
- Прогрев и ограничения: у Nate Herk отдельные главы про прогрев нового аккаунта, «view jail» и ограждения; результат 3 500 подписчиков за 60 дней на каруселях с ручной проверкой перед постом (самоотчёт автора с партнёрским кодом Blotato), 2026-11-27 — [YouTube](https://youtu.be/9gZXj1dqp40), [YouTube](https://youtu.be/aaTqimE1J9w)
- Переиспользованный контент: Dr. Firas отмечает, что клип «как есть» не монетизируется на YouTube, нужна персонализация, 2026-11-21 — [YouTube](https://youtu.be/yQpOYfWXEI4)
- Reddit, по заголовкам: «самое сложное не генерация контента» (2026-08-17, удалён); автоматизатор ИИ-UGC понял, что проблема не в процессе, 2026-07-07 — [Reddit](https://www.reddit.com/r/AI_Agents/comments/1uq2seu/); запрос подтверждённых кейсов контент-автоматизации собрал 4 комментария, 2026-08-11 — [Reddit](https://www.reddit.com/r/n8n/comments/1vl4wdb/); самоотчёт «10M views in a month» на ИИ-микродрамах с оценкой 0, 2026-06-30 — [Reddit](https://www.reddit.com/r/AI_Agents/comments/1uk3vsq/)
- Telegram: контент-заводы делают тонны хлама в расчёте на один процент попаданий, 2026-11-25 — [t.me/cgevent/17523](https://t.me/cgevent/17523); у одного автора ролики с живым лицом не залетали, а анимация кодом залетала, 2026-11-23 — [t.me/cgevent/17464](https://t.me/cgevent/17464)
- Права на лицо: история с условиями Higgsfield, 2026-07 — [YouTube](https://youtu.be/7vGp40qEV4s)
- Серьёзные операторы: Icon ушёл от ИИ-UGC к людям — [icon.com](https://icon.com/); у Syllaby и Creatify есть платные услуги «под ключ» с людьми — [syllaby.io](https://syllaby.io/pricing), [creatify.ai](https://creatify.ai/pricing)

### Inferences
- «Переделать идею» безопасно только на уровне формата и хука. Свой текст, свои кадры отеля, своя графика. Перевод или пересказ чужой речи попадает под новый тест Meta.
- Рилс с клоном ведущего в аккаунте отеля, вероятно, не требует метки профиля (аккаунт не про ИИ-персону), но это не подтверждено правилом. Разумно ставить метку ИИ на сам ролик и иметь письменное согласие человека.
- Серьёзные операторы отличаются тремя вещами: человек одобряет перед постом, ИИ работает поверх реальных съёмок, объём ниже.

### Gaps
- Высказывания Mosseri об ИИ и оригинальности во второй половине 2026: «не проверено» (на HN найдены только его слова про алгоритм, сентябрь 2026).
- Прямые отчёты о банах за автопостинг через API: «не проверено».
- Удержание у полностью сгенерированного b-roll, цифры: «не проверено».
- Статьи The Verge, Guardian, Mashable, Wired, NYMag про ИИ-инфлюенсеров и слоп: известны только заголовки с HN, «не проверено».
- Фраза «AI UGC is illegal as of June 9, 2026» есть лишь в шаблоне поста для партнёров Icon, закон не назван: «не проверено».

## 5. Отели и travel: кейсы ИИ-аватаров, ИИ-рилсов и конвейеров, результаты и негатив

### Takeaway
Ни одного проверенного кейса отеля, курорта или travel-бренда с ИИ-аватаром или автоматическим конвейером рилсов в прочитанных каналах не найдено. Ближайшее свидетельство касается ресторанов: ИИ-оформление читается как признак малых усилий.

### Cited Findings
- Запросы к HN про hotel AI, travel influencer, tourism AI ad с июня 2026 не дали релевантных историй с заметными очками — [HN Algolia](https://hn.algolia.com/api/v1/search?query=hotel%20AI%20video)
- Комментатор в треде про ИИ-меню: для «дорогого» места ИИ-меню плохой знак — [HN](https://news.ycombinator.com/item?id=49005973)
- В комментариях Kino пользователь хочет монтировать агентом свои реальные travel-съёмки, на которые нет времени, 2026-11-04 — [HN](https://news.ycombinator.com/item?id=50368804)
- Show HN TrailVid, анимации маршрутов путешествий для соцсетей, 2026-09-15 — [HN](https://news.ycombinator.com/item?id=49715460)

### Inferences
- Для бутик-отеля ценность в реальном месте. ИИ уместен как монтажёр, автор сценария и аналитик, а не как источник картинки места.
- Отсутствие кейсов само по себе аргумент в тестовом: сообщество продаёт faceless и товарный UGC, гостеприимство почти не покрыто.

### Gaps
- Skift, PhocusWire, Hospitality Net, r/hotels, r/InstagramMarketing, r/SocialMediaMarketing: «не проверено».
- Реакция аудитории на ИИ-аватары в гостеприимстве: «не проверено».

## 6. Итог: что брать в скелет, что игнорировать, общая архитектура, уроки, открытые вопросы

### Takeaway
Брать: Claude Code со skills как оркестратор, Apify-радар выбросов, видео кодом поверх реальных съёмок, один рилс с клоном через HeyGen, постинг через официальный API-посредник с одобрением человеком. Не брать: ИИ-персоны, фабрики faceless, большие n8n-шаблоны продавцов, постоянных агентов на VPS.

### Cited Findings
Что стоит использовать, по убыванию пользы:
- 1. Claude Code + skills + MCP как оркестратор: главный сдвиг сообщества осени 2026, и это прямо показывает «как инженер работает с ИИ» — [YouTube](https://youtu.be/a90pZ1DSyls), [HN](https://news.ycombinator.com/item?id=49888905)
- 2. Радар выбросов на apify/instagram-reel-scraper с базовой линией по аккаунту и разбором «почему взлетело» — [n8n 19256](https://n8n.io/workflows/19256), [YouTube Apify](https://youtu.be/AmPwi9TLxOk)
- 3. Видео кодом (Remotion, HyperFrames, OpenMotion или JS+Playwright+FFmpeg) для титров и графики поверх реальных кадров: дёшево, повторяемо, не выглядит как ИИ — [YouTube](https://youtu.be/rscb1DgJtNg), [t.me/cgevent/17380](https://t.me/cgevent/17380)
- 4. Клон ведущего через HeyGen для одного рилса — [heygen.com](https://www.heygen.com/pricing)
- 5. Постинг через Blotato, PostWire или Upload-Post, либо прямой Graph API — [blotato.com](https://www.blotato.com/pricing), [n8n 19738](https://n8n.io/workflows/19738)
- 6. Одобрение в Telegram перед публикацией и цикл обучения по метрикам — [n8n 20504](https://n8n.io/workflows/20504), [YouTube](https://youtu.be/9gZXj1dqp40)
- 7. Генеративное видео (Seedance 2.5, Kling 4.0, Veo 3.1) только короткими вставками — [HN](https://news.ycombinator.com/item?id=49138302)

Что игнорировать:
- ИИ-инфлюенсер или ИИ-персона для отеля: метка и риск охвата — [Instagram](https://creators.instagram.com/blog/ai-generated-profile-label)
- ИИ-UGC-актёры и фабрики faceless: не про бренд отеля, Icon от этого ушёл — [icon.com](https://icon.com/)
- Higgsfield как центр стека: партнёрский хайп и история с лицензией на лицо — [YouTube](https://youtu.be/7vGp40qEV4s)
- Claude Motion как продукт: бета для Team/Enterprise, API не подтверждён — [claude.com](https://claude.com/resources/articles/dashboards-and-motion)
- Hermes/Grok Bot на VPS: для теста хватит задачи по расписанию — [YouTube](https://youtu.be/c61m4q67Grc)
- Длинные полностью сгенерированные ролики: дорого и долго — [HN](https://news.ycombinator.com/item?id=48978961)

### Inferences
Архитектура, к которой сходится сообщество:
- Список аккаунтов и ключевых слов → Apify (профили, поиск рилсов) → хранилище (Sheets или SQLite) → оценка выброса (просмотры к медиане аккаунта, репосты) → скачивание, транскрипт, разбор видео моделью → библиотека форматов и хуков → сценарий в голосе бренда → три ветки производства (реальные кадры плюс графика кодом; аватар; короткие сгенерированные вставки) → автопроверка по брифу → одобрение человеком → публикация через API → сбор метрик → обратная связь в промпты → страница результатов.

Главные уроки провалов:
- Копировать формат, а не текст и картинку: Meta ищет совпадения по видео и тестирует по речи.
- Не изображать ИИ-человека без метки; клон реального сотрудника делать с согласием и меткой на ролике.
- Полная автономия даёт слоп: нужны раскадровка, контрольные точки и человек перед постом.
- Новый аккаунт прогревать, частоту держать ниже лимитов.
- Считать реальные затраты: итерации, время рендера, цену секунд видео.
- Не верить цифрам из роликов с партнёрскими ссылками.

### Gaps
Открытые вопросы и непроверенное:
- Требует ли Instagram метку для клона реального человека в аккаунте бизнеса: «не проверено».
- Поддерживают ли API-посредники trial reels: «не проверено».
- Банит ли Instagram тестовые аккаунты за постинг через сторонние API и какой прогрев нужен: «не проверено».
- Цены API HeyGen и видеомоделей, лимиты Apify для Instagram на декабрь 2026: «не проверено».
- Весь Reddit глубже заголовков, X/Twitter, Habr, vc.ru, Make.com, отраслевые travel-издания: «не проверено». Нужен повторный проход, когда вернётся квота поиска.
