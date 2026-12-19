<p align="center">
  <img src="assets/banner.png" alt="Максим Михайлов — @gommgo" width="100%">
</p>

# Максим Михайлов (`@gommgo`)

Backend & AI-инженер (Go, Python · 4 года коммерческой разработки). Проектирую и запускаю системы полного цикла: от Карт процесса-опыта (КПО / XPM) и дизайна интерфейсов до бэкенда на Go, локального инференса LLM и Voice AI на GPU и инфраструктуры в закрытом контуре.

> Backend & AI Engineer (Go, Python · 4 years of commercial experience). Building end-to-end systems — from Experience-Process Mapping (XPM) and UI design to Go microservices, local LLM/Voice GPU inference (`vLLM`, `SGLang`, `llama.cpp`), multi-agent harnesses, and on-premise infrastructure.

**Связь и организации:** [Telegram `@gommgo`](https://t.me/gommgo) · [gommgo@yandex.ru](mailto:gommgo@yandex.ru) · [stit-core](https://github.com/stit-core) · [stit-core-app](https://github.com/stit-core-app)

---

## Open-source организации

| Организация | Что внутри | Быстрый вход |
|---|---|---|
| [**stit-core**](https://github.com/stit-core) | Открытый инженерный стандарт и шаблоны ИИ-нативной разработки под `Apache-2.0`: от бизнес-стратегии и КПО до Go/Python/React/Astro-сервисов, библиотек `golibinfra`/`pylibinfra` и выкатки (`Claude Code`, `Codex`, `Antigravity`). | [harness-template](https://github.com/stit-core/harness-template) · [business-strategy-template](https://github.com/stit-core/business-strategy-template) · [go-backend-template](https://github.com/stit-core/go-backend-template) · [golibinfra](https://github.com/stit-core/golibinfra) |
| [**stit-core-app**](https://github.com/stit-core-app) | Веб-кабинет для визуальной работы с Картой процесса-опыта (КПО / XPM), КРИ, Картой гипотез и LinkedSWOT поверх YAML-файлов в `strategy/` и REST API для внешних AI-агентов. | [infra (`make up`)](https://github.com/stit-core-app/infra) · [backend](https://github.com/stit-core-app/backend) · [frontend](https://github.com/stit-core-app/frontend) |

Локальный запуск демо `stit-core-app` из готовых образов GHCR:

```bash
git clone https://github.com/stit-core-app/infra ~/stit-app
cd ~/stit-app && make up
```

## Над чем работаю

- **Go и распределённые системы:** микросервисы, высоконагруженные API, конкурентность, `PostgreSQL`, `NATS JetStream`, `Kafka`, `gRPC`, `ClickHouse`, `transactional outbox`.
- **Локальный AI и Voice инференс:** запуск и оптимизация `LLM` (`Gemma 4` / `vLLM`), потокового `TTS` (`Higgs TTS 3` / `SGLang-Omni`) и `STT` (`GigaAM v4`, `Qwen3-ASR` / `llama.cpp`, `ONNX Runtime`) на своих GPU/CPU и под 152-ФЗ.
- **AI-агенты и инженерные харнессы:** мультиагентная оркестрация поверх `Claude Code`, `Codex` и `Antigravity` (личный проект `mm-harness`), архитектурные тесты и машинные гейты качества кода.
- **Полный цикл продукта и база ML/DL:** от интервью и КПО/XPM до UX/UI, `React`/`TypeScript`/`Astro`, `Docker`/`Kubernetes`/`Ansible` и наблюдаемости (`OpenTelemetry`, `VictoriaMetrics`, `Grafana`). Дополнительно — математический аппарат нейросетей, `PyTorch` и опыт преподавания Deep Learning.

## Связь

Быстрее всего отвечаю в Telegram: [**@gommgo**](https://t.me/gommgo) · Почта: [gommgo@yandex.ru](mailto:gommgo@yandex.ru)
