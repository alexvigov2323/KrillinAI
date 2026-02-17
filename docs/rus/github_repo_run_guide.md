# Как запускать репозитории с GitHub

Ниже — универсальная схема, которая подходит для большинства проектов.

## 1) Установите базовые инструменты

Обычно нужны:
- `git`
- язык/рантайм проекта (например, `node`, `python`, `go`, `java`)
- менеджер зависимостей (`npm`/`pnpm`/`pip`/`poetry`/`go` и т.д.)

Проверьте, что инструменты доступны:

```bash
git --version
```

## 2) Склонируйте репозиторий

```bash
git clone https://github.com/<owner>/<repo>.git
cd <repo>
```

## 3) Прочитайте README и документацию

Сначала смотрите:
- `README.md`
- `docs/`
- примеры конфигурации: `.env.example`, `config.example.*`

Ищите разделы `Installation`, `Setup`, `Run`, `Development`, `Docker`.

## 4) Установите зависимости

В зависимости от стека:

### Node.js
```bash
npm install
# или
pnpm install
```

### Python
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Go
```bash
go mod download
```

## 5) Настройте переменные окружения

Если есть шаблон:

```bash
cp .env.example .env
```

После этого заполните `.env` нужными значениями (ключи API, URL БД и т.д.).

## 6) Запустите проект

Типовые команды:

```bash
# Node
npm run dev

# Python
python main.py

# Go
go run ./cmd/server
```

## 7) Если проект запускается через Docker

```bash
docker compose up --build
```

Это полезно, когда локально не хочется ставить зависимости.

## 8) Что делать при ошибках

1. Проверьте версию рантайма (часто требуется конкретная версия, например Node 18/20).
2. Убедитесь, что заполнен `.env`.
3. Перечитайте `README` и `FAQ`.
4. Проверьте Issues в GitHub — возможно, это известная проблема.
5. Запустите тесты/линтер, если есть команды в README.

## Быстрый чек-лист

- [ ] `git clone`
- [ ] `cd repo`
- [ ] прочитал `README`
- [ ] установил зависимости
- [ ] настроил `.env`
- [ ] запустил команду старта

