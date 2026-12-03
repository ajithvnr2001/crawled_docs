---
url: https://docs.comfy.org/ru/development/cloud/api-reference/
title: \u0421\u043f\u0440\u0430\u0432\u043e\u0447\u043d\u0438\u043a \u043f\u043e Cloud API - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:28.774401+00:00
---

# Справочник по Cloud API - ComfyUI

> Source: https://docs.comfy.org/ru/development/cloud/api-reference/

## На этой странице

Наверх

  * Настройка
  * Информация об объектах
  * Загрузка входов
    * Прямая загрузка (multipart)
    * Загрузить маску
  * Запуск рабочих процессов
    * Отправить рабочий процесс
    * Использование партнёрских узлов
    * Изменить входы рабочего процесса
  * Проверка статуса задачи
  * WebSocket для прогресса в реальном времени
    * Типы сообщений WebSocket
    * Бинарные сообщения (изображения предпросмотра)
  * Загрузка выходов
  * Полный сквозной пример
  * Управление очередью
    * Получить статус очереди
    * Отменить задачу
    * Прервать текущее выполнение
  * Обработка ошибок
    * Ошибки HTTP
    * Ошибки выполнения



v1 Cloud API (устарело)

# Справочник по Cloud API

Копировать страницуКопировать страницу

Полный справочник по API с примерами кода для Comfy Cloud

Копировать страницуКопировать страницу

**Устаревший:** Cloud API версии v1 устарел в пользу [Comfy API v2](https://docs.comfy.org/ru/api-reference/v2/overview). Конечные точки, форматы запросов и ответов, а также поведение могут изменяться без предупреждения. Некоторые конечные точки поддерживаются для совместимости с локальным ComfyUI, но могут иметь другую семантику (например, игнорируемые поля).

На этой странице приведены полные примеры для типовых операций Comfy Cloud API.

**Требуется подписка:** Для запуска рабочих процессов через API требуется активная подписка Comfy Cloud. Подробности см. в разделе [тарифные планы](https://www.comfy.org/cloud/pricing?utm_source=docs&utm_campaign=cloud-api).

## Настройка

Во всех примерах используются следующие общие импорты и конфигурация:

curl

TypeScript

Python
    
    
    export COMFY_CLOUD_API_KEY="your-api-key"
    export BASE_URL="https://cloud.comfy.org"
    
    
    
    import { readFile, writeFile } from "fs/promises";
    
    const BASE_URL = "https://cloud.comfy.org";
    const API_KEY = process.env.COMFY_CLOUD_API_KEY!;
    
    function getHeaders(): HeadersInit {
      return {
        "X-API-Key": API_KEY,
        "Content-Type": "application/json",
      };
    }
    
    
    
    import os
    import requests
    import json
    import time
    import asyncio
    import aiohttp
    
    BASE_URL = "https://cloud.comfy.org"
    API_KEY = os.environ["COMFY_CLOUD_API_KEY"]
    
    def get_headers():
        return {
            "X-API-Key": API_KEY,
            "Content-Type": "application/json"
        }
    

* * *

## Информация об объектах

Получить доступные определения узлов. Это полезно, чтобы понять, какие узлы доступны и каковы спецификации их входов и выходов.

curl

TypeScript

Python
    
    
    curl -X GET "$BASE_URL/api/object_info" \
      -H "X-API-Key: $COMFY_CLOUD_API_KEY"
    
    
    
    async function getObjectInfo(): Promise<Record<string, any>> {
      const response = await fetch(`${BASE_URL}/api/object_info`, {
        headers: getHeaders(),
      });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      return response.json();
    }
    
    const objectInfo = await getObjectInfo();
    console.log(`Available nodes: ${Object.keys(objectInfo).length}`);
    
    const ksampler = objectInfo["KSampler"] ?? {};
    console.log(`KSampler inputs: ${Object.keys(ksampler.input?.required ?? {})}`);
    
    
    
    def get_object_info():
        """Получить все доступные определения узлов из облака."""
        response = requests.get(
            f"{BASE_URL}/api/object_info",
            headers=get_headers()
        )
        response.raise_for_status()
        return response.json()
    
    # Получить все узлы
    object_info = get_object_info()
    print(f"Available nodes: {len(object_info)}")
    
    # Получить определение конкретного узла
    ksampler = object_info.get("KSampler", {})
    inputs = list(ksampler.get('input', {}).get('required', {}).keys())
    print(f"KSampler inputs: {inputs}")
    

* * *

## Загрузка входов

Загружайте изображения, маски и другие файлы для использования в рабочих процессах.

### Прямая загрузка (multipart)

curl

TypeScript

Python
    
    
    curl -X POST "$BASE_URL/api/upload/image" \
      -H "X-API-Key: $COMFY_CLOUD_API_KEY" \
      -F "image=@my_image.png" \
      -F "type=input" \
      -F "overwrite=true"
    
    
    
    async function uploadInput(
      filePath: string,
      inputType: string = "input"
    ): Promise<{ name: string; subfolder: string }> {
      const file = await readFile(filePath);
      const formData = new FormData();
      formData.append("image", new Blob([file]), filePath.split("/").pop());
      formData.append("type", inputType);
      formData.append("overwrite", "true");
    
      const response = await fetch(`${BASE_URL}/api/upload/image`, {
        method: "POST",
        headers: { "X-API-Key": API_KEY },
        body: formData,
      });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      return response.json();
    }
    
    const result = await uploadInput("my_image.png");
    console.log(`Uploaded: ${result.name} to ${result.subfolder}`);
    
    
    
    def upload_input(file_path: str, input_type: str = "input") -> dict:
        """Загрузить файл напрямую в облако.
        
        Аргументы:
            file_path: Путь к загружаемому файлу
            input_type: "input" для изображений, "temp" для временных файлов
            
        Возвращает:
            Ответ на загрузку с именем файла и подпапкой
        """
        with open(file_path, "rb") as f:
            files = {"image": f}
            data = {"type": input_type, "overwrite": "true"}
            
            response = requests.post(
                f"{BASE_URL}/api/upload/image",
                headers={"X-API-Key": API_KEY},  # Без Content-Type для multipart
                files=files,
                data=data
            )
        response.raise_for_status()
        return response.json()
    
    # Загрузить изображение
    result = upload_input("my_image.png")
    print(f"Uploaded: {result['name']} to {result['subfolder']}")
    

### Загрузить маску

Параметр `subfolder` принимается для совместимости с API, но игнорируется в облачном хранилище. Все файлы хранятся в плоском пространстве имён с адресацией по содержимому.

curl

TypeScript

Python
    
    
    curl -X POST "$BASE_URL/api/upload/mask" \
      -H "X-API-Key: $COMFY_CLOUD_API_KEY" \
      -F "image=@mask.png" \
      -F "type=input" \
      -F "subfolder=clipspace" \
      -F 'original_ref={"filename":"my_image.png","subfolder":"","type":"input"}'
    
    
    
    async function uploadMask(
      filePath: string,
      originalRef: { filename: string; subfolder: string; type: string }
    ): Promise<{ name: string; subfolder: string }> {
      const file = await readFile(filePath);
      const formData = new FormData();
      formData.append("image", new Blob([file]), filePath.split("/").pop());
      formData.append("type", "input");
      formData.append("subfolder", "clipspace");
      formData.append("original_ref", JSON.stringify(originalRef));
    
      const response = await fetch(`${BASE_URL}/api/upload/mask`, {
        method: "POST",
        headers: { "X-API-Key": API_KEY },
        body: formData,
      });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      return response.json();
    }
    
    const maskResult = await uploadMask("mask.png", {
      filename: "my_image.png",
      subfolder: "",
      type: "input",
    });
    console.log(`Uploaded mask: ${maskResult.name}`);
    
    
    
    def upload_mask(file_path: str, original_ref: dict) -> dict:
        """Загрузить маску, связанную с оригинальным изображением.
        
        Аргументы:
            file_path: Путь к файлу маски
            original_ref: Ссылка на оригинальное изображение {"filename": "...", "subfolder": "...", "type": "..."}
        """
        with open(file_path, "rb") as f:
            files = {"image": f}
            data = {
                "type": "input",
                "subfolder": "clipspace",
                "original_ref": json.dumps(original_ref)
            }
            
            response = requests.post(
                f"{BASE_URL}/api/upload/mask",
                headers={"X-API-Key": API_KEY},
                files=files,
                data=data
            )
        response.raise_for_status()
        return response.json()
    

* * *

## Запуск рабочих процессов

Отправьте рабочий процесс на выполнение.

**Поддерживаются параллельные отправки:** в зависимости от уровня подписки вы можете отправлять несколько рабочих процессов, не дожидаясь завершения предыдущих задач. Задачи выполняются параллельно до предела, установленного вашим уровнем подписки. Дополнительные задачи автоматически ставятся в очередь. Подробнее см. в разделе [Ограничения параллелизма](https://docs.comfy.org/ru/development/deploy/cloud-usage#%D0%BE%D0%B3%D1%80%D0%B0%D0%BD%D0%B8%D1%87%D0%B5%D0%BD%D0%B8%D1%8F-%D0%BF%D0%B0%D1%80%D0%B0%D0%BB%D0%BB%D0%B5%D0%BB%D1%8C%D0%BD%D1%8B%D1%85-%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA%D0%BE%D0%B2).

### Отправить рабочий процесс

curl

TypeScript

Python
    
    
    curl -X POST "$BASE_URL/api/prompt" \
      -H "X-API-Key: $COMFY_CLOUD_API_KEY" \
      -H "Content-Type: application/json" \
      -d '{"prompt": '"$(cat workflow_api.json)"'}'
    
    
    
    async function submitWorkflow(workflow: Record<string, any>): Promise<string> {
      const response = await fetch(`${BASE_URL}/api/prompt`, {
        method: "POST",
        headers: getHeaders(),
        body: JSON.stringify({ prompt: workflow }),
      });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      const result = await response.json();
    
      if (result.error) {
        throw new Error(`Workflow error: ${result.error}`);
      }
      return result.prompt_id;
    }
    
    const workflow = JSON.parse(await readFile("workflow_api.json", "utf-8"));
    const promptId = await submitWorkflow(workflow);
    console.log(`Submitted job: ${promptId}`);
    
    
    
    def submit_workflow(workflow: dict) -> str:
        """Отправляет рабочий процесс и возвращает prompt_id (ID задачи).
        
        Аргументы:
            workflow: рабочий процесс ComfyUI в формате API
            
        Возвращает:
            prompt_id для отслеживания задачи
        """
        response = requests.post(
            f"{BASE_URL}/api/prompt",
            headers=get_headers(),
            json={"prompt": workflow}
        )
        response.raise_for_status()
        result = response.json()
        
        if "error" in result:
            raise ValueError(f"Workflow error: {result['error']}")
        
        return result["prompt_id"]
    
    # Загрузить и отправить рабочий процесс
    with open("workflow_api.json") as f:
        workflow = json.load(f)
    
    prompt_id = submit_workflow(workflow)
    print(f"Submitted job: {prompt_id}")
    

### Использование партнёрских узлов

Если ваш рабочий процесс содержит [партнёрские узлы](https://docs.comfy.org/ru/tutorials/partner-nodes/overview) (узлы, которые вызывают внешние AI-сервисы, например Flux Pro, Ideogram и т.д.), необходимо указать ваш [Comfy API-ключ](https://docs.comfy.org/ru/development/api-development/getting-an-api-key) в поле `extra_data` тела запроса.

Фронтенд ComfyUI автоматически помещает ваш API-ключ в `extra_data` при запуске рабочих процессов в браузере. Этот раздел актуален только при прямом вызове API.

curl

TypeScript

Python
    
    
    curl -X POST "$BASE_URL/api/prompt" \
      -H "X-API-Key: $COMFY_CLOUD_API_KEY" \
      -H "Content-Type: application/json" \
      -d '{
        "prompt": '"$(cat workflow_api.json)"',
        "extra_data": {
          "api_key_comfy_org": "your-comfy-api-key"
        }
      }'
    
    
    
    async function submitWorkflowWithPartnerNodes(
      workflow: Record<string, any>,
      apiKey: string
    ): Promise<string> {
      const response = await fetch(`${BASE_URL}/api/prompt`, {
        method: "POST",
        headers: getHeaders(),
        body: JSON.stringify({
          prompt: workflow,
          extra_data: {
            api_key_comfy_org: apiKey,
          },
        }),
      });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      const result = await response.json();
      return result.prompt_id;
    }
    
    // Используйте, когда рабочий процесс содержит партнёрские узлы (например, Flux Pro, Ideogram и т.д.)
    const promptId = await submitWorkflowWithPartnerNodes(workflow, API_KEY);
    
    
    
    def submit_workflow_with_partner_nodes(workflow: dict, api_key: str) -> str:
        """Отправляет рабочий процесс, использующий партнёрские узлы.
        
        Аргументы:
            workflow: рабочий процесс ComfyUI в формате API
            api_key: ваш API-ключ с platform.comfy.org
            
        Возвращает:
            prompt_id для отслеживания задачи
        """
        response = requests.post(
            f"{BASE_URL}/api/prompt",
            headers=get_headers(),
            json={
                "prompt": workflow,
                "extra_data": {
                    "api_key_comfy_org": api_key
                }
            }
        )
        response.raise_for_status()
        return response.json()["prompt_id"]
    
    # Используйте, когда рабочий процесс содержит партнёрские узлы
    prompt_id = submit_workflow_with_partner_nodes(workflow, API_KEY)
    

Сгенерируйте API-ключ на [platform.comfy.org](https://platform.comfy.org/login). Это тот же ключ, который используется для аутентификации в Cloud API (заголовок `X-API-Key`). Пошаговые инструкции см. в разделе [Getting an API Key](https://docs.comfy.org/ru/development/api-development/getting-an-api-key).

### Изменить входы рабочего процесса

TypeScript

Python
    
    
    function setWorkflowInput(
      workflow: Record<string, any>,
      nodeId: string,
      inputName: string,
      value: any
    ): Record<string, any> {
      if (workflow[nodeId]) {
        workflow[nodeId].inputs[inputName] = value;
      }
      return workflow;
    }
    
    // Пример: задать seed и промпт
    let workflow = JSON.parse(await readFile("workflow_api.json", "utf-8"));
    workflow = setWorkflowInput(workflow, "3", "seed", 12345);
    workflow = setWorkflowInput(workflow, "6", "text", "a beautiful landscape");
    
    
    
    def set_workflow_input(workflow: dict, node_id: str, input_name: str, value) -> dict:
        """Изменяет значение входа рабочего процесса.
        
        Аргументы:
            workflow: словарь рабочего процесса
            node_id: ID узла, который нужно изменить
            input_name: имя поля входа
            value: новое значение
            
        Возвращает:
            изменённый рабочий процесс
        """
        if node_id in workflow:
            workflow[node_id]["inputs"][input_name] = value
        return workflow
    
    # Пример: задать seed и промпт
    workflow = set_workflow_input(workflow, "3", "seed", 12345)
    workflow = set_workflow_input(workflow, "6", "text", "a beautiful landscape")
    

* * *

## Проверка статуса задачи

Опрашивайте статус до завершения задачи. **Значения статуса задачи:** API возвращает одно из следующих значений статуса:

Статус| Описание  
---|---  
`success`| Задача успешно завершена. Терминальное состояние  
`error`| Задача не выполнена. Терминальное состояние  
`non_retryable_error`| Задача не выполнена, повторные попытки не помогут. Терминальное состояние  
`lost`| Задача исчезла до завершения. Терминальное состояние  
`cancelled`| Задача была отменена. Терминальное состояние  
  
Эти пять значений являются терминальными состояниями. Все остальные означают, что задача ещё выполняется, в том числе `submitted`, `queued_waiting`, `preparing`, `executing` и переходные состояния, такие как `cancel_requested`. Опрашивайте статус, пока не получите терминальное значение, вместо того чтобы ориентироваться на названия промежуточных состояний.

curl

TypeScript

Python
    
    
    # Опрос завершения задачи
    curl -X GET "$BASE_URL/api/job/{prompt_id}/status" \
      -H "X-API-Key: $COMFY_CLOUD_API_KEY"
    
    # Примеры ответов:
    # {"status": "queued_waiting"}       - Задача в очереди
    # {"status": "executing"}            - Задача выполняется прямо сейчас
    # {"status": "success"}              - Задача успешно завершена
    # {"status": "error"}                - Задача завершилась с ошибкой
    # {"status": "non_retryable_error"}  - Задача не выполнена, повторные попытки не помогут
    # {"status": "lost"}                 - Задача исчезла до завершения
    # {"status": "cancelled"}            - Задача была отменена
    
    
    
    interface JobStatus {
      status: string;
    }
    
    async function getJobStatus(promptId: string): Promise<JobStatus> {
      const response = await fetch(`${BASE_URL}/api/job/${promptId}/status`, {
        headers: getHeaders(),
      });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      return response.json();
    }
    
    async function pollForCompletion(
      promptId: string,
      timeout: number = 300,
      pollInterval: number = 2000
    ): Promise<void> {
      const startTime = Date.now();
    
      while (Date.now() - startTime < timeout * 1000) {
        const { status } = await getJobStatus(promptId);
    
        if (status === "success") {
          return;
        } else if (
          ["error", "non_retryable_error", "lost", "cancelled"].includes(status)
        ) {
          throw new Error(`Job failed with status: ${status}`);
        }
    
        await new Promise((resolve) => setTimeout(resolve, pollInterval));
      }
    
      throw new Error(`Job ${promptId} did not complete within ${timeout}s`);
    }
    
    await pollForCompletion(promptId);
    console.log("Job completed!");
    
    
    
    def get_job_status(prompt_id: str) -> str:
        """Получить текущий статус задачи."""
        response = requests.get(
            f"{BASE_URL}/api/job/{prompt_id}/status",
            headers=get_headers()
        )
        response.raise_for_status()
        return response.json()["status"]
    
    def poll_for_completion(prompt_id: str, timeout: int = 300, poll_interval: float = 2.0) -> None:
        """Опрашивать статус, пока задача не завершится или не истечёт таймаут."""
        start_time = time.time()
    
        while time.time() - start_time < timeout:
            status = get_job_status(prompt_id)
    
            if status == "success":
                return
            elif status in ("error", "non_retryable_error", "lost", "cancelled"):
                raise RuntimeError(f"Job failed with status: {status}")
    
            time.sleep(poll_interval)
    
        raise TimeoutError(f"Job {prompt_id} did not complete within {timeout}s")
    
    poll_for_completion(prompt_id)
    print("Job completed!")
    

* * *

## WebSocket для прогресса в реальном времени

Подключитесь к WebSocket, чтобы получать обновления выполнения в реальном времени.

В настоящее время параметр `clientId` игнорируется: все подключения одного пользователя получают одни и те же сообщения. Передавайте уникальный `clientId` для совместимости с будущими версиями.

TypeScript

Python
    
    
    async function listenForCompletion(
      promptId: string,
      timeout: number = 300000
    ): Promise<Record<string, any>> {
      const wsUrl = `wss://cloud.comfy.org/ws?clientId=${crypto.randomUUID()}&token=${API_KEY}`;
      const outputs: Record<string, any> = {};
    
      return new Promise((resolve, reject) => {
        const ws = new WebSocket(wsUrl);
        const timer = setTimeout(() => {
          ws.close();
          reject(new Error(`Job did not complete within ${timeout / 1000}s`));
        }, timeout);
    
        ws.onmessage = (event) => {
          // Бинарные кадры содержат изображения предпросмотра, а не JSON.
          if (typeof event.data !== "string") return;
    
          const data = JSON.parse(event.data);
          const msgType = data.type;
          const msgData = data.data ?? {};
    
          // Фильтр по нашей задаче
          if (msgData.prompt_id !== promptId) return;
    
          if (msgType === "executing") {
            const node = msgData.node;
            if (node) {
              console.log(`Executing node: ${node}`);
            } else {
              console.log("Execution complete");
            }
          } else if (msgType === "progress") {
            console.log(`Progress: ${msgData.value}/${msgData.max}`);
          } else if (msgType === "executed" && msgData.output) {
            outputs[msgData.node] = msgData.output;
          } else if (msgType === "execution_success") {
            console.log("Job completed successfully!");
            clearTimeout(timer);
            ws.close();
            resolve(outputs);
          } else if (msgType === "execution_error") {
            const errorMsg = msgData.exception_message ?? "Unknown error";
            clearTimeout(timer);
            ws.close();
            reject(new Error(`Execution error: ${errorMsg}`));
          }
        };
    
        ws.onerror = (err) => {
          clearTimeout(timer);
          reject(err);
        };
      });
    }
    
    // Ожидаем завершения и собираем выходы
    const outputs = await listenForCompletion(promptId);
    
    
    
    import asyncio
    import aiohttp
    import json
    import uuid
    
    async def listen_for_completion(prompt_id: str, timeout: float = 300.0) -> dict:
        """Подключиться к WebSocket и ожидать завершения задачи.
    
        Возвращает:
            Итоговые выходы задачи
        """
        ws_url = BASE_URL.replace("https://", "wss://")
        client_id = str(uuid.uuid4())
        ws_url = f"{ws_url}/ws?clientId={client_id}&token={API_KEY}"
    
        outputs = {}
    
        async with aiohttp.ClientSession() as session:
            async with session.ws_connect(ws_url) as ws:
                async def receive_messages():
                    async for msg in ws:
                        if msg.type == aiohttp.WSMsgType.TEXT:
                            data = json.loads(msg.data)
                            msg_type = data.get("type")
                            msg_data = data.get("data", {})
    
                            # Фильтр по нашей задаче
                            if msg_data.get("prompt_id") != prompt_id:
                                continue
    
                            if msg_type == "executing":
                                node = msg_data.get("node")
                                if node:
                                    print(f"Executing node: {node}")
    
                            elif msg_type == "progress":
                                value = msg_data.get("value", 0)
                                max_val = msg_data.get("max", 100)
                                print(f"Progress: {value}/{max_val}")
    
                            elif msg_type == "executed":
                                node_id = msg_data.get("node")
                                output = msg_data.get("output", {})
                                if output:
                                    outputs[node_id] = output
    
                            elif msg_type == "execution_success":
                                print("Job completed successfully!")
                                return outputs
    
                            elif msg_type == "execution_error":
                                error_msg = msg_data.get("exception_message", "Unknown error")
                                raise RuntimeError(f"Execution error: {error_msg}")
    
                        elif msg.type == aiohttp.WSMsgType.ERROR:
                            raise RuntimeError(f"WebSocket error: {ws.exception()}")
    
                try:
                    return await asyncio.wait_for(receive_messages(), timeout=timeout)
                except asyncio.TimeoutError:
                    raise TimeoutError(f"Job did not complete within {timeout}s")
    
    # Ожидаем завершения и собираем выходы
    outputs = await listen_for_completion(prompt_id)
    

### Типы сообщений WebSocket

Сообщения отправляются в виде текстовых фреймов JSON, если не указано иное.

Тип| Описание  
---|---  
`status`| Обновление статуса очереди со счётчиком `queue_remaining`  
`notification`| Понятное пользователю сообщение о статусе (поле `value` содержит текст вроде «Executing workflow…»)  
`execution_start`| Выполнение рабочего процесса началось  
`executing`| Сейчас выполняется конкретный узел (ID узла в поле `node`)  
`progress`| Прогресс шагов внутри узла (`value`/`max` для шагов выборки)  
`progress_state`| Расширенное состояние прогресса с метаданными узлов (вложенный объект `nodes`)  
`executed`| Узел завершён с выходами (изображения, видео и т. д. в поле `output`)  
`execution_cached`| Узлы пропущены, так как выходы взяты из кэша (массив `nodes`)  
`execution_success`| Весь рабочий процесс успешно завершён  
`execution_error`| Ошибка рабочего процесса (включает `exception_type`, `exception_message`, `traceback`)  
`execution_interrupted`| Рабочий процесс отменён пользователем  
  
#### Бинарные сообщения (изображения предпросмотра)

Во время генерации изображений ComfyUI отправляет **бинарные фреймы WebSocket** , содержащие изображения предпросмотра. Это необработанные бинарные данные (не JSON):

Бинарный тип| Значение| Описание  
---|---|---  
`PREVIEW_IMAGE`| `1`| Промежуточный предпросмотр во время выборки diffusion  
`TEXT`| `3`| Текстовый вывод узлов (текст прогресса)  
`PREVIEW_IMAGE_WITH_METADATA`| `4`| Изображение предпросмотра с метаданными контекста узла  
  
**Форматы бинарных фреймов** (все целые числа в порядке big-endian):

  * PREVIEW_IMAGE (1)

  * TEXT (3)

  * PREVIEW_WITH_METADATA (4)




Смещение| Размер| Поле| Описание  
---|---|---|---  
0| 4 bytes| `type`| `0x00000001`  
4| 4 bytes| `image_type`| Код формата (1=JPEG, 2=PNG)  
8| variable| `image_data`| Необработанные байты изображения  
  
Смещение| Размер| Поле| Описание  
---|---|---|---  
0| 4 bytes| `type`| `0x00000003`  
4| 4 bytes| `node_id_len`| Длина строки node_id  
8| N bytes| `node_id`| ID узла в кодировке UTF-8  
8+N| variable| `text`| Текст прогресса в кодировке UTF-8  
  
Смещение| Размер| Поле| Описание  
---|---|---|---  
0| 4 bytes| `type`| `0x00000004`  
4| 4 bytes| `metadata_len`| Длина JSON метаданных  
8| N bytes| `metadata`| JSON в кодировке UTF-8 (см. ниже)  
8+N| variable| `image_data`| Необработанные байты JPEG/PNG  
  
**Структура JSON метаданных:**
    
    
    {
      "node_id": "3",
      "display_node_id": "3",
      "real_node_id": "3",
      "prompt_id": "abc-123",
      "parent_node_id": null
    }
    

Полные определения схем для каждого типа JSON-сообщений см. в [спецификации OpenAPI](https://docs.comfy.org/ru/development/cloud/openapi).

* * *

## Загрузка выходов

Получите сгенерированные файлы после завершения задачи.

curl

TypeScript

Python
    
    
    # Шаг 1: прочитать цель перенаправления 302. Не используйте -L здесь: переход
    # по редиректу повторно отправит ваш API-ключ на хост хранилища.
    SIGNED_URL=$(curl -s -o /dev/null -w '%{redirect_url}' \
      "$BASE_URL/api/view?filename=output.png&subfolder=&type=output" \
      -H "X-API-Key: $COMFY_CLOUD_API_KEY")
    
    # Шаг 2: подписанный URL содержит собственную авторизацию, поэтому не отправляйте заголовки.
    curl -s "$SIGNED_URL" -o output.png
    
    
    
    import { mkdir, writeFile } from "fs/promises";
    
    async function downloadOutput(
      filename: string,
      subfolder: string = "",
      outputType: string = "output"
    ): Promise<ArrayBuffer> {
      const params = new URLSearchParams({ filename, subfolder, type: outputType });
      // Получить URL перенаправления
      const response = await fetch(`${BASE_URL}/api/view?${params}`, {
        headers: { "X-API-Key": API_KEY },
        redirect: "manual",
      });
      if (response.status !== 302) throw new Error(`HTTP ${response.status}`);
      const signedUrl = response.headers.get("location")!;
    
      // Получить файл по подписанному URL
      const fileResponse = await fetch(signedUrl);
      if (!fileResponse.ok) throw new Error(`HTTP ${fileResponse.status}`);
      return fileResponse.arrayBuffer();
    }
    
    async function saveOutputs(
      outputs: Record<string, any>,
      outputDir: string = "."
    ): Promise<void> {
      await mkdir(outputDir, { recursive: true });
      for (const nodeOutputs of Object.values(outputs)) {
        for (const key of ["images", "video", "audio"]) {
          for (const fileInfo of (nodeOutputs as any)[key] ?? []) {
            const data = await downloadOutput(
              fileInfo.filename,
              fileInfo.subfolder ?? "",
              fileInfo.type ?? "output"
            );
            const path = `${outputDir}/${fileInfo.filename}`;
            await writeFile(path, Buffer.from(data));
            console.log(`Saved: ${path}`);
          }
        }
      }
    }
    
    // Скачать все выходы
    await saveOutputs(outputs, "./my_outputs");
    
    
    
    def download_output(filename: str, subfolder: str = "", output_type: str = "output") -> bytes:
        """Скачать выходной файл.
    
        Аргументы:
            filename: имя файла
            subfolder: путь к подпапке (обычно пустой)
            output_type: "output" для итоговых выходов, "temp" для превью
    
        Возвращает:
            байты файла
        """
        params = {
            "filename": filename,
            "subfolder": subfolder,
            "type": output_type
        }
    
        # Не следуйте перенаправлению. requests отбрасывает Authorization при
        # межхостовом перенаправлении, но сохраняет пользовательские заголовки,
        # поэтому X-API-Key попадёт на хост хранилища. Подписанный URL несёт свою авторизацию.
        response = requests.get(
            f"{BASE_URL}/api/view",
            headers=get_headers(),
            params=params,
            allow_redirects=False
        )
        if response.status_code != 302:
            raise RuntimeError(f"Expected a 302 redirect, got {response.status_code}")
        signed_url = response.headers["Location"]
    
        file_response = requests.get(signed_url)
        file_response.raise_for_status()
        return file_response.content
    
    def save_outputs(outputs: dict, output_dir: str = "."):
        """Сохранить все выходы задачи на диск.
    
        Аргументы:
            outputs: словарь выходов задачи (node_id -> output_data)
            output_dir: каталог для сохранения файлов
        """
        import os
        os.makedirs(output_dir, exist_ok=True)
    
        for node_id, node_outputs in outputs.items():
            for key in ("images", "video", "audio"):
                for file_info in node_outputs.get(key, []):
                    filename = file_info["filename"]
                    subfolder = file_info.get("subfolder", "")
                    output_type = file_info.get("type", "output")
    
                    data = download_output(filename, subfolder, output_type)
    
                    output_path = os.path.join(output_dir, filename)
                    with open(output_path, "wb") as f:
                        f.write(data)
                    print(f"Saved: {output_path}")
    
    # Скачать все выходы
    save_outputs(outputs, "./my_outputs")
    

* * *

## Полный сквозной пример

Вот полный пример, который объединяет всё вместе:

TypeScript

Python
    
    
    import { mkdir, readFile, writeFile } from "fs/promises";
    
    const BASE_URL = "https://cloud.comfy.org";
    const API_KEY = process.env.COMFY_CLOUD_API_KEY!;
    
    function getHeaders(): HeadersInit {
      return { "X-API-Key": API_KEY, "Content-Type": "application/json" };
    }
    
    async function submitWorkflow(workflow: Record<string, any>): Promise<string> {
      const response = await fetch(`${BASE_URL}/api/prompt`, {
        method: "POST",
        headers: getHeaders(),
        body: JSON.stringify({ prompt: workflow }),
      });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      return (await response.json()).prompt_id;
    }
    
    async function waitForCompletion(
      promptId: string,
      timeout: number = 300000
    ): Promise<Record<string, any>> {
      const wsUrl = `wss://cloud.comfy.org/ws?clientId=${crypto.randomUUID()}&token=${API_KEY}`;
      const outputs: Record<string, any> = {};
    
      return new Promise((resolve, reject) => {
        const ws = new WebSocket(wsUrl);
        const timer = setTimeout(() => {
          ws.close();
          reject(new Error("Job timed out"));
        }, timeout);
    
        ws.onmessage = (event) => {
          // бинарные кадры несут изображения превью, а не JSON.
          if (typeof event.data !== "string") return;
    
          const data = JSON.parse(event.data);
          if (data.data?.prompt_id !== promptId) return;
    
          const msgType = data.type;
          const msgData = data.data ?? {};
    
          if (msgType === "progress") {
            console.log(`Progress: ${msgData.value}/${msgData.max}`);
          } else if (msgType === "executed" && msgData.output) {
            outputs[msgData.node] = msgData.output;
          } else if (msgType === "execution_success") {
            clearTimeout(timer);
            ws.close();
            resolve(outputs);
          } else if (msgType === "execution_error") {
            clearTimeout(timer);
            ws.close();
            reject(new Error(msgData.exception_message ?? "Unknown error"));
          }
        };
    
        ws.onerror = (err) => {
          clearTimeout(timer);
          reject(err);
        };
      });
    }
    
    async function downloadOutputs(
      outputs: Record<string, any>,
      outputDir: string
    ): Promise<void> {
      await mkdir(outputDir, { recursive: true });
      for (const nodeOutputs of Object.values(outputs)) {
        for (const key of ["images", "video", "audio"]) {
          for (const fileInfo of (nodeOutputs as any)[key] ?? []) {
            const params = new URLSearchParams({
              filename: fileInfo.filename,
              subfolder: fileInfo.subfolder ?? "",
              type: fileInfo.type ?? "output",
            });
            // получаем URL редиректа (не следуем ему, чтобы не отправлять авторизацию в хранилище)
            const response = await fetch(`${BASE_URL}/api/view?${params}`, {
              headers: { "X-API-Key": API_KEY },
              redirect: "manual",
            });
            if (response.status !== 302) throw new Error(`HTTP ${response.status}`);
            const signedUrl = response.headers.get("location")!;
            // запрашиваем по подписанному URL без заголовков авторизации
            const fileResponse = await fetch(signedUrl);
            if (!fileResponse.ok) throw new Error(`HTTP ${fileResponse.status}`);
    
            const path = `${outputDir}/${fileInfo.filename}`;
            await writeFile(path, Buffer.from(await fileResponse.arrayBuffer()));
            console.log(`Downloaded: ${path}`);
          }
        }
      }
    }
    
    async function main() {
      // 1. загружаем рабочий процесс
      const workflow = JSON.parse(await readFile("workflow_api.json", "utf-8"));
    
      // 2. меняем параметры рабочего процесса
      workflow["3"].inputs.seed = 42;
      workflow["6"].inputs.text = "a beautiful sunset over mountains";
    
      // 3. отправляем рабочий процесс
      const promptId = await submitWorkflow(workflow);
      console.log(`Job submitted: ${promptId}`);
    
      // 4. ждём завершения с отслеживанием прогресса
      const outputs = await waitForCompletion(promptId);
      console.log(`Job completed! Found ${Object.keys(outputs).length} output nodes`);
    
      // 5. скачиваем результаты
      await downloadOutputs(outputs, "./outputs");
      console.log("Done!");
    }
    
    main();
    
    
    
    import os
    import requests
    import json
    import asyncio
    import aiohttp
    import uuid
    
    BASE_URL = "https://cloud.comfy.org"
    API_KEY = os.environ["COMFY_CLOUD_API_KEY"]
    
    def get_headers():
        return {"X-API-Key": API_KEY, "Content-Type": "application/json"}
    
    def upload_image(file_path: str) -> dict:
        """Upload an image and return the reference for use in workflows."""
        with open(file_path, "rb") as f:
            response = requests.post(
                f"{BASE_URL}/api/upload/image",
                headers={"X-API-Key": API_KEY},
                files={"image": f},
                data={"type": "input", "overwrite": "true"}
            )
        response.raise_for_status()
        return response.json()
    
    def submit_workflow(workflow: dict) -> str:
        """Submit workflow and return prompt_id."""
        response = requests.post(
            f"{BASE_URL}/api/prompt",
            headers=get_headers(),
            json={"prompt": workflow}
        )
        response.raise_for_status()
        return response.json()["prompt_id"]
    
    async def wait_for_completion(prompt_id: str, timeout: float = 300.0) -> dict:
        """Wait for job completion via WebSocket."""
        ws_url = BASE_URL.replace("https://", "wss://") + f"/ws?clientId={uuid.uuid4()}&token={API_KEY}"
        outputs = {}
        
        async with aiohttp.ClientSession() as session:
            # receive_timeout ограничивает каждое ожидание кадра, поэтому молчащее
            # соединение не повиснет дольше дедлайна
            async with session.ws_connect(ws_url, receive_timeout=timeout) as ws:
                start = asyncio.get_event_loop().time()
                async for msg in ws:
                    if asyncio.get_event_loop().time() - start > timeout:
                        raise TimeoutError("Job timed out")
                    
                    if msg.type != aiohttp.WSMsgType.TEXT:
                        continue
                        
                    data = json.loads(msg.data)
                    if data.get("data", {}).get("prompt_id") != prompt_id:
                        continue
                    
                    msg_type = data.get("type")
                    msg_data = data.get("data", {})
                    
                    if msg_type == "progress":
                        print(f"Progress: {msg_data.get('value')}/{msg_data.get('max')}")
                    elif msg_type == "executed":
                        if output := msg_data.get("output"):
                            outputs[msg_data["node"]] = output
                    elif msg_type == "execution_success":
                        return outputs
                    elif msg_type == "execution_error":
                        raise RuntimeError(msg_data.get("exception_message", "Unknown error"))
        
        return outputs
    
    def download_outputs(outputs: dict, output_dir: str):
        """Download all output files."""
        os.makedirs(output_dir, exist_ok=True)
        
        for node_outputs in outputs.values():
            for key in ["images", "video", "audio"]:
                for file_info in node_outputs.get(key, []):
                    params = {
                        "filename": file_info["filename"],
                        "subfolder": file_info.get("subfolder", ""),
                        "type": file_info.get("type", "output")
                    }
                    response = requests.get(f"{BASE_URL}/api/view", headers=get_headers(), params=params)
                    response.raise_for_status()
                    
                    path = os.path.join(output_dir, file_info["filename"])
                    with open(path, "wb") as f:
                        f.write(response.content)
                    print(f"Downloaded: {path}")
    
    async def main():
        # 1. загружаем рабочий процесс
        with open("workflow_api.json") as f:
            workflow = json.load(f)
        
        # 2. при необходимости загружаем входные изображения
        # image_ref = upload_image("input.png")
        # workflow["1"]["inputs"]["image"] = image_ref["name"]
        
        # 3. меняем параметры рабочего процесса
        workflow["3"]["inputs"]["seed"] = 42
        workflow["6"]["inputs"]["text"] = "a beautiful sunset over mountains"
        
        # 4. отправляем рабочий процесс
        prompt_id = submit_workflow(workflow)
        print(f"Job submitted: {prompt_id}")
        
        # 5. ждём завершения с отслеживанием прогресса
        outputs = await wait_for_completion(prompt_id)
        print(f"Job completed! Found {len(outputs)} output nodes")
        
        # 6. скачиваем результаты
        download_outputs(outputs, "./outputs")
        print("Done!")
    
    if __name__ == "__main__":
        asyncio.run(main())
    

* * *

## Управление очередью

### Получить статус очереди

curl

TypeScript

Python
    
    
    curl -X GET "$BASE_URL/api/queue" \
      -H "X-API-Key: $COMFY_CLOUD_API_KEY"
    
    
    
    async function getQueue(): Promise<{
      queue_running: any[];
      queue_pending: any[];
    }> {
      const response = await fetch(`${BASE_URL}/api/queue`, {
        headers: getHeaders(),
      });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      return response.json();
    }
    
    const queue = await getQueue();
    console.log(`Running: ${queue.queue_running.length}`);
    console.log(`Pending: ${queue.queue_pending.length}`);
    
    
    
    def get_queue():
        """Получить текущий статус очереди."""
        response = requests.get(
            f"{BASE_URL}/api/queue",
            headers=get_headers()
        )
        response.raise_for_status()
        return response.json()
    
    queue = get_queue()
    print(f"Running: {len(queue.get('queue_running', []))}")
    print(f"Pending: {len(queue.get('queue_pending', []))}")
    

### Отменить задачу

curl

TypeScript

Python
    
    
    curl -X POST "$BASE_URL/api/queue" \
      -H "X-API-Key: $COMFY_CLOUD_API_KEY" \
      -H "Content-Type: application/json" \
      -d '{"delete": ["PROMPT_ID_HERE"]}'
    
    
    
    async function cancelJob(promptId: string): Promise<void> {
      const response = await fetch(`${BASE_URL}/api/queue`, {
        method: "POST",
        headers: getHeaders(),
        body: JSON.stringify({ delete: [promptId] }),
      });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
    }
    
    
    
    def cancel_job(prompt_id: str):
        """Отменить задачу в очереди или выполняющуюся задачу."""
        response = requests.post(
            f"{BASE_URL}/api/queue",
            headers=get_headers(),
            json={"delete": [prompt_id]}
        )
        response.raise_for_status()
        return response.json()
    

### Прервать текущее выполнение

curl

TypeScript

Python
    
    
    curl -X POST "$BASE_URL/api/interrupt" \
      -H "X-API-Key: $COMFY_CLOUD_API_KEY"
    
    
    
    async function interrupt(): Promise<void> {
      const response = await fetch(`${BASE_URL}/api/interrupt`, {
        method: "POST",
        headers: getHeaders(),
      });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
    }
    
    
    
    def interrupt():
        """Прервать текущую выполняющуюся задачу."""
        response = requests.post(
            f"{BASE_URL}/api/interrupt",
            headers=get_headers()
        )
        response.raise_for_status()
    

* * *

## Обработка ошибок

### Ошибки HTTP

Конечные точки REST API возвращают стандартные коды состояния HTTP:

Статус| Описание  
---|---  
`400`| Недопустимый запрос (неверный рабочий процесс, отсутствуют поля)  
`401`| Не авторизован (неверный или отсутствующий API-ключ)  
`402`| Недостаточно кредитов  
`429`| Подписка неактивна  
`500`| Внутренняя ошибка сервера  
  
### Ошибки выполнения

Во время выполнения рабочего процесса ошибки доставляются через сообщение WebSocket `execution_error`. Поле `exception_type` определяет категорию ошибки:

Тип исключения| Описание  
---|---  
`ValidationError`| Недопустимый рабочий процесс или входы  
`ModelDownloadError`| Требуемая модель недоступна или не удалось скачать  
`ImageDownloadError`| Не удалось скачать входное изображение по URL  
`OOMError`| Недостаточно памяти GPU  
`InsufficientFundsError`| Недостаточно средств на балансе аккаунта (для партнёрских узлов)  
`InactiveSubscriptionError`| Подписка неактивна  
  
Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/development/cloud/api-reference.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/development/cloud/api-reference)

[Обзор](https://docs.comfy.org/ru/development/cloud/overview)[Спецификация OpenAPI](https://docs.comfy.org/ru/development/cloud/openapi)
