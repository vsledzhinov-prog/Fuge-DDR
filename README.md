# КапРем · EGO Siliconbänder — двухпанельный перевод буклета

Интерактивная веб-страница: слева оригинал буклета EGO (DE, постранично),
справа — полный русский перевод. 14 разделов, синхронный скролл двух панелей.
Раздел 14 — фотоотчёт по референс-объектам (панельные дома, аналог серий
П-44 / II-18 / П-3) с двумя группами: «Объекты · общие виды» и
«Работа со швами · макро».

## Состав
```
index.html   — сама страница (всё встроено: текст и фото в base64, внешних файлов нет)
.nojekyll    — отключает обработку Jekyll на GitHub Pages
```
Один самодостаточный файл (~7,4 МБ) — все изображения зашиты внутрь.

## Публикация на GitHub Pages

### Через сайт GitHub (без командной строки)
1. Создайте Public-репозиторий, например `kaprem-ego`.
2. Add file → Upload files → перетащите `index.html` и `.nojekyll`.
   Если `.nojekyll` не перетаскивается — Add file → Create new file,
   имя `.nojekyll`, содержимое пустое, Commit.
3. Commit changes.
4. Settings → Pages → Source: Deploy from a branch → Branch: main, папка / (root) → Save.
5. Через ~1 минуту ссылка:
   `https://vsledzhinov-prog.github.io/kaprem-ego/`

### Через git
```bash
git clone https://github.com/vsledzhinov-prog/kaprem-ego.git
cd kaprem-ego
# скопируйте сюда index.html и .nojekyll
git add .
git commit -m "КапРем: EGO Siliconbänder — перевод + фотоотчёт"
git push origin main
```
Затем Settings → Pages → main / (root).

## Обновление
Страница самодостаточна. Чтобы обновить — пересоберите index.html
из исходного HTML-прототипа и замените файл новым коммитом.

> Примечание: страница носит справочно-технический характер (перевод буклета
> и фотоотчёт по швам), стоимостей не содержит — её можно показывать и инженерам,
> и руководству.
