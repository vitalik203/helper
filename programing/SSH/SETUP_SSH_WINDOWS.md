🔹 1️⃣ Перевір чи є SSH

```plaintext
%USERPROFILE%\.ssh
```


ЗАПУСТИТИ SSH AGENT
```plaintext
eval "$(ssh-agent -s)"
```

В Windows 10/11 OpenSSH вже вбудований.

або PowerShell і введи:

ssh -V

Якщо бачиш версію — все ок.
Якщо ні — скажи, покажу як встановити.

🔹 2️⃣ Згенерувати SSH ключ

В PowerShell або Git Bash введи:

```plaintext
ssh-keygen -t ed25519 -C "your_email@example.com"
```

📌 Якщо старий Windows — тоді:

```plaintext
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

Після запуску:

Enter file in which to save the key:

Просто натисни Enter (він збереже в стандартну папку):

C:\Users\ТВОЄ_ІМЯ\.ssh\

Далі:

Enter passphrase:

👉 Можеш залишити пустим (Enter → Enter)
або задати пароль для додаткової безпеки.

🔹 3️⃣ Додати ключ в SSH Agent

У PowerShell:

```plaintext
Start-Service ssh-agent
```

Потім:

```plaintext
ssh-add $env:USERPROFILE\.ssh\id_ed25519
```

```plaintext
ssh-add ~/.ssh/id_ed25519_github
```

🔹 4️⃣ Скопіювати публічний ключ

Виконай:

```plaintext
cat $env:USERPROFILE\.ssh\id_ed25519.pub
```

Скопіюй весь текст (починається з ssh-ed25519).

🔹 5️⃣ Додати ключ у GitHub
Для GitHub:

Зайди в Settings

SSH and GPG keys

New SSH key

Встав ключ

Або якщо використовуєш:

GitLab

VPS

DigitalOcean

сервер кафедри

— туди теж вставляється саме .pub файл.

🔹 6️⃣ Перевірити підключення

```plaintext
ssh -T git@github.com
```

Повинно написати:

Hi username! You've successfully authenticated...

📂 Де лежать ключі?
C:\Users\ТВОЄ_ІМЯ\.ssh\

id_ed25519 → приватний (нікому не давати!)

id_ed25519.pub → публічний (можна вставляти на сервери)

🔹 Як отримати ПУБЛІЧНИЙ ключ (.pub)

У PowerShell:

```plaintext
cat $env:USERPROFILE\.ssh\id_ed25519.pub
```

або

```plaintext
type $env:USERPROFILE\.ssh\id_ed25519.pub
```

Скопіюй весь текст — це той, який вставляється в GitHub / сервер.

🔹 Як подивитися ПРИВАТНИЙ ключ

```plaintext
cat $env:USERPROFILE\.ssh\id_ed25519
```
