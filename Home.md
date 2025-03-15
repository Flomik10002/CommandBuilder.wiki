# **📜 CommandBuilder – мощный плагин для кастомных команд**  

🚀 **CommandBuilder** – это инструмент для **создания кастомных команд** в Minecraft без необходимости писать Java-код или использовать сложные скрипты.  

С его помощью можно:  
✔ **Создавать команды** с кастомными действиями (`message`, `command`, `setflag`, `delay` и т. д.).  
✔ **Добавлять и удалять флаги**, проверять их через `checkflag`.  
✔ **Настроить команды через GUI (`TabComplete`)**, упрощая работу администраторам.  
✔ **Обновлять `commands.yml` и `flags.yml` без перезапуска сервера** (`/commandbuilder reload`).  

---

## **📌 Основные возможности**  

✔ **Создание кастомных команд** (`createcommand`, `addaction`).  
✔ **Редактирование `commands.yml` прямо в игре**.  
✔ **Управление флагами** (`setflag`, `removeflag`, `checkflag`).  
✔ **Гибкая система действий** (`message`, `command`, `delay`, `checkflag`).  
✔ **Полная поддержка `TabComplete`** – админ получает подсказки на всём протяжении ввода команд.  
✔ **Обновление команд и флагов без рестарта сервера** (`reload`).  

---

## **🔗 Основные разделы**  

📌 **[[Как работают кастомные команды](https://github.com/Flomik10002/CommandBuilder/wiki/%D0%9A%D0%B0%D0%BA-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0%D1%8E%D1%82-%D0%BA%D0%B0%D1%81%D1%82%D0%BE%D0%BC%D0%BD%D1%8B%D0%B5-%D0%BA%D0%BE%D0%BC%D0%B0%D0%BD%D0%B4%D1%8B-%D0%B2-%D0%B8%D0%B3%D1%80%D0%B5)](https://github.com/Flomik10002/CommandBuilder/wiki/Как-работают-кастомные-команды-в-игре)**  
👀 Подробное объяснение, как работает `commands.yml`, примеры квестов, проверки флагов и последовательность выполнения команд.

📌 **[[Основные команды](https://github.com/Flomik10002/CommandBuilder/wiki/%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D0%BD%D1%8B%D0%B5-%D0%BA%D0%BE%D0%BC%D0%B0%D0%BD%D0%B4%D1%8B)](https://github.com/Flomik10002/CommandBuilder/wiki/Основные-команды)**  
📜 Подробный список всех команд `/commandbuilder`, включая `createcommand`, `addaction`, `removeflag`, `setflag`, `reload`.

📌 **[[Система флагов (Flags)](https://github.com/Flomik10002/CommandBuilder/wiki/%D0%A1%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D1%84%D0%BB%D0%B0%D0%B3%D0%BE%D0%B2-(Flags))](https://github.com/Flomik10002/CommandBuilder/wiki/Система-флагов-(Flags))**  
🎯 Описание работы с флагами (`setflag`, `removeflag`, `checkflag`). Как создать глобальные (`defaults`) и персональные флаги.

📌 **[[Файлы настроек](https://github.com/Flomik10002/CommandBuilder/wiki/%D0%A4%D0%B0%D0%B9%D0%BB%D1%8B-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B5%D0%BA)](https://github.com/Flomik10002/CommandBuilder/wiki/Файлы-настроек)**  
⚙️ Разбор `commands.yml` и `flags.yml`, а также механизм `/commandbuilder reload`, который обновляет их без перезапуска сервера.

📌 **[[Советы и ответы на вопросы](https://github.com/Flomik10002/CommandBuilder/wiki/%D0%A1%D0%BE%D0%B2%D0%B5%D1%82%D1%8B-%D0%B8-%D0%BE%D1%82%D0%B2%D0%B5%D1%82%D1%8B-%D0%BD%D0%B0-%D0%B2%D0%BE%D0%BF%D1%80%D0%BE%D1%81%D1%8B)](https://github.com/Flomik10002/CommandBuilder/wiki/Советы-и-ответы-на-вопросы)**  
💡 Решение частых проблем, например, почему не работает `checkflag`, `reload` или `removeflag`.

---

## **🛠 Установка**  

1️⃣ Скачайте `CommandBuilder.jar`.  
2️⃣ Поместите его в папку `plugins/`.  
3️⃣ Перезапустите сервер.  
4️⃣ Файлы `commands.yml` и `flags.yml` создадутся автоматически.  
5️⃣ Используйте `/commandbuilder createcommand <название>` для создания кастомных команд.  

---

## **📖 Пример использования**  

Допустим, мы хотим создать команду `/queststart`, которая:  
✔ Отправит сообщение игроку.  
✔ Подождёт 3 секунды.  
✔ Выдаст ему яблоки.  
✔ Установит флаг `has_quest=true`.  

📌 **Создаём команду:**  
```
/commandbuilder createcommand queststart
```
📌 **Добавляем действия:**  
```
/commandbuilder addaction queststart message "&aТы начал квест!"
/commandbuilder addaction queststart delay 3
/commandbuilder addaction queststart command "give %player% apple 3"
/commandbuilder addaction queststart setflag has_quest=true
```
📌 **В `commands.yml` это выглядит так:**  
```yaml
commands:
  queststart:
    actions:
      - "message:\"&aТы начал квест!\""
      - "delay:3"
      - "command:\"give %player% apple 3\""
      - "setflag:has_quest=true"
```

Теперь при `/queststart` у игрока **сначала появится сообщение**, **через 3 секунды** он получит яблоки, а **флаг `has_quest` установится в `true`**.


---

## **📌 Поддержка**  

❓ Если у вас возникли вопросы или баги, пожалуйста, проверьте раздел [[Советы и ответы на вопросы](https://github.com/Flomik10002/CommandBuilder/wiki/%D0%A1%D0%BE%D0%B2%D0%B5%D1%82%D1%8B-%D0%B8-%D0%BE%D1%82%D0%B2%D0%B5%D1%82%D1%8B-%D0%BD%D0%B0-%D0%B2%D0%BE%D0%BF%D1%80%D0%BE%D1%81%D1%8B)](https://github.com/Flomik10002/CommandBuilder/wiki/Советы-и-ответы-на-вопросы).  

**Если ваш вопрос не решён**, создайте **Issue** в репозитории GitHub.  