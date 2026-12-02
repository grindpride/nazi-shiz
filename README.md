# nazi-shiz

Короткая Slidev-презентация (~15 мин) про Рудольфа Гесса: исторический стендап с чёрным юмором.

## Запуск

```bash
pnpm install
pnpm dev
```

Откроется локальный превьюер Slidev.

## Структура

- `slides.md` — слайды (без speaker notes)
- `public/images/` — локальные фото с Wikimedia Commons
- `public/CREDITS.md` — атрибуция изображений

## Экспорт

```bash
pnpm export   # PDF (нужен playwright)
pnpm build    # статический сайт в dist/
```
