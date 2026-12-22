# MD3 Web Elements

Набор пользовательских стилей (**UserStyles**) и готовых примеров компонентов в стиле **Material Design 3 Expressive (MD3E)** для браузера (**Firefox / Zen Browser**) и популярных веб-сервисов.

---

## Предпросмотр компонентов

![MD3 Morphing Spinner](assets/previews/morph-spinner.svg)

![MD3 Wavy Linear](assets/previews/wavy-linear.svg)

![MD3 Wavy Spinner](assets/previews/wavy-spinner.svg)

![MD3 Switch](assets/previews/switch.svg)

![MD3 Slider](assets/previews/slider.svg)

![MD3 Segmented Buttons](assets/previews/segmented-buttons.svg)

![MD3 Split Button](assets/previews/split-button.svg)

---

## Темы и стили

| Тема | Где работает | Что меняет | Файл | Установка |
| --- | --- | --- | --- | --- |
| **Universal MD3** | Все сайты (кроме перечисленных ниже) | Лоадеры → Morphing Spinner, переключатели → MD3 Switch, слайдеры `input[type="range"]`, адаптивный акцентный цвет | [`themes/universal-md3.user.css`](themes/universal-md3.user.css) | [![Установить в Stylus](https://img.shields.io/badge/Stylus-Установить-6750a4?style=for-the-badge)](https://raw.githubusercontent.com/Rom4ik-12/web-md3/main/themes/universal-md3.user.css) |
| **YouTube MD3** | `youtube.com` | Волнистый прогресс-бар (`MD3 Wavy Linear`) в плеере и Morphing Spinner вместо стандартных лоадеров | [`themes/youtube-md3.user.css`](themes/youtube-md3.user.css) | [![Установить в Stylus](https://img.shields.io/badge/Stylus-Установить-6750a4?style=for-the-badge)](https://raw.githubusercontent.com/Rom4ik-12/web-md3/main/themes/youtube-md3.user.css) |
| **Google Search MD3** | `google.*` (кроме Gemini) | Округлая строка поиска, чипсы-фильтры, скруглённые карточки, светлая/тёмная темы и волнистый индикатор | [`themes/google-md3.user.css`](themes/google-md3.user.css) | [![Установить в Stylus](https://img.shields.io/badge/Stylus-Установить-6750a4?style=for-the-badge)](https://raw.githubusercontent.com/Rom4ik-12/web-md3/main/themes/google-md3.user.css) |
| **Gemini MD3** | `gemini.google.com` | Morphing Spinner вместо стандартной анимации ожидания ответа | [`themes/gemini-md3.user.css`](themes/gemini-md3.user.css) | [![Установить в Stylus](https://img.shields.io/badge/Stylus-Установить-6750a4?style=for-the-badge)](https://raw.githubusercontent.com/Rom4ik-12/web-md3/main/themes/gemini-md3.user.css) |
| **ChatGPT MD3** | `chatgpt.com`, `chat.openai.com` | Morphing Spinner вместо стандартного индикатора печати/загрузки | [`themes/chatgpt-md3.user.css`](themes/chatgpt-md3.user.css) | [![Установить в Stylus](https://img.shields.io/badge/Stylus-Установить-6750a4?style=for-the-badge)](https://raw.githubusercontent.com/Rom4ik-12/web-md3/main/themes/chatgpt-md3.user.css) |
| **Firefox & Zen UI** | Firefox, Zen Browser 1.14.3b+ | Заменяет favicon на вкладке во время загрузки страницы на анимированный Morphing Spinner | [`firefox/userChrome.css`](firefox/userChrome.css) | [![Скачать userChrome.css](https://img.shields.io/badge/Firefox%20%2F%20Zen-Скачать-4f378b?style=for-the-badge)](https://raw.githubusercontent.com/Rom4ik-12/web-md3/main/firefox/userChrome.css) |

---

## Установка

### UserStyles (Stylus)
1. Установите расширение **Stylus**: [Chrome Web Store](https://chrome.google.com/webstore/detail/stylus/clngdbkbkbpnknglcjiaocjbopechmke) или [Firefox Add-ons](https://addons.mozilla.org/ru/firefox/addon/styl-us/).
2. Откройте Stylus → **«Создать стиль» (Write new style)**.
3. Скопируйте содержимое нужного файла из `themes/` (например, [`themes/youtube-md3.user.css`](themes/youtube-md3.user.css)) и вставьте в редактор.
4. Нажмите **«Сохранить» (Save)** — тема применится автоматически.

### Firefox и Zen Browser (`userChrome.css`)
1. Откройте `about:config` и примите предупреждение.
2. Переключите `toolkit.legacyUserProfileCustomizations.stylesheets` в `true`.
3. Откройте `about:support` → строка **«Папка профиля»**.
4. Создайте внутри подпапку `chrome` и скопируйте туда [`firefox/userChrome.css`](firefox/userChrome.css).
5. Полностью перезапустите браузер.

---

## Кастомизация цветов

### `google-md3.user.css`
Переопределите переменные в начале стиля:

```css
:root {
  --md3-primary: #d0bcff;
  --md3-on-primary: #21005d;
  --md3-primary-container: #4f378b;
  --md3-on-primary-container: #eaddff;
}
```

### `universal-md3.user.css`
Стиль автоматически подхватывает бренд-цвет сайта через популярные переменные (`--primary`, `--accent`, `--brand-color`, `--tg-theme-link-color` и др.). Чтобы зафиксировать свой акцент:

```css
:root {
  --md3-primary: #7dd87d;
  --md3-on-primary: #00390a;
}
```

---

## Примеры кода

<details>
<summary><strong>1. MD3 Morphing Spinner (CSS-маска)</strong></summary>

Готовая data URI маска из 6 SVG-форм находится в [`firefox/userChrome.css`](firefox/userChrome.css) и [`themes/universal-md3.user.css`](themes/universal-md3.user.css):

```css
.my-loader {
  width: 24px;
  height: 24px;
  background-color: var(--md3-primary, #d0bcff);
  mask-image: url("data:image/svg+xml;base64,<BASE64_ИЗ_THEMES>");
  -webkit-mask-image: url("data:image/svg+xml;base64,<BASE64_ИЗ_THEMES>");
  mask-size: contain;
  mask-position: center;
  mask-repeat: no-repeat;
}
```
</details>

<details>
<summary><strong>2. MD3 Wavy Linear (SVG)</strong></summary>

```html
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 40" width="100%" height="40">
  <defs>
    <clipPath id="m3-linear-clip">
      <rect x="6" y="0" width="388" height="40" />
    </clipPath>
  </defs>
  <line x1="10" y1="20" x2="390" y2="20"
        stroke="rgba(208, 188, 255, 0.12)" stroke-width="4" stroke-linecap="round" />
  <circle cx="390" cy="20" r="2" fill="rgba(208, 188, 255, 0.12)" />
  <g clip-path="url(#m3-linear-clip)">
    <path pathLength="100"
          d="M -120 20 Q -113.75 16, -107.5 20 T -95 20 T -82.5 20 T -70 20 T -57.5 20 T -45 20 T -32.5 20 T -20 20 T -7.5 20 T 5 20 T 17.5 20 T 30 20 T 42.5 20 T 55 20 T 67.5 20 T 80 20 T 92.5 20 T 105 20 T 117.5 20 T 130 20 T 142.5 20 T 155 20 T 167.5 20 T 180 20 T 192.5 20 T 205 20 T 217.5 20 T 230 20 T 242.5 20 T 255 20 T 267.5 20 T 280 20 T 292.5 20 T 305 20 T 317.5 20 T 330 20 T 342.5 20 T 355 20 T 367.5 20 T 380 20 T 392.5 20 T 405 20 T 417.5 20 T 430 20 T 442.5 20 T 455 20 T 467.5 20 T 480 20 T 492.5 20 T 505 20 T 517.5 20"
          fill="none" stroke="currentColor" stroke-width="4.5" stroke-linecap="round"
          stroke-dasharray="22 78">
      <animate attributeName="stroke-dashoffset" from="0" to="-100" dur="2.5s" repeatCount="indefinite" />
    </path>
  </g>
</svg>
```
</details>

<details>
<summary><strong>3. MD3 Wavy Spinner (SVG)</strong></summary>

```html
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100" width="64" height="64">
  <circle cx="50" cy="50" r="30" fill="none" stroke="rgba(208, 188, 255, 0.12)" stroke-width="5" />
  <path pathLength="100"
        d="M 80.00 50.00 C 81.46 51.65, 82.42 53.41, 82.59 55.16 C 81.89 56.78, 80.43 58.15, 78.53 59.27 C 76.61 60.21, 75.03 61.15, 74.06 62.26 C 73.73 63.70, 73.90 65.52, 74.27 67.63 C 74.48 69.82, 74.23 71.81, 73.33 73.33 C 71.81 74.23, 69.82 74.48, 67.63 74.27 C 65.52 73.90, 63.70 73.73, 62.26 74.06 C 61.15 75.03, 60.21 76.61, 59.27 78.53 C 58.15 80.43, 56.78 81.89, 55.16 82.59 C 53.41 82.42, 51.65 81.46, 50.00 80.00 C 48.51 78.46, 47.14 77.25, 45.78 76.67 C 44.30 76.80, 42.62 77.53, 40.73 78.53 C 38.71 79.41, 36.74 79.78, 35.02 79.40 C 33.70 78.23, 32.84 76.42, 32.37 74.27 C 32.06 72.15, 31.66 70.36, 30.91 69.09 C 29.64 68.34, 27.85 67.94, 25.73 67.63 C 23.58 67.16, 21.77 66.30, 20.60 64.98 C 20.22 63.26, 20.59 61.29, 21.47 59.27 C 22.47 57.38, 23.20 55.70, 23.33 54.22 C 22.75 52.86, 21.54 51.49, 20.00 50.00 C 18.54 48.35, 17.58 46.59, 17.41 44.84 C 18.11 43.22, 19.57 41.85, 21.47 40.73 C 23.39 39.79, 24.97 38.85, 25.94 37.74 C 26.27 36.30, 26.10 34.48, 25.73 32.37 C 25.52 30.18, 25.77 28.19, 26.67 26.67 C 28.19 25.77, 30.18 25.52, 32.37 25.73 C 34.48 26.10, 36.30 26.27, 37.74 25.94 C 38.85 24.97, 39.79 23.39, 40.73 21.47 C 41.85 19.57, 43.22 18.11, 44.84 17.41 C 46.59 17.58, 48.35 18.54, 50.00 20.00 C 51.49 21.54, 52.86 22.75, 54.22 23.33 C 55.70 23.20, 57.38 22.47, 59.27 21.47 C 61.29 20.59, 63.26 20.22, 64.98 20.60 C 66.30 21.77, 67.16 23.58, 67.63 25.73 C 67.94 27.85, 68.34 29.64, 69.09 30.91 C 70.36 31.66, 72.15 32.06, 74.27 32.37 C 76.42 32.84, 78.23 33.70, 79.40 35.02 C 79.78 36.74, 79.41 38.71, 78.53 40.73 C 77.53 42.62, 76.80 44.30, 76.67 45.78 C 77.25 47.14, 78.46 48.51, 80.00 50.00 Z"
        fill="none" stroke="currentColor" stroke-width="5" stroke-linecap="round"
        stroke-dasharray="25 75">
    <animate attributeName="stroke-dashoffset" from="0" to="-100" dur="2s" repeatCount="indefinite" />
  </path>
</svg>
```
</details>

<details>
<summary><strong>4. MD3 Switch (HTML + CSS)</strong></summary>

```html
<label class="m3-switch">
  <input type="checkbox" class="m3-switch-input">
  <div class="m3-switch-track">
    <div class="m3-switch-handle"></div>
  </div>
</label>
```

```css
.m3-switch { display: inline-flex; align-items: center; cursor: pointer; position: relative; }
.m3-switch-input { position: absolute; width: 0; height: 0; opacity: 0; }

.m3-switch-track {
  width: 52px;
  height: 32px;
  border-radius: 16px;
  background: #eaddff;
  border: 2px solid #79747e;
  box-sizing: border-box;
  display: flex;
  align-items: center;
  transition: all 0.2s cubic-bezier(0.2, 0, 0, 1);
}

.m3-switch-handle {
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: #79747e;
  margin-left: 6px;
  transition: all 0.2s cubic-bezier(0.2, 0, 0, 1);
}

.m3-switch-input:checked + .m3-switch-track {
  background: #6750a4;
  border-color: #6750a4;
}

.m3-switch-input:checked + .m3-switch-track .m3-switch-handle {
  width: 24px;
  height: 24px;
  background: #ffffff;
  margin-left: 20px;
}
```
</details>

<details>
<summary><strong>5. MD3 Slider (HTML + CSS)</strong></summary>

```html
<div class="m3-slider-track-wrapper">
  <div class="m3-slider-track-active" style="flex: 50"></div>
  <div class="m3-slider-handle"></div>
  <div class="m3-slider-track-inactive" style="flex: 50">
    <div class="m3-slider-end-dot"></div>
  </div>
</div>
```

```css
.m3-slider-track-wrapper {
  display: flex;
  align-items: center;
  gap: 4px;
  width: 100%;
  height: 36px;
  cursor: pointer;
}
.m3-slider-track-active { height: 20px; border-radius: 6px 2px 2px 6px; background: #cbbeff; }
.m3-slider-handle { width: 4px; height: 32px; border-radius: 2px; background: #cbbeff; flex-shrink: 0; }
.m3-slider-track-inactive {
  height: 20px;
  border-radius: 2px 6px 6px 2px;
  background: rgba(208, 188, 255, 0.12);
  position: relative;
}
.m3-slider-end-dot {
  position: absolute;
  top: 50%;
  right: 8px;
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.25);
  transform: translateY(-50%);
}
```
</details>

<details>
<summary><strong>6. MD3 Segmented Buttons (HTML + CSS)</strong></summary>

```html
<div class="m3-segmented-container">
  <button class="m3-segment-btn active">8 oz</button>
  <button class="m3-segment-btn">12 oz</button>
  <button class="m3-segment-btn">16 oz</button>
  <button class="m3-segment-btn">20 oz</button>
</div>
```

```css
.m3-segmented-container { display: flex; gap: 2.5px; width: 100%; max-width: 360px; }
.m3-segment-btn {
  flex: 1;
  height: 48px;
  border: none;
  cursor: pointer;
  background: #cbbeff;
  color: #372352;
  font-weight: 500;
  border-radius: 8px;
  transition: all 0.2s cubic-bezier(0.2, 0, 0, 1);
}
.m3-segment-btn:first-child { border-radius: 24px 8px 8px 24px; }
.m3-segment-btn:last-child { border-radius: 8px 24px 24px 8px; }
.m3-segment-btn.active { background: #544476; color: #ffffff; border-radius: 24px; }
```
</details>

<details>
<summary><strong>7. MD3 Split Button (HTML + CSS)</strong></summary>

```html
<div class="m3-split-button-container">
  <button class="split-btn-action">Добавить</button>
  <button class="split-btn-dropdown" aria-label="Ещё">▾</button>
</div>
```

```css
.m3-split-button-container { display: flex; gap: 2px; max-width: 280px; }
.split-btn-action,
.split-btn-dropdown {
  height: 56px;
  border: none;
  cursor: pointer;
  background: #cbbeff;
  color: #2e1c4e;
  font-weight: 600;
  transition: border-radius 0.25s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.split-btn-action { flex: 1; border-radius: 28px 8px 8px 28px; padding: 0 20px; }
.split-btn-dropdown { width: 56px; border-radius: 8px 28px 28px 8px; }
.split-btn-action:active,
.split-btn-dropdown:active { border-radius: 28px; }
```
</details>

---

## Структура репозитория

```text
.
├── assets/
│   └── previews/             # Анимированные SVG-превью компонентов для README
├── firefox/
│   └── userChrome.css        # Морфинг-лоадер на вкладке (Firefox / Zen Browser)
├── themes/                   # Готовые UserStyles для Stylus
│   ├── chatgpt-md3.user.css
│   ├── gemini-md3.user.css
│   ├── google-md3.user.css
│   ├── universal-md3.user.css
│   └── youtube-md3.user.css
└── README.md
```
