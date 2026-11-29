# AI Engineering & Agentic Software Development

**Карта курса · версия 1.0 · 28 ноября 2026**

> Цель: понимать инженерные принципы и современные инструменты работы с ИИ, самостоятельно оценивать их пользу и проверять на новом проекте. Не собирать инфраструктуру ради инфраструктуры.

## Исходные условия

- Сначала изучаем теорию и существующие подходы. Практические задания и эксперименты переносим на конец курса, в отдельный учебный проект.
- Мультиагентная система, которую ранее настраивали, находится на компьютере друга. Это не личная инфраструктура учащегося.
- Личный ноутбук ограничен по диску, RAM и GPU. Основной способ работы — облачные модели, подписки и API. Локальные большие LLM, тяжёлые контейнеры и платные сервисы не обязательны.
- Итоговый проект выбираем после теоретической части курса; старые проекты не изменяем ради экспериментов.
- Английские термины сохраняем, объяснения даём по-русски.

## Карта знаний

| Область | Что изучаем | Зачем |
|---|---|---|
| Software Engineering | SDLC, SDD, TDD, BDD, DDD, SOLID, архитектура | Понимать цикл создания ПО |
| AI Engineering | Prompt/Context Engineering, Structured Output, Function Calling | Управлять качеством и контекстом моделей |
| Agentic Engineering | Harness, Agent Loop, Tools, MCP, Skills, Hooks | Понимать механизмы агентной работы |
| Knowledge & Memory | RAG, embeddings, retrieval, memory | Предоставлять модели релевантные знания |
| Multi-Agent Systems | Orchestration, delegation, handoff, parallelization | Организовывать совместную работу агентов |
| DevOps | Git, worktrees, CI/CD, Docker, sandboxing | Воспроизводимая и изолированная разработка |
| Quality & Reliability | Evals, guardrails, observability, human-in-the-loop | Измерять качество и контролировать риски |
| Production Engineering | Security, deployment, monitoring, cost optimization | Доставлять и поддерживать работающие продукты |

## Тематический каталог

**A. Методологии и принципы.** SDLC; SDD (Spec-Driven Development); Spec Kit; TDD; BDD; DDD; SOLID; DRY; KISS; YAGNI; ADR; Clean Architecture; Design Patterns. Agile, Waterfall, Scrum, Kanban изучаем в контексте SDLC и отдельными углублениями по необходимости.

**B. Работа с нейросетями.** Prompt Engineering; Context Engineering; Structured Output; Function Calling; Context Compaction; Model Routing; Prompt Caching; ReAct; Fine-tuning (позже).

**C. Агенты.** Agent Harness; Agent Loop; MCP; Agent Skills; Hooks; Subagents; Orchestration; Handoff; Human-in-the-loop; A2A; Sandboxing; Agent Memory.

**D. Знания.** RAG; Embeddings; Vector Database; Chunking; Hybrid Search; Reranking; GraphRAG; Knowledge Graph; Semantic Search.

**E. Качество и инфраструктура.** Git Worktrees; CI/CD; GitHub Actions; Unit, Integration, E2E и Regression Testing; Agent Evals; Guardrails; Quality Gates; Observability; Tracing; Docker; Secrets Management; Cost Optimization. Дополнительно — Git, безопасность, развёртывание, мониторинг, документация.

## Каталог инструментов для исследования

Это кандидаты, не список обязательной установки. Перед использованием проверяем актуальную документацию, поддержку платформ, лицензии и расходы. Некоторые инструменты могут измениться или стать неактуальными.

| Направление | Кандидаты |
|---|---|
| SDD | [Spec Kit](https://github.com/github/spec-kit), OpenSpec, BMAD Method |
| Coding agents | Codex, Claude Code, OpenCode, Aider |
| Оркестрация | LangGraph, CrewAI, OpenAI Agents SDK, AutoGen |
| RAG | LlamaIndex, Haystack, LangChain |
| База знаний | Obsidian, Markdown, Git |
| Векторные БД | Qdrant, Chroma, pgvector |
| Evals | Promptfoo, DeepEval, Ragas |
| Observability | Langfuse, Phoenix, OpenTelemetry |
| Автоматизация | GitHub Actions, n8n, Prefect |
| Тесты | pytest, Vitest, Playwright |
| API и маршрутизация | LiteLLM, OpenRouter |
| Облачные среды | GitHub Codespaces, Google Colab |

## Последовательность обучения

| Модуль | Основные темы | Результат |
|---|---|---|
| 1. Foundations | SDLC → SDD → Spec Kit → TDD → BDD → DDD → SOLID → DRY/KISS/YAGNI → архитектура/ADR | Понимать цикл разработки и требования |
| 2. Models & Agents | Prompt, Context, Harness, Loop, Tool Calling, Structured Output, MCP, Skills, Hooks | Понимать, как агент получает контекст и действует |
| 3. Knowledge | Embeddings, поиск, chunking, RAG, базы, память, GraphRAG | Проектировать получение знаний |
| 4. Multi-Agent | Делегирование, handoff, worktrees, routing, human review | Разделять работу и контролировать изменения |
| 5. Reliability | Тесты, evals, CI/CD, безопасность, observability, расходы | Доказывать качество и управлять ресурсами |
| 6. Lab & Project | Выбор идеи, исследование, спецификация, архитектура, реализация, сравнение | Проверить методы на новом проекте |

Порядок внутри модулей допускает изменения; уникальные ID тем в трекере не переиспользуем. Практический проект и эксперименты идут после теоретической части курса.

## Практический проект: пока не выбран

| Кандидат | Чему научит |
|---|---|
| AI Knowledge Base | RAG, embeddings, источники, API, evals |
| AI Code Review Assistant | Git, MCP, анализ изменений, CI, контроль качества |
| AI Research Assistant | Поиск, проверка источников, structured output, handoff |
| AI Engineering Lab | Сравнение моделей, SDD/TDD, evals, расходы |

Для честного эксперимента можно сравнить A — обычный промпт; B — SDD; C — TDD; D — SDD+TDD; E — несколько агентов; F — несколько агентов с независимым ревью. Сохраняем одинаковые задачи, исходный код, тесты, модель и бюджет там, где это возможно; меняем один фактор за раз. Измеряем успешность тестов, время, дефекты, расходы и переделки. Небольшой эксперимент не доказывает универсального превосходства метода.

## Лёгкий стек

Браузер, облачные чаты, Git, Markdown, простой редактор и Python/Node при необходимости. Агентные CLI и API — по мере изучения. GitHub Actions и облачные среды могут снять часть локальной нагрузки, но имеют лимиты и тарифы. Подписка на чат не гарантирует оплаченный API. Не хранить ключи в Git или конспектах.

---
**Далее:** [правила курса](01_Course_Protocol.md) · [трекер](02_Progress_Tracker.md) · [урок 001](001_SDLC.md)
