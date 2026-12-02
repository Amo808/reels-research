# Обнаружение «выстреливших» Reels, фильтр накруток и автоматический разбор причин (состояние на 2 декабря 2026)

Служебные пометки для автора отчёта:

- Каким методом найден факт: **[W]** веб-поиск, **[D]** прямое чтение документации или каталога вендора (Google AI docs, Apify Store, n8n library, help-центры, прайс-страницы), **[G]** GitHub через `gh` (поиск репозиториев, чтение README и кода), **[C]** сообщество (подкасты, форумы, комментарии). Reddit поисковому инструменту недоступен (домен заблокирован для краулера), поэтому «голос практиков» взят из подкастов, форума n8n и README авторов.
- **«возможно устарело»** = источнику больше 6 месяцев (раньше июня 2026).
- **«по сниппету»** = факт виден только в выдаче поиска, страница целиком не читалась (не открылась или не хватило лимита).
- Почти всё пересказано своими словами. Названия продуктов, формулы, имена полей и значения словарей оставлены в оригинале.
- В конце сессии закончился общий лимит веб-поиска (200 запросов на всех агентов). Последний запрос (ограничения Gemini на чтение текста в кадре при 1 FPS) не выполнен, это отмечено в пробелах.

## 1. Как существующие инструменты и практики определяют outlier (формулы, пороги, возраст ролика, размер выборки)

### Takeaway

Отраслевой стандарт один: `outlier = views ролика ÷ типичные views того же аккаунта`. Расходятся только детали: медиана или среднее, окно 10–30 роликов или 30–90 дней, исключать ли ролики моложе 48 часов. Пороги сходятся к трём ступеням: 2–3x «стоит посмотреть», 5x «изучать» (на нём стоит автоматизация у основателя Sandcastles), 10x «вирусный».

### Cited Findings

#### Карточки инструментов (название, что делает, как считает, цена или лицензия, свежесть, использование, пригодность, риски)

- **Sandcastles.ai** [C][D]. Что: база outlier-роликов TikTok / Instagram / YouTube Shorts, watchlist каналов, глубокий разбор видео, MCP-коннектор. Формула: views ролика ÷ средние views канала за скользящие 3 месяца до публикации (среднее, не медиана; окно скользящее, чтобы рост или спад канала не искажал оценку). Порог основателя: авторазбор при ≥5x и engagement выше 2% (этот пол отсекает проплаченные брендовые интеграции с большими views и почти нулевой реакцией). Совет: изучать средние аккаунты 10K–250K, у гигантов outlier часто объясняется известностью, а не идеей. Свежесть: подкаст 01.09.2026. Использование: команда основателя ежедневно просматривает outliers и дважды в неделю отбирает идеи. Пригодность: образец логики, брать формулу и правило «5x + 2%». Риски: формула известна только со слов основателя, в документации не найдена — [Creator Science Podcast, эп. 316](https://creatorscience.com/podcast/kallaway/)
- **Sandcastles.ai, цены** [D]. Pro $49/мес (100 кредитов, MCP на всех платных планах), Visionary $99/мес, Titan $499/мес (API только здесь), бесплатного плана нет. Цены взяты со страницы конкурента, который сверял их 19.11.2026, поэтому перепроверить на сайте Sandcastles — [Virlo vs Sandcastles](https://virlo.ai/compare/virlo-vs-sandcastles)
- **Virlo** [D]. Что: social listening для TikTok / Reels / Shorts, outlier-лента, еженедельный бриф, REST API и MCP. Как считает: в API `outlier_ratio` = views ÷ followers; «Virality Score» (`weighted_score`) = насколько пост превысил число подписчиков автора с поправкой для крупных аккаунтов, точная формула не опубликована. Шкала: 35+ exceptional, 25–35 very strong, 18–25 strong, 10–18 promising, 0–10 просмотров больше, чем подписчиков, ниже 0 меньше (около половины видео). `strong_hit_rate` = доля роликов типа с оценкой ≥18. Цена API: $0.25 за запрос к trending / search, справочники типов бесплатны. Свежесть: снимок словаря датирован 24.09.2026 — [Virlo API docs: hooks](https://dev.virlo.ai/docs/hooks)
- **Virlo, маркетинговое определение** [D]. Outlier = ролик, который намного обошёл обычные views своего автора, «часто 10x и больше», без точной отсечки; еженедельный бриф по топ-5 содержит автора, платформу, views, формат, хук первых 3 секунд и то, на какую реакцию ролик рассчитан (saves, shares или comments). Страница обновлена 19.11.2026. Конфликт: на маркетинговых страницах база — обычные views автора, в API — подписчики — [Virlo: outlier videos](https://virlo.ai/resources/outlier-videos); [Virlo API docs](https://dev.virlo.ai/docs/hooks)
- **Virlo, цены и покрытие** [D][W]. Starter $49/мес, Pro $199/мес, Enterprise $499/мес (API привязан к Enterprise), пробный период 7 дней. Риск: в собственном обзоре года (январь 2026, по сниппету) индекс описан как TikTok и YouTube Shorts, глубина по Reels не подтверждена — [Virlo vs Sandcastles](https://virlo.ai/compare/virlo-vs-sandcastles); [Virlo Year in Review](https://virlo.ai/blog/virlo-year-in-review)
- **1of10** (YouTube) [D]. Формула: views ролика ÷ средние views канала на ролик. База: последние 10–20 загрузок, не за всё время. Пороги: 3x «стоит взглянуть», 5x и выше «стоит изучать»; авторы прямо называют это соглашением практиков, а не метрикой платформы, и советуют выбрать порог и не менять его. Возраст: формальной поправки нет, советуют смотреть последние 6–12 месяцев. Свежесть: 24.10.2026. Пригодность: только как источник порогов, продукт про длинные видео YouTube — [1of10 blog](https://1of10.com/blog/viral-youtube-video-ideas-outlier-method/)
- **ViewStats** (YouTube) [W]. Outlier score = во сколько раз ролик набрал больше, чем среднее канала «на тот же момент времени» (сравнение на одинаковом возрасте). Размер базы описан по-разному: 10 предыдущих видео у одного пересказчика и 9 у другого, официальная help-страница нам не открылась (403) — [OverseerOS](https://www.overseeros.com/blog/youtube-outlier-benchmark-report); расходится с [OutlierKit о ViewStats](https://outlierkit.com/resources/viewstats-chrome-extension/); первоисточник [ViewStats Help](https://viewstats.zendesk.com/hc/en-us/articles/23013034988955)
- **OutlierKit** (YouTube) [D]. Множитель к средним views канала по недавним загрузкам. Пороги: 2x может быть шумом, 3x+ значимый outlier, 5x+ потенциальный вирусный хит, рабочий диапазон 3–10x, 20x+ часто объясняется внешними причинами. Дата на странице не указана (© 2026). На другой странице того же сайта (по сниппету) упомянуты медиана, распределение и стандартные отклонения, то есть описание метода внутри сайта расходится — [OutlierKit: outlier scores](https://outlierkit.com/resources/outlier-scores/); [OutlierKit: outlier finder](https://outlierkit.com/resources/outlier-finder-tool/)
- **vidIQ Outliers** (YouTube) [D]. Views ролика против средних views канала «за сопоставимый срок». Цветовые ступени: до 2x чёрный, 2–5x синий, 5–10x фиолетовый, выше 10x красный. Есть фильтр Views Per Hour. Статья от 28.08.2026 — [vidIQ Help](https://intercom.help/vidiq/en/articles/9660010-outliers)
- **Vamos** [D]. Outlier score против медианы автора. Показывается только при 10+ постах автора. В еженедельный бриф ролик попадает при превышении медианы более чем в 2 раза. Обновлено 29.09.2026 — [Vamos Help](https://intercom.help/getvamos/en/articles/16934858-outlier-score)
- **Eden** [D]. Множитель = likes или views поста ÷ медиана автора. База: последние 30 постов того же типа или все посты за 7 дней, если их больше. Для Reels считаются views, у Reels и обычных постов отдельные базы. Очень свежим постам система оценивает, куда они придут, чтобы не считать их провалом. Для растущих аккаунтов сравнивает на подписчика, если известна история подписчиков. Ступени: до 1x серый, 1–3x синий, 3–5x зелёный, 5–10x янтарный, 10–50x оранжевый, 50x+ красный. «Top N%» требует 20+ постов. Статья от 04.10.2026 — [Eden Help](https://eden.so/help/discover/outlier-multiplier/)
- **IShort** (расширение Chrome/Edge для Reels) [W][D]. Ручная формула: views ÷ медиана последних 30 Reels; само расширение делит на среднее по загруженным Reels и предупреждает, что один мегахит раздувает среднее. Ярлыки (редакционные, не исследование): до 0.5x underperformer, 0.5–1.5x baseline, 1.5–2x above average, 2–5x strong hit, 5–10x notable outlier, выше 10x breakout viral. Метрика стабилизируется на 20–30 точках; свежий Reel советуют оценивать примерно через неделю. Обновлено 25.09.2026 — [IShort](https://ishort-pp.web.app/instagram-reels-outlier-score.html)
- **Outliers** (бывш. free-sort-feed-extension, расширение Chrome) [G]. Сортирует Reels профиля и оставляет только outliers по правилу «5×»: views ≥ followers × 5. С грида Instagram читает views, likes, comments; shares, saves и дата доступны только для TikTok. Код открыт, но файла лицензии нет (переиспользовать код нельзя, идею можно). 5 звёзд, последний push 25.11.2026. Пригодность: только как ручная проверка глазами — [GitHub: free-sort-feed-extension](https://github.com/RostyslavDzhohola/free-sort-feed-extension)
- **Sort Feed и аналоги** (расширения) [W]. Sort Feed сортирует Reels и посты по likes, views, comments, дате и выгружает CSV, outlier-оценки в описании нет; OutlierFeed (Firefox) показывает, во сколько раз ролик обходит типичные views профиля (оба по сниппету, страница OutlierFeed не загрузилась) — [Chrome Web Store: Sort Feed](https://chromewebstore.google.com/detail/sort-feed-tiktok-instagra/gabccihfalldbkbafogodoelhknbodbo); [Firefox: OutlierFeed](https://addons.mozilla.org/firefox/addon/outlierfeed/)
- **Apify actor `nerolabs/viral-outlier-finder`** [D]. `outlierScore` = views ÷ медиана views автора; медиана считается без самого ролика, закреплённые ролики в медиану не входят, но оцениваются. Уровни: `viral` ≥10x, `strong` ≥5x, `outlier` выше порога (`minOutlierScore` по умолчанию 2), `rising` для роликов моложе 3 дней, набирающих намного быстрее обычного темпа. Дополнительно: `paceScore`, `viewsPerDay`, `engagementRate` = (likes + comments + shares) ÷ views, `engagementVsCreator`, `viewsToFollowers`. Минимум роликов на автора по умолчанию 5 (не меньше 3). Цена $0.002 за оценённый ролик. Использование слабое: 12 пользователей всего. Пригодность: хороший образец схемы полей; сам расчёт проще написать у себя — [Apify: viral-outlier-finder](https://apify.com/nerolabs/viral-outlier-finder)
- **SocialCrawl** (API и исследование) [D]. «Вирусный относительно автора» = ≥2x медианы других сопоставимых постов автора. Посты моложе 48 часов в базу не входят и не оцениваются (`too_young`), закреплённые исключаются, при менее чем 8 сопоставимых постах базы нет. Данные октября 2026 — [SocialCrawl](https://www.socialcrawl.dev/blog/how-many-views-is-viral.md)
- **ShortsIntel** [D]. Outlier = views ÷ медиана автора по последним 20 видео; из базы исключены сам ролик и ролики моложе 48 часов; оценка выставляется только видео моложе 30 дней; при менее чем 5 видео включается запасной эталон по числу подписчиков с пометкой low confidence. Данные сняты 01.11.2026, только TikTok — [ShortsIntel](https://www.shortsintel.com/statistics/outlier-videos)
- **OverseerOS, методический отчёт** (YouTube) [D]. Рекомендуют: медиана роликов того же формата того же канала, сравнение на одинаковом возрасте, сам ролик из базы исключать, среднее держать как вторую проверку (большой разрыв со средним означает, что прошлые хиты искажают базу). Доверие к базе: меньше 5 роликов очень низкое, 5–9 низкое, 10–19 среднее, 20–30 высокое. Точки среза: 48–72 часа, 7, 28 и 90 дней. Шкала: 1.5–2x notable, 2–3x emerging, 3–5x strong, 5–10x breakout, 10–20x exceptional, 20x+ extreme. Авторы сами называют шкалу рабочей, не выведенной из данных. 28.07.2026, обновлено 20.08.2026 — [OverseerOS](https://www.overseeros.com/blog/youtube-outlier-benchmark-report)
- **Метод Sandy Lee** (Claude Code + YouTube API + n8n-дайджест по 10 каналам) [C]. Outlier Score = (views за первые 48 часов ÷ средние views канала за первые 48 часов) × 100, то есть сравнение строго на одном возрасте. 26.05.2026, возможно устарело — [Social Media Examiner](https://www.socialmediaexaminer.com/the-outlier-video-method-using-ai-to-study-what-works-and-create-your-own/)
- **`ig-radar-plugin`** (плагин Claude Code для Reels) [G]. 100-балльная оценка: `view_score` до 40 (views ÷ медиана), `comment_score` до 20 (к средним comments), `like_score` до 15 (к средним likes), `save_signal` +10 (в подписи есть «save», «bookmark» и т. п.), `completion_est` +10 (ролик ≤20 с и выше 2x медианы), `recency_bonus` +5 (моложе 7 дней и уже выше 1.5x медианы). Пороги: 70+ viral, 40–69 above average. База: Reels за последние 30 дней, перед медианой отбрасываются верхние 10% по views. Свой жёсткий пол: 20 000 views. Довод автора: «сырой» множитель на шумной базе маленьких аккаунтов даёт абсурдные значения, поэтому каждый компонент ограничен сверху. Лицензии нет, 1 звезда, push 02.09.2026 — [GitHub: ig-radar-plugin](https://github.com/shafeela-bot/ig-radar-plugin)
- **`ig-research`** (локальное приложение, Apify + Claude) [G]. Outlier = views ÷ медиана views «зрелых» Reels аккаунта, опубликованных за 90 дней до ролика, без самого ролика; нужно минимум 5 предыдущих роликов. «Зрелый» = старше 3 дней на момент сбора. Запасной вариант: медиана всех остальных зрелых роликов с пометкой approx. Views берётся из `videoPlayCount`, при отсутствии из `videoViewCount`. В README уровни 2x, 5x, 10x. MIT, создан 30.11.2026, звёзд нет — [GitHub: ig-research](https://github.com/blacktipdigital/ig-research)
- **`ig-trend-radar`** [G]. Outlier = views ÷ followers ≥ 4× по последним ~30 Reels аккаунта; аудио считается трендом, если один audio ID использовали ≥2 аккаунта за 30 дней. MIT, push 29.05.2026, возможно устарело. Риск: требует cookie «расходного» аккаунта Instagram — [GitHub: ig-trend-radar](https://github.com/sbmdjordan/ig-trend-radar)
- **n8n-шаблон 5795** (Apify + Gemini + Notion) [D][C]. «Trending» по умолчанию = процент превышения над медианой аккаунта, «early trend» по быстрому набору реакции; точных чисел автор не публикует. Шаблон обновлён около 9 месяцев назад, пост автора от 14.07.2025, возможно устарело — [n8n workflow 5795](https://n8n.io/workflows/5795-find-top-performing-instagram-reels-and-save-insights-to-notion-with-gemini-and-apify/); [n8n community](https://community.n8n.io/t/a-fully-automated-reels-trend-tracking-system-with-n8n-notion/149129)
- **n8n-шаблон 10303** [D]. Отбор не относительный, а абсолютный: 1000+ likes за последние 7 дней по хэштегу. Обновлён около 9 месяцев назад, возможно устарело — [n8n workflow 10303](https://n8n.io/workflows/10303-generate-viral-instagram-scripts-by-analyzing-trending-reels-with-apify-and-gpt-4/)
- **Sociable** (исследование) [D]. «Вирусный» Reel = 1 млн views или в 10 раз больше views, чем подписчиков, смотря что меньше. 13.10.2026 — [Sociable](https://www.sociable.how/blog/instagram-engagement-rate-benchmarks)
- **ContHunt / Synthenova, открытый бенчмарк** [G][D]. Скрипт в репозитории помечает outlier так: views ≥ p90 своей ячейки «платформа × ниша» и одновременно like-to-view не ниже медианы ячейки, то есть views проверяются реакцией. Данные под CC BY 4.0, обновление репозитория 01.12.2026 — [GitHub: short-form-video-benchmark-2026](https://github.com/Synthenova/short-form-video-benchmark-2026)
- **Favikon, NotJustAnalytics, Viral Findr, Poppy AI** [W][D]. Опубликованной формулы outlier не найдено. Обзор инструментов описывает Poppy AI как общий AI-ассистент для авторов без метода outlier и отмечает, что ни один инструмент из его списка формулу не раскрывает — [Creator Economy Tools](https://creatoreconomytools.com/best-outlier-detection-tools)

#### Данные о том, как часто встречаются outliers (для выбора порога)

- Reels, 239 роликов 23 авторов (выборка ручная, перекос к крупным англоязычным брендам, октябрь 2026): 15.5% достигли 2x медианы автора, 2.5% достигли 5x, 13.8% упали до 0.5x и ниже; у 16 из 23 авторов был хотя бы один ролик 2x. По всем платформам (1008 роликов, 62 автора): 18.2% ≥2x, 4.6% ≥5x [D] — [SocialCrawl](https://www.socialcrawl.dev/blog/how-many-views-is-viral.md)
- TikTok, 619 роликов 48 авторов (опубликованы 02.10–01.11.2026): ≥1x 44.1%, ≥2x 20.5%, ≥3x 14.5%, ≥5x 8.6%, ≥10x 4.8%; медианный ролик получил 0.88x; ролики моложе 48 часов имели медиану 0.30x, то есть ещё росли; у роликов 2x+ медианный темп 62.2 views в час против 17.6 у остальных. Авторы предупреждают, что доли завышены отбором авторов [D] — [ShortsIntel](https://www.shortsintel.com/statistics/outlier-videos)
- Reels, 500 роликов из 5 ниш (срез 23.11.2026, все ролики старше 7 дней): views p25 670, p50 3 068, p75 15 621, p90 78 858, то есть p90 в 25.7 раза выше медианы по выборке в целом (между аккаунтами, не внутри одного). Ниши travel в выборке нет [D][G] — [ContHunt benchmark](https://conthunt.app/blog/short-form-video-engagement-benchmark-2026)
- Бренды 1K–1M подписчиков публиковали в среднем 8 Reels в месяц в 2025 году (6 в 2024) [D] — [Socialinsider](https://www.socialinsider.io/blog/instagram-reels-benchmarks/)

#### Возраст ролика

- 65% views и 61% взаимодействий Reel набирает за первые три дня (Metricool, 24.36 млн постов, 375 118 аккаунтов, январь–февраль 2026; публикация 16.06.2026) [W][D] — [Net Influencer](https://www.netinfluencer.com/instagram-views-up-27-percent-in-early-2026-as-publishing-increases-report-finds/)
- На первый день приходится около 30% views за всю жизнь Reel (пересказ того же исследования Metricool, по сниппету, первичной цифры мы не видели) [W] — [Influencer Marketing Hub](https://www.influencermarketinghub.com/blog/instagram-reels-statistics)
- Кривая Socialinsider (25.5 млн Reels за 2025 год, обновлено 06.11.2026) даёт средние 17 100 views за первые пять дней и около 14 578 к десятому дню, но не поясняет, накопленные это значения или за период; как кривую набора использовать нельзя [D] — [Socialinsider](https://www.socialinsider.io/blog/how-long-does-it-take-for-reels-to-get-views/)

#### Статистическая база

- Модифицированный z-score Иглевича и Хоглина: `M_i = 0.6745 · (x_i − медиана) / MAD`; значения по модулю больше 3.5 рекомендуют считать потенциальными выбросами. Обычный z-score вводит в заблуждение на малых выборках. Для примерно логнормальных данных сначала берут логарифм [D] — [NIST Engineering Statistics Handbook](https://www.itl.nist.gov/div898/handbook/eda/section3/eda35h.htm)
- HypeAuditor считает «средние views» автора как медиану views недавних Reels после удаления выбросов (по сниппету) [W] — [HypeAuditor](https://hypeauditor.com/free-tools/instagram-average-views-calculator/)

### Inferences

- Медиану используют nerolabs, Eden, Vamos, ShortsIntel, SocialCrawl, `ig-research`, `ig-radar-plugin`, ручная формула IShort, шаблон n8n 5795. Среднее используют Sandcastles, 1of10, OutlierKit, vidIQ, ViewStats, расширение IShort. Все, кто объясняет выбор, приводят один довод: один прошлый хит раздувает среднее и прячет новые удачи. Для нашей задачи медиана обоснованнее, а в БД стоит хранить оба числа (заказчик просит «средние просмотры аккаунта»).
- Базу «views ÷ followers» используют Virlo API, расширение Outliers (5×), `ig-trend-radar` (4×), Sociable (10× или 1 млн). Она годится только как запасной вариант: по данным CreatorHouse (раздел 2) у аккаунтов до 10K медианный Reel набирает 227% от числа подписчиков, а у 1M+ только 8%, поэтому порог «в N раз больше подписчиков» систематически выбирает мелкие аккаунты и почти не срабатывает на крупных.
- Пороги у всех сводятся к трём ступеням. 2x: порог попадания в бриф Vamos, определение SocialCrawl, значение по умолчанию у nerolabs. 3x: «стоит взглянуть» у 1of10, «значимый» у OutlierKit. 5x: «стоит изучать» у 1of10, правило автоматизации Kallaway, `strong` у nerolabs. 10x: `viral` у nerolabs, красная зона vidIQ, «часто 10x+» у Virlo.
- Оценка числа срабатываний для нас: 40 аккаунтов × 8 Reels в месяц ≈ 320 роликов. При доле 5x от 2.5% (Reels, SocialCrawl) до 8.6% (TikTok, ShortsIntel) это 8–28 роликов уровня 5x в месяц; порог 3x даст ориентировочно в 1.5–2 раза больше. Для 3–5 собственных роликов этого хватает даже при недельном цикле, а первичная выгрузка по 30 роликов с аккаунта (около 1200 роликов) сразу даст 30–100 кандидатов уровня 5x.
- Возраст учитывают тремя способами: исключают молодые ролики из базы и оценки (48 часов у ShortsIntel и SocialCrawl, 3 дня у `ig-research`), сравнивают на одинаковом возрасте (ViewStats, vidIQ, Sandy Lee), прогнозируют итог (Eden, уровень `rising` у nerolabs). Для системы, которая сама регулярно опрашивает аккаунты, честнее всего копить собственные снимки views и сравнивать на одном возрасте; до накопления снимков достаточно консервативного правила «сырые views молодого ролика против зрелой медианы».
- Минимум выборки у практиков: 3–5 (nerolabs), 5 (ShortsIntel, `ig-research`), 8 (SocialCrawl), 10 (Vamos), 20 для топ-процентов (Eden), стабилизация на 20–30 (IShort). Разумная ступенчатая схема: меньше 5 нет базы, 5–7 низкое доверие, 8+ рабочее.
- В `ig-radar-plugin` компонент `view_score` считается как `min(views/median × 40, 40)`, то есть насыщается уже при 1x медианы и дальше не различает 1x и 50x (мой разбор кода). Поэтому их 100-балльная шкала по сути означает «выше своей медианы сразу по views, comments и likes плюс бонусы». Копировать её как есть не стоит; полезны идеи ограничения компонент и отбрасывания верхних 10% из базы.
- Строгий порог NIST 3.5 по лог-views слишком жёсткий для бизнес-определения «заметно выше среднего»: при типичном разбросе внутри аккаунта он требовал бы примерно 15x и выше (моя оценка по распределению ShortsIntel). Робастный z на логарифмах полезен как защита от «шумных» аккаунтов с порогом около 2, а не как основной критерий.

### Gaps

- Формулы Favikon, NotJustAnalytics, Viral Findr, Poppy AI не опубликованы или не найдены.
- Формула Sandcastles подтверждена только словами основателя в подкасте; в документации продукта её найти не удалось.
- Официальная страница ViewStats не открылась (403); размер окна (9 или 10 видео) расходится у пересказчиков.
- Нет крупной выборки распределения outlier-множителей именно для Reels в нише travel / hospitality / surf. Доступные выборки малы (239 Reels) или про TikTok.
- Нет надёжной кривой набора views по дням для Reels: есть только «65% за 3 дня» и непроверенные «30% в первый день».
- Reddit и X проверить не удалось (Reddit закрыт для краулера, на X поиск не дошёл).

## 2. Сигналы вовлечённости: что публично говорил Instagram, бенчмарки здоровых соотношений, признаки накрутки

### Takeaway

Instagram публично называет три главных сигнала ранжирования: watch time, likes per reach и sends per reach, причём sends важнее для показа неподписчикам, а комментарии, по октябрьским ответам Mosseri, далеко не главный сигнал. Публичных числовых порогов «накрученных просмотров» никто не публикует; защитимый фильтр строится на двух фактах: у органически взлетевших Reels доля лайков на просмотр не падает, а у проплаченных и ботовых падает в разы.

### Cited Findings

#### Заявления Instagram и Mosseri

- 22.01.2025, первое видео серии Mosseri о ранжировании (в пересказе Social Media Today): «…signals that matter most for ranking are watch time, likes and sends»; в статистике советует смотреть average watch time, likes per reach и sends per reach; likes чуть важнее для connected-показа (подписчикам), sends чуть важнее для unconnected (рекомендации). Возможно устарело, но это базовое заявление, на которое ссылаются все обзоры 2026 года [W][D] — [Social Media Today](https://www.socialmediatoday.com/news/instagram-shares-algorithm-insights-2025/738034/)
- 03.07.2024: Mosseri называл sends per reach одним из важнейших сигналов и советовал не выжимать его искусственно. Возможно устарело [D] — [Search Engine Journal](https://www.searchenginejournal.com/instagram-algorithm-shift-why-sends-matter-more-than-ever/521389/)
- Интервью Colin and Samir (без даты, в пересказе блога от 30.10.2026): sends per reach особенно важен для unconnected reach, для новых авторов это, вероятно, одна из главных метрик; Instagram опирается на watch time заметно меньше конкурентов, но учитывает его [W][D] — [ZoomSphere](https://www.zoomsphere.com/blog/instagram-algorithm-2026-what-actually-gets-reach)
- Stories Q&A 23.10.2026 (вторичный пересказ, сами Stories исчезают): Instagram гораздо сильнее сосредоточен на поиске Reels и фото, которые человек отправит другу, чем на комментариях; комментарии не самая важная часть ценности. Дата у других блогов расходится (16 или 23 октября) [W][D] — [ZoomSphere](https://www.zoomsphere.com/blog/instagram-algorithm-2026-what-actually-gets-reach)
- Stories Q&A 16 и 30.10.2026 (тот же вторичный источник): контент, сделанный в сторонних приложениях, не понижается; ролики с логотипом чужого приложения получают меньше показов; AI-контент не занижают только за то, что он AI, но он должен быть помечен; повторная выкладка одного и того же Trial Reel будет пресекаться; охват не занижают ради продажи рекламы [W][D] — [ZoomSphere](https://www.zoomsphere.com/blog/instagram-algorithm-2026-what-actually-gets-reach)
- Оригинальность: 30.04.2024 Instagram объявил, что аккаунты, регулярно перезаливающие чужое, убираются из рекомендаций, а репосты получают метку со ссылкой на оригинал; 30.04.2026 правило распространили на фото и карусели (обе новости TechCrunch в пересказе, первоисточники не читались) [W][D] — [PostEverywhere](https://posteverywhere.ai/blog/how-the-instagram-algorithm-works)
- Meta Transparency Center, карточка системы Reels (обновлена 11.11.2025, возможно устарело): система предсказывает, досмотрит ли человек меньше 3 секунд, перешлёт ли Reel, поделится ли вне Instagram, прокомментирует ли, подпишется ли, посмотрит ли больше, чем 95% зрителей роликов той же длины, использует ли аудио. Среди входных сигналов: сколько раз Reel смотрели не меньше 3 секунд, сколько раз пролистнули в первые две секунды, сколько раз смотрели со звуком, сколько времени зрители провели на Reel [W][D] — [Meta Transparency Center](https://transparency.meta.com/features/explaining-ranking/ig-reels-chaining/)
- Метрика Views: с 14.11.2024 Plays переименованы в Views, расчёт для Reels не менялся, отдельная метрика replays убрана. Возможно устарело. Минимальная длительность засчитываемого просмотра у пересказчиков расходится (1 мс или 3 с), первичного определения не найдено [W][D] — [Meta for Creators](https://creators.facebook.com/introducing-views-to-simplify-content)
- Среднее время просмотра Reel 8.5 секунды (январь–февраль 2026), год назад было 4 секунды (Metricool, 16.06.2026) [D] — [Net Influencer](https://www.netinfluencer.com/instagram-views-up-27-percent-in-early-2026-as-publishing-increases-report-finds/)
- Непроверенные утверждения, которые ходят по блогам: «sends весят в 3–5 раз больше likes» (это оценка из сборников Buffer / Later / CreatorFlow, не слова Mosseri); «в июле 2026 добавили сигнал skip rate» и «оригинальный контент получает на 40–60% больше показов» (подтверждений от Instagram нет) [D] — [Dataslayer](https://www.dataslayer.ai/blog/instagram-algorithm-2025-complete-guide-for-marketers); [Keywords Everywhere](https://keywordseverywhere.com/news/instagram-algorithm-updates/how-the-instagram-algorithm-works/)
- Конфликт дат: DesignRush относит заявление о трёх сигналах к январю 2026, Social Media Today публиковал его 22.01.2025; первично второе [D] — [DesignRush](https://www.designrush.com/agency/social-media-marketing/trends/social-media-metrics); [Social Media Today](https://www.socialmediatoday.com/news/instagram-shares-algorithm-insights-2025/738034/)

#### Бенчмарки соотношений для Reels

- CreatorHouse, 12 505 публичных Reels 321 аккаунта (посты 01.01–16.09.2026, Reels старше 7 дней и от 1000 views; публикация 29.09.2026). Likes ÷ views: p25 1.35%, медиана 2.35%, p75 3.84%, p90 5.84%. (Likes + comments) ÷ views: медиана 2.69%, p75 4.42%, p90 6.42%. Comments на 1000 views: медиана 0.77, p75 2.77, верхние 10% от 10.6. Выборка смещена к уже успешным аккаунтам, поэтому медианы читать как «здоровый уровень», не как минимум [W][D] — [CreatorHouse](https://creatorhouse.app/blog/average-engagement-rate-on-instagram)
- Там же, likes ÷ views по размеру ролика: 1K–10K views медиана 2.21%, 10K–100K 2.26%, 100K–1M 2.56%, 1M+ 3.41% (p25 2.13%). То есть с ростом охвата доля лайков не падает, а растёт. Comments на 1000 views, наоборот, снижаются: 1.14 при 1K–10K и 0.33 выше 1M [D] — [CreatorHouse](https://creatorhouse.app/blog/average-engagement-rate-on-instagram)
- Там же, по размеру аккаунта: медианные views Reel в процентах от подписчиков 227% (до 10K), 34% (10K–50K), 30% (50K–250K), 12% (250K–1M), 8% (1M+); медиана likes ÷ views по всем группам 2.13–2.64% [D] — [CreatorHouse](https://creatorhouse.app/blog/average-engagement-rate-on-instagram)
- Там же, ловушка данных: у Reel два счётчика просмотров, видимый и старый, который до сих пор отдают некоторые скрейперы; медиана старого равна 37% видимого, и деление на него завышает likes ÷ views в 2.9 раза (2.35% превращается в 6.82%). У 3.1% Reels лайки скрыты. Saves и shares в их публичных данных нет [D] — [CreatorHouse](https://creatorhouse.app/blog/average-engagement-rate-on-instagram)
- Там же: среди 10% Reels с наибольшим числом комментариев 39% просили написать ключевое слово (в среднем по выборке 11.2%), то есть комментарии часто накачаны автоворонками [D] — [CreatorHouse](https://creatorhouse.app/blog/average-engagement-rate-on-instagram)
- Sociable, 8300+ Reels (май–сентябрь 2026, около 2400 вирусных; 13.10.2026): доля лайков на просмотр около 5.4% у вирусных против 4.3% у невирусных; (likes + comments) ÷ views 5.5% против 4.6%; один комментарий приходится примерно на 320 views у роликов до 10K views, на 1100 при 10K–100K, на 2000 при 100K–1M, на 3000 при 1M–10M. Shares и saves не приводятся [W][D] — [Sociable](https://www.sociable.how/blog/instagram-engagement-rate-benchmarks)
- ContHunt, 500 Reels (срез 23.11.2026): likes ÷ views p25 2.66%, медиана 5.20%, p75 8.44%, p90 14.52%; comments ÷ views медиана 0.22%, p90 3.67%; shares для Reels в их данных закрыты. По длительности: до 15 с медиана likes ÷ views 2.55%, 15–30 с 4.11%, 30–60 с 5.85%, 60 с+ 5.92% [D][G] — [ContHunt benchmark](https://conthunt.app/blog/short-form-video-engagement-benchmark-2026)
- Конфликт: медиана likes ÷ views 2.35% (CreatorHouse) против 5.2–5.4% (ContHunt, Sociable). CreatorHouse объясняет такие расхождения разными счётчиками просмотров и составом выборки [D] — [CreatorHouse](https://creatorhouse.app/blog/average-engagement-rate-on-instagram); [ContHunt benchmark](https://conthunt.app/blog/short-form-video-engagement-benchmark-2026)
- Socialinsider, бренды 1K–1M (публикация 20.02.2026, изменено 04.11.2026; внутри страницы расходятся объём выборки, 35 млн или 67.5 млн постов, и подписи периодов). Средние views на Reel: 580 (1K–5K подписчиков), 1 000 (5K–10K), 2 460 (10K–50K), 6 095 (50K–100K), 16 035 (100K–1M). Комментариев на Reel: 3 / 6 / 12 / 22 / 60. Saves: 1 / 2 / 7 / 22 / 96. Engagement rate по подписчикам для Reels 0.52% за 2025 год и 0.48% в последнем квартальном срезе 2026 [W][D] — [Socialinsider](https://www.socialinsider.io/blog/instagram-reels-benchmarks/)
- Dash Social, 3.3K брендов (данные 01.07–31.12.2025, публикация 05.06.2026; в выборку входят органика, boosted и promoted, кроме чистой рекламы). Engagement ÷ views по отраслям 0.1–0.5%, Travel 0.5%. Travel в среднем на Reel: 98K views, 66K reach, 793 shares, 369 saves. По всем отраслям: 283K views, 1.3K shares, 618 saves [D] — [Dash Social](https://www.dashsocial.com/blog/instagram-reels-performance-benchmarks)
- Emplifi, 77 038 профилей брендов (Q3 2026, публикация 15.10.2026): медиана взаимодействий на Reel 38; shares составляют 9.7% взаимодействий, comments 3.8%, likes 78–83% [W][D] — [Emplifi](https://emplifi.io/resources/blog/q3-2026-social-media-benchmarks/)
- Ориентиры share rate без первичных данных: в таблице «Socialinsider 2025» (вторичная перепечатка, знаменатель не указан, возможно устарело) share rate в среднем 0.5%, хороший 1–2%, отличный выше 3%; агентский консенсус по sends per reach: ниже 1% типично, около 3.5% и выше сильный показатель (источник оценки CreatorFlow, не Instagram; обновлено 07.07.2026) [W][D] — [OwlClaw](https://owlclaw.com/benchmarks/instagram-reels-benchmarks); [DesignRush](https://www.designrush.com/agency/social-media-marketing/trends/social-media-metrics)
- Формула engagement rate у HypeAuditor для Reels: (likes + comments) ÷ views; они же отмечают, что 3% на 1000 views и 3% на 100 000 views означают разный уровень отклика (по сниппету) [W] — [HypeAuditor](https://hypeauditor.com/free-tools/instagram-content-analyzer/)

#### Как ловят накрутку

- Правило основателя Sandcastles: outlier ≥5x плюс engagement выше 2%; пол 2% нужен именно против проплаченных брендовых роликов с большими views и почти нулевой реакцией (01.09.2026) [C] — [Creator Science Podcast](https://creatorscience.com/podcast/kallaway/)
- HypeAuditor: Audience Quality Score 1–100 из достоверности аудитории, подлинности вовлечённости и паттернов роста; модель обучена на 53+ поведенческих паттернах; аудитория делится на real people, influencers (больше 5000 подписчиков), mass followers (подписаны более чем на 1500 аккаунтов) и suspicious accounts. Признаки: почти одинаковые лайки от поста к посту (likes spread), скачки и неестественная ровность истории ER, Like-Comment Ratio (комментариев на 100 лайков против похожих аккаунтов), комментарии из одних эмодзи и общих фраз, pod-паттерны, всплески и провалы роста подписчиков. Купленные просмотры Reels и соотношения like/view или views/followers в их описании не упоминаются. Блог создан 10.09.2025, обновлён 30.11.2026; help-статья от 26.06.2025, возможно устарело [W][D] — [HypeAuditor blog](https://blog.hypeauditor.com/how-hypeauditor-helps-marketers-spot-and-prevent-every-type-of-influencer-fraud/); [HypeAuditor Help](https://help.hypeauditor.com/en/articles/6281337-instagram-report)
- Платформы клиппинг-кампаний (платят за просмотры, поэтому проверяют их) описывают признаки только качественно. Органика: кривая разгоняется, выходит на плато и затухает; подозрительно: вертикальный скачок в одной точке и дальше ничего. Главный флаг: просмотры растут, а likes, shares и saves за ними нет. Оговорка: при выходе в Explore или Reels реакция может отставать от просмотров на несколько часов и потом выровняться. Ещё признаки: география не та, одна и та же небольшая группа аккаунтов реагирует в первые минуты (pod), слишком низкая или подозрительно одинаковая вовлечённость от поста к посту, шаблонные комментарии. Сравнивать советуют с собственной историей страницы. Числовых порогов нет (27.09.2026 и 22.07.2026) [W][D] — [FindClout: flagged for fake views](https://findclout.com/blog/clip-flagged-for-fake-views); [FindClout: bot views detection](https://findclout.com/blog/bot-views-detection)
- Ещё один вендор: боты отваливаются в первую секунду, поэтому надёжные признаки это низкое среднее время просмотра, мгновенные пропуски и чужая география; эти данные есть только у владельца аккаунта, по чужим Reels их не получить (21.07.2026, обновлено 31.08.2026) [W][D] — [LaunchPoint](https://www.launchpointhq.com/blog/catching-fake-views-bot-engagement-ugc)
- Content Rewards использует «bot score» с порогом, значение порога и долю отклонённых просмотров не публикует (по сниппету) [W] — [Content Rewards](https://contentrewards.com/articles/clipping-view-fraud)
- Платные просмотры в публичном счётчике: аналитический вендор берёт для чужих аккаунтов число с фронтенда Instagram и отмечает, что оно включает платные показы; Meta в API отдаёт Organic Views, но отдельной метрики Paid Views нет (по сниппету). Dash Social прямо пишет, что boosted и promoted входят в их бенчмарки. Официального заявления Meta о составе публичного счётчика не найдено [W][D] — [Measure Studio Help](https://intercom.help/measurestudio/en/articles/13754804-instagram-total-views-metric-post-level); [Dash Social](https://www.dashsocial.com/blog/instagram-reels-performance-benchmarks)
- Что отдаёт скрейпер: Apify `instagram-reel-scraper` возвращает `videoPlayCount` и `videoViewCount` (в примере 10 977 и 4 073), `likesCount` (бывает −1), `commentsCount`, `latestComments`, `isCommentsDisabled`, `timestamp`, `videoDuration`, `videoUrl`, `audioUrl`, `paidPartnership` и `sponsors`, `musicInfo`. `sharesCount` включается опцией `includeSharesCount` и доступен только платящим пользователям. Saves и числа подписчиков в выдаче по ролику нет. Цена $2.30–2.60 за 1000 результатов. 214 059 пользователей всего, 31 604 в месяц [D] — [Apify: instagram-reel-scraper](https://apify.com/apify/instagram-reel-scraper)
- В трекере этого актора есть обращение с заголовком о том, что ни ViewCount, ни PlayCount не совпадают с «Views» в интерфейсе; по сниппету, публичное число включает просмотры в Facebook, а `videoPlayCount` только Instagram. Тело обращения прочитать не удалось [W][D] — [Apify issue](https://apify.com/apify/instagram-reel-scraper/issues/viewcount--playcount-YXuqFfkhDu4ieslrB)
- Открытый скрипт бенчмарка требует от outlier одновременно views ≥ p90 и like-to-view не ниже медианы ниши [G] — [GitHub: short-form-video-benchmark-2026](https://github.com/Synthenova/short-form-video-benchmark-2026)

### Inferences

- В примере Apify отношение `videoViewCount` к `videoPlayCount` равно 4 073 ÷ 10 977 = 0.371, что совпадает с наблюдением CreatorHouse про «старый счётчик = 37% видимого». Значит, видимому числу на Reel соответствует `videoPlayCount`, и именно его надо брать (так же поступают `ig-research` и `ig-radar-plugin`). Смешивать два счётчика в одной базе нельзя: это даёт ложные outliers в 2.7 раза.
- Довод для защиты фильтра накруток: у органически выросших Reels доля лайков на просмотр не падает (CreatorHouse: 2.21% при 1K–10K views и 3.41% при 1M+; Sociable: 5.4% у вирусных против 4.3%). Если views выросли в 5 раз, а likes ÷ views упали втрое и больше относительно нормы аккаунта, значит добавленные просмотры пришли не от людей, которым ролик показали по интересу: это платное продвижение или боты.
- Абсолютный порог один на всех не работает. У авторских аккаунтов норма 2–3% (CreatorHouse), у брендовых с продвижением 0.1–0.5% (Dash Social). Поэтому основное условие должно быть относительным (к медиане самого аккаунта), а абсолютное служит дополнительной страховкой.
- Производные оценки доли shares (мой расчёт как отношение средних, не медиана долей): Travel 793 ÷ 98K ≈ 0.8% shares на просмотр и 369 ÷ 98K ≈ 0.4% saves; по всем отраслям 1.3K ÷ 283K ≈ 0.46% и 0.22% (Dash Social). По Emplifi shares ÷ likes ≈ 9.7 ÷ 80 ≈ 0.12. Это согласуется с ориентиром «0.5% средний share rate, 1–2% хороший».
- Комментарии слабое доказательство «живой реакции»: их накачивают просьбами написать слово, а сам Instagram ставит их ниже sends. В ранжирующей оценке веса должны идти так: shares/sends выше likes, likes выше comments.
- Наблюдаемые нами метрики (views, likes, comments, иногда shares) покрывают только часть сигналов Instagram. Watch time, долю пропусков в первые 2–3 секунды и sends per reach по чужим аккаунтам получить нельзя, поэтому «почему взлетел» по удержанию можно оценить только косвенно, через разбор самого видео.
- Так как система опрашивает аккаунты регулярно, она может сама видеть форму кривой: «views выросли на десятки процентов между двумя опросами, likes почти не изменились» воспроизводит главный качественный признак клиппинг-платформ без доступа к закрытой статистике. Сравнивать нужно на интервалах не короче суток из-за отставания реакции.

### Gaps

- Ни один источник не публикует числовые пороги для выявления купленных просмотров Reels. HypeAuditor и Modash описывают проверку подписчиков и комментариев; методику Modash найти не успели (лимит поиска).
- Нет первичных бенчмарков shares ÷ views и saves ÷ views по размеру аккаунта: Instagram не отдаёт эти числа публично в полном объёме, а отчёты дают либо абсолютные средние (Dash Social), либо доли во взаимодействиях (Emplifi).
- Нет официального подтверждения Meta, что публичный счётчик views включает платные показы; это наблюдение вендоров.
- Октябрьские цитаты Mosseri (Stories Q&A) известны только по вторичному блогу, Stories исчезают, даты расходятся. Заявленная в одном блоге «сентябрьская серия из четырёх видео» не прочитана: тело статьи не отдалось — [Bazzaal](https://www.bazzaal.com/blog/instagram-algorithm-2026-mosseri)
- Точное определение засчитанного просмотра Reel (минимальная длительность) в первичных документах Meta не найдено.
- Покрытие и точность `sharesCount` у Apify неизвестны; поле платное.

## 3. Мультимодальный разбор «почему взлетел»: модели с видеовходом, лимиты, цены, вспомогательные инструменты

### Takeaway

На декабрь 2026 целиком видео со звуком через обычный API принимает Gemini (любая модель линейки, File API до 2–20 ГБ, по умолчанию 1 кадр в секунду плюс звук); в официальных гайдах OpenAI и Claude описан только вход изображениями, поэтому для них нужен путь «кадры + транскрипт». Разбор одного 40-секундного Reel на Gemini стоит примерно $0.01–0.05 в зависимости от модели; готовый актор Apify делает похожее за $0.075.

### Cited Findings

#### Gemini (чтение документации 02.12.2026, дат обновления на страницах нет) [D]

- Все модели Gemini обрабатывают видео; в примерах кода используется `gemini-4-hydrogen`. Лимиты: File API 20 ГБ (платный) и 2 ГБ (бесплатный), файлы в Cloud Storage до 2 ГБ, встроенные данные до 100 МБ в таблице и «до 20 МБ на запрос» в тексте (внутреннее расхождение). Форматы: mp4, mpeg, mov, avi, x-flv, mpg, webm, wmv, 3gpp. До 10 видео в одном запросе. При контексте 1M токенов помещается до 1 часа видео в высоком разрешении или до 3 часов в низком — [Google AI: video understanding](https://aistudio.google.com/docs/video-understanding.md.txt)
- По умолчанию статическая выборка 1 FPS; `fps` можно задать в диапазоне (0, 24]. Звук обрабатывается по умолчанию: `content_layers` = `["frames", "audio"]`, есть ещё слой `"transcript"`. Обрезка: `start_offset` и `end_offset` в секундах. Таймкоды в ответах в формате MM:SS. Текст запроса рекомендуют ставить после видео. Статический режим подходит для клипов короче 5 минут; «агентный» режим нужен для длинных видео, а на коротких увеличивает задержку — [Google AI: video understanding](https://aistudio.google.com/docs/video-understanding.md.txt)
- Токены: около 100 токенов в секунду в низком разрешении (66 на кадр плюс 32 на звук) и около 300 в высоком (258 на кадр); звук 32 токена в секунду. Страница про токены даёт фиксированные 263 токена в секунду для видео в статическом режиме. Цифры двух страниц не согласованы, и какое разрешение стоит по умолчанию, из прочитанного неясно — [Google AI: video understanding](https://aistudio.google.com/docs/video-understanding.md.txt); [Google AI: tokens](https://aistudio.google.com/docs/tokens.md.txt)
- Схема вызова: `client.files.upload(file=...)`, ждать состояния `ACTIVE`, затем `client.interactions.create(model=..., input=[{"type": "video", "uri": ..., "mime_type": ...}, {"type": "text", "text": ...}])`; параметры выборки передаются в объекте `processing` (`type: "static"`, `fps`, `content_layers`, `start_offset`, `end_offset`), разрешение кадра через `media_resolution` — [Google AI: video understanding](https://aistudio.google.com/docs/video-understanding.md.txt)
- Структурированный вывод: `response_format` = `{"type": "text", "mime_type": "application/json", "schema": <JSON Schema>}`; поддерживаются Pydantic (`model_json_schema()`), `enum`, `minItems` / `maxItems`; часть ключевых слов (`minLength`, `maxLength`, `uniqueItems`) молча отбрасывается; слишком большие схемы отклоняются с 400. Рекомендуют проверять значения в приложении: JSON будет синтаксически верным, но не обязательно смыслово. Про сочетание с видеовходом страница ничего не говорит — [Google AI: structured output](https://aistudio.google.com/docs/structured-output.md.txt)
- Линейка: Gemini 4 Carbon, Neon, Hydrogen, Argon (контекст 1M; вход: текст, изображения, аудио, видео, PDF), стабильные 3.8 Flash, 3.6 Flash, 3.5 Flash-Lite, 3.1 Flash-Lite, ограниченно доступная 2.5 Flash-Lite. Для новых проектов Google советует Gemini 4 Hydrogen или 3.5 Flash-Lite — [Google AI: models](https://aistudio.google.com/docs/models)
- Цены за 1 млн токенов, вход / выход: `gemini-4-carbon` $4 / $20; `gemini-4-neon` $3 / $15; `gemini-4-hydrogen` $1.50 / $7.50 (есть бесплатный уровень); `gemini-3.8-flash` и `gemini-3.6-flash` $0.75 / $3.75 до 31.12.2026 и $1.50 / $7.50 с 01.01.2027; `gemini-3.5-flash-lite` $0.30 / $2.50; `gemini-3.1-flash-lite` $0.25 (аудио $0.50) / $1.50; `gemini-2.5-flash-lite` $0.10 (аудио $0.30) / $0.40. Batch вдвое дешевле. `gemini-3.5-transcribe` около $0.003 за минуту аудио. Страница прочитана автоматическим пересказом и не до конца (последние ~9 тыс. символов не вошли), перед бюджетом цифры сверить — [Google AI: pricing](https://aistudio.google.com/docs/pricing)
- Кто так делает: шаблон n8n скачивает ролик, кодирует в base64 и отдаёт Gemini 2.5 Pro (обновлён около 9 месяцев назад, возможно устарело); `ig-trend-radar` скачивает Reel через yt-dlp и отправляет в Gemini (по умолчанию `gemini-2.5-flash`, возможно устарело); `reels-analyzer` даёт Gemini «смотреть само видео со звуком» и сразу удаляет загруженный файл, а открытым моделям отдаёт кадры и транскрипт [D][G] — [n8n workflow 6104](https://n8n.io/workflows/6104-clone-viral-tiktok-and-instagram-reels-with-apify-and-gemini-25-pro/); [GitHub: ig-trend-radar](https://github.com/sbmdjordan/ig-trend-radar); [GitHub: AlphaaCode/reels-analyzer](https://github.com/AlphaaCode/reels-analyzer)
- Риск выборки кадров: в обсуждении одного анализатора отмечено, что он берёт ограниченный набор уменьшенных кадров и пропускает подписи, появляющиеся между ними (по сниппету) [C] — [Product Hunt: hooked_ai](https://www.producthunt.com/products/hooked_ai)

#### OpenAI и Claude

- OpenAI: официальный гайд «Images and vision» перечисляет только изображения (PNG, JPEG, WEBP, неанимированный GIF) и не упоминает видео; в примерах модели семейства `gpt-6.2-astra`, `gpt-5.x` (прочитано 02.12.2026) [D] — [OpenAI: images and vision](https://developers.openai.com/api/docs/guides/images-vision)
- OpenAI, сообщество: в issue SDK сказано, что Responses API принимает изображения, PDF и документы, но не видеофайлы; на форуме в июне 2026 просили нативную загрузку MP4/MOV, один разработчик писал, что ушёл на Gemini из-за нативного видео (всё по сниппету) [W][C] — [openai-node issue 1778](https://github.com/openai/openai-node/issues/1778); [OpenAI community](https://community.openai.com/t/feature-request-native-video-upload-support/1384775)
- Claude: страница Vision описывает только изображения, слова «video» на ней нет. До 600 изображений в запросе (100 для моделей с контекстом 200k), при более чем 20 изображениях действует более жёсткий лимит размера каждого; изображение стоит `⌈width/28⌉ × ⌈height/28⌉` визуальных токенов; пример из документации: картинка 1000×1000 обходится примерно в $1.30 за тысячу штук при цене $1 за млн токенов (прочитано 02.12.2026) [D] — [Claude docs: vision](https://platform.claude.com/docs/en/build-with-claude/vision.md)
- Кто использует Claude для разбора Reels: `ig-research` (транскрипт с таймкодами + статистика + топ-комментарии + данные о склейках, по оценке автора 2–5 центов за видео); `reels-analyzer` от Build-With-Sumit (Apify + faster-whisper + Claude Sonnet, AGPL-3.0, push 20.06.2026); `hook-radar` (локально: склейки, ключевые кадры, текст в кадре, транскрипт, MIT, push 01.12.2026) [G] — [GitHub: ig-research](https://github.com/blacktipdigital/ig-research); [GitHub: Build-With-Sumit/reels-analyzer](https://github.com/Build-With-Sumit/reels-analyzer); [GitHub: hook-radar](https://github.com/harsh-ai-tools/hook-radar)

#### Открытые модели и TwelveLabs

- Qwen3-VL: Apache-2.0, 20 289 звёзд, последний push 30.01.2026 (возможно устарело); Qwen3-Omni (текст, аудио, изображения, видео): Apache-2.0, 4 127 звёзд, push 23.04.2026 (возможно устарело) [G] — [GitHub: Qwen3-VL](https://github.com/QwenLM/Qwen3-VL); [GitHub: Qwen3-Omni](https://github.com/QwenLM/Qwen3-Omni)
- Qwen3.5-Omni (весна 2026): до 400 секунд видео 720p при 1 FPS и более 10 часов аудио; открыты ли веса старшей версии Plus, не подтверждено (по сниппету) [W] — [eWeek](https://www.eweek.com/news/qwen3-5-omni-alibaba-multimodal-ai-launch/)
- TwelveLabs: Pegasus 1.5 / 1.6 вход $1.75 за час видео (около $0.029 за минуту), выход $7.50 за 1 млн токенов; индексация Marengo 3.0 $2.50 за час видео; поиск $4 за 1000 запросов; хранение $0.065 за ГБ в месяц. Планы: Free $0 (3 ГБ), Plus $29/мес, Pro $99/мес; существующих клиентов переводят на новую тарификацию 04.01.2027. Дат обновления на страницах нет [D] — [TwelveLabs list price](https://www.twelvelabs.io/list-price); [TwelveLabs pricing](https://twelvelabs.io/pricing)

#### Вспомогательные инструменты

- Готовый разбор как сервис: Apify `afanasenko/instagram-reel-script-extractor` за один проход по звуку и кадрам возвращает транскрипт на языке оригинала, текст с экрана по карточкам, хук (сказанный и экранный, `hookType` из закрытого списка, момент окончания хука), биты структуры с таймингами, CTA и его тип, источник аудио, формат, темы, краткое резюме, сравнение views с медианой автора. Цена $0.075 за разобранный Reel (на старших тарифах от $0.066), неразобранные бесплатны. 1 829 пользователей всего, 645 в месяц, 99.6% успешных запусков. Ограничения: тексты песен не расшифровывает, видео длиннее 3 минут требует отдельной опции, какие модели внутри, не раскрыто [D] — [Apify: instagram-reel-script-extractor](https://apify.com/afanasenko/instagram-reel-script-extractor)
- Транскрипция локально: faster-whisper, MIT, 27 181 звезда, последний релиз v1.2.1 от 31.10.2025, репозиторий обновлялся 25.11.2026; в `reels-analyzer` работает модель base на CPU (int8) [G] — [GitHub: faster-whisper](https://github.com/SYSTRAN/faster-whisper)
- Транскрипция по API (цены из вторичных обзоров, по сниппету, сверить): ElevenLabs Scribe v2 около $0.22 за час; Deepgram Nova-3 $0.0043 за минуту для записей (у другого обзора $0.0036); OpenAI `gpt-transcribe` $0.0045 за минуту, `whisper-1` и `gpt-4o-transcribe` помечены как устаревающие (обзор от 06.08.2026) [W] — [Digital Applied](https://www.digitalapplied.com/blog/openai-gpt-transcribe-stt-model-comparison-2026); [Soniox pricing comparison](https://soniox.com/compare/stt/pricing)
- Склейки: PySceneDetect, BSD-3-Clause, 5 724 звезды, релиз v0.7.3 от 08.11.2026 [G] — [GitHub: PySceneDetect](https://github.com/Breakthrough/PySceneDetect)
- Склейки и тишина одним ffmpeg без зависимостей: фильтр `select='gt(scene,0.3)',showinfo` для таймкодов склеек, детектор тишины с порогом −30 дБ и минимумом 0.5 с (так сделано в `ig-radar-plugin`, по словам автора модуль покрыт тестами, но на реальном видео не запускался) [G] — [GitHub: ig-radar-plugin](https://github.com/shafeela-bot/ig-radar-plugin)
- Темп и биты: librosa, лицензия ISC, 9 309 звёзд, релиз 1.0.1 от 12.11.2026 [G] — [GitHub: librosa](https://github.com/librosa/librosa)
- Измеренные сигналы как «истина» для модели: `reels-analyzer` считает ffmpeg-ом склейки, склейки в минуту, громкость по EBU R128 (цель −14 LUFS), паузы и кадры окна хука, а модели сообщает, что это измеренные факты; итоговую оценку взвешивает локально из шести метрик: hook 25%, pacing 20%, visual quality 15%, trending elements 15%, CTA 15%, rewatch 10%. MIT, 4 звезды, push 06.11.2026 [G] — [GitHub: AlphaaCode/reels-analyzer](https://github.com/AlphaaCode/reels-analyzer)
- Музыка из метаданных: Apify отдаёт `musicInfo` с полями `artist_name`, `song_name`, `uses_original_audio`, `should_mute_audio`, `should_mute_audio_reason`, `audio_id`, а также `audioUrl` [D] — [Apify: instagram-reel-scraper](https://apify.com/apify/instagram-reel-scraper)
- Распознавание музыки: AudD $5 в месяц за 1000 запросов, дальше $0.005 за запрос, 300 бесплатных запросов новым аккаунтам; принимает URL страницы или видеофайл и сам извлекает звук; стандартный endpoint анализирует около 12 секунд за запрос; возвращает исполнителя, название, альбом, лейбл, ссылки на Apple Music и Spotify [D] — [AudD](https://audd.io/)
- ACRCloud: оплата по использованию, тариф за распознавание виден только в консоли после входа, пробный период 14 дней (по сниппету) [W] — [ACRCloud](https://acrcloud.com/music-recognition/)
- Скачивание: yt-dlp, 212 311 звёзд, релиз 2026.11.23; используется в `ig-trend-radar` [G] — [GitHub: yt-dlp](https://github.com/yt-dlp/yt-dlp)

#### Академические работы (возможно устарело, но рецензировано)

- «Large Language Models Are Natural Video Popularity Predictors» (Findings of ACL 2025): покадровые описания от VLM плюс заголовок и подписи подаются в LLM без дообучения; точность 82% против 80% у обученной нейросети на эмбеддингах, в связке 85.5%; 13 639 видео; модель даёт объяснения по признакам, но авторы отмечают риск галлюцинаций на шаге «видео в текст» [W][D] — [ACL Anthology](https://aclanthology.org/2025.findings-acl.597)
- Работы по предсказанию вовлечённости коротких видео (январь и июль 2025) комбинируют признаки видео-бэкбонов, текст от video-to-text моделей и табличные признаки вроде длительности и хэштегов; правил про хук или первые секунды в них нет (по сниппету) [W] — [arXiv 2501.01422](https://arxiv.org/abs/2501.01422v1); [arXiv 2507.00950](https://arxiv.org/html/2507.00950v1)

### Inferences

- Основной путь для каркаса за несколько дней: скачать mp4 по `videoUrl` из выдачи скрейпера, загрузить в Gemini File API, получить JSON по схеме. Это единственный вариант, где одна модель одновременно видит кадры и слышит музыку и речь, без сборки из трёх инструментов.
- Выбор модели: `gemini-4-hydrogen` как основной (рекомендован Google для новых проектов, есть бесплатный уровень), `gemini-3.5-flash-lite` как дешёвый запасной. Модели 3.8 / 3.6 Flash дорожают вдвое с 1 января 2027, закладываться на них невыгодно.
- Первые секунды нужно смотреть плотнее, чем 1 FPS: отдельный проход по отрезку 0–5 с при `fps` 3–4 и высоком `media_resolution`. Иначе быстрый экранный текст и смена кадра в первую секунду теряются (это вытекает из правила 1 FPS по умолчанию и из жалобы на пропуск подписей между кадрами).
- Измеряемое лучше измерять, а не спрашивать у модели: число склеек, длину плана, громкость, темп считать локально ffmpeg / PySceneDetect / librosa и передавать модели как факты. Так делает `reels-analyzer`, и это снижает галлюцинации в полях про монтаж.
- Музыку надёжнее брать из метаданных Instagram (`musicInfo`), а не распознавать: там уже есть трек, исполнитель и флаг оригинального звука. AudD нужен только если поле пустое, а музыка явно есть.
- Запасной путь без Gemini: кадры (первые 3 секунды по 2–4 кадра в секунду плюс по кадру после каждой склейки, всего до ~20) и транскрипт faster-whisper отправить в Claude с той же схемой. Claude не слышит музыку, поэтому аудио-поля заполняются из метаданных и librosa. Кадр 576×1024 стоит около ⌈576/28⌉ × ⌈1024/28⌉ = 21 × 37 = 777 токенов, 20 кадров около 15.5 тыс. токенов.
- Открытые модели (Qwen) и TwelveLabs для этой задачи избыточны: первые требуют GPU и настройки, вторая ориентирована на индексацию и поиск по большим архивам и не дешевле Gemini.

### Gaps

- Статус нативного видеовхода в API OpenAI на декабрь 2026 официально не подтверждён ни в одну сторону: гайд по изображениям видео не упоминает, свежих анонсов мы не нашли.
- Не выяснено: разрешение кадров по умолчанию и точный расход токенов на секунду видео в Gemini (100, 263 или 300), тарифицируются ли «thinking»-токены Gemini 4 как выход и сколько их уходит на такой запрос, квоты бесплатного уровня, работает ли `response_format` вместе с видеовходом (документация молчит; косвенно так делают сторонние проекты).
- Качество распознавания быстрого экранного текста и точность таймкодов Gemini на вертикальных 9:16 роликах не проверены: поисковый запрос на эту тему не выполнен из-за лимита. Нужен собственный тест на 10 роликах.
- Цены ElevenLabs, Deepgram, OpenAI STT и ACRCloud взяты из вторичных обзоров или недоступны без входа.
- Срок жизни `videoUrl` из выдачи Apify (упомянуто, что скачанное видео хранится 3 дня) и правовые ограничения на скачивание чужих Reels относятся к теме сбора данных и здесь не разбирались.

## 4. Готовые репозитории, n8n-шаблоны, опубликованные промпты и таксономии хуков

### Takeaway

Готовых открытых проектов «outlier + разбор Reels» много, но все маленькие (0–5 звёзд), свежие (сентябрь–декабрь 2026) и построены одинаково: Apify, медиана аккаунта, транскрипт или видео в LLM, строгая JSON-схема с закрытыми словарями. Самые полезные заимствования: схема разбора `ig-research`, словари хуков Virlo, трёхканальный хук «verbal / visual / written» из `ig-trend-radar` и правило «паттерн считается, только если повторился у нескольких аккаунтов».

### Cited Findings

#### Репозитории (найдены через `gh search repos`, содержимое прочитано через `gh api`) [G]

- **`blacktipdigital/ig-research`** (MIT, Python, создан 30.11.2026, звёзд нет). Что: список аккаунтов, выгрузка Reels через Apify, outlier-оценка, транскрипт, статистика монтажа, разбор Claude. Схема разбора (JSON): `summary`, `topic`, `angle`, `seed`, `common_belief`, `contrarian_reality`, `supporting_evidence`, `spoken_hook` {`text`, `start`, `end`, `category`, `template` с переменными в квадратных скобках, `why_it_works`}, `rehooks` [{`time`, `line`, `technique`, `purpose`}], `structure` {`format_category`, `format_type`, `sections` с таймингами}, `cta` {`text`, `time`, `type`}, `hook_alignment`, `editing_read`, `takeaways` (ровно три). Категории хука (14): List, Secret Reveal / Breakdown, Authority, Tutorial, Case Study, Scenario / Hypothetical, Comparison, Ranking / Rating, Problem, Question, Personal Experience, Trap / Mistake, Curiosity Gap, Receipts. Правила промпта: вернуть один JSON без обрамления; использовать только реплики, реально присутствующие в транскрипте, с их таймкодами; после ответа код проверяет обязательные поля и приводит типы. Вход для модели: статистика, подпись, 8 самых залайканных комментариев, транскрипт с таймкодами, данные о склейках. Стоимость по оценке автора 2–5 центов за видео; бесплатный кредит Apify $5 покрывает около 1900 Reels. Пригодность: лучшая готовая схема для нашего разбора. Риск: проект двухдневной давности без пользователей — [GitHub: ig-research](https://github.com/blacktipdigital/ig-research)
- **`shafeela-bot/ig-radar-plugin`** (без лицензии, Python, push 02.09.2026, 1 звезда). Что: плагин Claude Code: sweep по конкурентам, 100-балльная оценка, разбор топ-10, извлечение паттернов, сценарии в голосе автора. Структура разбора: тип хука (Text / Visual / Audio / Combo), формат хука (Question, Bold claim, Controversy, Pattern interrupt, Shock, Relatability, Pain, Curiosity gap, Hot take), первая фраза или кадр 0–3 с, ровно один психологический триггер из семи (`curiosity_gap`, `fear_fomo`, `identity_signal`, `pain_point`, `transformation_promise`, `social_proof`, `controversy_hot_take`) либо явное «ни один не подходит»; формат (`talking_head`, `tutorial`, `pov`, `text_on_screen`, `broll_voiceover`, `trend_audio`, `duet`, `stitch`); длина (short до 15 с, medium 15–30, long 30–60, extended 60+); темп (`fast_cuts`, `slow_storytelling`, `mixed`); плотность текста; CTA; «outlier factor» одной фразой из 11 вариантов (`timing`, `format_shift`, `unexpected_topic`, `raw_emotion`, `extreme_relatability`, `controversy`, `trend_jacking`, `exceptional_educational_density`, `pure_entertainment`, `unique_pov`, `vulnerable_personal_story`); оценки 1–5 по hook strength, emotional pull, shareability, save-worthiness, replicability; абзац «почему сработало» как причинная история и абзац «как переосмыслить в своём голосе». Принципы: закрытые словари обязательны, синоним ломает группировку; паттерн у одного конкурента шум, у двух сигнал; при отсутствии измерений честно писать, что это оценка. Реальная стоимость транскрипта через Apify около $0.05 за Reel, недельный прогон $2.00–2.20. Риски: лицензии нет (код копировать нельзя), расписание не реализовано, ffmpeg-модуль не проверен на реальном видео — [GitHub: ig-radar-plugin](https://github.com/shafeela-bot/ig-radar-plugin)
- **`sbmdjordan/ig-trend-radar`** (MIT, Python, push 29.05.2026, возможно устарело, звёзд нет). Что: еженедельный радар: watchlist, outliers, тренды аудио, кластеры хуков, журнал в Notion. Промпт разбора видео в Gemini просит четыре блока: Verbal/Audible Hook (что сказано или слышно в первые 1–3 с, дословно, плюс звуковые акценты и манера), Visual Hook (одно предложение до 25 слов: объект и то, что цепляет), Written Hook (текст оверлея дословно или «None»), Reel Summary (до двух предложений: формат и почему взлетел). Второй промпт кластеризует outliers одной текстовой операцией в «format patterns»: имя паттерна, шаблон, почему работает, участники; паттерн нужен минимум в 3 роликах; ранее найденные паттерны и их смысловые дубликаты пропускаются. Отдельный промпт по подписи присваивает категорию и флаг `BOOSTED: yes/no`. Примеры паттернов из README относятся к travel: «POV: you just arrived at X», «Map Zoom Reveal», «Day-in-the-Life with Twist Ending». Риск: работает через cookie расходного аккаунта Instagram — [GitHub: ig-trend-radar](https://github.com/sbmdjordan/ig-trend-radar)
- **`harsh-ai-tools/hook-radar`** (MIT, Python, push 01.12.2026, 2 звезды). Что: локальный разбор Reels и Shorts конкурентов вместе с приложением Claude. Признаки: склейки, склейки на 10 секунд, длина плана; ключевые кадры (первые секунды и кадр после каждой склейки); текст в кадре и его положение; меняется ли картинка в первую секунду и есть ли текст на нулевом кадре; транскрипт с точным временем слов; сказанное в первые 3 с; слова в минуту, время до первого слова; музыкальная подложка, паузы, провалы звука как «re-hooks»; outlier-оценка относительно обычных views автора — [GitHub: hook-radar](https://github.com/harsh-ai-tools/hook-radar)
- **`AlphaaCode/reels-analyzer`** (MIT, TypeScript, push 06.11.2026, 4 звезды). Что: локальная оценка своего ролика: ffmpeg-сигналы, отчёт выбранной модели, калибровка оценки на собственной истории (ранговая корреляция с поправкой на множественные сравнения, минимальный размер выборки, окно «зрелости» 14 дней; прогноз заблокирован, пока данных мало). Цепочка отказоустойчивости: открытая модель, затем Gemini, затем детерминированные эвристики; отчёт всегда сообщает, чем он произведён — [GitHub: AlphaaCode/reels-analyzer](https://github.com/AlphaaCode/reels-analyzer)
- **`Build-With-Sumit/reels-analyzer`** (AGPL-3.0, push 20.06.2026, 1 звезда). Конвейер: Apify `instagram-reel-scraper` (кэш 24 часа на аккаунт), faster-whisper, Claude Sonnet, отчёт с пятью готовыми сценариями; модель обязана цитировать доказательства из реальных роликов. Риск: AGPL заражает производный код — [GitHub: Build-With-Sumit/reels-analyzer](https://github.com/Build-With-Sumit/reels-analyzer)
- **`Synthenova/short-form-video-benchmark-2026`** (данные CC BY 4.0, обновлён 01.12.2026). Открытый CSV на 1500 роликов, сводка перцентилей, SQL и Python-заготовки для поиска outliers. Поддерживается вендором ContHunt (конфликт интересов раскрыт) — [GitHub: short-form-video-benchmark-2026](https://github.com/Synthenova/short-form-video-benchmark-2026)
- Прочие находки поиска по GitHub без чтения кода: `mergedmediateam/virality-analyzer` (MIT, навык Claude Code, оценка «виральности» видео с дашбордом), `procmeans/rainwell-douyin-viral-analyzer` (навык Claude для структурного разбора Douyin/TikTok), `JustinXai/nichescan` (MIT, ранжирует ролики конкурентов по доле сохранений), `devils-eye/reelscope` (расширение, outliers в Instagram и YouTube), `aadarsh012/hooklab` (оценка текстового хука классификатором, ниша фитнес, данные YouTube Shorts) — [GitHub: virality-analyzer](https://github.com/mergedmediateam/virality-analyzer); [GitHub: rainwell-douyin-viral-analyzer](https://github.com/procmeans/rainwell-douyin-viral-analyzer); [GitHub: nichescan](https://github.com/JustinXai/nichescan); [GitHub: reelscope](https://github.com/devils-eye/reelscope); [GitHub: hooklab](https://github.com/aadarsh012/hooklab)

#### n8n-шаблоны (каталог n8n.io) [D]

- 5795 «Find top-performing Instagram Reels & save insights to Notion with Gemini & Apify» (автор Eugene Green): мониторинг списка аккаунтов, метки early trend / trending / normal, тип и категория ролика по настраиваемому промпту, транскрипт с переводом, краткое описание хука; использует community-ноды, поэтому работает только на self-hosted n8n. Обновлён около 9 месяцев назад, возможно устарело — [n8n workflow 5795](https://n8n.io/workflows/5795-find-top-performing-instagram-reels-and-save-insights-to-notion-with-gemini-and-apify/)
- 6104 «Clone viral TikTok & Instagram reels with Apify and Gemini 2.5 Pro» (автор Lucas Walter): по ссылке на Reel строит «Generative Manifest» для воссоздания ролика в Veo или Sora: носитель и оптика, цвет и свет, покадровая раскладка с таймингом, движение камеры, действия в кадре, среда. Полей про хук, звук и текст нет. Возможно устарело. Для нашей задачи это пример подхода «копия», которого нужно избегать — [n8n workflow 6104](https://n8n.io/workflows/6104-clone-viral-tiktok-and-instagram-reels-with-apify-and-gemini-25-pro/)
- 10303 «Generate viral Instagram scripts by analyzing trending reels with Apify and GPT-4» (автор Nitin Dixit): хэштег, фильтр 1000+ likes за 7 дней, транскрипция, анализ темпа, тона, хуков и места CTA, новый сценарий на другую тему, запись в Google Sheets. Описание противоречит само себе по модели (GPT-4 в названии, Claude в шагах). Возможно устарело — [n8n workflow 10303](https://n8n.io/workflows/10303-generate-viral-instagram-scripts-by-analyzing-trending-reels-with-apify-and-gpt-4/)
- 2993 «Copy viral reels with Gemini AI» и 20396 «Test Instagram trial reel hooks with Gemini, Veo 3.1…» найдены в каталоге, но не читались (второй генерирует варианты хуков и публикует их как Trial Reels, по сниппету) — [n8n workflow 2993](https://n8n.io/workflows/2993-copy-viral-reels-with-gemini-ai/); [n8n workflow 20396](https://n8n.io/workflows/20396-test-instagram-trial-reel-hooks-with-gemini-veo-31-postwire-and-sheets/)

#### Таксономии хуков и структуры «content DNA»

- Virlo API, `hook_type` (16): question, bold_claim, shock_statement, story_tease, tutorial_promise, controversy, before_after, pov_setup, statistic, direct_address, trend_reference, cliffhanger, negation, relatable_scenario, comparison, mystery_setup (плюс `none`). `visual_hook_type` (12): text_hook, extreme_closeup, before_state, shocking_image, aesthetic_setup, person_speaking_to_camera, motion_action, crowded_scene, mystery_object, dramatic_zoom, animal_pet, product_reveal. `hook_text` = первая сказанная фраза примерно в первые 6 секунд, а если речи нет, текст с экрана. Документация предупреждает, что словарь может пополняться. Снимок от 24.09.2026 [D] — [Virlo API docs: hooks](https://dev.virlo.ai/docs/hooks)
- Sandcastles, поля глубокого разбора (со слов основателя, 01.09.2026): тема (ярлык из 3–5 слов и описание одной фразой), уникальный угол (распространённое убеждение против контринтуитивной реальности), ключевые факты и доказательства, хук (формула, точный текст, почему сработал, категория), сторителлинг (категория и структура), визуал, разбиение на секции (хук, интро, сетап, демонстрация, развязка). Разбор делается по транскрипту плюс vision-модель [C] — [Creator Science Podcast](https://creatorscience.com/podcast/kallaway/)
- Семичастный хук Sandy Lee (первые 30–60 с длинного видео): pattern interrupt, отражение конкретной боли зрителя, возможность, разрыв (ставки без искусственной срочности), трансформация, один якорь авторитета, переход к содержанию. 26.05.2026, возможно устарело [C] — [Social Media Examiner](https://www.socialmediaexaminer.com/the-outlier-video-method-using-ai-to-study-what-works-and-create-your-own/)
- Распространённая модель «три хука в одном окне»: первый кадр, первая сказанная фраза и текст на экране работают вместе и должны нести одну мысль; многие смотрят без звука, поэтому текст часто и есть хук (по сниппетам нескольких гайдов; единой общепринятой таксономии нет) [W] — [Kompozy](https://kompozy.io/guides/short-form-video-hooks); [Buffer](https://buffer.com/resources/good-hooks/)
- Транскрипт-первый подход: учебный материал Apify предлагает расшифровывать вирусные ролики и кластеризовать хуки по тексту (по сниппету; построен на TikTok) [W] — [Apify blog](https://blog.apify.com/analyze-tiktok-viral-content-with-transcripts/)
- Сообщество Skool описывает агента на Gemini 2.5 Flash, который выдаёт оценку хука, транскрипт, темп, силу CTA и три улучшения; там же замечание, что у бесплатного уровня AI Studio квота для моделей 2.5 через API была нулевой (по сниппету, возможно устарело) [C] — [Skool](https://www.skool.com/ai-automation-society/instagram-reel-analyzer)

### Inferences

- Готовый код целиком брать не стоит: проекты либо без лицензии (`ig-radar-plugin`, расширение Outliers), либо AGPL, либо без пользователей. Заимствовать нужно конструкции: схему полей, словари, правила валидации. Сами идеи и перечни категорий лицензией не ограничены.
- Для hospitality-ниши у большинства Reels нет речи (музыка, виды, текст на экране), поэтому транскрипт-первые схемы (`ig-research`, n8n 10303, Build-With-Sumit) потеряют половину сигнала. Нужна трёхканальная схема хука: visual + spoken + on-screen text, как у `ig-trend-radar` и Virlo, и отдельное поле про звуковой акцент.
- Двухуровневый разбор снижает и стоимость, и шум: каждый outlier разбирается один раз по строгой схеме, а «почему взлетел на уровне формата» выясняется второй дешёвой текстовой операцией по всем разборам недели (кластеризация паттернов, порог 2–3 ролика от разных аккаунтов).
- Закрытые словари плюс поле «none / other» важнее красноречия модели: только по ним можно группировать, считать частоты и показывать на странице результатов.
- В качестве короткого «разбора для БД» достаточно четырёх строк, которые требует заказчик (тема, первые секунды, визуал, музыка), собранных из структурного JSON; полный JSON хранить рядом.

### Gaps

- Промпты коммерческих инструментов (Sandcastles, Virlo, Blort, Poppy) не опубликованы; известны только названия полей.
- У n8n-шаблонов текст промптов на страницах каталога не показан, только описания; модели в них устаревшие.
- Нет ни одной проверенной на данных таксономии хуков именно для travel / hospitality; списки паттернов из `ig-trend-radar` даны как примеры.
- Качество найденных репозиториев не оценивалось запуском (по условиям исследования код не скачивался и не выполнялся).

## 5. Как превратить разбор в бриф «идея, а не копия» и не нарушить авторские права

### Takeaway

Формат, приём, структура, тренд и общая эстетика не охраняются, охраняются конкретные кадры, запись и композиция музыки, дословный текст и отдельные выразительные решения. Поэтому разбор нужно хранить в двух слоях: переносимая «карточка формата» и непереносимая «конкретика источника», а бриф строить только из первого слоя, с собственной съёмкой, своим текстом и разрешённой музыкой.

### Cited Findings

- Закон США об авторском праве, § 102(a), относит к охраняемым произведениям аудиовизуальные произведения, звукозаписи и музыкальные произведения; § 102(b) устанавливает, что охрана не распространяется на идеи, процедуры, процессы, системы, методы работы, концепции, принципы и открытия независимо от формы их изложения [D] — [Cornell LII: 17 U.S.C. § 102](https://www.law.cornell.edu/uscode/text/17/102)
- Юридические комментарии (по сниппетам, это мнения фирм, не судебные решения): идея ролика в жанре «Draw my Life» не охраняется, а конкретный ролик охраняется, значительный фрагмент чужого видео без разрешения будет нарушением; тренды и форматы трактуются как неохраняемые идеи; авторское право, как правило, не защищает общую эстетику, настроение, стиль, палитру и «вайб», но иск возможен за копирование конкретных выразительных элементов; для телеформатов действуют доктрины scènes à faire (элементы, естественные для жанра) и merger [W] — [LegalVision](https://legalvision.com.au/copy-a-video-idea-from-youtube); [Cozen O'Connor, 2026](https://www.cozen.com/news-resources/publications/2026/the-thin-line-of-copyright-why-some-valuable-works-receive-only-limited-protection); [Tilleke & Gibbins](https://www.tilleke.com/insights/protecting-tv-show-formats); [Loyola IP Bytes](https://blogs.luc.edu/ipbytes/wp-json/wp/v2/posts/5081)
- Музыка: справка Instagram сообщает, что часть бизнес-аккаунтов и часть типов публикаций не имеют доступа к лицензированной музыкальной библиотеке, чтобы музыка из неё не использовалась в коммерческих целях; в таких случаях Meta отсылает к Sound Collection (по сниппету, страница справки не отдала текст) [W] — [Instagram Help](https://help.instagram.com/ipad-app/402084904469945)
- Правила самой платформы про оригинальность: аккаунты, регулярно публикующие чужой контент, исключаются из рекомендаций, а с 30.04.2026 это распространено на фото и карусели (в пересказе); ролики с логотипом чужого приложения получают меньше показов; AI-контент допустим при маркировке (вторичные пересказы) [W][D] — [PostEverywhere](https://posteverywhere.ai/blog/how-the-instagram-algorithm-works); [ZoomSphere](https://www.zoomsphere.com/blog/instagram-algorithm-2026-what-actually-gets-reach)
- Практика основателя Sandcastles: не делать близких клонов, не повторять пример и подачу источника, а сохранить структуру и найти другой пример или угол; форматы заголовков, стили хуков и монтаж брать даже из чужих ниш, а темы искать в своей; 70–80% тем из данных о том, что сработало у других, около 20% собственных; черновик от AI считать готовым на 75–90% и дописывать руками (01.09.2026) [C] — [Creator Science Podcast](https://creatorscience.com/podcast/kallaway/)
- Практика Sandy Lee: сценарий повторяет структуру, ход и формат outlier-видео, но обращён к своей аудитории своим голосом; автор сам просматривает каждый outlier и решает, что моделировать (возможно устарело) [C] — [Social Media Examiner](https://www.socialmediaexaminer.com/the-outlier-video-method-using-ai-to-study-what-works-and-create-your-own/)
- Представление переносимого формата в открытых проектах: `template` хука с переменными в квадратных скобках, `seed` и `angle`, три `takeaways` для адаптации (`ig-research`); «pattern name + template + why it works + участники» с требованием минимум трёх роликов (`ig-trend-radar`); абзац «как переосмыслить в своём голосе», оценка replicability 1–5 и правило «паттерн у двух и более конкурентов» (`ig-radar-plugin`) [G] — [GitHub: ig-research](https://github.com/blacktipdigital/ig-research); [GitHub: ig-trend-radar](https://github.com/sbmdjordan/ig-trend-radar); [GitHub: ig-radar-plugin](https://github.com/shafeela-bot/ig-radar-plugin)
- Антипример: шаблон n8n 6104 строит покадровый манифест для воссоздания чужого ролика генеративным видео, а промпт разбора в `ig-trend-radar` прямо ставит цель дать команде достаточно деталей, чтобы воссоздать этот ролик [D][G] — [n8n workflow 6104](https://n8n.io/workflows/6104-clone-viral-tiktok-and-instagram-reels-with-apify-and-gemini-25-pro/); [GitHub: ig-trend-radar](https://github.com/sbmdjordan/ig-trend-radar)
- Шаблон n8n 10303 декларирует, что сценарии берут тайминг «хук, польза, CTA» от источников, но пишутся на новые темы и сюжеты [D] — [n8n workflow 10303](https://n8n.io/workflows/10303-generate-viral-instagram-scripts-by-analyzing-trending-reels-with-apify-and-gpt-4/)

### Inferences

- Двухслойное хранение разбора.
  - Слой A, «карточка формата» (переносимое): тема и угол на уровне категории; механика хука (тип из словаря и шаблон с переменными); структура по битам с долями длительности; темп (склеек на 10 секунд, средняя длина плана); стиль аудио (жанр, энергия, диапазон BPM, роль музыки, например «акцент на раскрытии вида»); стиль экранного текста (плотность, положение, длина фразы); тип CTA; на какую реакцию рассчитан ролик (shares, saves, comments); список роликов-свидетельств от разных аккаунтов.
  - Слой B, «конкретика источника» (не переносится): сами кадры и последовательность конкретных планов, дословный текст речи, подписи и оверлеев, конкретный трек, узнаваемая авторская постановка, обложка, персона автора.
- Бриф для своего ролика собирается только из слоя A плюс собственные объекты: наша локация и сюжеты (виды Улувату, номер, серф, еда), наш текст хука, наш список планов, наш выбор музыки. В брифе хранить ссылку «вдохновлено форматом X» только для аудита, не для публикации.
- Автоматические предохранители, которые можно реализовать в каркасе:
  1. В генератор сценария не передаются транскрипт и оверлеи источника, только шаблон с переменными и карточка формата.
  2. Проверка близости текста: хук и подпись нашего ролика сравниваются с текстами источников (нормированное расстояние редактирования или косинус эмбеддингов), при высокой близости переписать.
  3. Формат допускается к использованию, только если подтверждён минимум двумя–тремя роликами разных аккаунтов. Тогда мы берём жанровую условность, а не решение одного автора.
  4. Музыка: только из разрешённых для бизнес-аккаунта источников (Sound Collection, собственная запись, оригинальный звук, отдельно лицензированный трек). Трек источника в бриф не переносится, переносится только описание стиля.
  5. Никаких чужих кадров, скачанных роликов и водяных знаков в выходном видео.
  6. AI-сгенерированные кадры маркировать средствами Instagram.
  7. Журнал происхождения: для каждого опубликованного ролика хранить карточку формата, источники-свидетельства и результат проверки близости.
- Правила платформы и право здесь совпадают по направлению: перезалив и близкая копия рискованны юридически и одновременно режутся рекомендациями, а собственная съёмка в чужом формате безопасна в обоих смыслах.
- Отдельные риски вне авторского права: люди в кадре (гости, персонал) и их согласие, товарные знаки, а также «звучит как известный трек» при генерации музыки. Их нужно упомянуть в тестовом как известные ограничения.

### Gaps

- Это не юридическое заключение. Источники по праву вторичные (комментарии юрфирм), по США и Австралии; право Индонезии, где работает отель, не рассматривалось.
- Не найдено прецедентов именно про воссоздание формата Reels или TikTok; статья Cozen со ссылками на дела не открылась (403), известна по сниппету.
- Не подтверждено текстом Meta, что треки Sound Collection очищены для любого коммерческого использования, включая платное продвижение; страница справки не отдала содержимое.
- Правила Instagram про оригинальность известны по пересказам новостей TechCrunch 2024 и 2026 годов, первоисточники не читались.

## 6. Итог: что внедрять (формула и пороги, фильтр накруток, пайплайн разбора и запасной путь, стоимость, открытые вопросы)

### Takeaway

Предлагаем считать «взлетевшим» Reel старше 48 часов с views не ниже 3x медианы зрелых Reels того же аккаунта за 90 дней (5x для авторазбора, 10x «вирусный»), ранжировать по реакции с весами shares > likes > comments и отбрасывать ролики, у которых реакция на просмотр упала втрое относительно нормы аккаунта. Разбор делать одним вызовом Gemini с видео и строгой JSON-схемой, с запасным путём «кадры + транскрипт» в Claude; цена разбора одного Reel около $0.01–0.05.

### Cited Findings

Опорные факты для защиты решения (подробности и остальные источники в разделах 1–5):

- Медианная база и исключение самого ролика, закреплённых и «незрелых» роликов: так считают nerolabs, ShortsIntel, SocialCrawl, `ig-research` — [Apify: viral-outlier-finder](https://apify.com/nerolabs/viral-outlier-finder); [ShortsIntel](https://www.shortsintel.com/statistics/outlier-videos); [SocialCrawl](https://www.socialcrawl.dev/blog/how-many-views-is-viral.md); [GitHub: ig-research](https://github.com/blacktipdigital/ig-research)
- Окно 90 дней и скользящая база: Sandcastles (скользящие 3 месяца), `ig-research` (90 дней) — [Creator Science Podcast](https://creatorscience.com/podcast/kallaway/); [GitHub: ig-research](https://github.com/blacktipdigital/ig-research)
- Пороги 3x и 5x: 1of10 (3x взглянуть, 5x изучать), OutlierKit (3x+ значимо, 5x+ потенциальный хит), правило автоматизации 5x у Kallaway — [1of10 blog](https://1of10.com/blog/viral-youtube-video-ideas-outlier-method/); [OutlierKit](https://outlierkit.com/resources/outlier-scores/); [Creator Science Podcast](https://creatorscience.com/podcast/kallaway/)
- Частота: 2.5% Reels достигают 5x медианы автора (малая выборка брендов), на TikTok 14.5% достигают 3x и 8.6% достигают 5x — [SocialCrawl](https://www.socialcrawl.dev/blog/how-many-views-is-viral.md); [ShortsIntel](https://www.shortsintel.com/statistics/outlier-videos)
- Возраст: 65% views за первые три дня; ролики моложе 48 часов в среднем показывают 0.30x и в базу не берутся — [Net Influencer](https://www.netinfluencer.com/instagram-views-up-27-percent-in-early-2026-as-publishing-increases-report-finds/); [ShortsIntel](https://www.shortsintel.com/statistics/outlier-videos)
- Веса реакции: sends важнее для показа неподписчикам, likes для подписчиков, комментарии далеко не главный сигнал — [Social Media Today](https://www.socialmediatoday.com/news/instagram-shares-algorithm-insights-2025/738034/); [ZoomSphere](https://www.zoomsphere.com/blog/instagram-algorithm-2026-what-actually-gets-reach)
- Фильтр накруток: пол engagement 2% у Kallaway против проплаченных роликов; likes ÷ views p25 1.35% и рост этой доли с охватом; медиана 0.33 комментария на 1000 views у роликов 1M+; у брендов с продвижением engagement ÷ views 0.1–0.5% — [Creator Science Podcast](https://creatorscience.com/podcast/kallaway/); [CreatorHouse](https://creatorhouse.app/blog/average-engagement-rate-on-instagram); [Dash Social](https://www.dashsocial.com/blog/instagram-reels-performance-benchmarks)
- Качественный признак накрутки «просмотры растут, реакции нет, вертикальный скачок» и оговорка про отставание реакции на несколько часов — [FindClout](https://findclout.com/blog/clip-flagged-for-fake-views)
- Робастная статистика: модифицированный z-score на логарифмах, порог 3.5 как строгий — [NIST](https://www.itl.nist.gov/div898/handbook/eda/section3/eda35h.htm)
- Видеовход, токены и цены Gemini — [Google AI: video understanding](https://aistudio.google.com/docs/video-understanding.md.txt); [Google AI: pricing](https://aistudio.google.com/docs/pricing)
- Запасные пути и их цены: Claude только с изображениями, готовый актор $0.075 за Reel, TwelveLabs около $0.029 за минуту — [Claude docs: vision](https://platform.claude.com/docs/en/build-with-claude/vision.md); [Apify: instagram-reel-script-extractor](https://apify.com/afanasenko/instagram-reel-script-extractor); [TwelveLabs list price](https://www.twelvelabs.io/list-price)
- Сводка по методам поиска. [W] веб-поиск дал: обзор инструментов, бенчмарки CreatorHouse / Sociable / ContHunt, заявления Mosseri, статус OpenAI и Claude, цены TwelveLabs и STT. [D] прямое чтение документации и каталогов дало: формулы Vamos, Eden, vidIQ, 1of10, OutlierKit, Virlo API, акторов Apify, шаблонов n8n, лимиты и цены Gemini, прайс TwelveLabs и AudD, страницу Vision у Claude, NIST. [G] GitHub через `gh` дал: формулы и промпты `ig-radar-plugin`, `ig-research`, `ig-trend-radar`, правило 5× расширения Outliers, признаки `hook-radar` и `reels-analyzer`, свежесть и лицензии библиотек. [C] сообщество дало: формулу и правило «5x + 2%» Sandcastles (подкаст), метод Sandy Lee (подкаст), пост автора n8n-системы, замечания с Product Hunt и форума OpenAI.

### Inferences

#### 6.1. Предлагаемая формула outlier (стартовые значения, все пороги вынести в конфиг)

```
views      = videoPlayCount        # видимый счётчик; videoViewCount только если play нет,
                                   # и тогда вся база аккаунта считается по тому же полю
age_days   = (scraped_at - posted_at) / 86400

BASELINE(account, reel):
  pool = Reels аккаунта, у которых:
           posted_at в [reel.posted_at - 90 дней, reel.posted_at)
           id != reel.id
           age_days >= 7                  # «зрелые»
           не закреплён, не помечен suspect_inorganic
  если len(pool) < 8: взять последние 30 зрелых Reels аккаунта (кроме reel)
  n = len(pool)
    n >= 8   -> confidence = high
    5..7     -> confidence = low   (порог кандидата поднять до 5x)
    n < 5    -> базы нет; запасное правило views >= 5 * followers, confidence = fallback
  B       = median(views по pool)       # в БД хранить и median, и mean, и n
  med_ln  = median(ln v), mad_ln = median(|ln v - med_ln|)

R = views / B                                              # outlier-множитель
Z = 0.6745 * (ln(views) - med_ln) / max(mad_ln, 0.15)      # робастный z на логарифмах

Кандидат, если выполнено всё:
  age_days >= 2
  views >= 5000                      # шумовой пол
  R >= 3     (при confidence = low: R >= 5)
  Z >= 2     (применять при n >= 10)
  фильтр накруток (6.2) не сработал

Уровни:  3 <= R < 5  outlier   |   5 <= R < 10  strong (авторазбор)   |   R >= 10  viral
Ранний сигнал: age_days < 2 и views уже >= 2 * B  -> rising, пересчитать на 3-й и 7-й день
Фиксация итогового R: на 7-й день, обновлять до 14-го
```

Оценка реакции для ранжирования (не для отсечения):

```
like_rate    = likes / views        # None, если likesCount = -1 (лайки скрыты)
comment_rate = comments / views
share_rate   = shares / views       # None, если sharesCount недоступен
rel_x        = x_rate / median(x_rate по pool)     # относительно нормы своего аккаунта

score = 0.50 * clip(ln(R) / ln(20), 0, 1)
      + 0.25 * clip(rel_share / 2, 0, 1)
      + 0.15 * clip(rel_like / 2, 0, 1)
      + 0.10 * clip(rel_comment / 2, 0, 1)
без shares веса: 0.60 / 0 / 0.25 / 0.15
```

Как это защищать:

- Медиана, исключение самого ролика, закреплённых и незрелых роликов, окно 90 дней, минимум выборки 5–8, пороги 3x / 5x / 10x взяты из практики инструментов (раздел 1), а не придуманы.
- Порог 3x даёт достаточно кандидатов для 3–5 своих роликов, порог 5x совпадает с правилом автоматизации Sandcastles и отбирает примерно 2.5–8.6% роликов.
- Возраст: молодой ролик сравнивается «сырыми» views со зрелой базой. Это консервативно: ложных срабатываний от прогноза нет, а ранние взлёты ловит метка rising. Когда накопятся собственные снимки, перейти на сравнение на одинаковом возрасте.
- Веса реакции отражают порядок сигналов, названный Instagram: sends выше likes, likes выше comments. Сами числа 0.25 / 0.15 / 0.10 наши, их нужно прямо назвать эвристикой.
- Наши допущения без источника: пол 5000 views, порог Z ≥ 2, нижняя граница разброса 0.15, зрелость 7 дней (у практиков от 48 часов до «примерно недели»), нормировка ln(20). Их стоит откалибровать на первой выгрузке: посчитать, сколько роликов проходит, и просмотреть 20 глазами.

#### 6.2. Фильтр накруток и платного продвижения

```
er_view  = (likes + comments) / views
acc_er   = median(er_view по pool)
c_per_1k = comments / views * 1000

ЖЁСТКИЕ флаги (не разбирать; статус suspect_inorganic, причина пишется в БД):
  H1: er_view < 0.01  И  er_view < 0.33 * acc_er
  H2: views >= 50000  И  c_per_1k < 0.03  И  комментарии не отключены
  H3: по своим снимкам (интервал не короче 24 ч): >= 80% прироста views пришлось на один
      интервал, а likes за него выросли меньше чем на 5%

МЯГКИЕ флаги (оставить, пометить review, score умножить на 0.5):
  S1: er_view < 0.02 при acc_er >= 0.02            # правило Kallaway
  S2: paidPartnership = true или sponsors непуст
  S3: лайки скрыты, а c_per_1k и share_rate ниже 0.33 от медианы аккаунта
  S4: rel_like < 0.5 при R >= 5
```

Как это защищать:

- H1 сочетает относительное и абсолютное условие. Относительное (реакция выросла втрое медленнее просмотров) опирается на то, что у органических хитов доля лайков не падает; абсолютное (ниже 1%) лежит под нижним квартилем 1.35% и вдвое ниже пола Kallaway. Брендовые аккаунты с нормой 0.1–0.5% не отсекаются поголовно, потому что для них не выполняется относительное условие.
- H2: 0.03 комментария на 1000 views в 11 раз ниже медианы самых крупных роликов (0.33). На 50 000 views это меньше двух комментариев.
- H3 воспроизводит признак «вертикальный скачок без реакции»; суточный интервал учитывает, что реакция может отставать на несколько часов.
- S2 не означает подделку: это честная пометка, что views могли быть усилены партнёрской рекламой.
- Ограничения, которые нужно назвать открыто: числовых отраслевых порогов не существует, значения 1%, 0.33, 0.03, 80% и 5% наши; при скрытых лайках проверка слабее; комментарии бывают накачаны автоворонками, поэтому высокий comment_rate не доказывает органику.

#### 6.3. Рекомендуемый пайплайн разбора и запасной путь

1. Вход: outlier уровня strong и выше из БД (метаданные Apify: `videoUrl`, подпись, `videoDuration`, `musicInfo`, `latestComments`, статистика, R и score).
2. Скачать mp4 во временное хранилище, после разбора удалить.
3. Измерить локально (бесплатно): таймкоды склеек (ffmpeg scene filter или PySceneDetect), число склеек в первые 3 секунды, среднюю длину плана, громкость и паузы; по желанию темп через librosa. Музыку взять из `musicInfo` (трек, исполнитель, `uses_original_audio`, `audio_id`) и посчитать, сколько аккаунтов из watchlist использовали тот же `audio_id` за 30 дней.
4. Вызов Gemini: файл через File API, модель `gemini-4-hydrogen`, слои `frames` + `audio`, высокое разрешение кадра; текст запроса после видео; в запрос передать измеренные сигналы и статистику как факты. Отдельный короткий проход по отрезку 0–5 секунд при `fps` 3–4 для хука.
5. Структурированный вывод по JSON-схеме с закрытыми словарями. Предлагаемые поля:
   - `topic` (3–5 слов), `angle`, `theme_category` (словарь под нишу: property_tour, room_reveal, view_reveal, surf_action, food_drink, local_guide, day_in_life, behind_scenes, guest_story, tips_list, humor_meme, aesthetic_montage, before_after, event, other);
   - `hook`: `visual` (до 25 слов), `visual_type` (12 значений Virlo), `spoken` (дословно или пусто), `on_screen_text` (дословно или пусто), `audio_cue`, `hook_type` (16 значений Virlo), `trigger` (7 значений или none), `template` с переменными в скобках, `strength` 1–5;
   - `structure`: `format`, `sections` [{name, start, end, summary}], `rehooks` [{time, what}], `payoff_time`, `loopable`;
   - `visuals`: типы планов, `pacing` (fast_cuts / slow / mixed), измеренные `cuts_count` и `avg_shot_len` (подставляются из шага 3), движение камеры, цвет и настроение, кто в кадре, плотность текста;
   - `audio`: `type` (original_voice / voiceover / trending_track / music_bed / ambient / silent), трек и флаг оригинального звука из метаданных, роль музыки, энергия, попадание склеек в бит;
   - `cta`: тип, текст, время; `built_for` (shares / saves / comments / watch_time);
   - `why_it_worked` (до 60 слов, причинная связка со ссылками на таймкоды), `outlier_factor` (словарь из 11 значений);
   - `transferable_format`: `pattern_name`, `template`, `must_keep`, `must_change`; `do_not_copy` (что из источника нельзя переносить);
   - `confidence` 0–1 и `evidence` [{claim, t}].
6. Проверки: валидация схемы и словарей, таймкоды в пределах длительности, непустой хук хотя бы в одном из трёх каналов; при ошибке один повтор, затем запасной путь.
7. В БД записать полный JSON и короткую сводку из четырёх строк: тема, первые секунды, визуал, музыка.
8. Раз в неделю одной текстовой операцией кластеризовать разборы в «карточки формата» (паттерн засчитывается при 2–3 роликах разных аккаунтов) и из них строить брифы по правилам раздела 5.

Запасные пути по порядку:

- A. Повтор на `gemini-3.5-flash-lite` или тот же запрос в batch-режиме.
- B. Кадры + транскрипт в Claude: кадры первых 3 секунд (2–4 в секунду) плюс по кадру после каждой склейки, всего до ~20, уменьшенные до 576×1024; транскрипт faster-whisper с таймкодами; те же измеренные сигналы и та же схема. Аудио-поля заполняются из `musicInfo` и librosa.
- C. Готовый актор Apify `instagram-reel-script-extractor` (транскрипт, текст с экрана, хук, биты, CTA).
- D. Разбор только по метаданным (подпись, длительность, аудио, статистика) с пометкой low confidence, чтобы строка в БД не оставалась пустой и конвейер не останавливался.

В отчёте каждого разбора хранить, каким путём он получен (как в `reels-analyzer`).

#### 6.4. Оценка стоимости на один разобранный Reel

Допущения: Reel 40 секунд; высокое разрешение около 300 токенов в секунду, то есть 12 тыс. токенов видео, плюс около 1.5 тыс. токенов запроса и контекста; ответ около 1.2 тыс. токенов; «thinking»-токены не учтены.

| Вариант | Расчёт | Итог за Reel |
|---|---|---|
| `gemini-4-hydrogen` | 13.5k × $1.50/M + 1.2k × $7.50/M | около $0.03; с отдельным проходом по хуку около $0.04; с запасом на thinking до $0.05 |
| `gemini-3.5-flash-lite` | 13.5k × $0.30/M + 1.2k × $2.50/M | около $0.007; с проходом по хуку около $0.01 |
| `gemini-3.8-flash` | 13.5k × $0.75/M + 1.2k × $3.75/M | около $0.015 до 31.12.2026, около $0.03 с 01.01.2027 |
| Низкое разрешение (около 100 токенов/с), Hydrogen | 5.5k × $1.50/M + 1.2k × $7.50/M | около $0.017 |
| Batch-режим | половина цены | вдвое дешевле |
| Claude, кадры + транскрипт | около 15.5k токенов на 20 кадров плюс текст | 2–5 центов по оценке автора `ig-research` (без кадров); с кадрами зависит от модели |
| Apify `instagram-reel-script-extractor` | фиксированная цена | $0.075 |
| TwelveLabs Pegasus | 40 с × $0.029/мин + 1.2k × $7.50/M | около $0.03 плюс подписка и хранение |

Сопутствующие расходы: сбор метаданных $0.0023–0.0026 за ролик (Apify, платится за каждый собранный ролик, не только за разобранный); локальные ffmpeg, PySceneDetect, librosa, faster-whisper бесплатны; транскрипция через `gemini-3.5-transcribe` около $0.002 за 40 секунд; AudD $0.005 за запрос сверх пакета.

Порядок величин в месяц: 40 аккаунтов, опрос последних 12 роликов раз в неделю = около 1900 записей, то есть $4.5–5 за сбор; 40–120 разборов по $0.01–0.05 = $0.4–6. Весь контур «найти и разобрать» укладывается примерно в $5–11 в месяц без учёта генерации собственных роликов. Ежедневные снимки свежих роликов для кривой возраста добавят примерно $15 в месяц (200 записей в день).

Источники цен: [Google AI: pricing](https://aistudio.google.com/docs/pricing); [Google AI: video understanding](https://aistudio.google.com/docs/video-understanding.md.txt); [Apify: instagram-reel-scraper](https://apify.com/apify/instagram-reel-scraper); [Apify: instagram-reel-script-extractor](https://apify.com/afanasenko/instagram-reel-script-extractor); [TwelveLabs list price](https://www.twelvelabs.io/list-price); [GitHub: ig-research](https://github.com/blacktipdigital/ig-research); [AudD](https://audd.io/)

### Gaps

Открытые вопросы и утверждения, которые не удалось проверить:

1. Числовые пороги фильтра накруток (1%, 0.33, 0.03 на 1000, 80% / 5%) и пороги Z ≥ 2 и 5000 views наши, не отраслевые. Нужна калибровка на первой выгрузке и ручная проверка выборки.
2. Включает ли публичный счётчик views платные показы: только наблюдение вендоров, официального текста Meta нет.
3. Семантика `videoPlayCount` и `videoViewCount` у Apify: вывод сделан по совпадению отношения 0.37 с данными CreatorHouse; в трекере актора есть жалоба, что ни одно поле не совпадает с числом в интерфейсе, её текст прочитать не удалось. Проверить на 10 роликах глазами.
4. Доступность, цена и точность `sharesCount` (поле только для платящих пользователей Apify). Без него «особое внимание к shares» в формуле остаётся только на бумаге.
5. Возвращают ли скрейперы Trial Reels и можно ли их отличить; признак закрепления ролика в выдаче Apify мы не видели в примере.
6. Gemini: разрешение кадров по умолчанию и точный расход токенов (100, 263 или 300 в секунду), тарификация thinking-токенов, квоты бесплатного уровня, совместимость `response_format` с видеовходом, качество чтения быстрого экранного текста. Цены прочитаны автоматическим пересказом страницы и не до конца.
7. Нативный видеовход в API OpenAI на декабрь 2026 не подтверждён и не опровергнут официальным источником.
8. Формула Sandcastles известна только из подкаста; формулы Favikon, NotJustAnalytics, Viral Findr, Poppy AI не найдены; страница ViewStats недоступна.
9. Октябрьские цитаты Mosseri 2026 года известны по одному вторичному блогу, даты расходятся; «сентябрьская серия из четырёх видео» не прочитана.
10. Кривая набора views по дням для Reels: есть только «65% за три дня»; «30% в первый день» вторично; значений на 7-й и 14-й день нет.
11. Нет распределения outlier-множителей и бенчмарков share rate именно для hospitality / travel / surf. Dash Social даёт только средние по отрасли Travel у крупных брендов.
12. Юридическая часть опирается на вторичные комментарии и не учитывает право Индонезии; условия использования музыки Sound Collection в коммерческих и продвигаемых публикациях не подтверждены текстом Meta.
13. Reddit и X не просмотрены (Reddit закрыт для краулера); лимит веб-поиска на сессию исчерпан, последний запрос не выполнен.
14. Ни один найденный репозиторий не запускался: по условиям исследования код не скачивался и не выполнялся, выводы сделаны по README и исходникам.
