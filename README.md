# Разбор TG-каналов

Что заходит у конкурентов и почему. На выходе 5 тем для твоего канала, без копирования чужих постов.

Skill для ИИ-агентов и инструкция для обычного чата. Один из бесплатных подарков на [neurolaunch.ru/gifts](https://neurolaunch.ru/gifts/?g=4&utm_source=github&utm_medium=readme&utm_campaign=gifts).

## Что делает

- Сравнивает пост с медианой его же канала, поэтому большие каналы не перекрывают маленькие
- Считает залёт с кратности 1,5, свежие посты до 48 часов не берёт
- Ищет причину и проверяет, повторилась ли она. Одиночный залёт называет случаем
- Даёт 5 тем с первой строкой и местом под твой пример

## Поставить за 2 минуты, без кода

1. Скачай [tg-channel-analysis-ru.zip](https://github.com/NeuroLaunch-AI/tg-channel-analysis-ru/releases/latest/download/tg-channel-analysis-ru.zip). Архив не распаковывай.
2. В Claude открой **Settings -> Capabilities** и включи **Code execution and file creation** (в новом меню **Create and edit files**).
3. Открой **[Plugins](https://claude.ai/plugins)**, нажми **Add -> Upload plugin** и выбери ZIP. Если в меню вместо Plugins стоит Customize: **Customize -> Skills -> + -> Create skill -> Upload a skill**. [Справка Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
4. В новом чате напиши: "Разбери каналы и дай темы для моего: [вставь посты, скопированные со страницы t.me/s/имя_канала]".

Нет Claude? Возьми короткий промпт [на странице подарков](https://neurolaunch.ru/gifts/?g=4&utm_source=github&utm_medium=readme&utm_campaign=gifts) или скопируй `SKILL.md` без блока между `---` в инструкции проекта ChatGPT.

## Claude Code и другие агенты

```bash
git clone https://github.com/NeuroLaunch-AI/tg-channel-analysis-ru.git ~/.claude/skills/tg-channel-analysis-ru
```

## Кто сделал

Иван Суранов, [NeuroLaunch_AI](https://t.me/NeuroLaunch_AI). Устал вставлять инструкции в каждый чат, посмотри [Таппи](https://neurolaunch.ru/agent/): личный ИИ-агент в Telegram на твоём сервере, который помнит твой продукт, клиентов и стиль.

Лицензия MIT.
