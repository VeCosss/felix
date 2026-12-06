# 🎙 Феликс

**Голосовой ассистент для Windows.** Гибридная архитектура: Rust-ядро для аудио, Python-мозг для навыков, Tauri-GUI для интерфейса.

[![Stable](https://img.shields.io/badge/stable-0.7-green)](https://github.com/vecosss/felix/releases/latest)
[![Beta](https://img.shields.io/badge/beta-0.9--beta-yellow)](https://github.com/vecosss/felix/releases)
[![Rust](https://img.shields.io/badge/Rust-core-orange)](https://github.com/vecosss/felix)
[![Python](https://img.shields.io/badge/Python-skills-blue)](https://github.com/vecosss/felix)
[![Tauri](https://img.shields.io/badge/Tauri-GUI-cyan)](https://github.com/vecosss/felix)

---

## 📦 Версии

У Феликса две ветки разработки. Выбери ту, что подходит тебе:

| Версия | Статус | Стек | Скачать |
| :--- | :--- | :--- | :--- |
| **0.7** | ✅ **Стабильная** | Python, PySide6, Whisper, edge-tts | [Скачать 0.7](https://github.com/vecosss/felix/releases/latest) |
| **0.9** | 🟡 **Бета** | Rust (ядро), Python (навыки), Tauri (GUI) | [Скачать 0.9-beta](https://github.com/vecosss/felix/releases) |

> **⚠️ Важно:** 0.7 — это проверенный релиз на чистом Python. 0.9-beta — это **нестабильная** версия с новой архитектурой. Если ты хочешь просто пользоваться ассистентом, бери **0.7**.

---

## ✨ Что умеет Феликс

- 🎤 **Голосовое управление** — нажми `Shift + L`, скажи команду, отпусти.
- 🧠 **Навыки** — погода, время, открытие программ, громкость, скриншоты.
- 🔌 **Плагины** — заметки, таймер, управление громкостью приложений. Легко добавить свой.
- 🗣 **TTS** — говорит голосом Дмитрия или Светланы (edge-tts).
- 🤖 **LLM** — поддержка Ollama, OpenAI, Groq, ProxyAPI, DeepSeek (опционально).
- 🎨 **GUI** — orb (шар) с реакцией на амплитуду, настройки, магазин плагинов, мониторинг.

---

## 🚀 Быстрый старт (0.7 — стабильная)

1. **Скачай** `Felix.exe` и `FelixLauncher.exe` из [Releases](https://github.com/vecosss/felix/releases/latest).
2. **Положи** оба файла в одну папку.
3. **Запусти** `FelixLauncher.exe` — он скачает модель Whisper (~460 МБ) и создаст конфиг.
4. **Готово.** Нажми `Shift + L` и скажи: «Привет».

> **Требования:** Windows 10/11, микрофон, ~1 ГБ свободного места, интернет для первого запуска (скачивание модели).

---

## 🧪 Быстрый старт (0.9-beta — Rust)

1. **Скачай** `Felix_0.9-beta.exe` из [Releases](https://github.com/vecosss/felix/releases).
2. **Запусти.** Ядро (`felix-core`) и мозг (`ws_brain`) запустятся автоматически.
3. **Готово.** Нажми `Shift + L` и скажи: «Привет».

> **Важно:** 0.9-beta требует установленного **Rust** и **Python 3.11+** (если запускаешь из исходников). Если скачиваешь `.exe` — всё уже внутри.

---

## 🏗 Архитектура (0.9-beta)

В версии 0.9 Феликс разделён на три компонента, которые общаются по WebSocket:

```
┌──────────────────────┐
│   felix-core.exe     │  ← Rust: аудио, VAD, STT, state machine
│   WS-сервер :8765    │
└──────────┬───────────┘
           │
     ┌─────┴─────┐
     │           │
┌────▼─────┐ ┌───▼──────────┐
│ ws_brain │ │   felix-gui  │
│ .py      │ │ (Tauri)      │
│ навыки   │ │ orb, трей    │
└──────────┘ └──────────────┘
```

- **`felix-core`** (Rust) — захват микрофона (`cpal`), VAD (`ort`), STT (`faster-whisper` сайдкар), горячие клавиши (`rdev`), WebSocket-сервер (`tokio-tungstenite`).
- **`ws_brain.py`** (Python) — навыки, плагины, LLM, TTS.
- **`felix-gui`** (Tauri) — интерфейс: orb, настройки, магазин, мониторинг.

---

## 🔌 Плагины

Плагины — это Python-файлы, которые лежат в папке `plugins/`. Феликс подхватывает их автоматически.

**Установка:**
1. Скачай `.py` из [магазина](https://vecosss.pythonanywhere.com/felix) или напиши свой.
2. Положи в `plugins/`.
3. Перезапусти Феликса.

**Пример плагина:**

```python
from plugins.base import Plugin

class MyPlugin(Plugin):
    name = "my_plugin"
    display_name = "Мой плагин"
    description = "Делает что-то полезное"
    version = "1.0.0"
    author = "you"

    def try_handle(self, text: str) -> str | None:
        if "привет" in text.lower():
            return "Привет от моего плагина!"
        return None
```

---

## 🛠 Сборка из исходников

### 0.7 (Python)

```bash
git clone https://github.com/vecosss/felix.git
cd felix
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

### 0.9-beta (Rust + Python + Tauri)

```bash
git clone https://github.com/vecosss/felix.git
cd felix

# 1. Rust-ядро
cd felix-core
cargo build --release
cd ..

# 2. Python-мозг
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt

# 3. Tauri-GUI
cd felix-gui
npm install
npm run tauri build
cd ..

# 4. Запуск
python start.py
```

---

## 📋 Требования

| Компонент | 0.7 | 0.9-beta |
| :--- | :--- | :--- |
| **ОС** | Windows 10/11 | Windows 10/11 |
| **Python** | 3.11+ | 3.11+ |
| **Rust** | — | 1.75+ |
| **Node.js** | — | 18+ (для сборки Tauri) |
| **RAM (idle)** | ~550 МБ | ~150 МБ |
| **Место на диске** | ~1 ГБ | ~1.5 ГБ |

---

## ❓ FAQ

**Q: Почему 0.9-beta называется «бета»?**
A: Архитектура ещё меняется. TTS в Rust, VAD, wake word — в разработке. Для повседневного использования бери 0.7.

**Q: Где скачать плагины?**
A: В [магазине](https://vecosss.pythonanywhere.com/felix) или в папке `plugins/` после установки.

**Q: Можно ли использовать LLM?**
A: Да, в `config.yaml` включи `llm.enabled: true` и выбери провайдера (Ollama, OpenAI, Groq и т.д.).

**Q: Как добавить свой навык?**
A: Напиши плагин (см. раздел «Плагины») и положи в `plugins/`.

---

## 📜 Changelog

### 0.7 (стабильная)
- Голосовое управление (Shift+L)
- Погода, время, открытие программ
- Плагины: заметки, таймер, громкость
- Магазин плагинов и голосов
- LLM (Ollama, OpenAI, Groq, ProxyAPI)
- GUI с orb и настройками

### 0.9-beta
- Гибридная архитектура: Rust-ядро + Python-мозг + Tauri-GUI
- WebSocket-протокол между компонентами
- Orb с реальной амплитудой (из Rust)
- TTS в Rust (в разработке)
- VAD + wake word в Rust (в разработке)
- Linux / Home Assistant (в планах)

---

## 📄 Лицензия

MIT. Делай что хочешь, только не продавай.
для коммерческого использования TTS рекомендуется Azure Speech!!!

---

## 🙏 Благодарности

- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) — STT
- [edge-tts](https://github.com/rany2/edge-tts) — TTS
- [Tauri](https://tauri.app/) — GUI
- [cpal](https://github.com/RustAudio/cpal) — аудио
- [ort](https://github.com/pykeio/ort) — ONNX Runtime

---
