# Anime Faces Generation — DCGAN (PyTorch)

> Генерация аниме-лиц размером 64×64 с помощью глубокой свёрточной генеративно-состязательной сети (**DCGAN**).

---

## О проекте

В ноутбуке реализованы генератор (`ConvTranspose2d`, `BatchNorm2d`) и дискриминатор на **PyTorch** для обучения модели генерации аниме-лиц по вектору шума `z` размером `(100, 1, 1)`.

---

## Ключевые особенности

* Архитектура DCGAN (Generator + Discriminator) на PyTorch.
* Преобразование входного шума `(100, 1, 1)` в цветное изображение `(3, 64, 64)`.
* Визуализация результатов генерации и процесса обучения.

---

## Технологический стек

| Компонент | Технология |
| :--- | :--- |
| Язык | Python 3.x |
| Deep Learning | PyTorch (`torch`, `torch.nn`) |
| Работа с изображениями | torchvision (`ImageFolder`, `transforms`, `make_grid`) |
| Визуализация | Matplotlib |

---

## Структура проекта

```text
anime-faces-dcgan/
├── anime_faces_dcgan.ipynb
└── README.md
```

---

## Автор

| Имя | GitHub | Почта |
| :--- | :--- | :--- |
| **Малахов Александр Александрович** | [@MrSashaassasin](https://github.com/MrSashaassasin) | mrsashaassasin9@gmail.com |
