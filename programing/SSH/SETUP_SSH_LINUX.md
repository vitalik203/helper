🔹 1️⃣ Перевір чи встановлений SSH

У Linux OpenSSH майже завжди вже встановлений.

Відкрий термінал і введи:

```plaintext
ssh -V
```

Якщо бачиш версію — все ок ✅

Якщо команда не знайдена:

Ubuntu / Debian:
sudo apt install openssh-client

Arch:

```plaintext
sudo pacman -S openssh
```

Fedora:

```plaintext
sudo dnf install openssh
```

🔹 2️⃣ Згенерувати SSH ключ

У терміналі:

```plaintext
ssh-keygen -t ed25519 -C "your_email@example.com"
```

📌 Якщо дуже стара система:

```plaintext
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

Після запуску:

Enter file in which to save the key:

Просто натисни Enter

Ключ збережеться у:

/home/ТВОЄ_ІМЯ/.ssh/

Далі:

Enter passphrase:

👉 Можеш залишити пустим
або задати пароль для безпеки.

🔹 3️⃣ Додати ключ в SSH Agent

Запусти агент:

```plaintext
eval "$(ssh-agent -s)"
```

Додай ключ:

```plaintext
ssh-add ~/.ssh/id_ed25519
```

🔹 4️⃣ Скопіювати публічний ключ

```plaintext
cat ~/.ssh/id_ed25519.pub
```

Скопіюй весь текст (починається з ssh-ed25519).

🔹 5️⃣ Додати ключ у GitHub / GitLab / VPS

Для GitHub:

Settings

SSH and GPG keys

New SSH key

Вставити ключ

Так само вставляється .pub файл на:

GitLab

DigitalOcean

VPS

сервер

🔹 6️⃣ Перевірити підключення

```plaintext
ssh -T git@github.com
```

Побачиш:

Hi username! You've successfully authenticated...

📂 Де лежать ключі в Linux?

```plaintext
~/.ssh/
```

або повний шлях:

/home/ТВОЄ_ІМЯ/.ssh/

Файл Що це
id_ed25519 🔒 приватний (нікому не давати)
id_ed25519.pub 🌍 публічний (вставляється на сервери)
🔹 Як отримати ПУБЛІЧНИЙ ключ

```plaintext
cat ~/.ssh/id_ed25519.pub
```

🔹 Як подивитися ПРИВАТНИЙ ключ

```plaintext
cat ~/.ssh/id_ed25519
```

⚠ Але його нікуди не передають.

🔥 Корисні перевірки

Перевірити які ключі є:

```plaintext
ls -la ~/.ssh
```

Перевірити які ключі додані в агент:

```plaintext
ssh-add -l
```
