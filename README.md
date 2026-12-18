# Полночь

Одностраничный интернет-магазин товаров для взрослых: каталог, поиск,
фильтры, корзина и возрастное подтверждение. Чистый HTML/CSS/JS без
зависимостей и сборки.

## Запуск

Открыть `index.html` в браузере. Все фотографии товаров лежат в папке
`img/` и загружаются локально — интернет для карточек не нужен. Если
картинка не найдётся, карточка покажет заглушку.

## Публикация на GitHub Pages

```bash
git init
git add .
git commit -m "Магазин «Полночь»: каталог, корзина, возрастной экран"
git branch -M main
git remote add origin https://github.com/ВАШ_ЛОГИН/polnoch.git
git push -u origin main
```

Затем: Settings → Pages → Branch: main → Save.
Сайт появится на `https://ваш-логин.github.io/polnoch/`.

## Выкладка через opencode

Запустить opencode в папке проекта и попросить:

> Создай публичный репозиторий `polnoch` на моём GitHub, сделай первый коммит
> из файлов этой папки и запушь в main. Включи GitHub Pages из ветки main.

opencode выполнит `git init/add/commit`, создаст репозиторий через `gh repo
create polnoch --public --source . --push` (нужен установленный GitHub CLI
и выполненный `gh auth login`) и при желании включит Pages командой
`gh api repos/ВАШ_ЛОГИН/polnoch/pages -X POST -f "source[branch]=main" -f "source[path]=/"`.

## Структура

- `index.html` — вся страница: стили, каталог из 12 позиций, корзина, возрастной экран.
- `img/` — фотографии товаров (600×450, JPEG): `tenga-flip-hole.jpg`,
  `tenga-rolling-head-cup.jpg`, `fleshlight.jpg`, `glass-dildo.jpg`,
  `silicone-dildo.jpg`, `iroha-fit.jpg`, `fun-factory.jpg`, `smartballs.jpg`,
  `vibrating-ring.jpg`, `we-vibe-tango.jpg`, `durex-massage.jpg`, `toy-cleaner.jpg`.
- `README.md` — этот файл.

## Фотографии

Снимки взяты с Wikimedia Commons под свободными лицензиями (CC BY, CC BY-SA
и общественное достояние) и приведены к формату 4:3 (600×450) на нейтральном
фоне. Авторы и лицензии:

| Файл | Автор | Лицензия |
|---|---|---|
| `tenga-flip-hole.jpg` | Ars Tengalogia | CC BY 2.0 |
| `tenga-rolling-head-cup.jpg` | Banalities | CC BY 2.0 |
| `fleshlight.jpg` | stnu | CC BY-SA 2.0 |
| `glass-dildo.jpg` | JennyD | CC BY-SA 3.0 |
| `silicone-dildo.jpg` | VilHaMer | CC BY-SA 3.0 |
| `iroha-fit.jpg` | Jh1dow | CC BY-SA 4.0 |
| `fun-factory.jpg` | Morderska | CC BY-SA 3.0 |
| `smartballs.jpg` | Morderska | CC BY-SA 3.0 |
| `vibrating-ring.jpg` | Marc66 | CC BY-SA 4.0 |
| `we-vibe-tango.jpg` | Nathan Grasso | CC BY-SA 4.0 |
| `durex-massage.jpg` | Pava | общественное достояние |
| `toy-cleaner.jpg` | Donald Trung | CC BY-SA 4.0 |

## Заметки

- Возрастное подтверждение запоминается в `localStorage`; для сброса очистите данные сайта.
- Проект демонстрационный: перед реальным запуском нужны серверная часть,
  оплата (для категории 18+ с ограничениями на платёжных шлюзах) и
  соблюдение возрастных ограничений при продвижении.
