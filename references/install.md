# Свежий Node без root

Скрипт берёт текущий LTS с nodejs.org и распаковывает его в `~/.local/node/`. Сохрани его `write_file` как `tools/getnode.py` и запусти `python3 -I tools/getnode.py` (`run_command`, таймаут 300).

```python
import json, os, tarfile, urllib.request
idx = json.load(urllib.request.urlopen("https://nodejs.org/dist/index.json", timeout=60))
lts = next(v for v in idx if v["lts"])
ver = lts["version"]
dest = os.path.expanduser("~/.local/node")
os.makedirs(dest, exist_ok=True)
name = f"node-{ver}-linux-x64"
if not os.path.isdir(os.path.join(dest, name)):
    url = f"https://nodejs.org/dist/{ver}/{name}.tar.xz"
    path, _ = urllib.request.urlretrieve(url)
    with tarfile.open(path) as t:
        t.extractall(dest, filter="data")
print(ver, os.path.join(dest, name, "bin"))
```

Скрипт печатает версию и путь к `bin`. Дальше — в начале каждой команды:

```bash
export PATH=$HOME/.local/node/node-vXX.Y.Z-linux-x64/bin:$PATH; node -v
```

Проверка: `node -v` показывает новую версию, `npm -v` — новый npm.

## Если нужна конкретная мажорная версия
Проект требует `engines.node` или есть `.nvmrc`: выбери в скрипте `next(v for v in idx if v["version"].startswith("v22."))`. Версии лежат рядом, переключение — другим `PATH`.

## Заметки
- Не используй `sudo`, `apt` и `nvm` — root нет, а nvm требует профиль оболочки, который между командами не сохраняется.
- `npm install -g` пишет в папку этой версии Node — это нормально, root не нужен.
- Кеш npm в `~/.npm`; если место кончается — `npm cache clean --force`.
