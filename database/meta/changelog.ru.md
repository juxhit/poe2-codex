# Changelog базы знаний

> Обновляйте этот файл при каждом обновлении базы после патча. Отметки версий снимков живут в [README.md](../README.md).

## 2026-12-08 — сверка с официальным постом GGG

Конфликты зеркал сведены с официальным постом GGG «Content Update 1.0.0 — Full Release» (pathofexile2.com/community/post/683): восхождения официально **The Knight + The Master at Arms** (Duelist) и **The Assassin + The Infiltrator** (Shadow; stalker.md переименован в infiltrator.md, привязаны изображения деревьев с GGG CDN); полные официальные списки умений Duelist (23) и Shadow (29); награды челленджей = **Lordsworn Armour Set** + Conquerors of Wraeclast Totem; написание имени лидера лиги — **Varric**; HC CoW привязан к Standard-варианту своей лиги; официальные списки 66 новых и переработанных уникальных предметов в items/uniques.md; добавлен лор Shadow (род Perandus / бог Prospero) и лор Duelist (арены Oriath).

## 2026-12-08 — обновление по патчноутам 1.0.0

Применены данные полных патчноутов 1.0.0 (опубликованы 2026-12-07, форум 4023062 + зеркало Maxroll) до запуска 11 декабря:

- guides/campaign-route + mechanics/league-mechanics (EN/RU): Интерлюдии помечены удалёнными в 1.0, отключённые квесты, QoL-квесты; новая секция **Conquerors of Wraeclast** (конфликт Varik/Varric, Blood Lord, 70+ POI, stronghold + 3 фракции `(не подтверждено)`, осады 100+ замков, Commanders, перековка из Treasury, challenges 2/4/6/8 → Oathsworn Guard `(название не подтверждено)` + Totem Pole).
- crafting: переименование в Forgemaster's Workbench; Fracturing Orb — 4+ *фрактурируемых* модов; Desecrated не фрактурируются; Soul Core of Vezoma; реворк Solvents; Celestial Alloy на крит; Odur's Legacy 7 новых рун; детали перековки 1-0-crafting подтверждены.
- mechanics/atlas-waystones + pinnacle-bosses: Атлас пересоздан, **75 очков**, очки с карт со значками (механика зачистки крепости удалена), пиннаклы 3 очка (было 6), 6 карт с провалом при смерти, Monster Level в тултипах Waystone.
- mechanics/damage-calculation + buffs-curses-marks: секция реворка критов (удаление крита с дерева/самоцветов, локальный крит оружия, Critical Weakness, Supercritical 75%, Forced Outcome 50% less, Inevitable Critical удалён); Poison 3 с, Withered +5% DoT (макс. 10), Impale макс. 20, Armour Break 15 с, реворк Corrupted Blood.
- mechanics/flasks-charms: слоты чармов макс. 6, бонусы флаконов → фиксированная длительность. skills/support-gems: унификация Elemental Penetration, фикс Chain на первый удар, ~68 новых / 12 Lineage / ~40 удалённых саппортов, волна переименований, Ricochet 75/100%.
- 1.0/confirmed (EN/RU): секция проверки по патчноутам + обновлённый список неподтверждённого; leagues/index: строка 1.0.0 патчноутов, строка 1.0 macOS/турецкий; items/index: секция лут-скейлинга.

## 2026-11-17 — первичная сборка + три прохода расширения

- v1: README, game.md, classes/ (9), ascendancies/ (22, full node lists), 1.0/ (confirmed + rumors), skeleton folders.
- v2: mechanics/ (17), crafting/ (13), items/ (14), guides/ (9) — combat systems, all crafting, currency/bases/uniques catalog, how-to guides.
- v3: skills/ (5 — active/support/meta/uncut), mechanics/trials.md, guides +4 (campaign-route, campaign-quests, builds, loot-filters, tools), bosses/act-bosses.md, passive-tree filled, glossary.md → **104 files**.

## Ожидаемое обновление: патч 1.0 (2026-12-11)

Запланированные изменения в день релиза (правило: перенести контент 1.0/ в основные разделы, затем архивировать 1.0/ как историю патчей):

- [ ] classes/future-classes.md → разделить duelist.md + shadow.md в classes/; ascendancies/ +4 файла (Knight, Honourbound/Bannerlord/Glorious Entrance?, Assassin, Infiltrator)
- [ ] списки узлов вознесений: переработанные Infernalist, Blood Mage, Acolyte of Chayula
- [ ] контент 1.0/confirmed.md → объединить в game.md, classes/, mechanics/atlas-waystones.md (Atlas ~70 узлов), crafting/1-0-crafting.md проверен
- [ ] skills/skill-gems.md: добавить Molten Forge, Soul Extraction, набор мечей Duelist, набор кинжалов/ловушек Shadow
- [ ] items/uniques.md: +40 новых / 70 переработанных
- [ ] passive-tree/keystones.md: +Withering Disintegration, полный список keystones
- [ ] bosses/pinnacle-bosses.md: данные новых пинаклов, таблицы лута
- [ ] leagues/index.md: добавить подтверждённую строку 1.0
- [ ] повторно проверить все перекрёстные ссылки
