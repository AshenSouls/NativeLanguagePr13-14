# Практическая работа № 13-14: Transformers для анализа тональности текста

Проект содержит Notebook с сравнением двух подходов к бинарной классификации отзывов IMDb:

1. Fine-tuning предобученной модели `bert-base-uncased` из библиотеки Hugging Face Transformers.
2. Упрощённая архитектура `SimpleTransformer` на PyTorch с позиционным кодированием, self-attention, Feed-Forward Network и Masked Mean Pooling.

В ноутбуке также сравниваются синусоидальное и обучаемое позиционное кодирование, разное число голов attention, линейный и косинусный планировщики learning rate.

## Файл проекта

- `Pr13-14.ipynb` - основной Jupyter Notebook с загрузкой данных, обучением и графиками.
- `requirements.txt` - зависимости Python.
- `.gitignore` - исключает виртуальное окружение и загружаемые данные.

## Установка

Рекомендуется Python 3.10 или 3.11.

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Для установки поддержки NVIDIA GPU с установленными совместимыми драйверами используйте сборку PyTorch с CUDA, соответствующую вашей системе:

```powershell
pip install torch==2.6.0 --index-url https://download.pytorch.org/whl/cu124
```

Если отдельная установка не требуется, обычный `pip install -r requirements.txt` установит доступную для вашей системы сборку PyTorch.

## Запуск

Запустите Jupyter:

```powershell
jupyter notebook
```

Откройте `Pr13-14.ipynb` и выполните ячейки сверху вниз.

Ноутбук загружает датасет IMDb через Hugging Face. Если сервер недоступен, предусмотрен запасной вариант загрузки архива Stanford напрямую. Нужен доступ в интернет для загрузки датасета и модели `bert-base-uncased`.

## Основные возможности ноутбука

- фиксация seed для воспроизводимости;
- загрузка и сбалансированная выборка датасета IMDb;
- токенизация текста моделью BERT;
- fine-tuning с метриками accuracy, precision, recall и F1;
- собственный encoder-only Transformer;
- эксперименты с позиционными кодировками и attention;
- построение графиков обучения и сравнения результатов.

## Рекомендуемые ресурсы

- Для обучения предобученного BERT и множества экспериментов требуется достаточный объём RAM и видеопамяти.
- На Windows GPU используется автоматически, если доступен совместимый PyTorch с CUDA.
- Без GPU обучение продолжит работу на CPU, но будет заметно медленнее.