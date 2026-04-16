# 📘 Руководство по Git и GitHub для команды Элинж

> Практическое пособие: от первой установки до решения реальных проблем.
> Кодовые примеры — копируй и вставляй в терминал.

Если ты впервые работаешь с Git — читай сверху вниз. Если забыл конкретную команду — [содержание](#содержание) → нужный раздел.

---

## Содержание

1. [Что такое Git и GitHub (простыми словами)](#1-что-такое-git-и-github)
2. [Установка Git](#2-установка-git)
3. [Установка GitHub CLI (gh)](#3-установка-github-cli)
4. [Первая настройка — имя, email, ключи](#4-первая-настройка)
5. [Авторизация: gh auth login](#5-авторизация-gh-auth-login)
6. [Клонирование репозитория](#6-клонирование-репозитория)
7. [Базовый цикл работы: изменил → закоммитил → запушил](#7-базовый-цикл-работы)
8. [Статус, история, разница](#8-статус-история-разница)
9. [Ветки (branch)](#9-ветки)
10. [Слияние веток (merge) и rebase](#10-слияние-и-rebase)
11. [Конфликты — что это и как разрешать](#11-конфликты)
12. [Pull Request (PR)](#12-pull-request)
13. [.gitignore — что не коммитить](#13-gitignore)
14. [Теги и релизы](#14-теги-и-релизы)
15. [Типичные ошибки и как их починить](#15-типичные-ошибки)
16. [Шпаргалка команд — одним экраном](#16-шпаргалка-команд)
17. [Работа через VS Code / Cursor (без терминала)](#17-работа-через-vs-code)
18. [Правила организации Элинж](#18-правила-организации-элинж)

---

## 1. Что такое Git и GitHub

**Git** — программа для хранения истории изменений твоих файлов. Установлена на твоём компьютере локально. Каждое сохранение в Git называется **коммит** — это снапшот всех файлов проекта на определённый момент.

**GitHub** — это сайт, который хранит копии Git-репозиториев в облаке. Нужен чтобы:
- работать командой над одним проектом
- иметь бэкап кода
- видеть чужие изменения
- обсуждать правки через Pull Request

**Аналогия:** Git = твой Word с историей версий; GitHub = Google Drive куда ты эти Word-файлы заливаешь.

### Ключевые понятия

| Термин | Что это |
|---|---|
| **Репозиторий (repo)** | Папка с твоим проектом + скрытая папка `.git` с историей |
| **Коммит (commit)** | Сохранение состояния проекта + сообщение "что изменил" |
| **Ветка (branch)** | Параллельная линия разработки. Главная обычно `main` или `master` |
| **Remote** | Ссылка на удалённый репо (на GitHub). Обычно называется `origin` |
| **Push** | Отправить свои коммиты на GitHub |
| **Pull** | Скачать чужие коммиты с GitHub |
| **Clone** | Полностью скачать репо себе на компьютер (первый раз) |
| **Fork** | Сделать свою копию чужого репо на GitHub |
| **Pull Request (PR)** | Предложить вливание своих изменений в основной репо |

---

## 2. Установка Git

### Windows

1. Скачай установщик: **https://git-scm.com/download/win**
2. Запусти `.exe`, жми **Next** на всех экранах (дефолтные настройки ОК).
3. На экране **"Choosing the default editor"** можно выбрать **VS Code** если установлен.
4. На **"Adjusting your PATH environment"** выбери **"Git from the command line and also from 3rd-party software"**.
5. На **"Choosing HTTPS transport backend"** — **"Use the OpenSSL library"**.
6. На **"Configuring the line ending conversions"** — **"Checkout Windows-style, commit Unix-style line endings"** (важно для смешанных команд).

После установки открой **Git Bash** (поставится вместе с Git):

```bash
git --version
```

Должно показать: `git version 2.xx.x.windows.x`.

### macOS

```bash
# Если есть Homebrew:
brew install git

# Или через Xcode Command Line Tools:
xcode-select --install
```

### Linux (Ubuntu/Debian)

```bash
sudo apt update
sudo apt install git
```

---

## 3. Установка GitHub CLI

**GitHub CLI (`gh`)** — удобная программа для работы с GitHub из терминала: создание репо, PR, логин без возни с токенами.

### Windows

**Вариант А — winget (проще всего):**
```bash
winget install --id GitHub.cli --accept-source-agreements --accept-package-agreements
```

**Вариант Б — Chocolatey (если уже стоит):**
```bash
choco install gh -y
```

**Вариант В — ручная установка:**
Скачай MSI с **https://cli.github.com/** и запусти.

После установки **перезапусти терминал** и проверь:
```bash
gh --version
```

Должно быть: `gh version 2.xx.x`.

### macOS

```bash
brew install gh
```

### Linux

См. инструкции для своего дистрибутива: https://github.com/cli/cli/blob/trunk/docs/install_linux.md

---

## 4. Первая настройка

### Имя и email для коммитов

Каждый коммит подписывается твоим именем/email. **Сделай это один раз** на своём компьютере:

```bash
git config --global user.name "Иван Петров"
git config --global user.email "ivan.petrov@elinzh.ru"
```

Проверить:
```bash
git config --global --list
```

### Цветной вывод и нормальный редактор

```bash
git config --global color.ui auto
git config --global core.editor "code --wait"   # если стоит VS Code
# или:
git config --global core.editor "notepad"        # Windows Notepad
```

### Windows-специфичное: перевод строк

```bash
git config --global core.autocrlf true
```

(Git автоматически конвертирует `\r\n` при checkout и `\n` при commit. Нужно когда в команде есть Mac/Linux разработчики.)

---

## 5. Авторизация: gh auth login

GitHub больше не разрешает логиниться по паролю. Нужен либо токен, либо gh CLI.

### Через gh CLI (рекомендуется)

```bash
gh auth login
```

Интерактивный мастер спросит:

```
? Where do you use GitHub? → GitHub.com
? What is your preferred protocol for Git operations on this host? → HTTPS
? Authenticate Git with your GitHub credentials? → Yes
? How would you like to authenticate GitHub CLI? → Login with a web browser
```

Покажет код типа `ABCD-1234` и скажет "нажми Enter" — нажми. Откроется браузер, введи код, подтверди.

В конце должно быть:
```
✓ Authentication complete.
✓ Logged in as TwojNik
```

Проверить:
```bash
gh auth status
```

Должно показать:
```
github.com
  ✓ Logged in to github.com account TwojNik (keyring)
  ✓ Git operations protocol: https
  - Token scopes: 'gist', 'read:org', 'repo', 'workflow'
```

### Через Personal Access Token (альтернатива)

1. Зайди на **https://github.com/settings/tokens**
2. **Generate new token → classic**
3. Scope отметь: `repo`, `workflow`, `read:org`
4. Скопируй токен (начинается с `ghp_...`) — **показывается только один раз**!
5. В терминале:

```bash
# Windows / macOS / Linux:
gh auth login --with-token < token.txt
# или вставить напрямую:
echo ghp_ВАШ_ТОКЕН | gh auth login --with-token
```

---

## 6. Клонирование репозитория

Клонирование = скачать репо себе на комп.

### Проще всего — через gh

```bash
gh repo clone Elinzh-Engineering/elinzh-power-board-std
cd elinzh-power-board-std
```

### Через git напрямую

```bash
git clone https://github.com/Elinzh-Engineering/elinzh-power-board-std.git
cd elinzh-power-board-std
```

После клонирования ты увидишь все файлы + скрытую папку `.git` (не трогай её).

---

## 7. Базовый цикл работы

Самый частый сценарий: **изменил файл → сохранил в историю → отправил коллегам**.

### Шаг 1. Изменить файл

Открой `README.md` в любом редакторе, поправь что-нибудь, сохрани.

### Шаг 2. Посмотреть что изменилось

```bash
git status
```

Покажет:
```
Changes not staged for commit:
        modified:   README.md
```

### Шаг 3. Добавить в "корзину" для коммита (staging)

```bash
git add README.md

# или сразу все изменённые файлы:
git add -A
```

### Шаг 4. Закоммитить

```bash
git commit -m "Исправить опечатку в разделе 3"
```

### Шаг 5. Отправить на GitHub

```bash
git push
```

**Всё!** Твои коллеги теперь могут сделать `git pull` и получить твои изменения.

### Перед пушем — подтяни чужие изменения

Если коллега пушил раньше тебя — сначала:

```bash
git pull
```

Иначе `git push` отвергнёт с ошибкой `rejected: non-fast-forward`.

---

## 8. Статус, история, разница

### `git status` — что сейчас изменено

```bash
git status
```

### `git log` — история коммитов

```bash
git log                          # полный вывод
git log --oneline                # каждый коммит одной строкой
git log --oneline -10            # последние 10
git log --graph --oneline --all  # граф всех веток
```

### `git diff` — что именно изменилось

```bash
git diff                    # незакоммиченные изменения
git diff --staged           # что уже в staging
git diff HEAD~1             # разница с прошлым коммитом
git diff main feature-X     # разница между ветками
```

### `git show <hash>` — посмотреть коммит

```bash
git show abc123             # полный дифф коммита abc123
```

---

## 9. Ветки

**Ветка** — параллельная линия разработки. Например, `main` = прод, `feature-auth` = ты добавляешь логин.

### Посмотреть ветки

```bash
git branch                  # локальные
git branch -a               # включая удалённые
```

### Создать новую ветку и переключиться на неё

```bash
git checkout -b feature-auth
# или (новый синтаксис):
git switch -c feature-auth
```

### Переключиться на существующую ветку

```bash
git checkout main
# или:
git switch main
```

### Удалить ветку

```bash
git branch -d feature-auth        # безопасно (не удалит если не влита)
git branch -D feature-auth        # принудительно (осторожно!)
```

### Запушить новую ветку впервые

```bash
git push -u origin feature-auth
```

`-u` = "запомни что эта локальная ветка связана с удалённой". Дальше можно просто `git push`.

---

## 10. Слияние и rebase

Есть два способа объединить ветки: **merge** и **rebase**. Оба работают, но по-разному.

### Merge — безопасный, создаёт merge-коммит

```bash
git checkout main
git merge feature-auth
```

Создастся новый коммит "Merge branch 'feature-auth'". История ветвится и сливается — видно откуда что пришло.

### Rebase — "переклеить" коммиты на другую ветку

```bash
git checkout feature-auth
git rebase main
```

Твои коммиты из `feature-auth` будут перенесены поверх последнего коммита `main`. История становится линейной.

**Когда что использовать:**
- **merge** — если ты уже запушил ветку и над ней работают другие;
- **rebase** — если ветка только твоя (никто не клонировал), хочется чистой истории.

### `pull` с rebase

По умолчанию `git pull` делает merge. Если хочешь rebase:

```bash
git pull --rebase
```

Или настроить глобально (рекомендуется):
```bash
git config --global pull.rebase true
```

---

## 11. Конфликты

**Конфликт** = ты и коллега изменили одну и ту же строку в одном файле. Git не знает какую версию оставить — просит тебя разобраться.

### Как это выглядит

После `git merge` или `git pull` увидишь:

```
Auto-merging README.md
CONFLICT (content): Merge conflict in README.md
Automatic merge failed; fix conflicts and then commit the result.
```

Открой `README.md` — там будут маркеры:

```
<<<<<<< HEAD
Твоя версия строки.
=======
Версия коллеги.
>>>>>>> feature-auth
```

### Как разрешить

1. **Реши** какую версию оставить (или скомбинируй).
2. **Удали** маркеры `<<<<<<<`, `=======`, `>>>>>>>`.
3. **Сохрани** файл.
4. Скажи Git'у что разрешил:

```bash
git add README.md
git commit               # если был merge
# или:
git rebase --continue    # если был rebase
```

### Хитрости

**Принудительно взять свою версию:**
```bash
git checkout --ours README.md     # в merge: твоя; в rebase: версия с remote (!)
git checkout --theirs README.md   # наоборот
```

**Отменить merge / rebase и вернуться к началу:**
```bash
git merge --abort
# или:
git rebase --abort
```

---

## 12. Pull Request

**PR** = "посмотрите мои изменения перед тем как влить в main". Используется когда нужен code review.

### Стандартный workflow

```bash
# 1. Создать ветку
git checkout -b fix-temperature-threshold

# 2. Внести изменения, закоммитить
git add -A
git commit -m "Снизить порог разморозки до -5°C"

# 3. Запушить
git push -u origin fix-temperature-threshold

# 4. Создать PR через gh
gh pr create --title "Снизить порог разморозки" \
             --body "Жалобы от эксплуатации — лёд не успевает растаять при -3°C."
```

Или через сайт: после `git push` GitHub покажет ссылку "Create pull request" — кликнуть.

### Как посмотреть открытые PR

```bash
gh pr list
gh pr view 42                    # детали PR #42
gh pr diff 42                    # дифф PR #42
gh pr checkout 42                # скачать ветку PR локально
```

### Ревьюверу — одобрить и влить

```bash
gh pr review 42 --approve
gh pr merge 42 --squash          # слить "сквошем" (один коммит)
```

---

## 13. .gitignore

Файл `.gitignore` в корне репо говорит Git'у "эти файлы не трогай".

### Типичное содержимое для MPLAB-проектов Элинж

```gitignore
# Build artifacts MPLAB
*.o
*.cof
*.hex
*.err
*.lst
*.map
*.mcs
*.mcw

# Backup / temp
*.bak
*.tmp
*~

# IDE
.vscode/
.idea/

# OS
.DS_Store
Thumbs.db
```

### Если файл УЖЕ закоммичен — gitignore не поможет

Нужно удалить из истории:

```bash
git rm --cached секреты.txt
echo "секреты.txt" >> .gitignore
git commit -m "Убрать секреты из репо"
```

---

## 14. Теги и релизы

**Тег** = закладка на конкретный коммит (например `v1.0`).

### Создать тег

```bash
git tag v1.0                                # лёгкий тег
git tag -a v1.0 -m "Первый стабильный релиз"  # аннотированный (рекомендуется)
git push origin v1.0                        # отправить тег на GitHub
git push --tags                             # все теги разом
```

### Посмотреть теги

```bash
git tag -l
```

### Создать Release на GitHub

```bash
gh release create v1.0 --title "Версия 1.0" --notes "Исправлены баги XYZ."

# приложить файлы (например собранную прошивку):
gh release create v1.0 cond.hex --title "Версия 1.0"
```

---

## 15. Типичные ошибки

### "rejected non-fast-forward" при push

```
! [rejected]        main -> main (fetch first)
```

**Причина:** кто-то запушил раньше тебя.
**Решение:**
```bash
git pull --rebase
git push
```

### "fatal: refusing to merge unrelated histories"

**Причина:** ты пытаешься влить репо, созданные независимо.
**Решение (осторожно, убедись что нужно):**
```bash
git pull --rebase --allow-unrelated-histories
```

### "detached HEAD"

**Причина:** ты переключился на конкретный коммит или тег, а не на ветку. Изменения не на ветке — потеряются.
**Решение:**
```bash
git switch -c новая-ветка    # сохранить изменения в новую ветку
# или:
git switch main              # вернуться на main (изменения потеряются!)
```

### Случайно закоммитил секреты / большой файл

```bash
# Удалить последний коммит, сохранив изменения в рабочей папке:
git reset --soft HEAD~1

# Удалить последний коммит И изменения (осторожно!):
git reset --hard HEAD~1

# Если уже запушил — только force-push (опасно для команды):
git push --force-with-lease origin main
```

### Случайно закоммитил в неправильную ветку

```bash
# Переместить последний коммит на другую ветку:
git branch правильная-ветка               # создать закладку на текущий коммит
git reset --hard HEAD~1                   # убрать коммит с текущей ветки
git checkout правильная-ветка             # переключиться на правильную
```

### Хочу отменить изменения в файле (до коммита)

```bash
git checkout -- файл.txt     # старый синтаксис
git restore файл.txt         # новый синтаксис
```

### Хочу убрать файл из staging (без потери изменений)

```bash
git restore --staged файл.txt
# или старое:
git reset HEAD файл.txt
```

### "Your branch is ahead of 'origin/main' by N commits"

Просто `git push` — коммиты уйдут на GitHub.

### Потерял коммит, но он был!

```bash
git reflog               # журнал ВСЕХ действий (включая удалённые коммиты)
git reset --hard abc123  # восстановить состояние на коммит abc123 из reflog
```

Git хранит коммиты ~90 дней даже после удаления — практически всё можно вернуть.

---

## 16. Шпаргалка команд

```bash
# === НАСТРОЙКА ===
git config --global user.name "Ты"
git config --global user.email "ты@elinzh.ru"
gh auth login

# === СКАЧАТЬ / НАЧАТЬ ===
gh repo clone Elinzh-Engineering/elinzh-power-board-std
# ИЛИ
git init -b main              # создать новый локальный репо
git remote add origin <url>

# === ЦИКЛ РАБОТЫ ===
git status                    # что изменено
git add -A                    # всё в staging
git commit -m "Сообщение"     # сохранить
git push                      # отправить

# === СИНХРОНИЗАЦИЯ ===
git pull                      # забрать чужие изменения
git pull --rebase             # тоже, но без merge-коммита
git fetch                     # только проверить (без merge)

# === ВЕТКИ ===
git switch -c ветка           # новая ветка
git switch main               # переключиться
git branch -d ветка           # удалить ветку
git push -u origin ветка      # первый пуш новой ветки

# === ИСТОРИЯ ===
git log --oneline -20         # последние 20
git diff                      # что изменено
git show <hash>               # детали коммита

# === PR ===
gh pr create                  # создать PR
gh pr list                    # открытые PR
gh pr checkout <номер>        # скачать ветку PR
gh pr merge <номер> --squash  # влить PR

# === ОТМЕНА ===
git restore файл              # откатить изменения
git restore --staged файл     # убрать из staging
git reset --soft HEAD~1       # отменить последний commit, сохранив изменения
git revert <hash>             # создать "анти-коммит" (безопасно, даже после push)

# === СПАСЕНИЕ ===
git reflog                    # история ВСЕГО (включая удалённые коммиты)
git stash                     # временно спрятать незакоммиченное
git stash pop                 # вернуть из stash
```

---

## 17. Работа через VS Code

Если терминал пугает — всё то же самое можно делать мышкой.

### Установить расширение

В VS Code / Cursor открой Extensions (Ctrl+Shift+X), поставь **GitLens** — визуализирует историю и ветки.

Git встроен в VS Code изначально:
- **Левая панель → "Source Control"** (иконка с тремя точками и линиями)
- Показывает изменённые файлы
- Внизу — поле для сообщения коммита и кнопка `✓ Commit`
- `…` в правом верхнем углу → `Push`, `Pull`, `Branch` и т.д.

### Типичный поток в VS Code

1. Измени файл → он подсветится в Source Control.
2. Нажми `+` возле файла — он перейдёт в "Staged Changes".
3. Введи сообщение коммита → `Ctrl+Enter`.
4. Внизу слева строка статуса — клик на ↑↓ для push/pull.

### GitHub CLI встроен в Cursor Agent

В Cursor'е можно просто говорить "создай PR" — агент выполнит `gh pr create`.

---

## 18. Правила организации Элинж

Эти правила обязательны для всех наших репозиториев:

### Никогда не коммитить

- 🚫 Пароли, API-ключи, токены — **только в переменных окружения**
- 🚫 `.env` файлы с реальными данными
- 🚫 Бинарники сборки MPLAB (`.hex`, `.cof`, `.o`, `.err`, `.lst`, `.map`) — всегда в `.gitignore`
- 🚫 Приватные сертификаты (`.pem`, `.key`, `.p12`)

### Именование

- Репозитории: `kebab-case` (например `elinzh-power-board-std`)
- Ветки фич: `feature/что-то` или `fix/баг-в-чём-то`
- Коммиты: на русском, в повелительном наклонении ("Добавить X", "Исправить Y")

### Защита main

Ветка `main` защищена — прямой push запрещён. Все изменения через **Pull Request**.

Исключение: можно пушить прямо если ты инженер-админ и PR будет "шумом" (например опечатка в README).

### Подписи в коммитах AI-помощника

Если использовал Claude / Copilot / агента — добавляй подпись:

```
Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>
```

Это для прозрачности — коллеги знают где code review особенно нужен.

---

## Обратная связь

Нашёл ошибку в этом руководстве? Непонятно написано?

- Открой Issue: https://github.com/Elinzh-Engineering/elinzh-git-guide/issues
- Или сам сделай PR — это же open source 🙂

---

*Руководство актуально на: апрель 2026. Поддерживается командой Элинж.*
