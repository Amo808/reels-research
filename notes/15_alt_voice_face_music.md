# Дешевле ElevenLabs и HeyGen без потери качества, плюс музыка для Reels (на 3 декабря 2026)

Задача: ведущий отеля Assir говорит по-английски в 1–3 Reels. Считаю объём теста так: 3 ролика, у каждого до 30 секунд речи. Это около 1 500 символов текста и до 90 секунд говорящего лица.

Как читать.

- Это дополнение к `05_digital_clone.md`. Цены HeyGen, Sync, Kling, fal, арены голосов и рецепт там. Здесь только то, чего там нет: альтернативы, отзывы, самохостинг, лицензии, музыка.
- «возможно устарело»: источник старше июня 2026.
- «по выдаче»: взято из сводки поиска, страницу целиком не открывал.
- Reddit и X поисковому инструменту недоступны (как и в 05). «Отзывы пользователей» ниже это блоги, G2, Trustpilot, Product Hunt и обзоры. Многие написаны продавцами, это помечено.

## A. Голос: клон и TTS на английском

Сейчас: ElevenLabs Starter $6/мес, первый месяц $1, IVC, коммерческая лицензия ([pricing](https://elevenlabs.io/pricing), из 05). На тест нужно около 1 500 кредитов из 30 000.

| Вариант | Цена | Что на наш объём | Качество на английском, отзывы | Лицензия и согласие | Дата источника |
|---|---|---|---|---|---|
| **ElevenLabs Starter (текущий)** | $6/мес, первый месяц $1 | $1 | Обзоры сходятся, что на английском ElevenLabs всё ещё эталон: «Best in class» против «Very good» у Fish ([bitdoze](https://www.bitdoze.com/fish-audio-review/)); клон ElevenLabs «заметно выразительнее» на 500-словном тексте ([bitdoze vs](https://www.bitdoze.com/fish-audio-vs-elevenlabs/), по выдаче) | Коммерция с Starter; voice captcha при клоне (05) | 26 ноя 2026 |
| Fish Audio | API $15 за 1M байт без подписки; веб Plus $15/мес ($11 годовой), коммерция с Plus; Free только личное | API: около $0.02 | Клон по 10–15 с образца; английский «очень хороший», но уступает ElevenLabs в эмоциональных фразах; теги эмоций надо подбирать около часа; на Trustpilot один отзыв «7 из 10 слепых тестов против ElevenLabs» (анекдот) ([bitdoze](https://www.bitdoze.com/fish-audio-review/), [Trustpilot](https://www.trustpilot.com/review/fish.audio)) | Правил согласия на чужой голос в обзоре нет; Fish берёт бессрочную лицензию на загруженные материалы, публичные голоса видны всем, ставить голос **private** | 26 ноя 2026 |
| MiniMax Speech 2.8 | HD $100 за 1M символов, Turbo $60; клон $1.50 (по стороннему блогу) | $1.50 + $0.15 | Независимых тестов качества 2.8 нет даже у самих MiniMax ([invideo](https://invideo.io/blog/minimax-ai-voice-models/), август 2026) | Согласие целиком на пользователе; клон удаляется через 7 дней без использования (05) | [MiniMax pricing](https://platform.minimax.io/docs/guides/pricing-paygo.md), ноя 2026 по выдаче |
| Cartesia Sonic 3.6 | Pro $5/мес, 100k кредитов, коммерция, IVC от 10 с | $5 | В арене клонов 9-е место, ниже Eleven v4 на 3 пункта Elo (05). Пользовательских отзывов про клоны не нашёл, продукт заточен под голосовых агентов | Коммерция с Pro, на Free нет | [Cartesia](https://cartesia.ai/pricing); [CloudTalk, 21 мая 2026](https://www.cloudtalk.io/blog/cartesia-pricing/) возможно устарело |
| PlayHT | закрыт | нет | Команду купила Meta в июле 2025, API выключен, сервис закрыт к январю 2026, клоны удалены без экспорта (по выдаче) | нет | [Stork](https://www.stork.ai/blog/playht-alternatives-2026) |
| Resemble AI | TTS и клоны больше не продаёт | нет | Chatterbox и Dramabox «retired commercially» с августа 2026, остались открытыми как research ([Resemble](https://www.resemble.ai/resources/chatterbox-multilingual-v3-tts-with-embedded-watermarking-for-25-languages), по выдаче) | нет | 2026 |

### Открытые модели (самохостинг)

Аренда GPU: RunPod RTX 4090 $0.34/ч Community и $0.69/ч Secure, L40S $0.79–0.99/ч, A100 $1.19–1.79/ч, посекундная оплата. Страницы RunPod противоречат друг другу, даты на них нет ([RunPod pricing](https://www.runpod.io/pricing), по выдаче). Для TTS на 1 500 символов хватает 4090 на 1 час с установкой: **$0.35–0.70 железа**. Реальная цена это 2–4 часа инженера на установку и подбор образца.

| Модель | Лицензия весов | Коммерция | Английский клон, отзывы | Вывод |
|---|---|---|---|---|
| **VoxCPM2** (OpenBMB) | Apache-2.0 на веса и код ([HF](https://huggingface.co/openbmb/VoxCPM2)) | Да | 48 кГц, 30 языков; лучший клон «близок к ElevenLabs IVC на чистом образце»; британский акцент держит непостоянно, советуют режим «образец + транскрипт» ([andrew.ooo](https://andrew.ooo/posts/voxcpm2-tokenizer-free-tts-review/), [Better Stack](https://betterstack.com/community/guides/ai/voxcpm2-local-tts/)). Метрики WER и SIM только от авторов | Лучший открытый кандидат для коммерции |
| VoiceStudio (debpalash, бывш. OmniVoice-Studio) | Приложение AGPL-3.0, **движок по умолчанию OmniVoice с весами CC-BY-NC** | Только со сменой движка | Это оболочка (клон, дубляж, 646 языков), а не модель; клон по 5–15 с ([README](https://raw.githubusercontent.com/debpalash/VoiceStudio/main/README.md), [andrew.ooo](https://andrew.ooo/posts/voicestudio-review-local-elevenlabs-alternative/)). AGPL на наш случай (локальная генерация файла) почти не влияет, мешает именно NC у весов | Удобная обёртка, но коммерчески только поверх VoxCPM2 или Chatterbox |
| OmniVoice (k2-fsa) | CC-BY-NC (05) | Нет | неважно | Отпадает |
| Chatterbox Multilingual V3 | MIT | Да, но проект в архиве | Вендор: меньше «галлюцинаций», повторов и дрейфа акцента, 63.75% предпочтений против ElevenLabs (тест вендора, по семейству, не по V3); водяной знак PerTh в каждом файле ([Resemble](https://www.resemble.ai/learn/models/chatterbox-multilingual)). Независимых английских тестов V3 нет | Запасной, без поддержки |
| F5-TTS | Код MIT, **веса CC-BY-NC-4.0** с окт 2024 из-за датасета Emilia ([HF](https://huggingface.co/SWivid/F5-TTS)); есть общинный OpenF5 на CC-BY, сырой | Официальные веса нет | неважно | Отпадает |
| Zonos v0.1 (Zyphra) | Apache-2.0 (по зеркалу на HF, оригинал не открыт); ZONOS3-Mini (9 ноя 2026) лицензию не проверял | Вероятно да | В арене открытых моделей Elo 1000, последнее место списка (05) | Хуже VoxCPM2 |

**Вывод A.** Деньги здесь не решают: ElevenLabs стоит $1 за первый месяц, Fish API 2 цента. Экономия на тесте меньше $6. Терять английское качество ради этого нет смысла. Fish Audio API разумный запасной вариант без подписки, VoxCPM2 единственный нормальный открытый вариант с коммерческой лицензией, если голос нельзя отдавать третьей стороне.

## B. Лицо: lip-sync его реального видео или аватар-двойник

Сейчас: HeyGen Precision lip-sync $1.74/мин, на 90 с это **$2.61**; двойник Avatar 6: $2.13 + 90 с × $0.10 = **$11.13** (05).

| Вариант | Цена на 90 с | Отзывы и артефакты | Согласие | Дата |
|---|---|---|---|---|
| **HeyGen Precision lipsync (текущий)** | $2.61 | В тесте fal 3 из 5 смыканий губ (05) | Для lip-sync на своё видео проверки нет, ответственность наша | ноя 2026 |
| Sync lipsync-2 | $0.05/с = $4.50 + план (Hobbyist $5 с водяным знаком, Creator $19) | Слабые места по документации: лицо 512×512, руки, микрофон, волосы у рта портят губы, профиль плохо; сильный шарпинг или денойз после обработки выдаёт зубы ([Sync docs](https://sync.so/docs/compatibility-and-tips/improving-lip-sync-quality)). Независимых отзывов с Reddit не нашёл | В доках не описано | дек 2026 |
| Sync sync-3 | $0.133/с = $12 + план | Целый кадр, 4K, профили и перекрытия держит (вендор) | то же | дек 2026 |
| Kling LipSync | $0.014/с = $1.26 (fal) | Дешевле всех, 4 из 5 в тесте fal, но клипы 2–10 с на fal (в веб-приложении до 60 с); искажения на неанфасных лицах, сжатый звук и музыка под голосом ломают синхрон ([Atlas Cloud](https://www.atlascloud.ai/blog/guides/kling-ai-lip-sync), гайд перепродавца) | Нет | окт–ноя 2026 |
| LatentSync на fal | $0.20 за видео до 40 с = $0.60 | 1 из 5 в тесте fal, самая долгая очередь (05); среди открытых «выбор по качеству», 1.6 требует около 18 ГБ VRAM ([Creeta](https://news.creeta.com/en/open-source-lip-sync-models-2026/), по выдаче) | Нет | ноя 2026 |
| MuseTalk (самохостинг) | 4090 около часа = $0.35–0.70 + день настройки | Лицо 256×256, нужна отдельная модель апскейла, иначе рот мыльный в 1080p ([Sync blog](https://sync.so/blog/what-is-musetalk), конкурент); быстрый, около 35 fps на 1.0 | Код MIT | 2026 |
| InfiniteTalk v2v (WaveSpeed) | $0.03/с = $2.70 (480p), $5.40 (720p) | Двигает голову и позу, а не только рот ([osrepos](https://osrepos.com/compare/meigen-ai-infinitetalk-vs-tmelyralab-musetalk)); потолок 720p | Apache-2.0 | 2026 |
| Hedra Character-3 | 1080p $0.0625/с = $5.63 | Хвалят за портреты и персонажей; на реалистичных фото HeyGen и D-ID «чуть чище» ([Filmora](https://filmora.wondershare.com/video-editor-review/hedra-ai-review.html), по выдаче). Это фото + аудио, не правка его видео | Нет | 2026 |
| Tavus | $59/мес минимум | В топ-5 персональных аватаров нет (05) | Устное заявление в видео | ноя 2026 |
| Captions/Mirage | $0.175/с = $15.75 | Самый медленный, 4-е место (05) | не описано | ноя 2026 |
| D-ID | непрозрачно | Под фото-ведущих, не под правку живого видео ([гайд](https://nerdbot.com/2026/05/07/top-6-ai-lip-sync-tools-for-real-footage-in-2026-tested-and-compared/), май 2026, возможно устарело); «плывёт» после 60 с (05) | не описано | май 2026 |
| Akool | 5 кредитов за 10 с, кастом по запросу | Свежих отзывов не нашёл | не описано | 2026 |

**Вывод B.** Текущий HeyGen Precision за $2.61 уже дешёвый и при этом не хуже конкурентов по единственному сравнению. Реально дешевле только Kling LipSync ($1.26, но нарезка по 10 с и проблемы с ракурсом) и LatentSync ($0.60, качество худшее). Sync дороже из-за подписки. Двойник HeyGen за $11 нужен, только если у Assir нет подходящих клипов с непрерывной речью; тогда дешевле Avatar 6 Turbo ($2.13 + $4.50 = $6.63).

## C. Музыка с коммерческой лицензией для бизнес-аккаунта Instagram

Главное, что выяснилось: **ElevenLabs Starter музыку для бизнес-аккаунта не покрывает.** Таблица прав Eleven Music (обновлена 9 октября 2026): Free, Starter, Creator, Pro помечены «For Individual Use Only»; коммерческое использование компанией начинается со Scale (физлица или компании до 10 сотрудников) и Business (до 50) ([ElevenLabs Music Terms](https://elevenlabs.io/music-terms)). Альтернатива внутри ElevenLabs: разовая покупка трека в Music Marketplace с Social Media License, она покрывает свои каналы, включая Instagram ([docs](https://elevenlabs.io/docs/capabilities/music/marketplace)); цену лицензии не проверял.

| Вариант | Цена | Подходит отелю в Instagram | Риски | Дата |
|---|---|---|---|---|
| **Meta Sound Collection** | $0 | Да: бизнес-аккаунтам вместо лицензированной библиотеки доступна Sound Collection, своя royalty-free библиотека Meta, больше 14 000 треков и эффектов ([Instagram Help](https://help.instagram.com/ipad-app/402084904469945), пересказ [Soundstripe](https://www.soundstripe.com/blogs/instagram-music-library)) | Выбор и качество скромнее; трек добавляется в приложении, через API публикации прикрепить его нельзя, значит в автоконвейер не встраивается (вывод) | 2026, по выдаче |
| Обычная музыка Instagram | $0 | **Нет**: лицензирована для личного некоммерческого использования; на бизнес-аккаунте звук могут заглушить, немецкие юристы предупреждают о блокировке и претензиях ([e-recht24](https://www.e-recht24.de/urheberrecht/13142-musik-auf-instagram-abmahngefahr-wegen-urheberrechtsverletzung.html)) | высокий | 2026 |
| **Pixabay Music** | $0 | Да: коммерческое использование в видео и соцсетях без указания автора | Отдельные треки ловят Content ID, снимается сертификатом лицензии Pixabay; у Pixabay нет прямой интеграции с системами распознавания ([Pixabay blog](https://pixabay.com/ko/blog/posts/intellectual-property-explained-441/), [Thematic](https://hellothematic.com/thematic-vs-pixabay/), конкурент) | 2026 |
| YouTube Audio Library | $0 | Зависит от трека: часть под CC-BY (можно с указанием автора), часть только для YouTube ([Music Gateway](https://www.musicgateway.com/blog/music-industry/youtube-audio-library), [Third Chair](https://usethirdchair.com/blog/can-you-use-youtube-audio-library-music-on-instagram)). Официальных условий для внешних площадок не нашёл | средний, проверять каждый трек | по выдаче |
| Artlist Music & SFX Social | $9.99/мес годовой, $14.99 помесячно | По сторонним сравнениям стандартный индивидуальный план включает коммерческие и клиентские видео ([Sirency](https://www.sirency.com/blog/epidemic-sound-vs-artlist)), но есть и обратное мнение, что личный план не для бизнеса ([Quasa](https://quasa.io/stories/artlist-vs-epidemic-sound-same-entry-price-different-client-rights)) | Конфликт источников, перед покупкой читать лицензию | 2026 |
| Epidemic Sound | Creator $9.99 (только личный контент), Pro $16.99 (бизнес и реклама), Business $30 за 2 места, всё годовое ([Epidemic: compare](https://www.epidemicsound.com/how-it-works/how-we-compare/)) | Да с Pro | Трек остаётся под лицензией только пока активна подписка на момент публикации (стандартная практика, текст не открывал) | 2026 |
| Suno (Pro или Premier) | Pro около $10/мес (цену не перепроверял) | Коммерция только для треков, скачанных на платном плане; бесплатные треки задним числом не лицензируются; с 3 сентября 2026 лимит 20 скачиваний в месяц на Pro и 60 на Premier ([Suno blog](https://suno.com/blog/suno-updates-tos?lid=bow1dxligji8), [Mubert](https://mubert.com/blog/?p=5950)) | Условия меняются после сделки с Warner (ноябрь 2025), старые модели снимаются; Suno получает широкую лицензию на контент пользователя (мнение, [Basecamp](https://public.app.basecamp.com/p/Sbkg8yPhxeZpRdJHvmbeJqQR)) | авг–сен 2026 |
| Udio | нет | **Нет**: скачивание отключено с конца октября 2025, на февраль 2026 всё ещё выключено; лицензированная платформа с UMG обещана на 2026, запуск не подтверждён ([Digital Music News](https://www.digitalmusicnews.com/2025/10/31/udio-downloads-disabled-umg-deal/), возможно устарело) | Нельзя скачать трек | фев 2026, возможно устарело |

**Вывод C.** Для теста бесплатно и чисто: Pixabay Music (файл вшивается в ролик ffmpeg, конвейер автономный) или Meta Sound Collection (только вручную в приложении). ElevenLabs Music на Starter для отеля формально нельзя. Платить за Epidemic или Artlist имеет смысл только при регулярном постинге.

## Итоговая таблица

| Блок | Сейчас | Дешевле | Экономия на тесте (3 ролика) | Что теряем | Вердикт |
|---|---|---|---|---|---|
| Голос | ElevenLabs Starter, $1 первый месяц ($6 дальше) | Fish Audio API, около $0.02 | до $1 (до $6 со второго месяца) | Немного выразительности на английском; согласие не проверяется, лицензия Fish на загруженный образец | Оставить ElevenLabs. Fish как запасной |
| Голос, самохостинг | то же | VoxCPM2 на RunPod 4090, $0.35–0.70 | до $5.50, но 2–4 часа работы | Время, стабильность акцента, нет вендорской поддержки | Не для теста. Только если голос нельзя отдавать вендору |
| Лицо, lip-sync | HeyGen Precision, $2.61 | Kling LipSync $1.26; LatentSync $0.60 | $1.35–2.00 | Kling: нарезка по 10 с, ракурсы. LatentSync: худшие губы | Оставить HeyGen. Kling только если бюджет нулевой |
| Лицо, двойник | HeyGen Avatar 6, $11.13 | Avatar 6 Turbo, $6.63; InfiniteTalk $2.70 | $4.50–8.40 | Turbo чаще пропускает жесты; InfiniteTalk до 720p и без согласия | Для теста хватает lip-sync на его видео. Двойник только при нехватке клипов, тогда Turbo на черновики |
| Музыка | ElevenLabs Music на Starter (бизнесу не разрешено) | Pixabay Music или Meta Sound Collection, $0 | Цена та же, зато снимаем лицензионный риск | Выбор треков, у Pixabay возможны ложные claims | Перейти на Pixabay в конвейере, Sound Collection для ручной публикации |

Итого тест укладывается примерно в $4–5 (голос $1 + lip-sync $2.61 + музыка $0) против $13–15 с двойником. Главная находка не про цену, а про право: музыку ElevenLabs Starter для аккаунта отеля использовать нельзя.

## Пробелы

- Reddit и X недоступны, прямых пользовательских жалоб на артефакты Sync, Kling, HeyGen нет.
- Цена Social Media License в ElevenLabs Music Marketplace и цена Scale не проверены.
- Цена Suno Pro на декабрь 2026 не перепроверена; Instagram в условиях Suno прямо не назван.
- Лицензия Zonos у Zyphra и ZONOS3-Mini в первоисточнике не открыта.
- Политика Fish Audio по клону чужого голоса не найдена.
- Официальные условия YouTube Audio Library для внешних площадок не найдены.
- Условия Meta Sound Collection для рекламы (не органики) не открыты.
