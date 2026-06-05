# Домашнее задание — день 2

## Цель

Познакомиться с шестью файлами, которые должны сопровождать полноценный проект (особенно публичный): README, CHANGELOG, LICENSE, CONTRIBUTING, CODE_OF_CONDUCT, SECURITY. Понять, что внутри каждого, зачем он нужен, и какие из них обязательны, а какие — по ситуации.

## Что понадобится

- Текстовый редактор (VS Code, Sublime, любой по вкусу).
- Браузер — будем смотреть рендер на GitHub.

## Что лежит в этой папке

Каталог `samples/` — готовые образцы всех шести файлов для вымышленной утилиты `sample-cli`. Это реалистичные минимальные шаблоны, которые удобно взять как стартовую точку:

- `samples/README.md`
- `samples/CHANGELOG.md`
- `samples/LICENSE`
- `samples/CONTRIBUTING.md`
- `samples/CODE_OF_CONDUCT.md`
- `samples/SECURITY.md`

## Шаги

### 1. Открываем все шесть файлов рядом

Откройте `samples/` в редакторе и прочитайте все шесть файлов подряд. Не пытайтесь сразу их «применить» — просто посмотрите, что там вообще бывает.
- `README.md` — витрина проекта.  О проекте, что это, как запустить, как использовать.
- `CHANGELOG.md` — что менялось от версии к версии, в формате [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/).
- `LICENSE` — юридический статус кода. 
- `CONTRIBUTING.md` — как присоединиться к разработке (флоу, стиль, правила).
- `CODE_OF_CONDUCT.md` — правила общения/поведения в проекте (в случае совместной разработки).
- `SECURITY.md` — как сообщить об уязвимости или иной проблеме с безопасностью.


## Содержание

- [Быстрый старт](#быстрый-старт)
- [Установка](#установка)
- [Использование](#использование)
- [Разработка](#разработка)
- [Лицензия](#лицензия)
- [TODO](#TODO)

## Быстрый старт

```bash
git clone git@github.com:example/sample-cli.git
cd sample-cli
python -m sample_cli --help
```

## Установка

Зависимости: Python 3.11+. Виртуальное окружение по желанию.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Использование

Простейший сценарий:

```bash
python -m sample_cli greet --name "Git Bootcamp"
# → Hello, Git Bootcamp!
```

<details>
<summary>Расширенный сценарий (со сворачиваемым блоком)</summary>

```bash
python -m sample_cli greet --name "Git" --shout
# → HELLO, GIT!
```

Внутри `<details>` можно прятать редко нужные подробности, чтобы основной README оставался коротким.

</details>

## Разработка

- Запуск тестов: `pytest`
- Стиль: `ruff check .`
- Перед PR — см. [CONTRIBUTING.md](CONTRIBUTING.md).

## Лицензия

MIT — см. [LICENSE](LICENSE).


## TODO

- [ ] На машине настроен `~/.gitconfig`: `user.name`, `user.email`, `init.defaultBranch=main`, `core.editor`, минимум 3 алиаса.
- [ ] SSH-ключ сгенерирован, `ssh -T git@github.com` отвечает приветствием с вашим username.
- [ ] Создан публичный репозиторий `git-bootcamp-day-2` на GitHub.
- [ ] В корне репозитория лежат все 11 файлов из раздела «Состав репозитория».
- [ ] `gitconfig.example` и `ssh_config.example` не содержат приватных ключей, реальных токенов, корпоративных данных.
- [ ] `.gitattributes` содержит `* text=auto` и минимум одно дополнительное правило.
- [ ] `LICENSE` соответствует выбранной лицензии; в `LAB.md` есть короткое обоснование выбора.
- [ ] `CHANGELOG.md` оформлен по Keep a Changelog (минимум одна версионная секция или `[Unreleased]`).
- [ ] Суммарно в `README.md` и/или `LAB.md` есть: H1/H2/H3, оглавление с якорями, code block с подсветкой, `<details>`, внешняя ссылка.
- [ ] В `screenshots/` ровно 5 изображений из списка выше; каждое упомянуто в `LAB.md`.
- [ ] Репозиторий публичный, ссылка прислана в чат дня.