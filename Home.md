**Добро пожаловать в русскую версию документации по модулю Advanced Debugger. **
Тут будут расписаны основы по использованию модуля Advanced Debugger.

***

<img width="1492" height="790" alt="Этап 1" src="https://github.com/user-attachments/assets/e0113e16-e877-42f7-b99f-bb86ebfa2a31" />

**Начало работы**

Для начала, установи модуль `advdbg` в терминале твоей среды разработки (IDE)
```bash
pip install advdbg
```

Если хочешь, можешь проверить установку:
```bash
pip show advdbg
```
Если модуль установлен, тебе должно вернуть данные о модуле.

Импортируй в свой код:
```python
from advdbg import AdvDBG
```