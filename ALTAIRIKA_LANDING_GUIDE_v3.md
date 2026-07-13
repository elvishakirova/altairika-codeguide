# ALTAIRIKA — Landing Design System v3
> Актуальный стайлгайд на основе `invest-altairika-v2.html`. Следуй ему при генерации любого лендинга бренда.

---

## ⛔ КРИТИЧЕСКИЕ ПРАВИЛА — читать первыми, нарушать нельзя

Эти правила должны соблюдаться **во всех блоках без исключений**. Если какое-то из них нарушено — генерация неправильная.

### 1. Телефон — только в хедере и футере. Нигде больше.

Это правило нарушается чаще всего. Поэтому оно здесь и повторяется в разделе 11.

Номер телефона **запрещён** в любых секциях лендинга — ни как кнопка, ни как ссылка, ни как текст. Даже если контент «просит» добавить контакт — телефон туда не идёт.

Разрешено ТОЛЬКО:
- в хедере — как текстовая ссылка (не `.btn`)
- в футере — как текстовая ссылка (не `.btn`)

```html
<!-- ❌ ЗАПРЕЩЕНО везде кроме хедера и футера -->
<a href="tel:+78001234567" class="btn btn-outline">+7 (800) 123-45-67</a>
<a href="tel:+78001234567" class="btn btn-ghost-light">Позвонить</a>
<button>+7 (800) 123-45-67</button>

<!-- ✅ Только в .site-header или .footer, только как ссылка без .btn -->
<a href="tel:+78001234567" class="footer-phone">+7 (800) 123-45-67</a>
```

**Перед финализацией HTML — обязательная проверка:**
Найди в коде все вхождения `tel:` и все кнопки/ссылки с цифрами вида `+7`. Если хоть одна находится вне `.site-header` и вне `.footer` — удали её.

### 2. icon-wrap — только SVG-иконки
Внутри `.icon-wrap` может быть **только** инлайновый SVG с `fill="currentColor"`. Никакого текста, цифр, аббревиатур, эмодзи.

```html
<!-- ❌ ЗАПРЕЩЕНО -->
<div class="icon-wrap">85%</div>
<div class="icon-wrap">МЕТ</div>

<!-- ✅ Правильно -->
<div class="icon-wrap"><svg width="26" height="26">...</svg></div>
```

### 3. Кнопки без box-shadow
`.btn-primary` и все остальные варианты `.btn` — **без `box-shadow`**. Токен `--shadow-btn` в `:root` существует, но к кнопкам не применяется.

### 4. Хедер: лого слева, nav по центру
Структура хедера — 3-колоночный grid: лого | nav | actions. Никогда не наоборот, навигация всегда центрирована.

### 5. Ширина хедера = ширина контента
Хедер-пилюля оборачивается в `.container` и занимает ту же ширину, что и блоки страницы. Не `width: fit-content`, не узкая пилюля по контенту.

### 6. icon-wrap — только иконка, никогда не текст или цифра
Плашка `.icon-wrap` — исключительно для SVG-иконок. Если нужно показать цифру или метрику — это фактоид (`.stat-value` / `.fact-val`), а не карточка с иконкой. Смешивать нельзя.

```html
<!-- ❌ ЗАПРЕЩЕНО -->
<div class="icon-wrap">85%</div>
<div class="card"><div class="icon-wrap">3 млн</div><h3>Пользователей</h3></div>

<!-- ✅ Правильно — фактоид отдельно от карточки с иконкой -->
<div class="stat-cell">
  <div class="stat-value">3 млн</div>
  <div class="stat-label">пользователей</div>
</div>
```

### 8. h3 всегда с отступом снизу 8px
`h3 { margin-bottom: 8px; }` — обязательно. Нельзя убирать или обнулять.

### 9. Акцентная кнопка CTA — в каждом смысловом блоке
Кнопка главного действия (`.btn-primary` с `onclick="openModal()"` или аналогичным) должна появляться **через каждые 1–2 секции**. Нельзя размещать CTA только в герое и только в финальном блоке — пользователь должен иметь возможность оставить заявку в любой момент. Каждый содержательный блок (трекшен, продукт, команда, преимущества) завершается кнопкой.

### 10. Split-layout: заголовок всегда прижат к верху
В блоках с двухколоночной разбивкой (текст + визуал или текст + список), где заголовок находится в одной колонке — колонка должна быть `align-self:flex-start` или `align-items:flex-start`. Никакого `align-items:center` на родительском flex/grid если слева заголовок.

```css
/* ✅ Правильно */
.split-block { display:grid; grid-template-columns:1fr 1fr; gap:40px; align-items:start; }

/* ❌ Нельзя */
.split-block { align-items:center; } /* заголовок уедет в середину */
```

### 7. Кнопки-якоря внутри секций — запрещены
Кнопки, которые ведут к якорной ссылке внутри той же страницы (`href="#section"`), не нужны нигде, кроме Hero. В контентных блоках такие кнопки — лишние и засоряют страницу.

Разрешено:
- В Hero — кнопка «Оставить заявку» или «Узнать условия» может вести на `#apply`
- Кнопка «Наверх» (back-to-top)

Запрещено в любых других секциях:
```html
<!-- ❌ ЗАПРЕЩЕНО — кнопка-якорь в контентном блоке -->
<a href="#apply" class="btn btn-outline">Перейти к форме →</a>
<a href="#product" class="btn btn-ghost-light">Узнать больше →</a>
```

**Перед финализацией:** найди все `href="#` в кнопках вне Hero — удали их.

---

## КАК ПЕРЕДАВАТЬ И ИСПОЛЬЗОВАТЬ

**Два файла — всё что нужно:**
1. `ALTAIRIKA_LANDING_GUIDE_v3.md` — этот файл (содержит весь код: лого, иконки, стили)
2. `Asgard-FitXbold (Altairika).ttf` — файл шрифта (бинарный, должен лежать рядом с HTML)

**В новом чате:** загрузи оба файла и скажи «сгенерируй лендинг по этому стайлгайду». Claude прочитает гайд, возьмёт SVG-код логотипа и иконок прямо из него.

**Важно для шрифта:** В `@font-face` путь должен совпадать с расположением файла `.ttf` относительно HTML. Если HTML и шрифт в одной папке — `src: url('Asgard-FitXbold (Altairika).ttf')`. Без этого файла h1/h2 упадут на Onest.

---

## ЛОГОТИП (inline SVG)

Вставлять как есть — инлайновый SVG, без img-тегов. «А»-знак = `#FFA502`, wordmark = `#fff`.

**Хедер (height="22"):**
```html
<svg height="22" style="display:block" viewBox="0 0 251 40" fill="none" xmlns="http://www.w3.org/2000/svg">
<path d="M23.6056 13.6049C21.9143 13.664 20.3124 14.3638 19.1372 15.557C17.962 16.7502 17.3052 18.3438 17.3052 20.002C17.3052 21.6602 17.962 23.2537 19.1372 24.4469C20.3124 25.6401 21.9143 26.34 23.6056 26.399C20.7285 26.3918 17.8819 25.8224 15.2322 24.7239C12.5826 23.6255 10.1832 22.0202 8.17459 20.002C10.1835 17.9829 12.5835 16.3769 15.2339 15.2781C17.8843 14.1793 20.7318 13.6098 23.6097 13.6029V7.20581C18.8953 7.22837 14.2623 8.41189 10.1367 10.6475C6.01111 12.8832 2.52538 16.0992 0 19.9999C2.52566 23.9004 6.01145 27.1162 10.137 29.3518C14.2625 31.5874 18.8953 32.7711 23.6097 32.794V26.4031C25.292 26.3311 26.881 25.6257 28.0454 24.4339C29.2099 23.2421 29.8598 21.6559 29.8598 20.006C29.8598 18.3562 29.2099 16.7699 28.0454 15.5781C26.881 14.3863 25.292 13.6809 23.6097 13.609" fill="#FFA502"/>
<path d="M217.413 28.2543L219.363 26.3402L224.659 32.7407H232.67L224.17 22.3116L232.011 14.5054H224.172L217.413 20.8654V13.623H210.792V32.7306H217.413V28.2543Z" fill="white"/>
<path fill-rule="evenodd" clip-rule="evenodd" d="M144.549 32.7617H137.963V30.9697C137.261 31.5993 136.436 32.0833 135.538 32.3926C134.64 32.7019 133.687 32.83 132.737 32.7695C131.106 32.7892 129.499 32.3889 128.076 31.6074C126.672 30.8288 125.518 29.6786 124.748 28.2891C123.927 26.7561 123.526 25.04 123.585 23.3096C123.524 21.5142 123.923 19.7322 124.746 18.127C125.518 16.7472 126.672 15.6086 128.074 14.8418C129.5 14.0717 131.107 13.6773 132.735 13.6973C133.707 13.6813 134.672 13.8594 135.572 14.2207C136.471 14.5821 137.286 15.1197 137.967 15.7998V13.6973L144.549 13.6875V32.7617ZM134.127 18.8408C133.066 18.8409 132.046 19.2459 131.284 19.9697C130.499 20.9084 130.101 22.1014 130.169 23.3135C130.099 24.4713 130.497 25.6099 131.278 26.4814C132.035 27.2154 133.056 27.627 134.121 27.627C135.185 27.6269 136.207 27.2154 136.963 26.4814L136.969 26.4697C137.748 25.5972 138.146 24.4592 138.077 23.3018C138.142 22.0949 137.747 20.9072 136.969 19.9697C136.207 19.246 135.188 18.8408 134.127 18.8408Z" fill="white"/>
<path fill-rule="evenodd" clip-rule="evenodd" d="M250.98 32.7295H244.394V30.9375C243.692 31.567 242.866 32.0511 241.968 32.3604C241.07 32.6696 240.117 32.7977 239.168 32.7373C237.537 32.757 235.929 32.3566 234.506 31.5752C233.102 30.7966 231.949 29.6464 231.178 28.2568C230.357 26.7239 229.956 25.0078 230.015 23.2773C229.955 21.482 230.354 19.7 231.176 18.0947C231.949 16.715 233.102 15.5764 234.505 14.8096C235.931 14.0395 237.537 13.6451 239.166 13.665C240.138 13.649 241.103 13.8271 242.003 14.1885C242.902 14.5499 243.717 15.0875 244.398 15.7676V13.665L250.98 13.6553V32.7295ZM240.557 18.8086C239.496 18.8087 238.477 19.2137 237.714 19.9375C236.929 20.8762 236.532 22.0692 236.599 23.2812C236.529 24.4391 236.928 25.5777 237.709 26.4492C238.465 27.1832 239.487 27.5947 240.551 27.5947C241.616 27.5947 242.637 27.1832 243.394 26.4492L243.4 26.4375C244.179 25.565 244.577 24.4269 244.507 23.2695C244.573 22.0627 244.178 20.875 243.4 19.9375C242.638 19.2138 241.618 18.8086 240.557 18.8086Z" fill="white"/>
<path d="M57.9609 8.01953L68.2578 32.7598H61.0615L58.9453 27.6719H49.7783L47.6611 32.7656H40.4668L50.7559 8.01953L51.0596 7.28906H57.6543L57.9609 8.01953ZM51.9229 22.5264L56.8096 22.5283L54.3721 16.666L51.9229 22.5264Z" fill="white"/>
<path d="M179.421 32.5354C177.83 32.5354 176.47 32.1919 175.34 31.505C174.211 30.7952 173.346 29.7419 172.747 28.3451C172.171 26.9254 171.882 25.1165 171.882 22.9183C171.882 20.6972 172.159 18.8883 172.712 17.4916C173.266 16.0719 174.096 15.0186 175.202 14.3317C176.332 13.6447 177.738 13.3013 179.421 13.3013C181.127 13.3013 182.672 13.702 184.055 14.5034C185.461 15.2819 186.568 16.3925 187.375 17.835C188.205 19.2547 188.619 20.9491 188.619 22.9183C188.619 24.8875 188.205 26.5934 187.375 28.036C186.568 29.4785 185.461 30.5891 184.055 31.3676C182.672 32.1461 181.127 32.5354 179.421 32.5354ZM167.629 38.8895V13.6104H173.888V16.7703L173.853 22.9183L174.199 29.1007V38.8895H167.629ZM178.038 27.349C178.775 27.349 179.432 27.1773 180.009 26.8338C180.608 26.4904 181.081 25.9866 181.427 25.3226C181.796 24.6586 181.98 23.8571 181.98 22.9183C181.98 21.9795 181.796 21.1781 181.427 20.5141C181.081 19.85 180.608 19.3463 180.009 19.0028C179.432 18.6593 178.775 18.4876 178.038 18.4876C177.3 18.4876 176.631 18.6593 176.032 19.0028C175.456 19.3463 174.983 19.85 174.614 20.5141C174.268 21.1781 174.096 21.9795 174.096 22.9183C174.096 23.8571 174.268 24.6586 174.614 25.3226C174.983 25.9866 175.456 26.4904 176.032 26.8338C176.631 27.1773 177.3 27.349 178.038 27.349Z" fill="white"/>
<path d="M146.638 32.7407V13.623H153.148V25.0969L159.532 13.623H165.559V32.7407H159.015V22.9974L152.7 32.7407H146.638Z" fill="white"/>
<path d="M189.802 32.7407V13.623H196.312V25.0969L202.696 13.623H208.723V32.7407H202.179V22.9974L195.864 32.7407H189.802Z" fill="white"/>
<path d="M110.864 32.7535V17.4139L112.283 18.8498H104.805V13.6875H123.431V18.8498H115.953L117.407 17.4139V32.7535H110.864Z" fill="white"/>
<path d="M100.123 19.9782C102.6 20.001 104.493 20.548 105.8 21.6191C107.108 22.6903 107.761 24.2172 107.761 26.2C107.761 28.2512 107.004 29.8693 105.49 31.0544C103.999 32.2167 101.935 32.7865 99.2968 32.7637H90.6143L90.623 13.623H97.1264L97.1176 19.9782H100.123ZM98.6431 28.3196C99.423 28.3196 100.031 28.1372 100.467 27.7726C100.903 27.4079 101.121 26.8496 101.121 26.0975C101.121 25.3226 100.903 24.7756 100.467 24.4565C100.054 24.1375 99.4459 23.9665 98.6431 23.9438H97.1176V28.2854L98.6431 28.3196Z" fill="white"/>
<path d="M68.8848 32.7873L69.163 27.4482C69.3253 27.4712 69.476 27.4941 69.6151 27.5171C69.7542 27.5171 69.8817 27.5171 69.9976 27.5171C70.5772 27.5171 71.0293 27.3793 71.3539 27.1037C71.7016 26.8052 71.9567 26.4033 72.119 25.8981C72.3044 25.3929 72.4319 24.8073 72.5015 24.1414C72.5942 23.4524 72.6522 22.7061 72.6754 21.9023L72.9493 13.623H88.5406L88.545 32.7873H81.9375L81.9331 17.3432L83.3937 18.8244H77.2963L78.6873 17.2743L78.483 22.1779C78.4135 23.8543 78.2628 25.3814 78.0309 26.7593C77.8223 28.1142 77.4861 29.2738 77.0224 30.2383C76.5587 31.2028 75.9212 31.9492 75.1097 32.4773C74.3215 32.9825 73.3129 33.2352 72.0842 33.2352C71.6437 33.2352 71.1452 33.1892 70.5888 33.0974C70.0556 33.0285 69.4876 32.9251 68.8848 32.7873Z" fill="white"/>
</svg>
```

**Футер (height="26"):** то же SVG, только `height="26"`, плюс `margin-bottom:16px` на обёртку.

---

## ФАВИКОНКА

Файл: `favicon.svg` — хранится рядом с HTML и шрифтом.

Фавиконка — фирменный знак Альтаирики (оранжевая линза/глаз) на фиолетовом скруглённом квадрате.

**Подключение в `<head>`:**
```html
<link rel="icon" type="image/svg+xml" href="favicon.svg">
<link rel="apple-touch-icon" href="favicon.svg">
```

**SVG-код фавиконки** (для встраивания или пересоздания файла):
```svg
<svg width="128" height="128" viewBox="0 0 128 128" fill="none" xmlns="http://www.w3.org/2000/svg">
<path d="M0.352059 74.9032C0.608101 78.7865 1.12019 82.6271 1.88831 86.4251C5.89965 106.482 21.5609 122.143 41.5749 126.112C45.3729 126.88 49.2135 127.392 53.0968 127.648C60.3514 128.117 67.6486 128.117 74.9032 127.648C78.7865 127.392 82.6271 126.88 86.4251 126.112C106.482 122.1 122.143 106.439 126.112 86.4251C126.88 82.6271 127.392 78.7865 127.648 74.9032C128.117 67.6486 128.117 60.3514 127.648 53.0968C127.392 49.2135 126.88 45.3729 126.112 41.5749C122.1 21.5183 106.439 5.85698 86.4251 1.88831C82.6271 1.12019 78.7865 0.608101 74.9032 0.352059C67.6486 -0.117353 60.3514 -0.117353 53.0968 0.352059C49.2135 0.608101 45.3729 1.12019 41.5749 1.88831C21.5183 5.89965 5.85698 21.5609 1.88831 41.5749C1.12019 45.3729 0.608101 49.2135 0.352059 53.0968C-0.117353 60.3941 -0.117353 67.6486 0.352059 74.9032Z" fill="url(#paint0_linear_24929_61788)"/>
<path d="M82.612 50.2854C78.9857 50.412 75.5511 51.9118 73.0314 54.4691C70.5117 57.0263 69.1036 60.4414 69.1036 63.9951C69.1036 67.5489 70.5117 70.9639 73.0314 73.5211C75.5511 76.0784 78.9857 77.5782 82.612 77.7048C76.4434 77.6894 70.34 76.4689 64.659 74.1148C58.978 71.7608 53.8335 68.3204 49.5269 63.9951C53.8342 59.668 58.9799 56.2262 64.6625 53.8713C70.3452 51.5165 76.4505 50.2959 82.6209 50.2811V36.5714C72.5128 36.6198 62.5793 39.1562 53.7338 43.9475C44.8882 48.7387 37.4146 55.6311 32 63.9908C37.4152 72.3499 44.889 79.2418 53.7343 84.033C62.5797 88.8242 72.5129 91.3609 82.6209 91.4101V77.7135C86.2278 77.5593 89.6347 76.0475 92.1314 73.4933C94.628 70.9391 96.0216 67.5397 96.0216 64.0038C96.0216 60.4679 94.628 57.0685 92.1314 54.5143C89.6347 51.9601 86.2278 50.4483 82.6209 50.2941" fill="#FFC120"/>
<defs>
<linearGradient id="paint0_linear_24929_61788" x1="7.22124" y1="-4.05353e-07" x2="66.0121" y2="139.603" gradientUnits="userSpaceOnUse">
<stop stop-color="#7937FF"/>
<stop offset="1" stop-color="#9662FF"/>
</linearGradient>
</defs>
</svg>
```

**Что передавать коллегам:** добавить `favicon.svg` к комплекту (гайд + шрифт + иконки).

---

## ИКОНКИ (inline SVG)

Все иконки — `fill="currentColor"`, цвет задаётся через CSS `color` на `.icon-wrap` (всегда `#fff`).  
Используй строго инлайновый SVG внутри `.icon-wrap` — не `<img>`, не `<use>`.

### 01 — planet (Планетарии, игровые темы)
```html
<svg width="26" height="26" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M7 1H17V3H13V5H11V3H7V1Z" fill="currentColor"/><path d="M5 5H7V3H5V5Z" fill="currentColor"/><path d="M3 7H5V5H3V7Z" fill="currentColor"/><path d="M9 17H11V19H9V17Z" fill="currentColor"/><path fill-rule="evenodd" clip-rule="evenodd" d="M9 7H7V11H3V7H1V17H3V19H5V21H7V23H17V21H19V19H21V17H23V7H21V5H19V3H17V5H19V7H21V11H17V7H15V5H13V7H15V11H9V7ZM15 17H17V13H21V17H19V19H17V21H13V19H15V17ZM9 17H7V13H3V17H5V19H7V21H11V19H13V17H15V13H9V17Z" fill="currentColor"/><path d="M9 7H11V5H9V7Z" fill="currentColor"/></svg>
```

### 02 — gamepad (Контент, каталог)
```html
<svg width="26" height="26" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M15 11V17H17V11H15Z" fill="currentColor"/><path d="M9 13V11H11V13H9Z" fill="currentColor"/><path d="M9 13H7V15H9V17H11V15H13V13H11V15H9V13Z" fill="currentColor"/><path fill-rule="evenodd" clip-rule="evenodd" d="M13 2V4H15V6H3L3 22H21V6H17V4H15V2H13ZM19 8V20H5L5 8H19Z" fill="currentColor"/></svg>
```

### 03 — vr-goggles (VR, образование, очки)
```html
<svg width="26" height="26" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M15 11L13 11L13 9L15 9V11Z" fill="currentColor"/><path d="M13 9L11 9L11 3L13 3L13 9Z" fill="currentColor"/><path d="M11 11L9 11L9 9L11 9L11 11Z" fill="currentColor"/><path d="M9 13L3 13L3 11L9 11L9 13Z" fill="currentColor"/><path d="M11 15L9 15L9 13H11L11 15Z" fill="currentColor"/><path d="M13 21L11 21L11 15H13L13 21Z" fill="currentColor"/><path d="M15 15H13L13 13L15 13V15Z" fill="currentColor"/><path d="M21 13H15V11L21 11V13Z" fill="currentColor"/></svg>
```

### 04 — trophy (Награда, лидерство, рейтинг)
```html
<svg width="26" height="26" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M13 9L13 5L15 5V7L17 7L17 9H19V11L15 11L15 13L19 13V15H21L21 9H19V5L15 5V3L9 3V5L5 5V9H3L3 15H5L5 19H9V21L15 21V19H19L19 15L17 15L17 17H15L15 19H13L13 15H11L11 19H9L9 17H7V15L5 15L5 13L9 13V11L5 11L5 9L7 9V7L9 7V5L11 5L11 9H13Z" fill="currentColor"/></svg>
```

### 05 — hashtag-grid (Контент, маркетинг, сеть)
```html
<svg width="26" height="26" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M16 8L16 10L14 10L14 8L16 8ZM14 10L14 12L12 12L12 10L14 10ZM12 12L12 14L10 14L10 12L12 12ZM10 10L10 12L8 12L8 10L10 10Z" fill="currentColor"/><path d="M15 22H9V20H15V22ZM9 20H7V18H9V20ZM17 20H15V18H17V20ZM7 18H5V16H7V18ZM19 18H17V16H19V18ZM17 4H7V6H5V16H3V4H7V2H17V4ZM21 16H19V6H17V4H21V16Z" fill="currentColor"/></svg>
```

### 06 — trend-up (Рост, динамика, кризисоустойчивость)
```html
<svg width="26" height="26" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M13 3H11V1H13V3Z" fill="currentColor"/><path d="M15 7H13V3H15V7Z" fill="currentColor"/><path d="M17 11H15V7H17V11Z" fill="currentColor"/><path d="M19 13H17V11H19V13Z" fill="currentColor"/><path d="M21 15H19V13H21V15Z" fill="currentColor"/><path d="M21 17V15H23V17H21Z" fill="currentColor"/><path fill-rule="evenodd" clip-rule="evenodd" d="M17 19H21V17H17V15H13V17H11V15H7V17H3V15H5V13H7V11H9V7H11V3H9V7H7V11H5V13H3V15H1V17H3V19H7V21H11V19H13V21H17V19ZM17 19V17H13V19H17ZM11 19V17H7V19H11Z" fill="currentColor"/><path d="M13 13H11V9H13V13Z" fill="currentColor"/></svg>
```

### 07 — star-diamond (AI, технологии, ядро продукта)
```html
<svg width="26" height="26" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M11 3L13 3V1L11 1L11 3Z" fill="currentColor"/><path d="M13 5L15 5V3L13 3V5Z" fill="currentColor"/><path d="M9 5L11 5L11 3L9 3L9 5Z" fill="currentColor"/><path d="M7 9H9L9 5L7 5L7 9Z" fill="currentColor"/><path d="M15 9L17 9L17 5L15 5V9Z" fill="currentColor"/><path d="M21 11L23 11V9L21 9V11Z" fill="currentColor"/><path d="M19 13L21 13V11H19V13Z" fill="currentColor"/><path d="M15 9H23V7L15 7L15 9Z" fill="currentColor"/><path d="M17 15L19 15V13H17V15Z" fill="currentColor"/><path d="M19 21H21L21 15L19 15V21Z" fill="currentColor"/><path d="M15 21H17V19H15L15 21Z" fill="currentColor"/><path d="M13 19H15L15 17H13L13 19Z" fill="currentColor"/><path d="M11 17H13L13 15H11L11 17Z" fill="currentColor"/><path d="M9 19H11V17H9L9 19Z" fill="currentColor"/><path d="M7 21H9L9 19H7L7 21Z" fill="currentColor"/><path d="M3 21H5L5 17H3L3 21Z" fill="currentColor"/><path d="M3 17H5V15H3L3 17Z" fill="currentColor"/><path d="M5 15L7 15L7 13H5L5 15Z" fill="currentColor"/><path d="M3 13H5L5 11H3L3 13Z" fill="currentColor"/><path d="M1 11H3L3 9L1 9L1 11Z" fill="currentColor"/><path d="M1 9L9 9L9 7L1 7L1 9Z" fill="currentColor"/><path d="M17 21H19V19H17V21Z" fill="currentColor"/><path d="M5 21H7L7 19H5L5 21Z" fill="currentColor"/></svg>
```

### 08 — document (Реестр, документы, NDA)
```html
<svg width="26" height="26" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M22 1L22 23H6L6 21H20V17H6L6 21H4L4 3H6V15H20V3H6V1H22Z" fill="currentColor"/><path d="M18 5H8V7H18V5Z" fill="currentColor"/></svg>
```

### 09 — cinema (Маркетинг сеансов, кинотеатр, розница)
```html
<svg width="26" height="26" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M20 12V20H18V12H20Z" fill="currentColor"/><path d="M6 12L6 20H4L4 12H6Z" fill="currentColor"/><path d="M20 22L4 22L4 20H20V22Z" fill="currentColor"/><path d="M20 14L4 14L4 12H20V14Z" fill="currentColor"/><path d="M22 12H20V9L22 9V12Z" fill="currentColor"/><path d="M4 12H2L2 9L4 9L4 12Z" fill="currentColor"/><path d="M15 20L13 20V8L15 8V20Z" fill="currentColor"/><path d="M11 20L9 20V8L11 8V20Z" fill="currentColor"/><path d="M15 5L13 5V3L15 3V5Z" fill="currentColor"/><path d="M17 5H15V3H17V5Z" fill="currentColor"/><path d="M17 7H15V5H17V7Z" fill="currentColor"/><path d="M11 5L9 5V3L11 3V5Z" fill="currentColor"/><path d="M13 7H11V5L13 5V7Z" fill="currentColor"/><path d="M9 5H7V3H9V5Z" fill="currentColor"/><path d="M9 7H7V5H9V7Z" fill="currentColor"/><path d="M20 9L4 9L4 7L20 7V9Z" fill="currentColor"/></svg>
```

### 10 — growth-arrow (Доход, франчайзи, инвестиции)
```html
<svg width="26" height="26" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M16 2V6H14V2L16 2Z" fill="currentColor"/><path d="M10 16V14H12V12H10V14H8V16H6V18H4V20H2L2 22H4V20H6V18H8V16H10Z" fill="currentColor"/><path d="M16 16H14V12H16V16Z" fill="currentColor"/><path d="M12 10V8H8V10H12Z" fill="currentColor"/><path d="M18 10V8H22V10H18Z" fill="currentColor"/><path d="M20 6V4H18V6H20Z" fill="currentColor"/><path d="M20 12V14H18V12H20Z" fill="currentColor"/><path d="M12 6V4H10V6H12Z" fill="currentColor"/></svg>
```

### 11 — robot-head (AI, Зорг, технологии)
```html
<svg width="26" height="26" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M7 1H17V3H7V1Z" fill="currentColor"/><path d="M5 5V3H7V5H5Z" fill="currentColor"/><path d="M5 15H3V5H5V15Z" fill="currentColor"/><path d="M7 17H5V15H7V17Z" fill="currentColor"/><path d="M9 19H7V17H9V19Z" fill="currentColor"/><path d="M11 21H9V19H11V21Z" fill="currentColor"/><path d="M13 21V23H11V21H13Z" fill="currentColor"/><path d="M15 19V21H13V19H15Z" fill="currentColor"/><path d="M17 17H15V19H17V17Z" fill="currentColor"/><path d="M19 15V17H17V15H19Z" fill="currentColor"/><path fill-rule="evenodd" clip-rule="evenodd" d="M19 5V3H17V5H19ZM19 5H21V15H19V5Z" fill="currentColor"/><path fill-rule="evenodd" clip-rule="evenodd" d="M14 6H10V8H8V12H10V14H14V12H16V8H14V6ZM14 8V12H10V8H14Z" fill="currentColor"/></svg>
```

### 12 — frame-bracket (Раунды, партнёрство, структура)
```html
<svg width="26" height="26" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M5 3H19V5H5V3Z" fill="currentColor"/><path d="M5 17H3V5H5V17Z" fill="currentColor"/><path d="M17 19H5V17H17V19Z" fill="currentColor"/><path d="M19 19H21V5H19V19Z" fill="currentColor"/><path d="M19 19H17V21H19V19Z" fill="currentColor"/></svg>
```

---

## 1. Токены

```css
:root {
  /* Фоны */
  --bg-dark: #1C0134;
  --bg-lavender: #F7F5FF;
  --bg-white: #fff;

  /* Главный градиент */
  --gradient: linear-gradient(135deg, #4D00E7 0%, #A478FC 100%);

  /* Текст */
  --text-heading: #1A0826;
  --text-body:    #2D1B4E;
  --text-muted:   rgba(45,27,78,.55);
  --muted-dark:   rgba(255,255,255,.65);  /* текст на тёмном */

  /* Акценты */
  --purple: #7B2DBF;
  --red:    #E8253C;
  --orange: #FFAF00;

  /* Eyebrow */
  --eyebrow-light: #7B2DBF;
  --eyebrow-dark:  rgba(255,255,255,.6);

  /* Границы */
  --border-l: rgba(26,8,38,.12);    /* светлый фон */
  --border-d: rgba(255,255,255,.12); /* тёмный фон */

  /* Тени */
  --shadow:     0 4px 32px rgba(90,20,160,.12);
  --shadow-btn: 0 4px 20px rgba(232,37,60,.35);
}
```

---

## 2. Шрифты

| Шрифт | Применение |
|---|---|
| **AsgardFitX** | h1, h2, крупные цифры, аббревиатуры, статы. Всегда `font-weight:700; text-transform:uppercase` |
| **Onest** | h3, body, кнопки, лейблы, UI |
| **Tiny5** | eyebrow-метки, колонтитулы разделов, подписи |

```css
/* Подключение кастомного шрифта */
@font-face {
  font-family: 'AsgardFitX';
  src: url('Asgard-FitXbold (Altairika).ttf') format('truetype');
  font-weight: 700;
  font-display: swap;
}
/* Google Fonts */
@import url('https://fonts.googleapis.com/css2?family=Onest:wght@400;500;600;700;800;900&family=Tiny5&display=swap');
```

### Иерархия заголовков

```css
h1 { font-family:'AsgardFitX','Onest',sans-serif; font-size:clamp(32px,5vw,80px); font-weight:700; line-height:1; text-transform:uppercase; }
h2 { font-family:'AsgardFitX','Onest',sans-serif; font-size:clamp(24px,3.5vw,56px); font-weight:700; line-height:1.05; text-transform:uppercase; }
h3 { font-family:'Onest',sans-serif; font-size:24px; font-weight:700; line-height:1.3; margin-bottom:8px; }
@media(max-width:768px){ h3 { font-size:18px; } }
/* margin-bottom:8px у h3 — обязательно везде, не убирать */
p  { font-size:16px; }
```

### Eyebrow (надзаголовок секции)

```html
<span class="eyebrow">Текст метки</span>
```

```css
.eyebrow {
  font-family:'Tiny5',monospace; font-size:13px;
  text-transform:uppercase; letter-spacing:.18em;
  display:inline-block; margin-bottom:12px;
}
.section--white .eyebrow,
.section--lavender .eyebrow { color:var(--purple); }
.section--dark .eyebrow,
.section--gradient .eyebrow { color:rgba(255,255,255,.6); }
```

### Section intro (блок с заголовком секции)

```html
<div class="section-intro fade-up">
  <span class="eyebrow">Метка</span>
  <h2>Заголовок</h2>
  <p>Подзаголовок — одно-два предложения, max-width 640px.</p>
</div>
```

```css
.section-intro { max-width:640px; margin-bottom:56px; }
.section-intro h2 { margin-top:8px; color:var(--text-heading); }
.section-intro p  { font-size:18px; color:var(--text-body); margin-top:16px; }
/* на тёмном/градиентном фоне */
.section--dark .section-intro h2,
.section--gradient .section-intro h2 { color:#fff; }
.section--dark .section-intro p { color:var(--muted-dark); }
```

---

## 3. Сетка и контейнер

```css
.container { width:100%; padding:0 20px; }
@media(min-width:1200px){ .container { padding:0 80px; } }
@media(min-width:1680px){ .container { padding:0 300px; } }

.grid-2 { display:grid; grid-template-columns:repeat(2,1fr); gap:20px; }
.grid-3 { display:grid; grid-template-columns:repeat(3,1fr); gap:20px; }
.grid-4 { display:grid; grid-template-columns:repeat(4,1fr); gap:16px; }

@media(max-width:1000px){ .grid-4 { grid-template-columns:repeat(2,1fr); } .grid-3 { grid-template-columns:repeat(2,1fr); } }
@media(max-width:600px) { .grid-2, .grid-3, .grid-4 { grid-template-columns:1fr; } }
```

---

## 4. Секции

Каждый смысловой блок = `<section class="section section--[тип]">`.  
Паддинг секции: `100px 0` (десктоп), `64px 0` (мобильный ≤768px).

| Класс | Фон | Когда использовать |
|---|---|---|
| `section--white` | `#fff` | Нейтральный блок, светлый контент |
| `section--lavender` | `#F7F5FF` | Акцентный светлый блок |
| `section--dark` | `#1C0134` | Тёмный блок, важные данные |
| `section--gradient` | градиент 135° #4D00E7→#A478FC | Конверсионный блок, CTA |

### Правила цвета текста внутри секций

```css
.section--dark h2, .section--dark h3 { color:#fff; }
.section--dark p { color:rgba(255,255,255,.65); }
.section--gradient h2, .section--gradient h3 { color:#fff; }
.section--gradient p { color:rgba(255,255,255,.85); }
/* Белый и сиреневый — стандартные тёмные тексты */
```

---

## 5. Иконки

Иконки — пиксельный стиль из коллекции Figma. Формат: `Вид=X, Значение=Y, Тип=Z.svg`.  
Иконки всегда инлайновые SVG с `fill="currentColor"`. Цвет задаётся через CSS `color` на `.icon-wrap`.

### Плашка иконки (icon-wrap)

```html
<div class="icon-wrap">
  <svg width="26" height="26" ...><path fill="currentColor" .../></svg>
</div>
```

```css
.icon-wrap {
  width:56px; height:56px; border-radius:16px;
  display:flex; align-items:center; justify-content:center;
  flex-shrink:0; margin-bottom:16px;
  color:#fff; /* иконки всегда белые */
}
```

### Цвет фона плашки по контексту

| Контекст | Фон плашки |
|---|---|
| Белая секция (`section--white`) | `#FFAF00` (оранжевый) |
| Сиреневая секция (`section--lavender`) | `var(--gradient)` |
| Сиреневые карточки внутри белой секции (`.card--lavender`) | `var(--gradient)` |
| Тёмная секция / тёмные карточки (`.section--dark`, `.card--dark`) | `#43265B` |
| Градиентная секция / градиентные карточки | `var(--gradient)` |

```css
.icon-wrap { background:var(--gradient); color:#fff; }
.section--white .icon-wrap { background:#FFAF00; }
.section--white .card--lavender .icon-wrap { background:var(--gradient); }
.section--dark .icon-wrap, .card--dark .icon-wrap { background:#43265B; }
```

---

## 6. Карточки

### Универсальная структура карточки

```
[icon-wrap]  ←  или [card-top: icon-wrap + badge/тег]
[h3]
[p]
[outline-кнопка / ссылка]  ←  всегда прижата к низу через flex:1 на p
```

```html
<!-- Простая карточка -->
<div class="card fade-up">
  <div class="icon-wrap"><!-- svg --></div>
  <h3>Заголовок</h3>
  <p>Описание</p>
  <a href="#" class="btn btn-outline">Ссылка →</a>
</div>

<!-- Карточка с тегом (NDA и т.п.) -->
<div class="card fade-up">
  <div class="card-top">
    <div class="icon-wrap"><!-- svg --></div>
    <div class="nda-label">Под NDA</div>
  </div>
  <h3>Заголовок</h3>
  <p style="flex:1">Описание</p>
  <button class="btn btn-outline">Действие →</button>
</div>
```

```css
.card-top { display:flex; justify-content:space-between; align-items:flex-start; margin-bottom:16px; }
.card-top .icon-wrap { margin-bottom:0; }
```

### Типы карточек и их фон/тень/обводка

| Тип | Фон | Тень | Обводка |
|---|---|---|---|
| `.card` на **белом** фоне | `#fff` | ❌ | `1.5px solid var(--border-l)` |
| `.card` на **сиреневом** фоне | `#fff` | `var(--shadow)` | ❌ |
| `.card--dark` | `rgba(255,255,255,.06)` | ❌ | `1px solid var(--border-d)` |
| `.card--lavender` (inline) | `var(--bg-lavender)` | ❌ | ❌ |
| `.card--outline` | transparent | ❌ | `1.5px solid rgba(255,255,255,.35)` |

```css
.card { background:#fff; border-radius:28px; box-shadow:var(--shadow); padding:28px; }
.section--white .card { box-shadow:none; border:1.5px solid var(--border-l); }
.card--dark { background:rgba(255,255,255,.06); border:1px solid var(--border-d); border-radius:28px; padding:28px; }
.card--outline { background:transparent; border:1.5px solid rgba(255,255,255,.35); border-radius:28px; padding:28px; }
```

### Скругление

Все карточки и блоки: `border-radius:28px`.  
Таблетки, теги, маленькие кнопки: `border-radius:14px` или `border-radius:100px`.

### NDA-тег

```css
.nda-label {
  background:rgba(255,175,0,.18); color:var(--orange);
  font-size:13px; font-weight:600; padding:3px 10px;
  border-radius:8px; letter-spacing:.05em;
  flex-shrink:0; align-self:flex-start;
}
```

---

## 7. Кнопки

```html
<button class="btn btn-primary">Основная →</button>
<button class="btn btn-outline">Outline →</button>
<button class="btn btn-ghost-light">Прозрачная на тёмном</button>
<button class="btn btn-outline-light">Outline на тёмном</button>
```

```css
.btn {
  display:inline-flex; align-items:center; gap:8px;
  height:48px; padding:0 32px; border-radius:20px;
  font-family:'Onest',sans-serif; font-size:15px; font-weight:500;
  border:none; cursor:pointer;
  transition:transform .2s, background .2s, border-color .2s, opacity .2s;
  /* ⚠️ НЕ добавлять box-shadow по умолчанию ни на один вариант кнопки */
}
.btn:hover { transform:translateY(-2px); }

.btn-primary       { background:var(--red); color:#fff; }
/* ⚠️ НЕ добавлять box-shadow к .btn-primary — тень на кнопке не используется */
.btn-primary:hover { background:#C91E34; }
/* --shadow-btn существует в токенах, но НЕ применяется ни к одной кнопке */

.btn-outline       { background:transparent; color:var(--text-heading); border:1.5px solid var(--border-l); }
.btn-outline:hover { border-color:var(--purple); color:var(--purple); }

.btn-ghost-light       { background:transparent; color:#fff; border:1.5px solid rgba(255,255,255,.4); }
.btn-ghost-light:hover { border-color:#fff; }

.btn-outline-light       { background:transparent; color:#fff; border:1.5px solid rgba(255,255,255,.4); }
.btn-outline-light:hover { border-color:#fff; }
```

### Ссылка-кнопка внутри карточки

Используется вместо `<button>` когда ссылка ведёт во вне.

```css
/* На светлом фоне */
.card-link {
  display:inline-flex; align-items:center;
  height:36px; padding:0 16px;
  border:1.5px solid var(--border-l); border-radius:14px;
  font-size:15px; font-weight:500; color:var(--text-heading);
  transition:border-color .2s, color .2s; text-decoration:none;
  margin-top:20px; align-self:flex-start;
}
.card-link:hover { border-color:var(--purple); color:var(--purple); }

/* На тёмном/градиентном фоне */
.card-link-dark {
  border:1.5px solid var(--border-d);
  color:rgba(255,255,255,.8);
}
.card-link-dark:hover { border-color:rgba(255,255,255,.6); color:#fff; }
```

---

## 8. Статистика

### Крупные цифры — блок Трекшен (stats-grid)

Белый фон, цифры с градиентным текстом, разделители — левая граница.

```html
<div class="stats-grid">
  <div class="stat-cell">
    <div class="stat-value">128</div>
    <div class="stat-label">франшиз в сети</div>
  </div>
</div>
```

```css
.stats-grid { display:grid; grid-template-columns:repeat(5,1fr); }
@media(max-width:900px){ .stats-grid { grid-template-columns:repeat(3,1fr); } }
@media(max-width:500px) { .stats-grid { grid-template-columns:repeat(2,1fr); } }

.stat-cell { padding:28px 24px; border-left:1px solid var(--border-l); }

.stat-value {
  font-family:'AsgardFitX','Onest',sans-serif; font-size:36px; font-weight:700;
  background:var(--gradient); -webkit-background-clip:text; -webkit-text-fill-color:transparent;
  background-clip:text; text-transform:uppercase; line-height:1;
}
.stat-label { font-size:16px; color:var(--text-body); margin-top:8px; line-height:1.4; }
```

### Фактоиды с вертикальной чертой (внутри тёмных/градиентных карточек)

```html
<div class="net-facts">
  <div class="net-fact">
    <span class="net-fact-val">128</span>
    <span class="net-fact-lbl">франшиз в сети</span>
  </div>
</div>
```

```css
.net-facts { display:flex; flex-direction:column; gap:16px; margin-top:20px; }
.net-fact { border-left:2px solid rgba(255,255,255,.3); padding:4px 0 4px 16px; }
.net-fact-val {
  display:block; font-family:'AsgardFitX','Onest',sans-serif;
  font-size:36px; font-weight:700; color:#fff; text-transform:uppercase; line-height:1;
}
.net-fact-lbl { display:block; font-size:15px; color:rgba(255,255,255,.6); margin-top:6px; }
```

### Метрики в герой-полоске (hero-meta)

```html
<div class="hero-meta">
  <div class="hero-meta-item">
    <strong>×7,6</strong>рост выручки за 4 года
  </div>
</div>
```

```css
.hero-meta-item { flex:1; padding:0 32px; font-size:14px; color:rgba(255,255,255,.8); position:relative; }
.hero-meta-item::before { content:''; position:absolute; left:0; top:4px; bottom:4px; width:1px; background:rgba(255,255,255,.5); }
.hero-meta-item strong { display:block; font-family:'AsgardFitX','Onest',sans-serif; font-size:20px; font-weight:700; color:#fff; text-transform:uppercase; line-height:1.1; margin-bottom:4px; }
```

---

## 9. Числа с градиентным текстом

Применяется везде, где крупная цифра/заголовок должна быть окрашена в градиент (на светлом фоне).

```css
.gradient-text {
  background:var(--gradient);
  -webkit-background-clip:text;
  -webkit-text-fill-color:transparent;
  background-clip:text;
}
```

Пример: заголовки карточек в блоке «Растущие рынки».

---

## 10. Градиентные акцент-блоки

Используются внутри секций для выделения ключевого контента.

```html
<div class="zorg-block">
  <span class="zorg-eyebrow">Подзаголовок метка</span>
  <h3>Заголовок блока</h3>
  <!-- метрики -->
  <div class="zorg-metric">
    <div class="zorg-val">6 023</div>
    <div class="zorg-lbl">регистраций в тесте</div>
  </div>
</div>
```

```css
.zorg-block {
  background:var(--gradient); border-radius:28px;
  padding:28px; position:relative; overflow:hidden;
}
/* Текстуры фона — опционально */
.zorg-block::before { content:''; position:absolute; inset:0; background:url('...pattern...'); }
.zorg-eyebrow { font-family:'Tiny5',monospace; font-size:13px; letter-spacing:.18em; text-transform:uppercase; color:rgba(255,255,255,.7); display:block; margin-bottom:12px; }
.zorg-block h3 { color:#fff; margin-bottom:20px; }
.zorg-metric { display:flex; align-items:baseline; gap:12px; margin-bottom:14px; }
.zorg-val { font-family:'AsgardFitX','Onest',sans-serif; font-size:32px; font-weight:700; color:#fff; text-transform:uppercase; }
.zorg-lbl { font-size:16px; color:rgba(255,255,255,.75); }
```

---

## 11. Запреты — НЕЛЬЗЯ делать никогда

### Телефон в кнопках секций — ЗАПРЕЩЕНО
Номер телефона может появляться **только** в двух местах:
1. В хедере (как текстовая ссылка `<a href="tel:...">`)
2. В футере (как текстовая ссылка)

Кнопки `.btn` с `href="tel:..."` или текстом номера телефона в любых секциях лендинга — **недопустимы**.

```html
<!-- ❌ НЕЛЬЗЯ — кнопка с телефоном в секции -->
<a href="tel:+78001234567" class="btn btn-outline">+7 (800) 123-45-67</a>

<!-- ✅ МОЖНО — только в хедере или футере, только как текстовая ссылка -->
<a href="tel:+78001234567" class="footer-phone">+7 (800) 123-45-67</a>
```

### icon-wrap — только иконки, никогда текст
`.icon-wrap` — контейнер исключительно для SVG-иконок. Текст, цифры, аббревиатуры (`МЕТ`, `ВАУ`, `85%`) внутри `.icon-wrap` — **запрещены**.

Если нужно отобразить цифру или метрику рядом с заголовком — используй блок фактоида (см. раздел 8), а не icon-wrap.

```html
<!-- ❌ НЕЛЬЗЯ — текст внутри icon-wrap -->
<div class="icon-wrap">85%</div>
<div class="icon-wrap" style="font-size:10px">МЕТ</div>

<!-- ✅ ПРАВИЛЬНО — SVG-иконка внутри icon-wrap -->
<div class="icon-wrap">
  <svg width="26" height="26">...</svg>
</div>

<!-- ✅ ПРАВИЛЬНО — цифра как фактоид рядом с карточкой, не в icon-wrap -->
<div class="stat-value">85%</div>
<div class="stat-label">вовлечённость детей</div>
```

### Блок с метриками (фактоиды) вместо icon-wrap + текст
Если содержание блока — это числовые данные или ключевые факты, используй сетку фактоидов, а не карточки с иконками:

```html
<div class="facts-grid">
  <div class="fact-item fade-up">
    <div class="fact-val gradient-text">85%</div>
    <div class="fact-lbl">рост вовлечённости детей на уроке</div>
  </div>
  <div class="fact-item fade-up">
    <div class="fact-val gradient-text">70%</div>
    <div class="fact-lbl">улучшение понимания материала</div>
  </div>
</div>
```

```css
.facts-grid { display:grid; grid-template-columns:repeat(3,1fr); gap:20px; }
@media(max-width:700px){ .facts-grid { grid-template-columns:repeat(2,1fr); } }
.fact-item { padding:28px 24px; border-left:1px solid var(--border-l); }
.fact-val {
  font-family:'AsgardFitX','Onest',sans-serif; font-size:48px; font-weight:700;
  text-transform:uppercase; line-height:1;
  background:var(--gradient); -webkit-background-clip:text; -webkit-text-fill-color:transparent; background-clip:text;
}
.fact-lbl { font-size:16px; color:var(--text-body); margin-top:8px; line-height:1.4; }
/* На тёмном фоне */
.section--dark .fact-item { border-left-color:rgba(255,255,255,.2); }
.section--dark .fact-val { -webkit-text-fill-color:#fff; background:none; }
.section--dark .fact-lbl { color:rgba(255,255,255,.6); }
```

---

## 11. Анимация появления

```css
.fade-up { opacity:0; transform:translateY(28px); transition:opacity .6s ease, transform .6s ease; }
.fade-up.visible { opacity:1; transform:none; }
/* Задержки для дочерних элементов */
.fade-up:nth-child(2) { transition-delay:.08s }
.fade-up:nth-child(3) { transition-delay:.16s }
.fade-up:nth-child(4) { transition-delay:.24s }
.fade-up:nth-child(5) { transition-delay:.32s }
```

JS (IntersectionObserver):

```js
const io = new IntersectionObserver(entries => {
  entries.forEach(e => { if(e.isIntersecting) e.target.classList.add('visible'); });
}, { threshold:0.1 });
document.querySelectorAll('.fade-up').forEach(el => io.observe(el));
```

---

## 12. Формы

### Инпуты и поля

```css
.field-group { margin-bottom:16px; }
.field-group label { display:block; font-size:16px; font-weight:600; color:var(--text-heading); margin-bottom:6px; }
.field { width:100%; height:48px; padding:0 16px; border:1.5px solid var(--border-l); border-radius:14px; font-family:'Onest',sans-serif; font-size:15px; color:var(--text-heading); outline:none; transition:border-color .2s; }
.field:focus { border-color:var(--purple); }
textarea.field { height:80px; padding:12px 16px; resize:none; }
select.field { cursor:pointer; }
```

### Toggle-группа (радио-кнопки)

```css
.toggle-group { display:flex; flex-wrap:wrap; gap:8px; margin-top:8px; }
.toggle-btn input { display:none; }
.toggle-btn span { display:inline-flex; align-items:center; height:38px; padding:0 16px; border:1.5px solid var(--border-l); border-radius:20px; font-size:16px; font-weight:500; cursor:pointer; transition:all .2s; color:var(--text-body); }
.toggle-btn input:checked + span { background:var(--bg-dark); color:#fff; border-color:var(--bg-dark); }
```

### Телефон — только цифры

```html
<input type="tel" inputmode="numeric" oninput="this.value = this.value.replace(/[^0-9]/g, '');" ...>
```

### Двухшаговая форма

- **Шаг 1**: Имя, Телефон, Email, Удобный канал, Чекбокс согласия → кнопка «Далее»
- **Шаг 2**: Сумма инвестиций, Предыдущие инвестиции (необязательно), Экспертиза, Аккредитация МВФ, Кэшбэк по НДФЛ → «Отправить»
- Индикатор шага: «Шаг 1 из 2 · ~5 минут» внутри шага 1
- Кнопка «← Назад» + «Шаг 2 из 2» рядом на шаге 2
- Заголовок «Расскажите о себе» на шаге 2 не нужен — индикатор шага достаточен

---

## 13. Блок с формой (CTA-секция)

Блок с формой всегда строится по единой структуре: **левая плашка с контентом + правая белая плашка с формой**, внутри тёмной или градиентной секции.

### Структура

```
[ section--dark или section--gradient ]
  [ apply-grid: 1fr | 1fr ]
    [ apply-info ]          [ apply-form-card ]
    eyebrow                 (нет заголовка)
    h2                      шаг-индикатор
    p (подзаголовок)        поля формы
    ul.apply-perks          кнопка submit
    (иконки + пункты)
```

**Важно:** белая плашка формы (`.apply-form-card`) — **без заголовка**. Только индикатор шага (`Шаг 1 из 2 · ~5 минут`) и поля.

### CSS

```css
.apply-grid {
  display:grid; grid-template-columns:1fr 1fr; gap:32px; align-items:stretch;
}
@media(max-width:900px){ .apply-grid { grid-template-columns:1fr; } }

/* Левая плашка — прозрачная с обводкой */
.apply-info {
  border:1.5px solid rgba(255,255,255,.35); border-radius:28px;
  padding:28px; display:flex; flex-direction:column;
}
.apply-info h2 { color:#fff; margin-bottom:16px; }
.apply-info p  { font-size:16px; color:rgba(255,255,255,.8); margin-bottom:28px; }

/* Список преимуществ в левой плашке */
.apply-perks { list-style:none; display:flex; flex-direction:column; gap:12px; margin-top:auto; }
.apply-perks li {
  font-size:16px; color:rgba(255,255,255,.85);
  display:flex; align-items:flex-start; gap:12px; /* align-items:flex-start — иконка прижата к верху текста */
}
.apply-perks li svg { flex-shrink:0; width:20px; height:20px; color:rgba(255,255,255,.65); margin-top:2px; }

/* Описание под заголовком — НЕ применять к .apply-disclaimer */
.apply-info > p:not(.apply-disclaimer) { font-size:16px; color:rgba(255,255,255,.8); margin-bottom:28px; }

/* Дисклеймер — в левой плашке, прибит к низу, 14px, 50% прозрачность.
   margin-top:auto прижимает его к низу, margin-bottom:0 — никакого отступа снизу.
   ⚠️ Селектор .apply-info>p задаёт margin-bottom:28px — он ДОЛЖЕН содержать :not(.apply-disclaimer),
   иначе дисклеймер получит лишний отступ снизу. */
.apply-disclaimer { font-size:14px; color:rgba(255,255,255,.5); margin-top:auto; margin-bottom:0; padding-top:20px; line-height:1.5; }

/* Правая плашка — белая, без заголовка */
.apply-form-card { background:#fff; border-radius:28px; padding:28px; }

/* apply-form-sub — индикатор шага. Использовать ТОЛЬКО если форма многошаговая.
   Если форма простая (один шаг) — этот элемент не нужен вообще. */
.apply-form-sub  { font-size:16px; color:var(--text-muted); margin-bottom:24px; }
```

### HTML

```html
<section class="section section--dark">
  <div class="container">
    <div class="apply-grid fade-up">

      <!-- Левая плашка: контент -->
      <div class="apply-info">
        <span class="eyebrow">Заявка</span>
        <h2>Заголовок блока</h2>
        <p>Короткое описание — что получит пользователь после отправки.</p>
        <ul class="apply-perks">
          <li>
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none"><!-- иконка --></svg>
            Пункт преимущества
          </li>
          <li>
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none"><!-- иконка --></svg>
            Пункт преимущества
          </li>
        </ul>
        <!-- Дисклеймер: только "оферта + менеджер" — в левой плашке, прибит к низу.
             НЕ путать с чекбоксом согласия — он остаётся в форме справа. -->
        <p class="apply-disclaimer">Информация на сайте не является публичной офертой. Условия уточняйте у менеджера.</p>
      </div>

      <!-- Правая плашка: форма — без заголовка -->
      <div class="apply-form-card">

        <!-- Шаг 1 -->
        <div id="formStep1" class="modal-step active">
          <p class="apply-form-sub">Шаг 1 из 2 · ~5 минут</p>

          <div class="field-group">
            <label>Имя *</label>
            <input class="field" type="text" autocomplete="name" required placeholder="Иван">
          </div>
          <div class="field-group">
            <label>Телефон *</label>
            <input class="field" type="tel" inputmode="numeric"
              oninput="this.value = this.value.replace(/[^0-9]/g, '');"
              required placeholder="+7 (___) ___-__-__">
          </div>
          <div class="field-group">
            <label>Email *</label>
            <input class="field" type="email" autocomplete="email" required placeholder="email@example.com">
          </div>
          <div class="field-group">
            <label>Удобный канал</label>
            <div class="toggle-group">
              <label class="toggle-btn"><input type="radio" name="channel" value="phone" checked><span>Телефон</span></label>
              <label class="toggle-btn"><input type="radio" name="channel" value="telegram"><span>Telegram</span></label>
              <label class="toggle-btn"><input type="radio" name="channel" value="whatsapp"><span>WhatsApp</span></label>
            </div>
          </div>
          <!-- Чекбокс: текст фиксированный, меняется только текст кнопки -->
          <div class="form-check">
            <input type="checkbox" id="consent" checked>
            <label for="consent">Я соглашаюсь на обработку персональных данных в соответствии с <a href="https://altairika.ru/privacy" target="_blank">политикой конфиденциальности</a>.</label>
          </div>
          <button class="btn btn-primary" style="width:100%;justify-content:center" onclick="formNext()">Далее →</button>
        </div>

        <!-- Шаг 2 -->
        <div id="formStep2" class="modal-step">
          <div style="display:flex;align-items:center;gap:12px;margin-bottom:20px">
            <button class="btn btn-outline" style="height:36px;padding:0 16px;font-size:14px;border-radius:14px;flex-shrink:0" onclick="formBack()">← Назад</button>
            <p class="apply-form-sub" style="margin-bottom:0">Шаг 2 из 2</p>
          </div>
          <div class="field-group">
            <label>Сумма инвестиций *</label>
            <select class="field" required>
              <option value="">Выберите диапазон</option>
              <option>до 1 млн ₽</option>
              <option>1–5 млн ₽</option>
              <option>5–10 млн ₽</option>
              <option>10–20 млн ₽</option>
              <option>более 20 млн ₽</option>
            </select>
          </div>
          <div class="field-group">
            <label>Инвестировали ли ранее? (необязательно)</label>
            <textarea class="field" placeholder="Например, венчурные сделки, прямые инвестиции, суммы"></textarea>
          </div>
          <div class="field-group">
            <label>Ваша экспертиза *</label>
            <textarea class="field" required placeholder="EdTech, AI, ритейл..."></textarea>
          </div>
          <div class="field-group">
            <label>Аккредитация в МВФ?</label>
            <div class="toggle-group">
              <label class="toggle-btn"><input type="radio" name="mvf" value="yes"><span>Да</span></label>
              <label class="toggle-btn"><input type="radio" name="mvf" value="no" checked><span>Нет</span></label>
              <label class="toggle-btn"><input type="radio" name="mvf" value="unknown"><span>Не знаю</span></label>
            </div>
          </div>
          <div class="field-group">
            <label>Кэшбэк по НДФЛ?</label>
            <div class="toggle-group">
              <label class="toggle-btn"><input type="radio" name="ndfl" value="yes"><span>Да, интересно</span></label>
              <label class="toggle-btn"><input type="radio" name="ndfl" value="no" checked><span>Нет</span></label>
            </div>
          </div>
            <button class="btn btn-primary" style="width:100%;justify-content:center" onclick="formSubmit()">Отправить заявку →</button>
        </div>

        <!-- Успех -->
        <div id="formSuccess" class="modal-step">
          <h3>Заявка отправлена</h3>
          <p>Мы свяжемся с вами в течение рабочего дня.</p>
        </div>

      </div>
    </div>
    <!-- ❌ НЕТ .apply-disclaimer под сеткой — дисклеймер находится в левой плашке -->
  </div>
</section>
```

### Правила блока формы
- Секция с формой — **всегда `section--gradient`**. Никогда не белая, не сиреневая, не тёмная.
- Белая плашка (`.apply-form-card`) — **никогда не содержит h2 или h3**. Только поля, чекбокс и кнопка.
- Телефонное поле — только цифры: `oninput="this.value = this.value.replace(/[^0-9]/g, '');"`
- Кнопка submit всегда `width:100%`, последний элемент в белой плашке.
- **Если форма простая** (до 4–5 полей) — без шагов, без `apply-form-sub`, просто инпуты.

**Два разных текста — два разных места:**

| Текст | Где | Стиль |
|---|---|---|
| Чекбокс «Я соглашаюсь на обработку персональных данных…» | Белая плашка, перед кнопкой | `.form-check`, всегда в форме |
| «Информация не является публичной офертой. Условия у менеджера.» | Левая плашка, прибит к низу | `.apply-disclaimer`, 14px, 50% opacity |

Эти два текста **никогда не меняются местами**. Чекбокс — в форме. Дисклеймер — в левой плашке.

---

## 13б. Модальные окна

```css
.modal-overlay { position:fixed; inset:0; background:rgba(28,1,52,.8); backdrop-filter:blur(8px); z-index:1000; display:none; align-items:center; justify-content:center; padding:20px; }
.modal-overlay.open { display:flex; }
.modal { background:#fff; border-radius:28px; padding:32px; width:100%; max-width:500px; max-height:90vh; overflow-y:auto; position:relative; }
.modal-close { position:absolute; top:20px; right:20px; width:36px; height:36px; border-radius:50%; background:var(--bg-lavender); border:none; cursor:pointer; font-size:16px; display:flex; align-items:center; justify-content:center; }
```

---

## 14. Хедер

Плавающая пилюля, фиксированная сверху, `backdrop-filter:blur(20px)`.

```css
.site-header { position:fixed; top:16px; left:0; right:0; z-index:900; display:flex; justify-content:center; }
.header-pill {
  display:grid; grid-template-columns:1fr auto 1fr; align-items:center; gap:4px;
  background:rgba(28,1,52,.92); backdrop-filter:blur(20px);
  border:1px solid var(--border-d); border-radius:100px;
  padding:0 8px 0 20px; height:56px;
  width:calc(100% - 40px);
}
```

**Правила хедера — строго:**
- Лого **всегда слева** (первая колонка сетки)
- Пункты меню **всегда по центру** (вторая колонка)
- Кнопки действий **всегда справа** (третья колонка)
- Ширина хедера совпадает с шириной контентных блоков страницы (`width: 100%; max-width` совпадает с контейнером)
- Хедер — **не узкая пилюля по содержимому**, а полная ширина контейнера

На мобильном (≤900px): лого слева, кнопка CTA справа, nav скрыт (бургер при необходимости).

**Полный HTML хедера:**
```html
<header class="site-header" id="top">
  <div class="container">
    <div class="header-pill">
      <!-- Колонка 1: ЛОГО — всегда слева -->
      <div class="header-logo">
        <a href="#top"><!-- SVG логотипа, height="22" --></a>
      </div>
      <!-- Колонка 2: NAV — всегда по центру -->
      <nav class="header-nav">
        <a href="#about">О компании</a>
        <a href="#product">Продукт</a>
        <a href="#traction">Трекшен</a>
        <a href="#invest">Условия</a>
        <a href="#team">Команда</a>
      </nav>
      <!-- Колонка 3: ДЕЙСТВИЯ — всегда справа -->
      <div class="header-actions">
        <button class="btn btn-ghost-light btn-sm" onclick="openModal('login')">Войти</button>
        <button class="btn btn-primary btn-sm" onclick="openModal('apply')">Оставить заявку</button>
      </div>
    </div>
  </div>
</header>
```

```css
/* Хедер обёрнут в .container — ширина совпадает с контентом страницы */
.site-header { position:fixed; top:16px; left:0; right:0; z-index:900; }
.header-pill {
  display:grid; grid-template-columns:1fr auto 1fr; align-items:center; gap:4px;
  background:rgba(28,1,52,.92); backdrop-filter:blur(20px);
  border:1px solid var(--border-d); border-radius:100px;
  padding:0 8px 0 20px; height:56px;
  /* width задаётся через .container, не инлайново */
}
.header-logo { display:flex; align-items:center; }
.header-nav { display:flex; gap:4px; justify-content:center; }
.header-nav a { padding:8px 14px; border-radius:100px; font-size:14px; color:rgba(255,255,255,.7); transition:color .2s, background .2s; text-decoration:none; white-space:nowrap; }
.header-nav a:hover { color:#fff; background:rgba(255,255,255,.08); }
.header-actions { display:flex; gap:8px; justify-content:flex-end; align-items:center; }
.btn-sm { height:38px; padding:0 16px; font-size:14px; }

/* Активный пункт меню */
.header-nav a.active { background:var(--purple); color:#fff; }

@media(max-width:900px){
  .header-nav { display:none; }
  .header-pill { grid-template-columns:auto 1fr auto; padding:0 12px; }
  .header-logo { justify-content:flex-start; }
}
```

### Навигация формируется из контента страницы

Пункты меню — это якорные ссылки на секции страницы. Каждая секция должна иметь `id`. Последний пункт меню всегда «Контакты» → `https://altairika.ru/contacts`.

```html
<nav class="header-nav">
  <a href="#about">О компании</a>
  <a href="#product">Продукт</a>
  <a href="#traction">Трекшен</a>
  <a href="#invest">Условия</a>
  <a href="#team">Команда</a>
  <a href="https://altairika.ru/contacts">Контакты</a>  <!-- всегда последний -->
</nav>
```

### Активный пункт при скролле (JS — обязательно)

```js
window.addEventListener('DOMContentLoaded', () => {
  const secs  = document.querySelectorAll('section[id]');
  const links = document.querySelectorAll('.header-nav a');
  window.addEventListener('scroll', () => {
    let cur = '';
    secs.forEach(s => { if (window.scrollY >= s.offsetTop - 100) cur = s.id; });
    links.forEach(a => a.classList.toggle('active', a.getAttribute('href') === '#' + cur));
  }, { passive: true });
});

---

## 15. Футер

Тёмный фон `var(--bg-dark)`, 3-колоночная сетка.  
Лого: `margin-bottom:16px` (не слипается с описанием).

```css
.footer { background:var(--bg-dark); padding:80px 0 40px; border-top:1px solid var(--border-d); }
.footer-grid { display:grid; grid-template-columns:1.5fr 1fr 1fr; gap:40px; margin-bottom:60px; }
.footer-col-title { font-family:'Tiny5',monospace; font-size:13px; letter-spacing:.15em; text-transform:uppercase; color:rgba(255,255,255,.35); margin-bottom:16px; }
.footer-links a { font-size:14px; color:rgba(255,255,255,.55); transition:color .2s; }
.footer-links a:hover { color:#fff; }

/* Подвал футера: копирайт + политика — под чертой */
.footer-bottom {
  padding-top:32px; border-top:1px solid var(--border-d);
  display:flex; justify-content:space-between; align-items:center;
  font-size:14px; color:rgba(255,255,255,.35);
  flex-wrap:wrap; gap:8px;
}
.footer-bottom a { color:rgba(255,255,255,.35); text-decoration:underline; transition:color .2s; }
.footer-bottom a:hover { color:rgba(255,255,255,.7); }
```

### HTML футера (копирайт + политика)

Второй год в копирайте — динамический через JS. Первый год всегда 2010.

```html
<div class="footer-bottom">
  <span>© АО Альтаирика, 2010–<span id="currentYear"></span></span>
  <a href="https://altairika.ru/privacy" target="_blank">Политика конфиденциальности</a>
</div>
```

```js
document.getElementById('currentYear').textContent = new Date().getFullYear();
```

### Якорные ссылки в футере

Футер дублирует навигацию страницы якорными ссылками. Последняя ссылка — «Контакты» → `https://altairika.ru/contacts`.
```

---

## 16. Лого

Две версии: обе — инлайновый SVG (не img-файл).

| Версия | Применение | Размер |
|---|---|---|
| «Жёлтый с белым» | Хедер, футер (тёмный фон) | h:22px (хедер), h:26px (футер) |
| Монохром | Светлый фон — при необходимости | — |

Цвета вшиты в SVG: «А»-знак = `#FFA502`, wordmark = `#fff`. CSS-фильтры не нужны.

---

## 17. Горизонтальный таймлайн

```html
<div class="tl-h">
  <div class="tl-h-years">
    <span>2010</span><span>2017</span><span>2025+</span>
  </div>
  <div class="tl-h-rail">
    <div class="tl-h-rail-item"><div class="tl-h-dot"></div></div>
    <!-- ×3 -->
  </div>
  <div class="tl-h-cards">
    <div class="tl-card fade-up">
      <div class="icon-wrap"><!-- svg --></div>
      <h3>Период</h3>
      <p>Описание</p>
    </div>
  </div>
</div>
```

Мобильный (≤700px): горизонтальный скролл. Тени не обрезаются — добавлен `padding:20px 4px` на `.tl-h`.

```css
@media(max-width:700px){
  .tl-h { overflow-x:auto; padding:20px 4px 24px; margin:0 -4px; }
  .tl-h-years, .tl-h-rail, .tl-h-cards { grid-template-columns:repeat(3,82vw); width:max-content; }
}
```

---

## 18. Цитаты

```html
<div class="quote-card">
  <p>«Цитата.»</p>
  <div class="quote-author">Имя · Должность · <a href="#">Источник →</a></div>
</div>
```

```css
.quote-card {
  background:#fff; border-left:3px solid var(--purple);
  border-radius:0 28px 28px 0; padding:28px;
  box-shadow:0 2px 12px rgba(90,20,160,.07);
}
.quote-card p { font-style:italic; color:var(--text-body); }
.quote-author { font-size:16px; color:var(--text-muted); margin-top:8px; }
```

---

## 19. Карточки «Сотрудничество» (smart-tag)

Белая карточка с обводкой, h3-заголовок.

```html
<div class="smart-tag">
  <div class="icon-wrap"><!-- svg --></div>
  <strong>Заголовок</strong>
  <span>Описание</span>
</div>
```

```css
.smart-tag { background:#fff; border:1.5px solid var(--border-l); border-radius:28px; padding:28px; display:flex; flex-direction:column; }
.smart-tag strong { font-family:'Onest',sans-serif; font-size:24px; font-weight:700; line-height:1.3; color:var(--text-heading); margin-bottom:8px; display:block; }
@media(max-width:768px){ .smart-tag strong { font-size:18px; } }
.smart-tag span { font-size:16px; color:var(--text-body); }
```

---

## 20. Правила компоновки карточек

1. Карточка всегда `display:flex; flex-direction:column`
2. Описание `p` получает `flex:1` — чтобы занять всё свободное пространство
3. Кнопка/ссылка — последний элемент, `margin-top:20px` (либо `16px` для компактных карточек)
4. Тег/badge (NDA и т.п.) — в `.card-top` справа от иконки, никогда не абсолютно позиционированный вне падингов

---

## 21. Секция-призыв к действию внутри блока

```html
<div class="section-cta fade-up">
  <button class="btn btn-primary" onclick="openModal('apply')">Стать акционером →</button>
</div>
```

```css
.section-cta { margin-top:40px; display:flex; gap:12px; flex-wrap:wrap; }
```

---

## 22. Тени и обводки — правила

| Ситуация | Тень | Обводка |
|---|---|---|
| Белая карточка на **белом** фоне | ❌ | `1.5px solid var(--border-l)` |
| Белая карточка на **сиреневом** фоне | `var(--shadow)` | ❌ |
| Тёмная карточка | ❌ | `1px solid var(--border-d)` |
| Сиреневая карточка (`.card--lavender`) | ❌ | ❌ |

---

## 23. Плавный скролл и якорные ссылки

Добавить в `<html>` или `<body>`:
```css
html { scroll-behavior: smooth; }
```

Все якорные ссылки в меню и на странице используют `href="#section-id"`. У каждой целевой секции должен быть соответствующий `id`:
```html
<section id="about" class="section section--lavender">...</section>
<section id="product" class="section section--white">...</section>
```

Если нужен отступ под фиксированный хедер (56px + 16px отступ = 72px):
```css
[id] { scroll-margin-top: 88px; }
```

---

## 24. Кнопка «Наверх»

Плавающая кнопка в правом нижнем углу. Появляется после прокрутки на 300px, скрывается у самого верха.

```html
<!-- Вставить перед закрывающим </body> -->
<button class="back-to-top" id="backToTop" onclick="window.scrollTo({top:0,behavior:'smooth'})" aria-label="Наверх">
  <svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
    <path d="M12 4L12 20M12 4L6 10M12 4L18 10" stroke="currentColor" stroke-width="2" stroke-linecap="square"/>
  </svg>
</button>
```

```css
.back-to-top {
  position:fixed; bottom:32px; right:32px; z-index:800;
  width:48px; height:48px; border-radius:16px;
  background:var(--bg-dark); border:1px solid var(--border-d);
  color:#fff; cursor:pointer;
  display:flex; align-items:center; justify-content:center;
  opacity:0; pointer-events:none;
  transition:opacity .3s, transform .3s;
}
.back-to-top.visible { opacity:1; pointer-events:auto; }
.back-to-top:hover { transform:translateY(-3px); background:#2D1060; }
@media(max-width:600px){ .back-to-top { bottom:20px; right:16px; } }
```

```js
// В блок <script> в конце страницы
const btt = document.getElementById('backToTop');
window.addEventListener('scroll', () => {
  btt.classList.toggle('visible', window.scrollY > 300);
});
```

---

## 25. Мобильная адаптация — ключевые точки

| Breakpoint | Что меняется |
|---|---|
| ≤1200px | Контейнер: `padding:0 80px` |
| ≤900px | Хедер: бургер-режим. `grid-3` → 2 колонки |
| ≤768px | Секция: `padding:64px 0`. h3: `18px`. Footer: 1 колонка |
| ≤700px | Таймлайн: горизонтальный скролл |
| ≤600px | Все грид → 1 колонка. Hero-meta: flex-wrap |
| ≤500px | stats-grid → 2 колонки |
