# Architecture

## C4 Context diagram

```mermaid
C4Context
    title Manuals Expert Bot - System Context

    Person(owner, "Small Business Owner", "Uses the bot to answer equipment questions from their manuals")
    Person(admin, "Bot Admin", "Manages the bot: adds manuals, configures access")

    System(bot, "Manuals Expert Bot", "Docker container answering questions from uploaded manuals")

    System_Ext(docker, "Docker Hub", "goldvalleysolutions/manuals-expert-bot image")
    System_Ext(ai, "AI Provider", "Anthropic, OpenAI, xAI, or OpenRouter")

    Rel(owner, bot, "Asks questions via chat or MCP")
    Rel(admin, bot, "Uploads manuals, configures via /setup and /admin")
    Rel(bot, ai, "Sends prompts, receives completions", "HTTPS")
    Rel(admin, docker, "docker pull")
```

## C4 Container diagram

```mermaid
C4Container
    title Manuals Expert Bot - Container

    Person(user, "User", "Signed-in chat user")
    Person(admin, "Admin", "Bot administrator")

    Container_Boundary(bot, "Manuals Expert Bot (single Docker image)") {
        Container(core, "Bot Core", "Python/FastAPI", "Chat, auth, admin, MCP, storage, logging")
        Container(role, "Role Layer", "Markdown + Python", "role.md, tools/, services/, skills/")
        ContainerDb(db, "SQLite", "/data/bot.db", "Settings, users, chats, logs")
        ContainerDb(manuals, "Manuals Store", "/data/manuals-expert/", "Uploaded .md and .pdf files")
    }

    Rel(user, core, "HTTP/WS chat, MCP")
    Rel(admin, core, "/admin, /setup, /r/manuals-expert/upload")
    Rel(core, role, "Loads at startup")
    Rel(core, db, "Read/write")
    Rel(role, manuals, "search_manuals reads")
    Rel(admin, manuals, "Upload writes")
```

## C4 Component diagram (Role Layer)

```mermaid
C4Component
    title Manuals Expert Bot - Role Layer Components

    Container_Boundary(role, "Role Layer") {
        Component(rolemd, "role.md", "System prompt", "Bot personality, scope rules, search instructions")
        Component(tool, "search.py (tool)", "Python", "search_manuals: query -> ranked excerpts")
        Component(service, "search.py (service)", "FastAPI Router", "Manuals page, upload, REST search")
        Component(skill, "lookup/SKILL.md", "Skill definition", "How to use search and cite results")
        Component(demo, "demo/manuals/", "Markdown", "Bundled coffee-shop demo manuals")
    }

    Rel(rolemd, skill, "References")
    Rel(tool, demo, "Searches when no owner manuals")
    Rel(service, tool, "Uses search_corpus, format_hits")
```
