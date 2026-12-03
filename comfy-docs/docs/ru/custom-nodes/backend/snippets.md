---
url: https://docs.comfy.org/ru/custom-nodes/backend/snippets/
title: \u0424\u0440\u0430\u0433\u043c\u0435\u043d\u0442\u044b \u043a\u043e\u0434\u0430 Python \u0434\u043b\u044f \u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u0435\u043b\u044c\u0441\u043a\u0438\u0445 \u0443\u0437\u043b\u043e\u0432 ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:24.736066+00:00
---

# Фрагменты кода Python для пользовательских узлов ComfyUI - ComfyUI

> Source: https://docs.comfy.org/ru/custom-nodes/backend/snippets/

## На этой странице

Наверх

  * Изображения и маски
    * Загрузить изображение
    * Сохранить пакет изображений
    * Инвертировать маску
    * Преобразовать маску к форме изображения
    * Использование масок как слоёв прозрачности
  * Шум
    * Создание вариаций шума



Python (бэкенд)

# Фрагменты кода Python для пользовательских узлов ComfyUI

Копировать страницуКопировать страницу

Разобранные примеры кода для пользовательских узлов ComfyUI: загрузка и сохранение изображений, инверсия масок, маски как слой прозрачности и шум.

Копировать страницуКопировать страницу

Растущая коллекция фрагментов примера кода…

## Изображения и маски

### Загрузить изображение

Загружает изображение в пакет размером 1 (по исходному коду `LoadImage` в `nodes.py`)
    
    
    i = Image.open(image_path)
    i = ImageOps.exif_transpose(i)
    if i.mode == 'I':
        i = i.point(lambda i: i * (1 / 255))
    image = i.convert("RGB")
    image = np.array(image).astype(np.float32) / 255.0
    image = torch.from_numpy(image)[None,]
    

### Сохранить пакет изображений

Сохраняет пакет изображений (по исходному коду `SaveImage` в `nodes.py`)
    
    
    for (batch_number, image) in enumerate(images):
        i = 255. * image.cpu().numpy()
        img = Image.fromarray(np.clip(i, 0, 255).astype(np.uint8))
        filepath = # некоторый путь, учитывающий номер батча
        img.save(filepath)
    

### Инвертировать маску

Инвертировать маску несложно. Маски нормализованы к диапазону [0,1]:
    
    
    mask = 1.0 - mask
    

### Преобразовать маску к форме изображения
    
    
    # We want [B,H,W,C] with C = 1
    if len(mask.shape)==2: # we have [H,W], so insert B and C as dimension 1
        mask = mask[None,:,:,None]
    elif len(mask.shape)==3 and mask.shape[2]==1: # we have [H,W,C]
        mask = mask[None,:,:,:]
    elif len(mask.shape)==3:                      # we have [B,H,W]
        mask = mask[:,:,:,None]
    

### Использование масок как слоёв прозрачности

В задачах вроде inpainting или сегментации значения MASK в итоге округляются до ближайшего целого, то есть становятся бинарными: 0 обозначает области, которые нужно игнорировать, а 1 — области, на которые нужно воздействовать. Однако это происходит только когда MASK передаётся таким узлам. Благодаря этой гибкости MASK можно использовать как слой прозрачности, как в цифровой фотографии:
    
    
    # возвращаем маску к исходному слою прозрачности
    mask = 1.0 - mask
    
    # добавляем размерность `C` (каналы)
    mask = mask.unsqueeze(-1)
    
    # конкатенация («cat») по размерности `C`
    rgba_image = torch.cat((rgb_image, mask), dim=-1)
    

## Шум

### Создание вариаций шума

Вот пример создания объекта шума, который смешивает шум из двух источников. Так можно получать небольшие вариации шума, меняя `weight2`.
    
    
    class Noise_MixedNoise:
        def __init__(self, nosie1, noise2, weight2):
            self.noise1  = noise1
            self.noise2  = noise2
            self.weight2 = weight2
    
        @property
        def seed(self): return self.noise1.seed
    
        def generate_noise(self, input_latent:torch.Tensor) -> torch.Tensor:
            noise1 = self.noise1.generate_noise(input_latent)
            noise2 = self.noise2.generate_noise(input_latent)
            return noise1 * (1.0-self.weight2) + noise2 * (self.weight2)
    

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/custom-nodes/backend/snippets.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/custom-nodes/backend/snippets)

[Тензоры](https://docs.comfy.org/ru/custom-nodes/backend/tensors)[Модель выполнения](https://docs.comfy.org/ru/development/comfyui-server/execution_model_inversion_guide)
