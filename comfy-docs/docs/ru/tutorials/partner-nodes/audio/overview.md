---
url: https://docs.comfy.org/ru/tutorials/partner-nodes/audio/overview/
title: \u0410\u0443\u0434\u0438\u043e\u043c\u043e\u0434\u0435\u043b\u0438 \u0432 ComfyUI: \u043c\u0443\u0437\u044b\u043a\u0430, \u0437\u0432\u0443\u043a\u043e\u0432\u044b\u0435 \u044d\u0444\u0444\u0435\u043a\u0442\u044b \u0438 \u0440\u0435\u0447\u044c - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:29.820829+00:00
---

# Аудиомодели в ComfyUI: музыка, звуковые эффекты и речь - ComfyUI

> Source: https://docs.comfy.org/ru/tutorials/partner-nodes/audio/overview/

## На этой странице

Наверх

  * Просмотреть аудиомодели
  * Что можно делать с аудиомоделями
  * Выбор модели по задаче
    * Музыка и звуковые дорожки
    * Звуковые эффекты и очистка аудио
  * Все аудиопартнёры



Аудио

# Аудиомодели в ComfyUI: музыка, звуковые эффекты и речь

Копировать страницуКопировать страницу

Сравнение облачных аудиомоделей ComfyUI от ByteDance, Mirelo, Sonilo и VEED: текст в аудио, видео в музыку, звуковые эффекты и очистка аудио.

Копировать страницуКопировать страницу

Партнёрские узлы ComfyUI дают доступ к облачным моделям генерации аудио от таких провайдеров, как ByteDance, Mirelo, Sonilo и VEED, поэтому вы можете генерировать музыку, речь и звуковые эффекты без локального GPU. Эта страница поможет выбрать подходящую модель для задач «текст в аудио», музыки, звуковых эффектов или озвучивания видео.

## Просмотреть аудиомодели

## Seed Audio 1.0

Текст в аудио и текст в музыку, включая инструментальные треки и вокал

## Sonilo

Создать полноценную звуковую дорожку, соответствующую ритму и содержимому видео

## Mirelo SFX 2.0

Звуковые эффекты по текстовому промпту или Foley, синхронизированный с действием в клипе

## VEED Clean Audio

Удалить шум, музыку и эффекты из записи речи или из звуковой дорожки видео

## Что можно делать с аудиомоделями

  * **Текст в аудио** : генерируйте музыку или звуковые эффекты по текстовому описанию
  * **Видео в музыку** : создайте звуковую дорожку, соответствующую содержимому и темпу видео
  * **Голос и речь** : генерируйте речь или пение по тексту и референсному аудио



## Выбор модели по задаче

### Музыка и звуковые дорожки

  * **Seed Audio 1.0** (ByteDance): генерация по принципу «текст в аудио» и «текст в музыку», включая инструментальные треки и вокал
  * **Sonilo** (Sonilo): создание полноценной звуковой дорожки по видео: модель анализирует ритм и содержимое видео, чтобы создать подходящее музыкальное сопровождение



### Звуковые эффекты и очистка аудио

  * **Mirelo SFX 2.0** (Mirelo): звуковые эффекты по текстовому описанию или Foley, синхронизированный с действием в клипе, при этом диалог возвращается отдельной дорожкой
  * **VEED Clean Audio** (VEED): удаляет шум, музыку и эффекты из речи в записи или в звуковой дорожке видео
  * **Seed Audio 1.0** (ByteDance): также поддерживает звуковые эффекты и перенос аудиостиля



## Все аудиопартнёры

Партнёр| Модели  
---|---  
ByteDance| [Seed Audio 1.0](https://docs.comfy.org/ru/tutorials/partner-nodes/bytedance/seed-audio-1-0)  
Mirelo| [SFX 2.0](https://docs.comfy.org/ru/tutorials/partner-nodes/mirelo/mirelo-sfx)  
Sonilo| [Sonilo](https://docs.comfy.org/ru/tutorials/partner-nodes/sonilo/video-to-music)  
VEED| [Clean Audio](https://docs.comfy.org/ru/tutorials/partner-nodes/veed/veed-clean-audio)  
  
Тарифы для каждой модели смотрите в разделе [Цены](https://docs.comfy.org/ru/tutorials/partner-nodes/pricing), а ограничения использования указаны в разделе [Ограничения параллелизма](https://docs.comfy.org/ru/tutorials/partner-nodes/concurrency-limits).

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/tutorials/partner-nodes/audio/overview.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/tutorials/partner-nodes/audio/overview)

[Генерация модели](https://docs.comfy.org/ru/tutorials/partner-nodes/tripo/model-generation)[Breeze TTS 2](https://docs.comfy.org/ru/tutorials/partner-nodes/breeze/breeze-tts-2)
