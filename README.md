# 💪 DisciplineEvolution

![Python](https://shields.io)
![Platform](https://shields.io)
![License](https://shields.io)
![Status](https://shields.io)

[English](#-english) | [Русский](#-русский)

---

## 🇬🇧 English

**DisciplineEvolution** is a lightweight, early-stage desktop app that turns real-world workouts into an RPG game. Built to help you beat procrastination: launch the app, complete your daily set, level up your character, and unlock new ranks.

### 📥 Download
You don't need to install Python to use the app.
👉 **[Download latest `.exe` for Windows](https://github.com)**

*(Note: Since this is an early indie build without a paid digital signature, Windows SmartScreen might show a warning on first launch — click **"More info" → "Run anyway"**).*

### ✨ Key Features
* **36 Stages & 12 Ranks:** Progress from beginner ranks all the way to *"OLYMPUS"*. Each rank dynamically changes the entire color theme of the interface.
* **RPG Progression System:** Earn XP for completed workouts, level up, choose specialization branches, and complete daily quests.
* **"Hard Discipline" Mode:** Fullscreen topmost window that prevents minimizing or switching tasks until you finish your workout.
* **Accurate Plank Timer:** Uses monotonic system time so seconds never drift or lag.
* **Visual Stats:** Built-in workout volume chart rendered directly inside the app.
* **Zero Dependencies:** Written in pure Python (`tkinter`) with safe, atomic local JSON saves (`workout_streak.json`).

### 🛠 Run from Source
1. Make sure you have **Python 3** installed (with `tkinter`).
2. Clone or download this repository.
3. Run the script:
   ```bash
   python Discipline_Evolution.py
   ```

---

## 🇷🇺 Русский

**DisciplineEvolution** — это лёгкое десктопное приложение на ранней стадии разработки, которое превращает реальные физические тренировки в RPG-игру. Программа создана для борьбы с прокрастинацией: запускаете приложение, выполняете подход, прокачиваете уровень и открываете новые ранги.

### 📥 Скачать
Для запуска программы не нужно устанавливать Python или дополнительные библиотеки.
👉 **[Скачать актуальный `.exe` для Windows](https://github.com)**

*(Примечание: так как это ранняя версия без платной цифровой подписи, при первом запуске Windows SmartScreen может показать предупреждение — нажмите **«Подробнее» → «Выполнить в любом случае»**).*

### ✨ Основные фишки
* **36 ступеней и 12 рангов:** Пройдите путь от стартового звания «ТАК СЕБЕ» до «ОЛИМП». При получении нового ранга цветовая тема всего окна меняется автоматически.
* **RPG-прокачка:** Получайте опыт (XP) за тренировки, повышайте уровень, развивайте ветки специализации и выполняйте ежедневные квесты.
* **Режим «Жёсткой дисциплины»:** Полноэкранный режим поверх всех окон с возвратом фокуса при попытке свернуть программу — сначала тренировка, потом всё остальное.
* **Честный таймер планки:** Работает по системному монотонному времени, поэтому секунды идут точно без отставаний.
* **График прогресса:** Встроенный график объёма тренировок прямо в окне приложения.
* **Ничего лишнего:** Написано на чистом Python (`tkinter`) с защитой от повторного запуска и безопасным сохранением прогресса в `workout_streak.json`.

### 🛠 Запуск из исходного кода
1. Убедитесь, что у вас установлен **Python 3** (со стандартным модулем `tkinter`).
2. Скачайте репозиторий.
3. Запустите файл:
   ```bash
   python Discipline_Evolution.py
   ```

---

## 📄 License
Distributed under the **MIT License**. See `LICENSE` for more information.
