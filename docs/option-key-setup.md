# ⌨️ Настройка Option (Alt) key для Sesh

## Проблема

На Mac клавиша **Option** = **Alt**, но по умолчанию в терминалах она используется для ввода специальных символов.

Нам нужно настроить её как **Meta key** чтобы работал биндинг **Option-s** (Alt-s).

---

## 🎯 Рекомендация: Используйте iTerm2 или Kitty

**VS Code терминал** работает, но **iTerm2** и **Kitty** гораздо лучше для:
- Работы с tmux
- Производительности
- Настройки горячих клавиш
- Цветов и шрифтов

---

## 🔧 Настройка для iTerm2 (Рекомендуется!)

### Шаг 1: Откройте iTerm2
```bash
open -a iTerm
```

### Шаг 2: Откройте настройки
**Меню:** iTerm2 → Settings (или `Cmd + ,`)

### Шаг 3: Настройте Option key

1. Перейдите в **Profiles** → **Keys**
2. Внизу найдите **Left Option key** (или **Right Option key**)
3. Измените на **Esc+** (это и есть Meta key)

![iTerm2 Option Key Setting](https://i.imgur.com/example.png)

### Шаг 4: Проверьте

Откройте новую вкладку в iTerm2 и нажмите **Option-s**.

Должно открыться меню sesh! ✅

---

## 🔧 Настройка для Kitty

### Шаг 1: Откройте конфиг Kitty

```bash
code ~/.config/kitty/kitty.conf
# или
open -a "Sublime Text" ~/.config/kitty/kitty.conf
```

Если файла нет, создайте:
```bash
mkdir -p ~/.config/kitty
touch ~/.config/kitty/kitty.conf
```

### Шаг 2: Добавьте настройку Option key

Добавьте в конфиг:
```bash
# Use Option as Alt/Meta key
macos_option_as_alt yes
```

### Шаг 3: Перезапустите Kitty

```bash
# Закройте и откройте Kitty заново
killall kitty && open -a kitty
```

### Шаг 4: Проверьте

Нажмите **Option-s** в Kitty — должно работать! ✅

---

## 🔧 Настройка для VS Code терминала

Если всё-таки хотите использовать VS Code терминал:

### Шаг 1: Откройте настройки VS Code

**Меню:** Code → Settings (или `Cmd + ,`)

### Шаг 2: Найдите настройку

В поиске введите:
```
terminal.integrated.macOptionIsMeta
```

### Шаг 3: Включите настройку

Поставьте галочку на:
```
Terminal › Integrated › Mac Option Is Meta
```

Или добавьте в `settings.json`:
```json
{
  "terminal.integrated.macOptionIsMeta": true
}
```

### Шаг 4: Перезапустите терминал

Закройте и откройте терминал в VS Code.

---

## 🎹 Альтернативный биндинг (если Option не работает)

Если не хотите менять Option key, можно использовать другой биндинг:

### Вариант 1: Ctrl-o

Откройте `.zshrc`:
```bash
code ~/Workspaces/dotfiles/home/.zshrc
```

Найдите строку:
```bash
bindkey '\es' sesh-sessions  # Alt-s
```

Замените на:
```bash
bindkey '^o' sesh-sessions  # Ctrl-o
```

Сохраните и примените:
```bash
cp ~/Workspaces/dotfiles/home/.zshrc ~/.zshrc
source ~/.zshrc
```

Теперь используйте **Ctrl-o** вместо Option-s!

### Вариант 2: Ctrl-Space

```bash
bindkey '^ ' sesh-sessions  # Ctrl-Space
```

### Вариант 3: Ctrl-g

```bash
bindkey '^g' sesh-sessions  # Ctrl-g
```

Выберите тот который вам удобнее!

---

## ✅ Проверка работы

После настройки проверьте:

```bash
# 1. Перезагрузите конфиг
source ~/.zshrc

# 2. Создайте tmux сессию
tmux new -s test

# 3. Нажмите Option-s (или ваш альтернативный биндинг)
# Должно открыться меню sesh!
```

Если видите меню — всё работает! 🎉

---

## 🤔 Что выбрать?

### Рекомендую:

1. **iTerm2** + Option-s — лучший опыт для tmux
2. **Kitty** + Option-s — быстрый и современный
3. **VS Code** + Ctrl-o — если работаете в основном в VS Code

### Моё мнение:

**iTerm2** — золотой стандарт для терминала на Mac, особенно для работы с tmux.

---

## 📝 Краткая шпаргалка

| Терминал | Настройка |
|----------|-----------|
| **iTerm2** | Settings → Profiles → Keys → Left Option key → **Esc+** |
| **Kitty** | `~/.config/kitty/kitty.conf` → добавить `macos_option_as_alt yes` |
| **VS Code** | Settings → `terminal.integrated.macOptionIsMeta` → **✓** |

| Альтернативные биндинги | В .zshrc замените |
|-------------------------|-------------------|
| **Ctrl-o** | `bindkey '^o' sesh-sessions` |
| **Ctrl-Space** | `bindkey '^ ' sesh-sessions` |
| **Ctrl-g** | `bindkey '^g' sesh-sessions` |

---

## 🆘 Не работает?

```bash
# Проверьте что функция создана
zsh -i -c "type sesh-sessions"
# Должно показать: sesh-sessions is a shell function

# Проверьте текущие биндинги
bindkey | grep sesh
# Должно показать ваш биндинг

# Перезагрузите всё
source ~/.zshrc
tmux kill-server  # убьёт все tmux сессии
```

Если всё равно не работает — используйте альтернативный биндинг (Ctrl-o)!
