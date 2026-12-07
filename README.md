# Inline Gallery

## Что это такое RU

Это компонент галереи, в которой кадры перелистываются горизонтальным движением курсора или свайпом на сенсорном экране. Несколько статичных изображений накладываются друг на друга, а положение курсора или свайпа выбирает кадр. Компонент не требует библиотек и автономен.

Пример: https://franksergey.github.io/inline-gallery/

>*Код адаптирован из `promo-block.js` и `promo-block.css` проекта [Intuition Design System](https://github.com/intuition-tech/ids). Проект IDS распространяется по лицензии MIT. В адаптированном JavaScript сохранено указание авторства и лицензии.*

### Как подключить к своей странице

Подключите скрипт `inline-gallery.js` в `<head>` с атрибутом `defer`:

```html
<script src="inline-gallery.js" defer></script>
```

Скопируйте классы `.inline-gallery`, `.inline-gallery > img` и `.inline-gallery > img:first-child` в свой файл стилей:

```css
.inline-gallery {
  display: grid;
  position: relative;
  width: 100%;
  max-width: 900px;
  touch-action: pan-y;
}

.inline-gallery > img {
  display: block;
  grid-area: 1 / 1;
  width: 100%;
  height: auto;
  aspect-ratio: var(--img-aspect-ratio, 1 / 1);
  object-fit: cover;
  object-position: center;
  pointer-events: none;
  visibility: hidden;
}

.inline-gallery > img:first-child {
  visibility: visible;
}
```

Добавьте контейнер с изображениями:

```html
<div class="inline-gallery" style="--img-aspect-ratio: 1024 / 658;">
  <img src="images/frame-1.jpg" alt="Описание кадра 1">
  <img src="images/frame-2.jpg" alt="Описание кадра 2">
  <img src="images/frame-3.jpg" alt="Описание кадра 3">
</div>
```

Все кадры должны быть прямыми дочерними элементами `.inline-gallery` и иметь одинаковое соотношение сторон. Порядок тегов `<img>` задаёт порядок перелистывания. Укажите собственные пути к файлам. Переменная `--img-aspect-ratio` задаёт пропорции области в формате «ширина / высота», например `1024 / 658`.

### Классы и логика

- `.inline-gallery` — контейнер галереи; размещает кадры в одной области и разрешает вертикальную прокрутку страницы на сенсорном экране.
- `.inline-gallery > img` — кадры галереи. CSS размещает их в одной ячейке и скрывает все, кроме первого при загрузке.
- `inline-gallery.js` находит все контейнеры, считает дочерние изображения и по горизонтальному положению указателя выбирает соответствующий кадр. На сенсорном устройстве горизонтальный свайп вызывает те же события указателя.
- Скрипт обновляет переменные `--index`, `--count` и `--x` у контейнера. Их можно использовать для добавления собственных индикаторов позиции.


## What it is ENG

This is a gallery component where frames are selected by moving the pointer horizontally or swiping on a touch screen. Multiple static images are stacked on top of each other, and the pointer or swipe position selects the frame. The component requires no libraries and standalone.

Demo: https://franksergey.github.io/inline-gallery/

>*The code is adapted from `promo-block.js` and `promo-block.css` in [Intuition Design System](https://github.com/intuition-tech/ids). IDS is distributed under the MIT License. The adapted JavaScript retains its copyright and license notice.*

### How to add it to your page

Load the script the `inline-gallery.js` in the `<head>` with the `defer` attribute:

```html
<script src="inline-gallery.js" defer></script>
```

Copy the class `.inline-gallery`, `.inline-gallery > img`, and `.inline-gallery > img:first-child` into your stylesheet:

```css
.inline-gallery {
  display: grid;
  position: relative;
  width: 100%;
  max-width: 900px;
  touch-action: pan-y;
}

.inline-gallery > img {
  display: block;
  grid-area: 1 / 1;
  width: 100%;
  height: auto;
  aspect-ratio: var(--img-aspect-ratio, 1 / 1);
  object-fit: cover;
  object-position: center;
  pointer-events: none;
  visibility: hidden;
}

.inline-gallery > img:first-child {
  visibility: visible;
}
```

Add a container with your images:

```html
<div class="inline-gallery" style="--img-aspect-ratio: 1024 / 658;">
  <img src="images/frame-1.jpg" alt="Frame 1 description">
  <img src="images/frame-2.jpg" alt="Frame 2 description">
  <img src="images/frame-3.jpg" alt="Frame 3 description">
</div>
```

All frames must be direct children of `.inline-gallery` and have the same aspect ratio. The order of the `<img>` elements determines the frame order. Set the paths to your own image files. The `--img-aspect-ratio` custom property defines the gallery area as width / height, for example `1024 / 658`.

### Classes and behavior

- `.inline-gallery` — the gallery container; stacks the frames in one area and allows vertical page scrolling on touch screens.
- `.inline-gallery > img` — gallery frames. CSS places them in the same grid cell and hides all but the first frame on load.
- `inline-gallery.js` finds all gallery containers, counts their child images, and selects a frame based on the pointer's horizontal position. On touch devices, a horizontal swipe generates the same pointer events.
- The script updates `--index`, `--count`, and `--x` on the container. You can use these values to add your own position indicators.
