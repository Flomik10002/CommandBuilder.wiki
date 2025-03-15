# **5. Система флагов (Flags)**  

Флаги (`flags`) используются для хранения **состояния** игрока. Например:  

- **Прошел ли игрок квест?** (`has_quest=true`)  
- **Открывал ли игрок сундук?** (`opened_chest=true`)  
- **Новичок ли он?** (`newbie=false`)  

Флаги могут быть **двух видов**:  
1. **Дефолтные** (`defaultFlags`) – назначаются **всем новым игрокам** при первом заходе на сервер.  
2. **Индивидуальные** – назначаются или изменяются во время игры (например, `setflag`).  

---

## **5.1. Добавление и удаление флагов**  

### **📌 Добавить дефолтный флаг**  
Добавляет флаг в `flags.yml`. Все новые игроки получат его со значением `false`.  

```
/commandbuilder addflag <flagName>
```
📌 **Пример:**  
```
/commandbuilder addflag newbie
```
👉 В `flags.yml` появится:  
```yaml
defaults:
  - newbie
```
**Теперь у всех новых игроков `newbie=false` по умолчанию.**  

---

### **📌 Удалить флаг у всех игроков**  
```
/commandbuilder removeflag <flagName>
```
📌 **Пример:**  
```
/commandbuilder removeflag newbie
```
👉 Этот флаг **полностью удаляется**:  
- **Из дефолтов** (`defaults:`).  
- **У всех игроков**, у которых он был установлен.  

---

## **5.2. Изменение флагов у игроков**  

### **📌 Установить флаг игроку**  
```
/commandbuilder setflag <player> <flagName>=<true|false>
```
📌 **Пример:**  
```
/commandbuilder setflag Steve has_quest=true
```
👉 Теперь у игрока **Стива** `has_quest=true`.  

---

## **5.3. Проверка флагов (`checkflag`)**  

### **📌 Использование в `commands.yml`**  
Флаг можно **проверить** перед выполнением действий:  
```yaml
- "checkflag:has_quest=false message:\"&cТы еще не начинал этот квест!\" setflag:has_quest=true"
```
📌 Как это работает?  
1. **Если** `has_quest=false`, игрок получит сообщение **"&cТы еще не начинал этот квест!"**.  
2. **Затем** флаг `has_quest` изменится на `true`.  
3. **Если у игрока уже `has_quest=true`**, эта строка **не сработает**.  

---

### **📌 Использование через команды (`addaction`)**  
Вы можете настроить `checkflag` без редактирования `commands.yml`:  
```
/commandbuilder addaction queststart checkflag "has_quest=false message:\"&cТы еще не начинал этот квест!\" setflag:has_quest=true"
```
👉 В `commands.yml` запишется:  
```yaml
- "checkflag:has_quest=false message:\"&cТы еще не начинал этот квест!\" setflag:has_quest=true"
```
Теперь при `/queststart` будет **автоматическая проверка** флага.

---

## **5.4. Просмотр всех флагов**  

### **📌 Посмотреть список флагов**  
Вывести **все существующие** флаги:  
```
/commandbuilder listflags
```
📌 **Пример вывода:**  
```
Список флагов:
 - has_quest
 - newbie
 - opened_chest
```

---

## **5.5. Перезагрузка флагов (`reload`)**  

```
/commandbuilder reload
```
📌 Теперь `reload` **моментально обновляет** `commands.yml` и `flags.yml`, загружая их в память без перезапуска сервера.  

👉 После изменений в `flags.yml` просто выполните `/commandbuilder reload`, и **все изменения сразу применятся**.  

---

## **5.6. Автодополнение (`TabComplete`)**  

Теперь **на каждом этапе** набора команды админ получает подсказки.

📌 **Примеры:**  

1️⃣ Вводим `/commandbuilder setflag <TAB>`  
   ```
   Steve  Alex  Notch  (список онлайн-игроков)
   ```

2️⃣ Вводим `/commandbuilder setflag Steve <TAB>`  
   ```
   has_quest  newbie  opened_chest  (список всех флагов)
   ```

3️⃣ Вводим `/commandbuilder setflag Steve has_quest=<TAB>`  
   ```
   true  false
   ```