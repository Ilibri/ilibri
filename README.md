# Привет, я Serlord (`Ilibri`)

Разработчик на **Java** и **C# / .NET**. Занимаюсь отказоустойчивой клиентской автоматизацией, игровым ИИ и симуляциями, а также низколатентными десктопными инструментами.

---

### Ключевые проекты

#### 🔊 [NMS_Reader](https://github.com/Ilibri/NMS_Reader) *(Public · v2.0 Showcase)*
Автономный нейросетевой компаньон для озвучки сюжета *No Man's Sky* (**C# / .NET 8 WPF**).
- **Синтез речи < 80 мс** через резидентный демон-воркер Piper TTS с потоковым выводом по предложениям.
- **SQLite `FuzzyMatch` + адаптивный OCR fallback** для сопоставления диалогов и защиты от фантомных срабатываний.
- **Процедурный DSP-аудиоконвейер:** game audio ducking, formant shifting, радио-интерком и склейка радио-глитчей (`kzzzt`).
- **[▶ Смотреть демо на YouTube](https://youtu.be/HgjwVEaXkRE)**

#### 🤖 2D Top-Down Arena & AI Simulator *(Private · R&D)*
Автономный симулятор арены в реальном времени (вид сверху / изометрия) для разработки и тренировки игрового ИИ.
- **Симулятор и бенчмаркинг:** карта 1000×1000, воспроизведение тактической боевой математики, headless-прогон партий и оценка силы ботов.
- **Алгоритмический и обучаемый ИИ:** деревья поиска (MCTS), конечные автоматы позиционирования и дистанции, многолучевой обход препятствий, эксперименты с Self-Play / RL и спарринг против «призраков» по телеметрии.

#### ⚙️ Закрытый игровой Java-клиент *(Private · Для закрытого сообщества)*
Многосессионный клиент и инфраструктура автоматизации (**560+ коммитов** за последние 3 месяца).
- **Автоматизация и логистика:** многоэтапные сценарии, навигация и обход ресурсов, учёт ёмкости контейнеров, защита от серверного флуд-дисконнекта и предотвращение дедлоков UI-потока.
- **Headless и качество кода:** последовательная очередь задач, оптимизированный фоновый цикл, многосессионная изоляция, тесты на JUnit 5 и парная локализация EN/RU.

---

### Стек и навыки
- **Языки:** Java 8+, C# (.NET 8), SQL
- **Направления:** многопоточность (concurrency), Game AI (MCTS / RL / симуляции), pathfinding, конечные автоматы, headless-воркеры, WPF, Audio DSP, Piper TTS / ONNX Runtime, OCR, SQLite
- **Инструменты:** Git, Apache Ant, JUnit 5, GitHub Actions

---

### Контакты
- GitHub: [@Ilibri](https://github.com/Ilibri)
- Языки: Русский (родной), Английский (технический / базовое общение с игроками)

<details>
<summary><b>English summary</b></summary>

Software Engineer (**Java** / **C# .NET**) focused on fault-tolerant client automation, game AI / simulation engines, and low-latency desktop tools.

- **[NMS_Reader](https://github.com/Ilibri/NMS_Reader)** *(Public · v2.0)* — Offline neural TTS lore companion for *No Man's Sky* (C# / .NET 8 WPF, sub-80ms Piper daemon, SQLite FuzzyMatch + OCR fallback, procedural DSP). [YouTube Demo](https://youtu.be/HgjwVEaXkRE)
- **2D Top-Down Arena & AI Simulator** *(Private · R&D)* — Real-time 1000×1000 arena simulator for training & benchmarking game AI (MCTS, spacing FSMs, multi-ray obstacle avoidance, Self-Play / RL experiments, telemetry ghost sparring).
- **Private Game Client Project** *(Private)* — Multi-session Java client & automation infrastructure (560+ commits in 3 months: logistics workflows, anti-flood server pacing, headless worker, JUnit 5 tests, EN/RU localization).

Languages: Russian (native), English (reading docs / basic community chat).

</details>
