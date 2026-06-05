# LAB — день 2

Отчёт о выполнении домашнего задания дня 2 в рамках курса ["Интенсив по погружению в GIT"](https://slurm.io/git-intensive): настройка `gitconfig` и SSH, создание публичного репозитория, наполнение его служебными и стандартными файлами.

## Содержание

- [LAB — день 2](#lab--день-2)
  - [Содержание](#содержание)
  - [Настройка gitconfig](#настройка-gitconfig)
  - [SSH-ключ и подключение к GitHub](#ssh-ключ-и-подключение-к-github)
  - [Создание репозитория](#создание-репозитория)
  - [Служебные файлы](#служебные-файлы)
    - [`.gitignore`](#gitignore)
    - [`.gitattributes`](#gitattributes)
  - [Стандартные файлы и выбор лицензии](#стандартные-файлы-и-выбор-лицензии)
    - [Почему именно эта лицензия](#почему-именно-эта-лицензия)
  - [Markdown](#markdown)
  - [Финальный пуш](#финальный-пуш)

## Настройка gitconfig

Установлена по умолчанию ветка, заполненные данные пользователя, в качестве редактора выбран vim (так как работаю с ВМ на Linux).
Алиасы взял из примеров
```
        st = status
        lg = log --oneline --graph --all --decorate
        last = log -1 HEAD --stat
        undo = reset HEAD~1 --mixed
```

Скриншот вывода `git config --global --list`:

![git config --global --list](screenshots/01-gitconfig.png)

Полный фрагмент моего конфига — в файле [`gitconfig.example`](gitconfig.example).

## SSH-ключ и подключение к GitHub

Использовал (`ed25519`), сейчас это уже стандарт. `~/.ssh/config` наполнен из примера с использованием passphrase. 

Скриншот ответа GitHub на `ssh -T git@github.com`:

![ssh -T git@github.com](screenshots/02-ssh.png)

Фрагмент моего `~/.ssh/config` — в файле [`ssh_config.example`](ssh_config.example).

## Создание репозитория

Репозиторий был создан сразу с видимостью Public, без README и license. Файл для license был создан на примере шаблона из GitHub. Всё было собрано локально и далее запушино в репозиторий.

Скриншот свежесозданного репозитория:

![Создание репозитория](screenshots/03-repo-created.png)

## Служебные файлы

### `.gitignore`

Стек: `<Python>`. Выбра, потому что с ним работал.

За основу взял шаблон с `https://www.toptal.com/developers/gitignore/api/python` и оставил только правила для env, pip logs,PyInstaller и Python.

### `.gitattributes`

Минимум — `* text=auto` для нормализации переносов строк между macOS/Linux и Windows. Дополнительные правила:
```text
*.sh text eol=lf
*.bat text eol=crlf
*.png binary
```

## Стандартные файлы и выбор лицензии

В корне лежат:

- [`README.md`](README.md) — визитка проекта.
- [`CHANGELOG.md`](CHANGELOG.md) — формат Keep a Changelog.
- [`LICENSE`](LICENSE) — выбранная лицензия.
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — как контрибьютить.
- [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) — Contributor Covenant.
- [`SECURITY.md`](SECURITY.md) — политика раскрытия уязвимостей.

### Почему именно эта лицензия
Пусть каждый пользуется как ему хочется, мне не жалко
Ссылка на дерево решений: https://choosealicense.com/]

## Markdown


В этом отчёте и в `README.md` использованы:

- заголовки `H1`/`H2`/`H3`;
- оглавление в начале со ссылками на якоря;
- блоки кода с подсветкой (`bash`, `text`);
- сворачиваемый блок (см. ниже);
- ссылки на внешние URL.

<details>
<summary>Как сменить url репозитория</summary>
```
git remote set-url --push origin <push-URL>
git remote set-url origin <fetch-URL>
```

</details>

## Финальный пуш

Ветка изначально создавалась main и push прозиводился в main. Предупреждений не было. Проверка что репозиторий публичный производилась из режима Инкогнито без авторизации.
Терминал с пушем:

![git push](screenshots/04-push.png)

Главная страница репозитория после пуша:

![Главная страница репо](screenshots/05-rendered-readme.png)