# Домашнее задание 5

Чепеньков Артём Игоревич, 23213

- **Предсказатели:** ESMFold v1 и OpenFold (веса OpenFold, monomer).
- **Веб-выравнивание:** jFATCAT-rigid, [RCSB PDB](https://www.rcsb.org/alignment).
- **Исходная последовательность:** 100 аминокислот, [sequence.fasta](input/sequence.fasta).

## Основные материалы

- [report.pdf](report.pdf) — двухстраничный отчёт с параметрами, результатами, рисунками и выводами.
- [ESMFold.ipynb](notebooks/ESMFold.ipynb) и [OpenFold.ipynb](notebooks/OpenFold.ipynb) — выполненные ноутбуки с выходными данными.
- [ESMFold.pdb](results/ESMFold.pdb) и [OpenFold.pdb](results/OpenFold.pdb) — исходные предсказания, полные цепи A.
- [alignment/](alignment/) — вся доступная выдача веб-выравнивания: исходный ZIP с наложенными mmCIF, оба mmCIF, FASTA, матрицы преобразования, полный JSON ответа, запрос, ссылка на результат, журнал действий и снимок Mol*.
- [alignment.pse](results/alignment.pse) — сессия PyMOL с двумя наложенными структурами: `ESMFold_A` (бирюзовый), `OpenFold_A` (оранжевый).
- [overlay.png](results/overlay.png) и [overlay_rotated.png](results/overlay_rotated.png) — два вида того же наложения.
- [confidence_comparison.png](results/confidence_comparison.png) — сравнение pLDDT по остаткам.

На снимке [rcsb_overlay.png](alignment/rcsb_overlay.png) сохранены исходные цвета Mol*: ESMFold — золотистый, OpenFold — синий.

## Итог

Сопоставлены остатки 1–91 в обеих моделях. RMSD = 5,69 Å, TM-score = 0,39, идентичность последовательностей = 100%.

По всем 100 одноимённым Cα при том же преобразовании RMSD = 9,80 Å. Сходство моделей частичное; особенно различается участок 92–100.

Средний pLDDT: ESMFold 65,04; OpenFold 86,14. Более высокая уверенность модели не заменяет сравнение с экспериментальной структурой.

## Ноутбуки и исходные программы

Ноутбуки содержат выполненные ячейки и их выходные данные из Google Colab. Пути `/content/...` и создаваемые кодом промежуточные файлы относятся к облачному сеансу расчёта, а не к каталогам этого репозитория. Ссылки на сохранённые итоговые структуры и отчёт добавлены в начало каждого ноутбука.

Параметры варианта сохранены в [variant.json](input/variant.json).

- [Исходный ноутбук ESMFold](https://github.com/sokrypton/ColabFold/blob/main/ESMFold.ipynb).
- [Исходный ноутбук OpenFold](https://github.com/aqlaboratory/openfold/blob/main/notebooks/OpenFold.ipynb).

Ссылки на временно загруженные на RCSB файлы могут истечь. Локальные исходные и наложенные координаты, матрицы и полный ответ сохранены.
