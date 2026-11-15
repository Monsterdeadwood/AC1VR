> [!IMPORTANT]
> **[ТЕСТИРОВАНИЕ И ОБСУЖДЕНИЕ · FLAT2VR DISCORD](https://discord.gg/P4q9zt7ek)**
> Тестирование, запрос сборок, отзывы и обсуждение проходят в **Flat2VR Modding Discord**. Перейди на сервер и найди тему **Assassin’s Creed VR**.

<p align="center">
  <img src="assets/vr-banner.png" alt="Assassin’s Creed VR — VR" width="470">
</p>

# Assassin’s Creed VR

[English](README.md) · [Русский](README_RU.md) · [Flat2VR Discord](https://discord.gg/P4q9zt7ek) · [All projects](PORTFOLIO.md)

![Project status](assets/vr-status.svg)

Экспериментальная VR-ветка Assassin’s Creed PC/DX10 от Monsterdeadwood: обзор от первого лица шлемом, руки от контроллеров, лазание за уступы и взаимодействие мечом с родными системами игры.

**Базовая сборка на этой странице: DX10 OpenXR variants / November 14 grip branch.**

## Установка

1. Запроси текущую сборку **AC1VR DX10 OpenXR** в теме Assassin’s Creed на Flat2VR. Нужен именно поддерживаемый сборкой игровой EXE.
2. Распакуй полную папку мода и выполни инструкцию размещения для выбранного варианта.
3. Подключи PC VR, включи OpenXR runtime и открой **RUN.bat** сборки.
4. Используй приложенное управление и указанное для теста сохранение/место. Текущие опыты с лазанием и мечом привязаны к версии.

Доступность актуальных тестовых пакетов уточняется в Discord. Нужен полный пакет для поддерживаемой версии игры; страница проекта сама по себе не является скачиваемым релизом.

## Что есть в проекте

- Вывод в OpenXR-шлем и интеграция камеры от первого лица и рук.
- Экспериментальные независимые опоры левой и правой руки на уступе и подтягивание контроллерами.
- Удерживаемый Grip продолжает поиск после промаха; опору можно передавать между руками.
- При лазании меч убирается через штатный инвентарь.
- Привязка и контакт меча доходят до штатного игрового урона в контролируемых тестах.

<details>
<summary><b>Краткое управление</b></summary>

| Действие / кнопка | Назначение |
| --- | --- |
| Grip near a tested ledge | Удерживать для поиска и удержания опоры в кандидате новых хватов |
| Controller movement while anchored | Управлять экспериментальным подтягиванием |
| Release Grip | Отпустить опору этой руки |
| Included package controls | Использовать точную раскладку выбранного варианта |

Полная инструкция управления в конкретной сборке учитывает её версию и профиль контроллеров.

</details>

## Особенности новых тестовых сборок

- **Перенос веса при лазании.** Прототип использует данные оригинальных анимаций Альтаира, чтобы переносить опору между руками. В XR Sim проверили оба порядка хвата, подъём на одной руке и возврат на штатную опору после отпускания.
- **Охранник может встать после падения.** После удара VR-мечом и физического падения проверенный охранник встал штатной анимацией и вернулся в обычное состояние. Подпор ногами и ощущения в шлеме ещё предстоит проверить.

## Текущий статус

**Экспериментальная разработка.** Кандидат новых хватов прошёл 32 проверки настоящей игры/XR Sim: два уступа Acre, передача опоры, подтягивание, приземление, штатный захват/бросок противника и контакт меча.

- Последним изменениям лазания и камеры нужна проверка удобства в физическом шлеме; два уступа не подтверждают все поверхности городов.
- Исторические сбои запуска/загрузки и восстановление после дополнительного боевого теста остаются открытыми вопросами.

Динамика камеры висения, направление меча и расширение взаимодействий развиваются в локальных экспериментах рядом с сохранёнными тестовыми вариантами.

[Подробный статус и область проверки](docs/PROJECT_STATUS.md)

## Тестирование и отзывы

Напиши в [тему игры на Flat2VR](https://discord.gg/P4q9zt7ek): укажи **версию мода, игру/магазин, шлем, OpenXR runtime, GPU, шаги воспроизведения и диагностический ZIP сборки**. Для проблем изображения или управления полезно короткое видео.

<!-- COMMUNITY_TESTERS_START -->
## ❤️ Спасибо нашим тестерам!

Эти VR-проекты становятся лучше благодаря людям, которые присылают отчёты, логи, видео и практические отзывы по разным играм.

alvaro · Arkturus [CODA] · Arkturus Primacronus [HD2M] · Arthur G [ORE] · Bestgamer3 · Chtiblue · creative name [SC℧M] · Derp Dog · DNana51 [R1Δ] · Gritt [F2VR] · headbangerle. · huligan01 · jeremiasadasmki · Kerin\_Serica [1984] · kilo · Lawyer [WYRD] · little\_boxbr · Lord Beardsteak · MeWhenINameMyself · MetalikSix · neoz\_1980 · Notagameaddict · Pelmeschka · Potato Pancake Person · ReseTV · Rusty Gere · SilentBang [LTS] · SilentVortigaunt · Terry · ThE LaNd GuLl · Thomas-3D-VR · Uruz [F2VR] · Willthethrill · wxorys\_ · Xavier H. G.

[Полные благодарности: игры, авторы отзывов, совместная работа и добровольцы](TESTERS.md).

В полном списке указано, с какими играми помогал каждый участник. Спасибо также всем, чьи отчёты пришли без публичного ника.

<!-- COMMUNITY_TESTERS_END -->

## Другие мои VR-моды

| Игра / проект | Направление | Доступ |
| --- | --- | --- |
| [Crysis 2: VRevamp](https://github.com/Monsterdeadwood/C2VR) | Нанокостюм, физическое взаимодействие и интерфейс | Открытый |
| [Star Wars: The Force Unleashed II VR](https://github.com/Monsterdeadwood/TFU2VR) | Два световых меча, телекинез каждой рукой и Сила | Открытый |
| [NOVA · CS:GO Legacy VR](https://github.com/Monsterdeadwood/CSGOVR) | Локальные матчи CS:GO Legacy с VR-управлением | Открытый |
| [TimeShift VR](https://github.com/Monsterdeadwood/TimeShiftVR) | Управление временем, девять видов оружия и позы | Открытый |
| [You Are Empty: Absolute Edition VR](https://github.com/Monsterdeadwood/YouAreEmptyAEVR) | Absolute Edition в VR, оружие и взаимодействие | Открытый |
| [Alone in the Dark 2008 VR](https://github.com/Monsterdeadwood/AloneInTheDark2008VR) | VR-хоррор и взаимодействие с предметами | Открытый |
| [Rainbow Six Siege VR](https://github.com/Monsterdeadwood/SiegeVR) | Стерео и оружие от контроллеров в старой Siege | Открытый |
| [Burnout Paradise Remastered VR](https://github.com/Monsterdeadwood/BUrnOutPvr) | Стереовождение, меню автомобилей и эффекты | Открытый |
| [Titanfall 1 VR](https://github.com/Monsterdeadwood/Titanfall1VR) | Бой пилота и кабины титанов | Открытый |
| [Metro 2033 VR](https://github.com/Monsterdeadwood/Metro2033VR) | Оригинальная Metro в VR и нативная физика | Открытый |
| [Insurgency VR](https://github.com/Monsterdeadwood/InsurgencyVR) | Начальная подготовка VR-интеграции | Закрытый |
| [Counter-Strike: Source VR](https://github.com/Monsterdeadwood/CSSVR) | Разработка VR для Counter-Strike: Source | Закрытый |

Ссылки на закрытые репозитории доступны приглашённым участникам. Открытые страницы отмечены в таблице.

## Авторство и заметки разработки

Проект ведёт [Monsterdeadwood](https://github.com/Monsterdeadwood). Это независимый фанатский VR-проект; нужна собственная поддерживаемая копия оригинальной игры.

Описание сверено: **14 ноября 2026 года**.
