---
раздел: "—"
страницы: "—"
файл: "spc/spc-style/spc_style/style.py"
тип: инфраструктура
---

# Стиль графиков (LaTeX)

Общий академический стиль для всех репозиториев воркспейса `spc`.
Канонический источник — `spc-core/src/spc_core/style.py`.

## Формула

```
apply_minimal_latex_style()
```

## Файл и функции

`spc/spc-style/spc_style/style.py` — копия `spc_core/style.py`.

- `apply_minimal_latex_style` — применение стиля к `rcParams`
- `math_text` — текст в math-режиме
- `hline` — горизонтальная линия в семантической роли
- `annotate_values` — подписи значений
- `data_legend` — блок данных в стиле легенды
- `despine` — минималистичные рамки

## Подключение

```bash
PYTHONPATH=/home/nebolsinvasili/repo/spc/spc-style python3 -c \
  "from spc_style import apply_minimal_latex_style"
```

## Связи

- [Общий стиль](../README.md) — состав, подключение, API.
