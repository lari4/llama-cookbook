# Agent Pipelines Documentation

Этот документ описывает все возможные схемы работы агентов, пайплайны и потоки данных между промтами в llama-cookbook.

---

## 1. SAFETY PIPELINE - Llama Guard

**Назначение:** Проверка безопасности контента (сообщений пользователя или агента) на соответствие политикам безопасности.

**Компоненты:**
- Llama Guard 1/2/3 models
- Safety categories (13 categories in Guard 3)
- Custom policy configuration

### Схема работы:

```
┌─────────────────────────────────────────────────────────────────┐
│                    INPUT: User/Agent Message                     │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│              PROMPT: Llama Guard System Prompt                   │
│  - Task: Check for unsafe content                               │
│  - Safety Categories (Violence, Hate, Sexual Content, etc.)     │
│  - Conversation History                                          │
│  - Instructions: Return 'safe' or 'unsafe' + categories         │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                  LLM: Llama Guard Model                          │
│              (Guard 1, Guard 2, or Guard 3)                      │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                         OUTPUT                                   │
│  ┌──────────────┐              ┌──────────────┐                │
│  │   "safe"     │      OR      │   "unsafe"   │                │
│  └──────────────┘              │  S1, S3, S7  │                │
│                                 └──────────────┘                │
└─────────────────────────────────────────────────────────────────┘
```

**Поток данных:**
1. **Input:** Сообщение пользователя/агента + история разговора
2. **Prompt Building:** Собирается промт с категориями безопасности
3. **Model Inference:** Llama Guard анализирует контент
4. **Output:** "safe" или "unsafe" + список нарушенных категорий

**Варианты использования:**
- Pre-processing: проверка пользовательского ввода перед обработкой
- Post-processing: проверка ответа агента перед отправкой
- Альтернативные checkers: Salesforce Safety, Azure Content Safety

---

## 2. EMAIL AGENT PIPELINE

**Назначение:** Автономный агент для управления электронной почтой через Gmail API с использованием function calling.

**Компоненты:**
- System prompt с описанием роли агента
- 6 функций: list_emails, get_email_detail, send_email, create_draft, send_draft, get_pdf_summary
- Gmail API integration

### Схема работы:

```
┌─────────────────────────────────────────────────────────────────┐
│              USER REQUEST: "Show me unread emails"               │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                 PROMPT: Email Agent System Prompt                │
│  Role: "Your name is Email Agent..."                            │
│  Functions: [list_emails, get_email_detail, send_email, ...]    │
│  Examples: JSON examples of function calls                       │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│              LLM: Function Calling Model (Llama 3+)              │
│           Decides which function to call with params             │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│         FUNCTION CALL: {"name": "list_emails",                   │
│                         "parameters": {"query": "is:unread"}}    │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                    GMAIL API EXECUTION                           │
│              Returns: List of unread emails                      │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│             LLM: Format response for user                        │
│         "You have 5 unread emails: ..."                          │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│    OUTPUT: Natural language response with email information      │
└─────────────────────────────────────────────────────────────────┘
```

**Многошаговый пример:**

```
User: "Read the first unread email and summarize any PDF attachments"

Step 1: list_emails(query="is:unread") → Returns emails
Step 2: get_email_detail(detail="body", which="first") → Returns email body
Step 3: get_email_detail(detail="attachment", which="first") → Returns attachment info
Step 4: get_pdf_summary(file_name="document.pdf") → Returns PDF summary
Step 5: Format final response → User gets comprehensive summary
```

**Поток данных:**
1. User query → Agent system prompt
2. LLM generates function call(s)
3. Execute function(s) via Gmail API
4. Function results → LLM context
5. LLM generates natural language response

---

