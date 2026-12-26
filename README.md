# spc-style

Общий академический LaTeX-стиль графиков для всех репозиториев воркспейса
`spc`. Единственная точка настройки внешнего вида графиков: serif-шрифт и
математика Computer Modern, сдержанная палитра, семантические роли цвета.

Канонический источник — `SPC/spc-core/src/spc_core/style.py`. Здесь хранится
копия, чтобы репозитории могли пользоваться стилем без установки пакета
`spc-core`. При изменении стиля сначала правьте канонический файл, затем
синхронизируйте копию:

```bash
cp SPC/spc-core/src/spc_core/style.py spc/spc-style/spc_style/style.py
```

## Состав

```text
spc-style/
├── README.md
├── spc_style/
│   ├── __init__.py     # реэкспорт публичного API
│   └── style.py        # копия spc_core/style.py
└── docs/
    └── 08 Стиль графиков (LaTeX).md
```

## Подключение

Без установки пакета — добавьте `spc-style` в `PYTHONPATH`:

```bash
PYTHONPATH=/home/nebolsinvasili/repo/spc/spc-style python3 -c \
  "from spc_style import apply_minimal_latex_style; print('ok')"
```

В коде:

```python
from spc_style import (
    apply_minimal_latex_style,
    hline,
    ACCENT,
    ALERT,
    LIMIT,
    CENTER,
)

apply_minimal_latex_style()
fig, ax = plt.subplots()
hline(ax, 0, "center", label="CL")
hline(ax, a, "limit", label=f"UCL = {a}")
```

## Публичный API

- `apply_minimal_latex_style(usetex=True, font_serif=None, figsize=(10, 5))` —
  применить стиль к глобальным `rcParams` matplotlib.
- `hline(ax, y, role, ...)` — горизонтальная линия в семантической роли.
- `math_text(text)` — обернуть текст в math-режим.
- `annotate_values(ax, x, y, ...)` — подписи значений в едином стиле.
- `data_legend(ax, lines, ...)` — блок данных в стиле легенды.
- `despine(ax, ...)` — убрать верхнюю и правую рамки.

Цветовые роли: `INK`, `ACCENT`, `ALERT`, `VIOLATION`, `CENTER`, `LIMIT`,
`WARNING`, `ZONE_LINE`, `ZONE_FILL`, `GRID`; палитра серий — `PALETTE`;
стили ролей — `ROLE_STYLES`; размеры маркеров — `DATA_MARKER_SIZE`,
`SIGNAL_MARKER_SIZE`.

## Требования к LaTeX

По умолчанию `usetex=True`: подписи, включая кириллицу, набирает внешний
LaTeX (Computer Modern, `T2A`, `utf8`, `babel russian`, `amsmath`). Если TeX
в системе недоступен, вызовите `apply_minimal_latex_style(usetex=False)` —
тогда используется mathtext, а кириллица рендерится через DejaVu Serif.

## Ограничения

Это копия, а не единый источник правды. Расхождение с
`spc-core/src/spc_core/style.py` означает, что копию забыли синхронизировать.
