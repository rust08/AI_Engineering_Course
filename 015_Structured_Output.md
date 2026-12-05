# 015 — Structured Output

Модуль 2 · AI Engineering · T-017 · 03.12.2026

Цель: проектировать проверяемые контракты между моделями, программами и агентами. Основной профиль — сильные облачные модели по подписке/API; дополнительный — компактные локальные LLM. API и подписка не одно и то же.

## 1. Зачем нужен структурированный вывод

Свободный текст удобен человеку, но программе нужны предсказуемые поля. Например, ревьюер возвращает `status`, массив `issues`, пути файлов, уровни серьёзности и ID нарушенных требований. Это можно сохранить, показать в интерфейсе или передать следующему агенту. Для общения с человеком обычный Markdown часто достаточен.

```mermaid
flowchart TD
  A[LLM] --> B[Structured output]
  B --> C[Syntax and schema validation]
  C --> D[Semantic validation]
  D --> E[Authorization]
  E --> F[Application or next agent]
```

## 2. Четыре уровня надёжности

| Уровень | Вопрос |
|---|---|
| Syntax | Можно ли разобрать JSON? |
| Schema | Соблюдены ли поля, типы и ограничения? |
| Semantics | Верны ли факты, бизнес-правила и ссылки? |
| Authorization | Разрешено ли использовать результат для действия? |

Правильный JSON `{"approved":true,"estimated_cost_cents":500}` не доказывает, что осталось достаточно денег. Структура не гарантирует истину или право выполнить действие.

## 3. JSON и JSON Schema

JSON — формат сериализации. Объекты, массивы, строки, числа, true/false и null. Integer — тип схемы для целых чисел. В Python соответствующие значения True/False/None. JSON сам не определяет обязательных полей.

```json
{
  "type": "object",
  "properties": {
    "category": {"type": "string", "enum": ["api", "subscription", "other"]},
    "amount_cents": {"type": "integer", "minimum": 0}
  },
  "required": ["category", "amount_cents"],
  "additionalProperties": false
}
```

`properties` описывает поля; `required` — обязательность; `enum` — перечень значений; `minimum` — нижнюю границу; `items` — элементы массива; `description` поясняет смысл. `null` и отсутствие поля различны. Схема генератора может поддерживать лишь подмножество стандарта. Не удалять ограничения из прикладного валидатора ради совместимости с API.

## 4. Pydantic v2

```python
from typing import Literal
from pydantic import BaseModel, ConfigDict, Field

class Expense(BaseModel):
    model_config = ConfigDict(strict=True, extra="forbid")
    category: Literal["api", "subscription", "other"]
    amount_cents: int = Field(ge=0)

raw = '{"category":"api","amount_cents":150}'
expense = Expense.model_validate_json(raw)
schema = Expense.model_json_schema()
```

`strict=True` ограничивает неявные преобразования (нюансы зависят от типа и входного формата); `extra="forbid"` отклоняет лишние поля. Pydantic создаёт JSON Schema из модели, что уменьшает дублирование знаний. TypeScript: Zod, Ajv. Не считать автоматически сгенерированную схему совместимой со всеми провайдерами.

## 5. Уровни контроля генерации

| Метод | Гарантии при успешном завершении |
|---|---|
| Prompt-based JSON | Только инструкция; возможны ошибки |
| JSON Mode | Синтаксически правильный JSON, не обязательно нужные поля |
| Schema-constrained output | Поддерживаемые ограничения схемы в пределах гарантий конкретного API |

Обрабатывать отказ, незавершённый ответ, сетевые ошибки, лимиты и неподдерживаемую схему отдельно. Не разбирать частичный streaming JSON как завершённый результат.

## 6. Constrained decoding и грамматики

Генератор ограничивает допустимые продолжения последовательности. Условно модель предлагает passed (45%), success (30%), failed (15%), null (10%). Если разрешены только passed/failed, оставшиеся веса после нормализации 75/25%. Это не реальные измерения и не обязательно целые токены. Механизм не проверяет правильность смысла.

GBNF (llama.cpp) — один из способов задавать формальные грамматики:

```text
root ::= "passed" | "failed" | "unknown"
```

JSON Schema может преобразовываться в грамматику поддерживаемого подмножества. Ограничения генерации иногда добавляют задержку и могут ухудшить смысловой результат при слишком узком контракте.

## 7. Облачные и локальные интерфейсы

| Среда | Механизм |
|---|---|
| OpenAI Responses API | text.format с type=json_schema и strict:true |
| Claude API | output_config.format для JSON outputs; strict tool use отдельно |
| Gemini API | JSON Schema через поддерживаемый интерфейс и SDK |
| LM Studio | response_format в /v1/chat/completions |
| Ollama local | format: JSON Schema или json |
| llama.cpp | GBNF, поддерживаемое подмножество JSON Schema |

Документы проверены 03.12.2026; конкретную версию модели, endpoint, ограничения и параметры проверять перед интеграцией. Claude документирует ограничения, включая оговорку о регистре некоторых enum/const. Ollama указывает, что его облачный сервис пока не поддерживает structured outputs. Совместимость формата API не гарантирует одинаковое поведение моделей. Подписочный чат не даёт автоматически программной гарантии схемы: для человека достаточно Markdown, а для файла JSON нужен внешний валидатор. Не подключать платный API только для того, чтобы получить структурированный отчёт от coding-агента: можно попросить сохранить файл и выполнить тест схемы.

Локальный пример запроса (шаблон, не запускался; нужен установленный сервер, модель и клиент):

```python
from ollama import chat
response = chat(
    model="<installed-model>",
    messages=[{"role": "user", "content": "Извлеки расход: API, 150 центов."}],
    format=Expense.model_json_schema(),
    stream=False,
)
expense = Expense.model_validate_json(response.message.content)
```

Для малой модели: узкая задача, короткая схема, небольшие enum, конкретные единицы, возможность сообщить unknown, минимум вложенности. Для сильной: более богатая схема только при реальной необходимости. Не требовать JSON в обычном диалоге. Большие схемы и описания занимают контекст, а грамматики требуют ресурсов. Схема не превращает слабую модель в сильную.

## 8. Семантическая проверка и безопасность

Суммы проверяются относительно первичного источника; цены и доступный баланс вычисляет код, не модель. Пример детерминированной проверки (только предварительная, не атомарное резервирование):

```python
def can_spend(expense: Expense, available_cents: int) -> bool:
    if type(available_cents) is not int or available_cents < 0:
        raise ValueError("Invalid balance")
    return expense.amount_cents <= available_cents
```

Корректная сумма 150 при остатке 100 отклоняется; при 150 разрешена. Для реальных платных действий необходимы проверенные источники цены, транзакции и резервирование (уроки DDD/Clean Architecture). Не доверять полям `approved`, `confidence`, `tests_passed` без независимого основания. Проверять права, путь файла, scope, принадлежность объектов, разрешение на побочные эффекты. Строки внутри JSON могут содержать prompt injection; не исполнять их как команды.

## 9. Контракт, позволяющий сообщить неизвестность

Если схема принуждает вернуть число даже при отсутствии данных, модель может придумать его. Лучше предусмотреть состояние `unknown` и nullable-поле, а затем проверять согласованность полей.

```python
from pydantic import model_validator

class Extraction(BaseModel):
    model_config = ConfigDict(strict=True, extra="forbid")
    status: Literal["found", "unknown"]
    amount_cents: int | None = Field(ge=0)

    @model_validator(mode="after")
    def check_status(self):
        if (self.status == "found") != (self.amount_cents is not None):
            raise ValueError("Inconsistent status and amount")
        return self
```

Оба поля обязательны: `{"status":"unknown","amount_cents":null}` допустим, `{"status":"found","amount_cents":null}` нет. Межполевое правило не обязательно отражается в JSON Schema автоматически: прикладная проверка остаётся обязательной. Не использовать оценку confidence модели как калиброванную вероятность без измерений.

## 10. Ошибки и повторные попытки

```mermaid
flowchart TD
  A[Receive response] --> B{Completed non-refusal?}
  B -->|No| H[Handle refusal or incomplete result]
  B -->|Yes| C{Schema valid?}
  C -->|No| D[Limited repair or retry]
  C -->|Yes| E{Facts and policy valid?}
  E -->|No| F[Reject or request evidence]
  E -->|Yes| G[Authorize and consume]
```

Ограничить число попыток (например, одна повторная попытка для исправимой ошибки структуры), бюджет, время. Отказ модели не обходить. Не повторять автоматически необратимую или платную операцию; отделить генерацию предложения от его исполнения, использовать idempotency и проверку статуса при необходимости. Не «ремонтировать» неизвестные суммы догадками. При систематических ошибках упростить контракт, сменить модель или эскалировать человеку. Хранить диагностические сведения без секретов.

## 11. Structured Output и Function Calling

Структурированный ответ — данные для приложения. Tool call — предложение вызвать конкретный инструмент с аргументами; исполнение контролирует harness. Строгая схема аргументов не гарантирует, что сам вызов разрешён или полезен. Подробности — урок 016.

Для handoff достаточно JSON-файла со статусом, baseline, изменёнными файлами, ссылками на доказательства и нерешёнными задачами, если его читает программа. Для человека часто удобнее Markdown. Версионировать контракт (`schema_version`), отдельно хранить факты и решения; несовместимые изменения требуют миграции и контрактных тестов. Не превращать все сообщения агентов в JSON без потребителя.

## 12. Проверки и эксперимент E-019 (DEFERRED)

Сравнить prompt-based JSON, JSON Mode и schema-constrained output (там, где доступны) на одинаковом наборе задач и модели. Отдельно облачный и опциональный локальный профиль. Измерить parse rate, schema pass rate, semantic accuracy, корректное unknown, число повторов, latency, токены/стоимость при наличии. Записывать версию модели, runtime, схему, настройки, число запусков, отказ/обрыв отдельно. Независимый эталон, одинаковый бюджет; оценивать итоговый успех, не только красивый JSON. Собственных сравнительных LLM-бенчмарков не было.

## 13. Мысленная самопроверка

1. Чем корректный JSON отличается от соответствия схеме?
2. Почему `approved: true` не разрешает платный запрос?
3. Как Pydantic уменьшает дублирование знаний?
4. Как работает constrained decoding?
5. Как представить неизвестное значение без выдумывания?
6. Как отличается работа в подписочном чате и API?
7. Почему для маленькой модели полезна небольшая схема?
8. Как измерить смысловую корректность независимо от структуры?

## 14. Источники (проверены 03.12.2026)

- OpenAI Structured Outputs: https://developers.openai.com/api/docs/guides/structured-outputs
- Claude Structured Outputs: https://platform.claude.com/docs/en/build-with-claude/structured-outputs (русская версия: https://platform.claude.com/docs/ru/build-with-claude/structured-outputs)
- Gemini Structured Outputs: https://ai.google.dev/gemini-api/docs/structured-output
- LM Studio: https://lmstudio.ai/docs/developer/openai-compat/structured-output
- Ollama: https://docs.ollama.com/capabilities/structured-outputs
- llama.cpp grammars: https://github.com/ggml-org/llama.cpp/blob/master/grammars/README.md
- Pydantic strict mode: https://docs.pydantic.dev/latest/concepts/strict_mode/

Главная мысль: модель предлагает данные; схема ограничивает форму; независимый код проверяет смысл и полномочия. Не заменять одно другим.

Проверка учебного кода: 12/12 сценариев PASS (Pydantic 2.13.5); Expense — 6, Extraction — 4, проверка остатка — 2. API и локальная генерация не запускались. Это проверка примера преподавателем, не практический результат ученика.
