# Запуск AI-анализа снимков

Чтобы приложение начало анализировать загруженные снимки, нужен один из трёх вариантов.

---

## Вариант 1: Локальный AI (одна машина)

Подходит, если backend запускаете на своём компьютере или VPS с установленным PyTorch.

1. **Установите зависимости** (в корне проекта или в backend):
   ```bash
   pip install torch torchvision opencv-python pillow numpy
   ```

2. **Запускайте backend из корня проекта**, чтобы находился модуль `ai_model`:
   ```bash
   cd /путь/к/проекту
   export PYTHONPATH=.
   uvicorn backend.app.main:app --host 0.0.0.0 --port 8000
   ```
   Либо из папки backend, но тогда в `PYTHONPATH` должен быть корень проекта:
   ```bash
   cd backend
   export PYTHONPATH=..
   uvicorn app.main:app --host 0.0.0.0 --port 8000
   ```

3. **Веса модели** (опционально): для детекции кариеса/кисты/ретинированного зуба положите обученные веса в `ai_model/weights/`:
   - `best_model.pth` или `model.pth` или `final_model.pth`
   Без весов модель работает на предобученном ResNet (общая классификация, без стоматологической дообученности).

---

## Вариант 2: Удалённый AI-сервис (VPS)

Подходит, если backend на shared hosting, где PyTorch недоступен. AI крутится на отдельном VPS.

1. **На VPS** скопируйте папки `ai_model` и `ai_inference_service`, установите зависимости и запустите:
   ```bash
   pip install -r ai_inference_service/requirements.txt
   export PYTHONPATH=.
   uvicorn ai_inference_service.main:app --host 0.0.0.0 --port 8001
   ```
   На VPS в `ai_model/weights/` при необходимости положите `best_model.pth`.

2. **На сервере с backend** (или локально в `.env` в backend) задайте переменную:
   ```env
   AI_INFERENCE_URL=http://IP_VPS:8001
   ```
   Пример: `AI_INFERENCE_URL=http://90.156.170.134:8001`  
   Если на VPS настроен домен: `AI_INFERENCE_URL=https://ai.dentalassistaint.ru`

3. Перезапустите backend. Анализ будет отправляться на указанный URL.

---

## Вариант 3: OpenAI Vision (по API-ключу)

Подходит, если нет локального PyTorch и нет отдельного VPS с `ai_inference_service`.

1. В `backend/.env` добавьте:
   ```env
   OPENAI_API_KEY=sk-ваш_реальный_ключ
   OPENAI_VISION_ANALYZE=1
   OPENAI_VISION_MODEL=gpt-4o-mini
   ```

2. Перезапустите backend.

3. Запустите анализ снимка обычным endpoint (`POST /api/analyze/{image_id}` или через UI).
   Если локальная модель и удалённый сервис недоступны, backend выполнит анализ через OpenAI Vision.

---

## Проверка

1. Загрузите снимок на Dashboard.
2. Нажмите «Загрузить и проанализировать» (или запустите анализ по кнопке).
3. Дождитесь статуса «Завершено» и откройте отчёт.

Если в отчёте сообщение «AI не настроен» — проверьте:
- для варианта 1 — `PYTHONPATH` и установку PyTorch;
- для варианта 2 — доступность `AI_INFERENCE_URL` и работу сервиса на VPS (например, `curl http://IP_VPS:8001/health`);
- для варианта 3 — корректность `OPENAI_API_KEY`, наличие доступа в интернет и включённый `OPENAI_VISION_ANALYZE=1`.
