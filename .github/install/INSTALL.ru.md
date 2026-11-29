# Как установить

Блок с правилами для постоянного режима приведён [один раз ниже](#правила-для-постоянного-режима); в разделах инструментов даны только команды и ссылка на него.

<details>
<summary><strong>Antigravity (<code>agy</code>)</strong></summary>

### Установка

```bash
agy plugin install https://github.com/Zerrtika/i-have-adhd
```

### Проверка

```bash
agy plugin list
```

### Обновление

```bash
agy plugin uninstall i-have-adhd
agy plugin install https://github.com/Zerrtika/i-have-adhd
```

### Удаление

```bash
agy plugin uninstall i-have-adhd
```

Или оставьте установленным, но выключите: `agy plugin disable i-have-adhd`.

### Постоянный режим (необязательно)

Добавьте в `~/.gemini/GEMINI.md` [блок правил](#правила-для-постоянного-режима).

</details>

<details>
<summary><strong>AstronClaw (свой навык)</strong></summary>

AstronClaw умеет импортировать Markdown-файл как навык. Этот путь использует готовый `SKILL.md`; элементы управления загрузкой описаны в [официальном руководстве по навыкам](https://github.com/iflytek/astronclaw-tutorial/blob/main/docs/guide/astronclaw/skills.md).

Процедура основана на документации AstronClaw, но с этим навыком не проверялась. Перед включением сверьте импортированные инструкции.

### Установка

1. Скачайте [канонический SKILL.md](https://raw.githubusercontent.com/Zerrtika/i-have-adhd/main/skills/i-have-adhd/SKILL.md) и сохраните как `SKILL.md`. Перед загрузкой проверьте содержимое.
2. В AstronClaw откройте **我的技能 (Мои навыки)**, выберите **新建 (Создать)** и загрузите `.md`-файл.
3. Убедитесь, что импортированный навык называется `i-have-adhd`. Доступность управляется через **启用/禁用 (Включить/Выключить)**.

Нужен только Markdown навыка: манифесты плагинов и хуки в эту схему не входят.

### Проверка и активация

Убедитесь, что `i-have-adhd` появился в **Моих навыках**. Через **下载 (Скачать)** сверьте импортированные инструкции с оригиналом, включите навык и попробуйте:

```text
Use the i-have-adhd skill for this conversation. Explain how to create an empty Git repository in a new folder.
```

Проверьте, что ответ начинается с действия и содержит нумерованные шаги. Это ручная проверка; сама по себе успешная загрузка ничего не доказывает.

### Особенность активации

AstronClaw поддерживает и явный вызов, и автоматический. В руководстве не указано, учитывается ли `disable-model-invocation: true`, поэтому когда навык не нужен, используйте **Выключить**. Полагаться на `/i-have-adhd` не обязательно.

Навык просит сохранять стиль до фразы `stop adhd mode` или `normal mode`. Это не меняет переключатель платформы: для чистой сессии выключите навык и начните новый диалог.

### Обновление

Скачайте актуальный `SKILL.md`. Если вы меняли импортированную копию, сначала сохраните её через **下载 (Скачать)**. Для чистой замены удалите старую запись `i-have-adhd`, повторите импорт и проверьте навык в новом диалоге.

### Удаление

В **Моих навыках** выберите `i-have-adhd` и **删除 (Удалить)**, затем начните новый диалог. Чтобы сохранить копию, выберите **Выключить**.

</details>

<details>
<summary><strong>Claude Code</strong></summary>

### Установка

```bash
claude plugin marketplace add Zerrtika/i-have-adhd
claude plugin install i-have-adhd@i-have-adhd
```

Введите `/i-have-adhd`.

### Проверка

```bash
claude plugin list
```

### Обновление

```bash
claude plugin marketplace update i-have-adhd
claude plugin update i-have-adhd@i-have-adhd
```

Первая команда обновляет список маркетплейса, вторая — установленный плагин. Перезапустите Claude Code.

`claude plugin update` пропускает плагин, если `version` не изменился. Если вы поддерживаете форк, после правки правил увеличите `version` в `.claude-plugin/plugin.json`.

### Удаление

```bash
claude plugin uninstall i-have-adhd
claude plugin marketplace remove i-have-adhd
```

Или оставьте установленным, но выключите: `claude plugin disable i-have-adhd`.

### Постоянный режим (необязательно)

Хук `SessionStart` загружает полный набор правил в начале каждой сессии, без `/i-have-adhd`:

```bash
touch ~/.claude/.i-have-adhd-always
```

Если используется нестандартная директория конфигурации, создайте флаг там:

```bash
touch "$CLAUDE_CONFIG_DIR/.i-have-adhd-always"
```

Вернуть режим по запросу:

```bash
rm ~/.claude/.i-have-adhd-always
```

Хук срабатывает только при наличии флага; сама установка ничего не меняет. `stop adhd mode` по-прежнему выключает режим для текущей сессии.

</details>

<details>
<summary><strong>Codex</strong></summary>

### Установка

```bash
codex plugin marketplace add Zerrtika/i-have-adhd --ref main
codex plugin add i-have-adhd@i-have-adhd
```

Навык вызывается явно через `$i-have-adhd`. Codex не активирует его сам.

### Проверка

```bash
codex plugin list
```

### Обновление

```bash
codex plugin marketplace upgrade i-have-adhd
codex plugin remove i-have-adhd
codex plugin add i-have-adhd@i-have-adhd
```

### Удаление

```bash
codex plugin remove i-have-adhd
codex plugin marketplace remove i-have-adhd
```

### Постоянный режим (необязательно)

Добавьте [блок правил](#правила-для-постоянного-режима) в `~/.codex/AGENTS.md`.

</details>

<details>
<summary><strong>Grok (<code>grok</code>)</strong></summary>

Grok загружает уже имеющиеся в репозитории файлы плагина и навыка; отдельный манифест не нужен. Установите из GitHub, включите плагин, затем вызовите навык. Два шага только для Grok: `--trust` (без него хуки и навыки неактивны) и `grok plugin enable` (плагины выключены до включения).

### Установка

```bash
grok plugin install Zerrtika/i-have-adhd --trust
grok plugin enable i-have-adhd
```

Начните новую сессию Grok и введите `/i-have-adhd`. Grok учитывает `disable-model-invocation: true`, поэтому правила не применяются до вызова навыка или включения постоянного режима.

### Проверка

```bash
grok plugin list
grok plugin details i-have-adhd
```

Убедитесь, что `i-have-adhd` указан, включён и содержит навык и хуки.

### Обновление

```bash
grok plugin update i-have-adhd
```

### Удаление

```bash
grok plugin uninstall i-have-adhd --confirm
```

Или оставьте установленным, но выключите: `grok plugin disable i-have-adhd`.

### Постоянный режим (необязательно)

Добавьте [блок правил](#правила-для-постоянного-режима) в `~/.grok/AGENTS.md` или в `~/.grok/rules/i-have-adhd.md` (Grok читает оба файла при старте сессии).

</details>

<details>
<summary><strong>Gemini CLI</strong></summary>

У Gemini CLI нет маркетплейса плагинов, поэтому есть два пути: **пользовательская команда** (включается только вызовом) и **расширение** (постоянный режим после установки). Команда соответствует стандартному поведению навыка; используйте её, если не хотите правила в каждой сессии.

### Установка (команда, по запросу)

```bash
mkdir -p ~/.gemini/commands
curl -fsSL https://raw.githubusercontent.com/Zerrtika/i-have-adhd/main/skills/i-have-adhd/agents/gemini.toml \
  -o ~/.gemini/commands/i-have-adhd.toml
```

Начните новую сессию, введите `/i-have-adhd`. Режим действует до конца сессии.

### Установка (расширение, постоянный режим)

```bash
gemini extensions install https://github.com/Zerrtika/i-have-adhd
```

Расширение загружает `GEMINI.md`, который импортирует полный навык, поэтому правила действуют с первого сообщения. Требуется установленный `git`.

### Проверка

```bash
gemini extensions list          # путь через расширение
ls ~/.gemini/commands           # путь через команду: должен быть i-have-adhd.toml
```

Или введите `/` в сессии и убедитесь, что `i-have-adhd` в списке.

### Обновление

```bash
gemini extensions update i-have-adhd    # путь через расширение
# путь через команду: повторите curl выше
```

### Удаление

```bash
gemini extensions uninstall i-have-adhd    # путь через расширение
rm ~/.gemini/commands/i-have-adhd.toml     # путь через команду
```

</details>

<details>
<summary><strong>GitHub Copilot (VS Code и Copilot CLI)</strong></summary>

Copilot читает Agent Skills напрямую: тот же `SKILL.md`, без преобразования. Он ищет `.github/skills/`, `.claude/skills/` и `.agents/skills/` в проекте, а также `~/.copilot/skills/` и `~/.agents/skills/` глобально.

### Установка

```bash
npx skills add Zerrtika/i-have-adhd -a github-copilot        # текущий проект
npx skills add Zerrtika/i-have-adhd -a github-copilot -g     # все проекты
```

Без CLI скопируйте папку навыка в любую директорию, которую сканирует Copilot:

```bash
git clone https://github.com/Zerrtika/i-have-adhd
mkdir -p ~/.copilot/skills
cp -R i-have-adhd/skills/i-have-adhd ~/.copilot/skills/
```

### Проверка

Введите `/` в поле чата и убедитесь, что `i-have-adhd` появился. Или:

```bash
npx skills list
npx skills ls -g    # если установлено глобально
```

### Обновление

```bash
npx skills update i-have-adhd
```

Или скопируйте папку заново после `git pull`.

### Удаление

```bash
npx skills remove i-have-adhd
```

Или удалите папку `i-have-adhd` из директории навыков.

### Особенность активации

Copilot учитывает `disable-model-invocation`: правила не применяются до вызова навыка, как и в Claude Code (проверено в upstream [#60](https://github.com/ayghri/i-have-adhd/pull/60)).

### Постоянный режим (необязательно)

Добавьте [блок правил](#правила-для-постоянного-режима) в `.github/copilot-instructions.md` проекта (Copilot читает его в каждом чате).

</details>

<details>
<summary><strong>Hermes</strong></summary>

### Установка

```bash
hermes skills install Zerrtika/i-have-adhd/skills/i-have-adhd
```

Введите `/i-have-adhd`. Навык устанавливается в `~/.hermes/skills/` и доступен как slash-команда со следующей сессии.

Хотите сначала посмотреть? Добавьте репозиторий как источник навыков, затем найдите и установите:

```bash
hermes skills tap add Zerrtika/i-have-adhd
hermes skills search adhd
hermes skills install Zerrtika/i-have-adhd/skills/i-have-adhd
```

### Проверка

```bash
hermes skills list
```

### Обновление

```bash
hermes skills update i-have-adhd
```

### Удаление

```bash
hermes skills uninstall i-have-adhd
```

Можно также удалить источник: `hermes skills tap remove Zerrtika/i-have-adhd`.

### Постоянный режим (необязательно)

Добавьте [блок правил](#правила-для-постоянного-режима) в `AGENTS.md` рабочей директории (Hermes читает его для каждой рабочей папки) или в `SOUL.md` для всех сессий.

</details>

<details>
<summary><strong>Kimi Code CLI</strong></summary>

### Установка

Начните сессию Kimi Code, затем:

1. Выполните `/plugins`.
2. Нажмите `Tab`, чтобы выбрать вкладку **Custom**.
3. Вставьте `https://github.com/Zerrtika/i-have-adhd` и нажмите `Enter`.
4. Выберите **Trust and install**.
5. Выполните `/reload` или начните новую сессию.

Правила СДВГ загружаются автоматически при старте сессии. Для явного вызова используйте `/skill:i-have-adhd:i-have-adhd`.

### Обновление

В сессии Kimi Code выполните `/plugins`, поставьте курсор на **I Have ADHD**, нажмите `Enter`.

### Удаление

В сессии Kimi Code выполните `/plugins`, поставьте курсор на **I Have ADHD**, нажмите `D`.

</details>

<details>
<summary><strong>OpenCode</strong></summary>

Плагин поддерживает OpenCode V1 **1.18.29+** и V2. Он регистрирует навык и команду `/i-have-adhd`, а также необязательный постоянный режим. Старые версии V1 требуют обновления или плагина из предыдущего релиза навыка.

### Установка

Для использования во всех проектах:

```bash
git clone https://github.com/Zerrtika/i-have-adhd ~/.config/opencode/vendor/i-have-adhd
mkdir -p ~/.config/opencode/plugins
cat > ~/.config/opencode/plugins/i-have-adhd.js <<'EOF'
export { default } from '../vendor/i-have-adhd/.opencode/plugins/i-have-adhd.mjs';
EOF
```

Для существующей установки V1 оставьте запись `plugin` в `opencode.json`. При переходе на загрузчик выше удалите её.

Начните новую сессию и введите `/i-have-adhd`. Правила действуют до `stop adhd mode` или `normal mode`.

#### Только навык и команда (без постоянного режима)

Из клона скопируйте навык и команду в глобальные директории OpenCode:

```bash
mkdir -p ~/.config/opencode/skills/i-have-adhd ~/.config/opencode/commands
cp skills/i-have-adhd/SKILL.md ~/.config/opencode/skills/i-have-adhd/SKILL.md
cp .opencode/command/i-have-adhd.md ~/.config/opencode/commands/i-have-adhd.md
```

### Проверка

Запустите OpenCode, введите `/` и убедитесь, что `i-have-adhd` есть в списке команд.

### Обновление

```bash
git -C ~/.config/opencode/vendor/i-have-adhd pull
```

При установке копированием сделайте `pull` и скопируйте два файла заново.

### Удаление

Удалите `~/.config/opencode/plugins/i-have-adhd.js`. При установке копированием удалите `~/.config/opencode/skills/i-have-adhd/` и `~/.config/opencode/commands/i-have-adhd.md`. В конфигурационной установке V1 удалите запись `plugin`.

### Постоянный режим (необязательно)

Требует плагин. Флаг добавляет полный набор правил в системный промпт на каждом ходе:

```bash
touch ~/.config/opencode/.i-have-adhd-always
```

`stop adhd mode` или `normal mode` просит агента вернуться к обычному стилю на текущую сессию. Удалите флаг, чтобы остановить автоматическую подстановку:

```bash
rm ~/.config/opencode/.i-have-adhd-always
```

Если задан `XDG_CONFIG_HOME`, замените `~/.config` в этих путях на эту директорию.

</details>

<details>
<summary><strong>Pi</strong></summary>

Pi обнаруживает репозиторий как родной пакет: `extensions/` обеспечивает режим, сохраняющийся в сессии, а `skills/` оставляет обычную точку входа Agent Skills.

### Установка

```bash
pi install https://github.com/Zerrtika/i-have-adhd
```

Начните новую сессию Pi. Переключите режим для текущей сессии:

```text
/i-have-adhd
```

В нижней строке отображается `● ADHD ON`, пока режим активен. Повторная команда выключает его, либо явно:

```text
/i-have-adhd on
/i-have-adhd off
stop adhd mode
```

Как и хук Claude Code, расширение добавляет правила в беседу один раз, а не переписывает системный промпт на каждый запрос, и добавляет их снова после сжатия контекста.

Существующая команда Agent Skills доступна как псевдоним:

```text
/skill:i-have-adhd
```

Новая сессия с включённым режимом:

```bash
pi --adhd
```

### Проверка

```bash
pi list
```

Убедитесь, что GitHub-пакет указан, затем введите `/i-have-adhd` и проверьте `● ADHD ON` в нижней строке.

### Обновление

```bash
pi update https://github.com/Zerrtika/i-have-adhd
```

Или обновите все нефиксированные пакеты: `pi update --extensions`.

### Удаление

```bash
pi remove https://github.com/Zerrtika/i-have-adhd
```

### Постоянный режим (необязательно)

Создайте флаг в директории конфигурации агента Pi:

```bash
touch ~/.pi/agent/.i-have-adhd-always
```

Расширение проверяет флаг при каждой новой, возобновлённой, разветвлённой или перезагруженной сессии. Сохранённый выбор для текущей сессии важнее значения по умолчанию, поэтому `stop adhd mode` оставляет сессию выключенной.

Вернуть режим по запросу:

```bash
rm ~/.pi/agent/.i-have-adhd-always
```

### Конфигурационный файл (необязательно)

Создайте `~/.pi/agent/i-have-adhd.json` в директории конфигурации агента Pi:

```json
{
  "alwaysOn": true,
  "hideStatus": true
}
```

- `alwaysOn`: начинать каждую сессию с активными правилами — то же, что флаг `.i-have-adhd-always`, который по-прежнему работает
- `hideStatus`: скрыть индикатор `● ADHD ON` в строке состояния; правила и команда `/i-have-adhd` продолжают работать

Файл читается один раз при запуске расширения, поэтому после изменения перезапустите Pi. Сохранённый выбор для текущей сессии важнее `alwaysOn`.

Если задан `PI_CODING_AGENT_DIR`, положите `.i-have-adhd-always` туда. После изменения флага выполните `/reload` или начните новую сессию.

</details>

<details>
<summary><strong>Oh My Pi (OMP)</strong></summary>

### Установка

```bash
omp plugin marketplace add Zerrtika/i-have-adhd
omp plugin install --scope user i-have-adhd@i-have-adhd
```

Начните новую сессию OMP и выполните `/i-have-adhd` для переключения режима.

### Обновление

```bash
omp plugin marketplace update i-have-adhd
omp plugin upgrade --scope user i-have-adhd@i-have-adhd
```

### Удаление

```bash
omp plugin uninstall --scope user i-have-adhd@i-have-adhd
omp plugin marketplace remove i-have-adhd
```

</details>

<details>
<summary><strong>Qwen Code</strong></summary>

### Установка

```bash
qwen extensions install Zerrtika/i-have-adhd
```

Qwen Code поддерживает сокращённую форму GitHub и устанавливает репозиторий как родное расширение. Расширение находит навык в `skills/`.

Введите `/i-have-adhd` для явного вызова. Установка расширения не меняет ответы, пока навык не вызван.

### Проверка

```bash
qwen extensions list
```

Затем начните новую сессию Qwen Code и выполните:

```text
/skills
```

Убедитесь, что `i-have-adhd` есть в списке.

### Обновление

```bash
qwen extensions update i-have-adhd
```

### Удаление

```bash
qwen extensions uninstall i-have-adhd
```

</details>

<details>
<summary><strong>Zed</strong></summary>

Агент Zed читает Agent Skills напрямую в том же формате `SKILL.md`, без преобразования. Учтите, что старые «Rules» заменены навыками рядом с инструкциями `AGENTS.md`.

### Установка

В панели Agent откройте менеджер навыков, выберите **Create skill from URL** (в палитре команд `agent: create skill from url`) и вставьте:

```
https://github.com/Zerrtika/i-have-adhd/blob/main/skills/i-have-adhd/SKILL.md
```

Сохраните в области **User** для всех проектов или **Project** для одного. Затем введите `/i-have-adhd` в панели Agent.

Предпочитаете файловую систему? Клонируйте репозиторий и положите папку навыка в директорию пользовательских навыков:

```bash
git clone https://github.com/Zerrtika/i-have-adhd
mkdir -p ~/.agents/skills
cp -R i-have-adhd/skills/i-have-adhd ~/.agents/skills/
```

### Проверка

Откройте менеджер навыков в панели Agent и убедитесь, что `i-have-adhd` указан. Или введите `/` и проверьте список.

### Обновление

Повторно импортируйте по тому же URL (перезапишет) или скопируйте папку заново после `git pull`.

### Удаление

Удалите `i-have-adhd` из менеджера навыков или удалите `~/.agents/skills/i-have-adhd`.

### Постоянный режим (необязательно)

Добавьте [блок правил](#правила-для-постоянного-режима) в `~/.config/zed/AGENTS.md`.

</details>

<details>
<summary><strong>Cursor, Amp и другие системы с Agent Skills</strong></summary>

Работает с любой системой, читающей навыки агентов. Замените `-a <agent>` на нужную.

### Установка

```bash
npx skills add Zerrtika/i-have-adhd                  # текущая рабочая директория
npx skills add Zerrtika/i-have-adhd -g               # все проекты
npx skills add Zerrtika/i-have-adhd -a cursor -y     # только один агент
npx skills add Zerrtika/i-have-adhd -a opencode -y
```

В новом чате введите `/i-have-adhd`.

Без CLI скопируйте папку навыка в директорию, которую сканирует агент:

```bash
git clone https://github.com/Zerrtika/i-have-adhd
mkdir -p ~/.cursor/skills     # Cursor; для OpenCode — .agents/skills
cp -R i-have-adhd/skills/i-have-adhd ~/.cursor/skills/
```

### Проверка

```bash
npx skills list
npx skills ls -g    # если установлено глобально
```

### Обновление

```bash
npx skills update i-have-adhd
npx skills update -g    # если установлено глобально
```

### Удаление

```bash
npx skills remove i-have-adhd
npx skills remove i-have-adhd -g    # если установлено глобально
```

### Постоянный режим (необязательно)

Вставьте [блок правил](#правила-для-постоянного-режима) в постоянный файл правил агента. Cursor: **Settings → Rules → User Rules** или правило проекта в `.cursor/rules/` с `alwaysApply: true`. OpenCode: `~/.config/opencode/AGENTS.md`.

</details>

## Правила для постоянного режима

Используются в разделах выше. Добавьте блок в файл, который читает ваш агент:

```markdown
## Стиль ответов

Читатель — человек с СДВГ. Стройте каждый ответ так, чтобы по нему можно было действовать:

1. Сначала ответ или действие: для вопросов — вердикт, для задач — команда, путь или фрагмент кода.
2. Нумеруйте многошаговую работу; на шаг — одно действие. Используйте инструмент задач, если он есть; не пересказывайте прогресс каждый ход.
3. Завершите текущую задачу, прежде чем поднимать другую. Обязательные проверки, документация и обновление версий — часть задачи.
4. После изменения покажите, что теперь работает, и добавьте короткую фактическую строку проверки.
5. Об ошибках по делу: место, причина, исправление.
6. Никаких вступлений, прощальных фраз и пересказа сделанного.

Намеренно убраны: обязательная строка «следующий шаг», пересказ прогресса, оценки времени по умолчанию и ограничение списков. Следующий шаг — только если работа осталась; оценки времени — только если шаги выполняет читатель или он их запросил; показывайте все важные пункты.

Исключения: по просьбе «объясни» отвечайте подробно. Перед разрушительными действиями подтверждайте. После трёх неудачных попыток остановитесь и назовите сомнительное допущение. При неясности задайте один короткий уточняющий вопрос.
```

## Как работает активация

1. **Установлено — не значит вызвано.** В Claude Code, Qwen Code, Codex и Grok ничего не происходит до явного вызова навыка. Claude Code, Qwen Code и Grok учитывают `disable-model-invocation: true` в `SKILL.md`; Codex учитывает `policy.allow_implicit_invocation: false` в `agents/openai.yaml`. Другие системы могут загружать описания навыков при старте и активировать их сами.
2. **Вы вызываете навык.** Введите `/i-have-adhd` в Claude Code, Qwen Code или Grok, либо `$i-have-adhd` в Codex. Правила действуют до конца сессии. `stop adhd mode` или `normal mode` выключают их.
3. **Флаг `~/.claude/.i-have-adhd-always`** (Claude Code). Хук `SessionStart` загружает полный набор правил с первого сообщения в каждой сессии.
4. **Блок постоянного режима выше** (Grok, Codex и другие системы). Grok читает `~/.grok/AGENTS.md` и `~/.grok/rules/*.md`. Основные правила остаются в постоянном контексте агента.

В Claude Code, Qwen Code, Codex и Grok промежуточных вариантов нет: не включили — значит выключено.

## Устранение неполадок

**`/i-have-adhd` нет в автодополнении.** Перезапустите агента. Индекс плагинов читается при старте. В Grok дополнительно выполните `grok plugin enable i-have-adhd` и убедитесь, что установка была с `--trust`.

**Флаг постоянного режима не работает.** Обновите плагин (`claude plugin marketplace update i-have-adhd`, затем `claude plugin update i-have-adhd@i-have-adhd`) и перезапустите. Хуки читаются при старте, а флаг требует версии плагина с `hooks/hooks.json`. Grok не читает `~/.claude/.i-have-adhd-always`; положите блок в `~/.grok/AGENTS.md` или `~/.grok/rules/i-have-adhd.md`.

**`claude plugin marketplace add` завершается ошибкой.** Используйте форму `owner/repo`. Локальный путь должен указывать на корень репозитория, а не на `.claude-plugin/`.

**`grok plugin install` ничего не делает.** Добавьте `--trust`, выполните `grok plugin enable i-have-adhd`, затем начните новую сессию. Плагины Grok остаются выключенными и недоверенными до этих двух шагов.

**Плагин установлен, но ответы всё равно начинаются со вступления.** Откройте новую сессию. Если проблема остаётся, ужесточите формулировки в `skills/i-have-adhd/SKILL.md`.

**Хотите другие правила.** Сделайте форк, отредактируйте `skills/i-have-adhd/SKILL.md` и подключите свою копию:

```bash
claude plugin uninstall i-have-adhd            # сначала удалите копию из upstream:
claude plugin marketplace remove i-have-adhd   # форк и upstream используют одинаковые имена
claude plugin marketplace add <your-username>/i-have-adhd
claude plugin install i-have-adhd@i-have-adhd
```

Перезапустите и вызовите `/i-have-adhd` снова.

**Навык пропал после `npx skills add`.** Начните новый чат. Навыки индексируются при старте сессии. Убедитесь, что папка попала туда, где агент их ищет (`~/.cursor/skills/` для Cursor, `.agents/skills/` для OpenCode), и что `name` во frontmatter совпадает с именем папки.
