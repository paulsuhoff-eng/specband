# СПЕЦИИ — лендинг кавер-группы

Одностраничный сайт кавер-группы «СПЕЦИИ» (Екатеринбург). Статическая сборка
Next.js, правится локально, публикуется через GitHub на tatnet.

Этот файл — точка входа для новой сессии. Читай его целиком перед первой правкой:
здесь есть всё, что нельзя вывести из кода (откуда проект, как публикуется, что
ломать нельзя).

## Что это и где живёт

- **Прод:** https://specband.tatnet.app/
- **Репозиторий:** https://github.com/paulsuhoff-eng/specband, ветка `main`
- **Локальная папка:** `H:\OPENCODE fprojects\SPC site`
- **Цепочка публикации:** правка → `git commit` → `git push` → GitHub → tatnet
  пересобирает статику (~2–3 минуты) → прод
- **Происхождение:** сайт собран в SourceCraft (Яндекс) по шаблону VibeCraft.
  Яндекс начал брать деньги за правки, поэтому проект выгружен сюда и правится
  локально. Наследие платформы (`.vibecraft/`, `.sourcecraft/`, мост инспектора)
  вычищено 08.12.2026 — см. раздел «Что уже сделано».

## Стек

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, shadcn/ui,
lucide-react (иконки), sonner (тосты), tw-animate-css. Тема тёмная: фон
`#1a110b`, акцент золотой `#f1c35f` — переменные в `app/globals.css`.

## Жёсткие ограничения

- `next.config.ts` держит `output: "export"`. Сайт — только статика: никаких
  API-роутов, баз данных, серверных экшенов, авторизации, вебхуков, фоновых
  задач. tatnet раздаёт готовые файлы из `out/`.
- **Docker на машине не установлен**, и docker-файлы из шаблона SourceCraft
  удалены. Всё делается через `npm` (дев-сервер, сборка, проверки).
- `next/image` работает с `images.unoptimized: true`: файлы отдаются как есть,
  поэтому вес и размеры картинок — ручная работа (см. раздел «Картинки»).
- Не удалять и не ломать:
  - Яндекс.Метрику `99692500` (счётчик + `webvisor`) и строку про cookie в
    подвале — это аналитика сайта;
  - `verification` (Яндекс `ff36cbfc6c572c34`, Google) в `app/layout.tsx` —
    без них слетит подтверждение прав в поисковиках;
  - `public/sitemap.xml` (`https://specband.tatnet.app/`);
  - `app/api/health/route.ts` — статический артефакт, отдаётся как файл.

## Команды (все — на хосте, из папки проекта)

| Задача                  | Команда                                                     |
| ----------------------- | ----------------------------------------------------------- |
| Установить зависимости  | `npm install`                                               |
| Дев-сервер              | `npm run dev` (порт 8080)                                   |
| Проверки (ESLint + tsc) | `npm run check`                                             |
| Сборка статики          | `npm run build` → `out/`                                    |
| Форматирование          | `npm run format` (меняет файлы)                             |
| Опубликовать            | `git add -A && git commit -m "..." && git push origin main` |

Дев-сервер на время работы обычно висит на http://localhost:8080.

## Структура проекта

| Путь                 | Что внутри                                                                                                          | Когда трогать                     |
| -------------------- | ------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| `app/page.tsx`       | сборка секций главной: hero, «О группе», «Где играем», финальный блок                                               | тексты и порядок секций           |
| `app/layout.tsx`     | `appName`, `navLinks`, metadata, Метрика, шапка, подвал                                                             | меню, SEO, аналитика              |
| `app/globals.css`    | палитра, шрифт Bicubik, утилиты `card-hover`, `pattern-grid-dark`, `text-glow-soft`, `portrait-zoom`, `event-photo` | цвета, тени, эффекты              |
| `lib/data.ts`        | **весь контент**: контакты, фронтмены, преимущества, площадки, галерея, видео, репертуар                            | 90% правок контента               |
| `components/*.tsx`   | секции: `repertoire`, `gallery`, `video-card`, `frontmen`, `contact`, `mobile-menu`                                 | разметка конкретной секции        |
| `components/ui/*`    | примитивы shadcn (сейчас только `card` и `sonner`)                                                                  | только при добавлении UI-элемента |
| `public/assets/`     | фото и фоны (WebP)                                                                                                  | замена фотографий                 |
| `public/fonts/`      | Bicubik (woff2/woff/ttf)                                                                                            | фирменный шрифт                   |
| `public/sitemap.xml` | карта сайта для поисковиков                                                                                         | смена домена                      |

Якоря навигации: `#about`, `#repertoire`, `#riders`, `#gallery`, `#contacts` —
все существуют в разметке, при переименовании секции правь `navLinks`.

## Где править контент

| Что                                         | Где                                                                    |
| ------------------------------------------- | ---------------------------------------------------------------------- |
| Телефон, Telegram, MAX, Instagram, VK       | `lib/data.ts` → `contactPhones`, `contactMessengers`, `contactSocials` |
| Фронтмены (фото, имя, роль, описание)       | `lib/data.ts` → `frontmen`                                             |
| Блок «Почему СПЕЦИИ»                        | `lib/data.ts` → `advantages` (иконка — компонент из lucide)            |
| «Где играем» (4 карточки с фото)            | `lib/data.ts` → `eventTypes` (+ `width`/`height` фото)                 |
| Фото галереи                                | `lib/data.ts` → `galleryPhotos` (`src`, `alt`, `aspectRatio`)          |
| Видео (обложка, VK-embed, вертикальное/нет) | `lib/data.ts` → `galleryVideos`                                        |
| Ссылки на репертуар и райдеры               | `lib/data.ts` → `repertoireLinks` (Яндекс.Диск)                        |
| Заголовки и тексты секций                   | `app/page.tsx`, `components/*`                                         |
| Title/description сайта                     | `app/layout.tsx` → `metadata`                                          |

Правило: данные — в `lib/data.ts`, разметка — в компонентах. Не хардкодить
контент в JSX, если он уже живёт в data.

## Картинки

Все фото — WebP q95 (ffmpeg `libwebp`), размеры подобраны под реальный показ с
запасом ×2 под retina. Логотип — lossless WebP с альфой.

| Файл                                                | Ширина / длинная сторона |
| --------------------------------------------------- | ------------------------ |
| `spec-stage-bg.webp`, `spec-stage-bg-2.webp` (фоны) | 2560                     |
| `events/*.webp` (карточки «Где играем»)             | 1200                     |
| `gallery/gallery-*.webp`                            | 1800 по длинной стороне  |
| `gallery/video-cover-1..3,8.webp`                   | 800 (16:9)               |
| `gallery/video-cover-4..7.webp`                     | 405 (9:16)               |
| `frontmen/polina.webp`                              | 1104                     |
| `spec-logo.webp`                                    | 1600, lossless, с альфой |

Конвертация (ffmpeg лежит в `H:\OPENCODE fprojects\tools\ffmpeg\ffmpeg-9.0.2-essentials_build\bin\`):

```powershell
& $ff -i photo.jpg -vf "scale=1200:-2:flags=lanczos" -c:v libwebp `
  -quality 95 -compression_level 6 -preset photo -pix_fmt yuv420p photo.webp
# логотип с прозрачностью:
& $ff -i logo.png -vf "scale=1600:-2:flags=lanczos" -c:v libwebp `
  -lossless 1 -quality 100 logo.webp
```

Правила:

- После замены фото обнови `width`/`height` (в `eventTypes`) и `aspectRatio`
  (в `galleryPhotos`) — от них зависит пропорции в `next/image`.
- Галерею не уменьшать ниже 1800 px по длинной стороне: лайтбокс показывает
  файл целиком (`max-w-4xl`, `80vh`), мельче — будет мылить.
- `frontmen/ruslan.jpg` намеренно оставлен JPEG: исходник 82 КБ, после
  перекодирования в WebP становится больше. Не «оптимизировать».
- `public/` уходит на прод целиком, мастеров там держать не нужно: оригиналы
  лежат в git-истории (коммит `5fdbf2c`), достаются через
  `git show 5fdbf2c:public/assets/<файл> > <файл>`.

## Проверка и публикация

1. `npm run check` — ESLint и TypeScript должны быть чистыми.
2. `npm run build` — должен появиться `out/`.
3. Посмотреть глазами на http://localhost:8080 (особенно мобильную ширину).
4. `git add -A && git commit -m "..."` и `git push origin main`.
5. Через ~3 минуты проверить прод: `Invoke-WebRequest https://specband.tatnet.app/`
   и убедиться, что в HTML появились ожидаемые изменения.

Откат: `git revert <commit> && git push origin main` — вернёт предыдущее
состояние и передеплоит.

## Подводные камни

- **Деплой не мгновенный.** После пуша tatnet 2–3 минуты отдаёт старую версию;
  HTML идёт с `Cache-Control: no-cache`, так что обновление видно сразу, как
  только сборка доехала.
- **`next/image` требует `width`/`height`**, иначе падает сборка. Плюс
  `images.unoptimized: true` — ресайза на сервере нет.
- **`git config core.autocrlf`** на этой машине включён: git ругается
  предупреждениями про LF → CRLF, это нормально и не портит файлы.
- **Мастера фото лежат вне репозитория**:
  `H:\OPENCODE fprojects\_archive\specband-masters\` — полные исходники в
  разрешении до 7517 px и таблица соответствия файлам сайта. Не удалять: это
  единственные оригиналы в удобном виде (дубль есть в git-истории, но достаётся
  через `git show`).
- **Шрифт Bicubik** подключён через `@font-face` в `globals.css`, а основной
  текст — Geist из `next/font`. Не удалять `public/fonts`, иначе пропадёт
  фирменная типографика.
- **Одна страница.** Новые страницы потребуют `generateStaticParams` и
  отдельного маршрута — статический экспорт это поддерживает, но для лендинга
  не нужно.

## Что уже сделано

- **2026-12-03 — переезд на локальную работу.**
  - Поставлены зависимости, проверено, что проект собирается без SourceCraft и
    Docker (`npm run build` → `out/`).
  - Подключён GitHub (`git init` + `origin`), ветка `main` синхронизирована.
  - Обнаружено, что локальная копия была **старше** GitHub: в ней не хватало
    Метрики, verification-метатегов, cookie-строки и `public/sitemap.xml`.
    Всё восстановлено из `origin/main` — папка стала 1:1 с продом.
- **2026-12-04 — оптимизация картинок.**
  - Все фото переведены в WebP q95 и уменьшены под реальный показ:
    **40,6 МБ → 6,0 МБ** (вес `public/`), `out/` 40,8 МБ → 7,1 МБ.
  - Логотип — lossless WebP с альфой, 175 КБ → 15 КБ.
  - Качество проверено по SSIM против оригиналов: 0,988–0,997 (визуально
    неотличимо), логотип — пиксель в пиксель.
  - `ruslan.jpg` оставлен как есть (перекодирование давало файл толще).
  - Задеплоено и проверено на проде: 47 ссылок на `.webp`, все отдаются 200
    с `Content-Type: image/webp`.
- **2026-12-04 — эта инструкция** (`AGENTS.md` + `README.md`).
- **2026-12-08 — чистка наследия SourceCraft.**
  - Удалено из репозитория: `.vibecraft/` (53 МБ исходников и заметок),
    `.sourcecraft/`, `Dockerfile.dev`, `docker-compose.yml`, `.dockerignore`.
  - Удалён мост предпросмотра SourceCraft: `lib/bridge/`,
    `components/bridge-provider.tsx`, `components/inspector-overlay.tsx`
    (он слушал `postMessage` редактора и на проде делал ничего).
  - Удалены неиспользуемые примитивы shadcn (`badge`, `button`, `input`,
    `textarea`, `separator`), `scripts/` (`check-backlog.ts`,
    `gen-gallery-images.mjs`), docker/backlog-скрипты из `package.json`,
    зависимости `@base-ui/react`, `class-variance-authority`, `js-yaml`,
    `tsx`.
  - Удалены agent-скиллы, завязанные на платформу: `asset-workflow`
    (ходил в `.vibecraft/assets`) и `pwa` (PWA на сайте нет).
  - `package.json` переименован в `specband-site`, `npm run dev` теперь на
    порту 8080.
  - Мастера фото перед удалением скопированы в
    `H:\OPENCODE fprojects\_archive\specband-masters\` (вне git) вместе с
    таблицей соответствия.
  - Сборка и проверки после чистки — зелёные.

## Идеи на будущее (не сделано)

- Скрипт `npm run images` для конвертации новых фото одной командой (правила
  размеров — в разделе «Картинки»).
- `<link rel="preload">` для фона hero (LCP) вместо `priority` у `next/image`.
- Микроразметка `LocalBusiness`/`MusicGroup` + OG-картинка для соцсетей.
