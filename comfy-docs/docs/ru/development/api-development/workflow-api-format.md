---
url: https://docs.comfy.org/ru/development/api-development/workflow-api-format/
title: \u0424\u043e\u0440\u043c\u0430\u0442 API \u0440\u0430\u0431\u043e\u0447\u0435\u0433\u043e \u043f\u0440\u043e\u0446\u0435\u0441\u0441\u0430 ComfyUI: \u044d\u043a\u0441\u043f\u043e\u0440\u0442 JSON \u0434\u043b\u044f \u043e\u0442\u043f\u0440\u0430\u0432\u043a\u0438 \u0447\u0435\u0440\u0435\u0437 API - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:27.669170+00:00
---

# Формат API рабочего процесса ComfyUI: экспорт JSON для отправки через API - ComfyUI

> Source: https://docs.comfy.org/ru/development/api-development/workflow-api-format/

## На этой странице

Наверх

  * Формат сохранения и формат API
  * Как экспортировать
  * Преобразование форматов
  * Связанные страницы



Запуск рабочих процессов

# Формат API рабочего процесса ComfyUI: экспорт JSON для отправки через API

Копировать страницуКопировать страницу

Формат JSON, который принимает API ComfyUI: чем он отличается от сохранённого рабочего процесса, какие данные интерфейса теряются и как его экспортировать.

Копировать страницуКопировать страницу

Рабочие процессы ComfyUI представляют собой JSON-объекты, которые описывают граф узлов. При программном вызове ComfyUI, будь то через Cloud API или при запуске собственного сервера, рабочий процесс необходимо отправить в **формате API** , который представляет собой специализированную структуру JSON и отличается от обычного формата сохранения, используемого в браузере. На этой странице объясняются различия и описывается, как правильно экспортировать ваши рабочие процессы.

* * *

## Формат сохранения и формат API

ComfyUI фронтенд (интерфейс) может сохранять рабочие процессы в двух форматах:

| Формат сохранения| Формат API  
---|---|---  
**Меню File**| `File → Save` или `Ctrl+S`| `File → Export Workflow (API)`  
**Расширение файла**| `.json`| `.json`  
**Ключи узлов**|  Названия или метки узлов| Числовые ID узлов  
**Значения виджетов**|  Включено| Включено  
**Данные положения и компоновки**|  Включено (x, y, width)| **Не включено**  
**Цвета и группы**|  Включено| **Не включено**  
**Использование**|  Повторное открытие во фронтенде| Отправка через API  
**Можно загрузить в интерфейсе**|  Да| Да, но без компоновки  
  
Ключевая разница: **формат API не содержит метаданные интерфейса** (положение, цвета, группы, размеры узлов), которые нужны только для визуального редактирования во фронтенде. Благодаря этому JSON остаётся меньше и чище для программного использования.

* * *

## Как экспортировать

Откройте рабочий процесс в интерфейсе ComfyUI, затем перейдите в `File → Export Workflow (API)`:

![Сохранение рабочего процесса в формате API](https://mintcdn.com/dripart/ozpqEvCuCvE4rrKe/images/development/export_workflow_api_format.png?fit=max&auto=format&n=ozpqEvCuCvE4rrKe&q=85&s=8a8d872f29df9d6a39326899c06714ed)

Экспорт рабочего процесса в формате API из интерфейса ComfyUI

Будет скачан файл `.json`, содержащий только данные, относящиеся к API:
    
    
    {
      "3": {
        "inputs": {
          "seed": 156680208700286,
          "steps": 20,
          "cfg": 8,
          "sampler_name": "euler",
          "scheduler": "normal",
          "denoise": 1,
          "model": [
            "4",
            0
          ],
          "positive": [
            "6",
            0
          ],
          "negative": [
            "7",
            0
          ],
          "latent_image": [
            "5",
            0
          ]
        },
        "class_type": "KSampler",
        "_meta": {
          "title": "KSampler"
        }
      },
      "4": {
        "inputs": {
          "ckpt_name": "v1-5-pruned-emaonly-fp16.safetensors"
        },
        "class_type": "CheckpointLoaderSimple",
        "_meta": {
          "title": "Load Checkpoint"
        }
      },
      "5": {
        "inputs": {
          "width": 512,
          "height": 512,
          "batch_size": 1
        },
        "class_type": "EmptyLatentImage",
        "_meta": {
          "title": "Empty Latent Image"
        }
      },
      "6": {
        "inputs": {
          "text": "beautiful scenery nature glass bottle landscape, , purple galaxy bottle,",
          "clip": [
            "4",
            1
          ]
        },
        "class_type": "CLIPTextEncode",
        "_meta": {
          "title": "CLIP Text Encode (Prompt)"
        }
      },
      "7": {
        "inputs": {
          "text": "text, watermark",
          "clip": [
            "4",
            1
          ]
        },
        "class_type": "CLIPTextEncode",
        "_meta": {
          "title": "CLIP Text Encode (Prompt)"
        }
      },
      "8": {
        "inputs": {
          "samples": [
            "3",
            0
          ],
          "vae": [
            "4",
            2
          ]
        },
        "class_type": "VAEDecode",
        "_meta": {
          "title": "VAE Decode"
        }
      },
      "9": {
        "inputs": {
          "filename_prefix": "ComfyUI",
          "images": [
            "8",
            0
          ]
        },
        "class_type": "SaveImage",
        "_meta": {
          "title": "Save Image"
        }
      }
    }
    

* * *

## Преобразование форматов

Если у вас есть рабочий процесс в формате сохранения и его нужно перевести в формат API, проще всего сделать так:

  1. Откройте файл `.json` через `File → Load` во фронтенде.
  2. Экспортируйте его через `File → Export Workflow (API)`.



* * *

## Связанные страницы

  * [Запуск рабочих процессов](https://docs.comfy.org/ru/development/run-workflows/overview): сравните варианты API и развёртывания
  * [Обзор Cloud API](https://docs.comfy.org/ru/development/cloud/overview): отправка рабочих процессов в формате API в Comfy Cloud
  * [Примеры API](https://docs.comfy.org/ru/development/comfyui-server/api-examples): посмотрите рабочие процессы в формате API в действии
  * [Получение API-ключа](https://docs.comfy.org/ru/development/api-development/getting-an-api-key): обязательно для Cloud API и партнёрских узлов



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/api-development/workflow-api-format.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/api-development/workflow-api-format)

[API-прокси](https://docs.comfy.org/ru/development/comfyui-server/api-proxy)[Метаданные рабочего процесса](https://docs.comfy.org/ru/development/api-development/workflow-metadata)
