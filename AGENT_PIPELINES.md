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

## 3. GITHUB TRIAGE PIPELINE

**Назначение:** Трехэтапный пайплайн для анализа GitHub issues: парсинг → категоризация → исполнительное резюме.

**Компоненты:**
- Parse Issue Prompt (извлечение структурированных данных)
- Assign Category Prompt (группировка по темам)
- Get Overview Prompt (создание отчета)

### Схема работы:

```
┌─────────────────────────────────────────────────────────────────┐
│            INPUT: List of GitHub Issues (raw text)               │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                    ┌────────────┴────────────┐
                    │   FOR EACH ISSUE        │
                    ▼                         │
┌─────────────────────────────────────────────────────────────────┐
│                  STAGE 1: PARSE ISSUE                            │
│  PROMPT: "You are an expert maintainer..."                      │
│  Input: Issue discussion thread                                  │
│  JSON Schema: {summary, possible_causes, remediations,          │
│                component, sentiment, issue_type, severity,       │
│                op_expertise}                                     │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│              LLM: Llama 3.1 70B (or similar)                     │
│              Extracts structured data from issue                 │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│     OUTPUT STAGE 1: Structured Issue Data (for each issue)      │
│  {                                                               │
│    "summary": "User can't load model X...",                     │
│    "issue_type": "bug_report",                                  │
│    "severity": "major",                                         │
│    "possible_causes": ["CUDA version mismatch", ...],           │
│    "remediations": ["Update installation docs", ...]            │
│  }                                                               │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                    ┌────────────┴────────────┐
                    │   COLLECT ALL ISSUES    │
                    ▼                         │
┌─────────────────────────────────────────────────────────────────┐
│              STAGE 2: ASSIGN CATEGORIES                          │
│  PROMPT: "You are the lead maintainer..."                       │
│  Input: All structured issues                                    │
│  Task: Categorize by themes (Installation, Model Loading,       │
│         Performance, CUDA, etc.)                                 │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│              LLM: Llama 3.1 70B (or similar)                     │
│         Groups issues into thematic categories                   │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│     OUTPUT STAGE 2: Categorized Issues                          │
│  {                                                               │
│    "report": [                                                   │
│      {                                                           │
│        "theme": "Model Loading",                                │
│        "description": "Users facing issues with...",            │
│        "related_issues": [#123, #456, #789]                     │
│      },                                                          │
│      ...                                                         │
│    ]                                                             │
│  }                                                               │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│          STAGE 3: GENERATE EXECUTIVE OVERVIEW                    │
│  PROMPT: "You are an experienced Open Source maintainer..."     │
│  Input: All structured data + categorization                     │
│  Task: Create concise report with:                              │
│    - Executive summary                                           │
│    - Key challenges + affected issues                            │
│    - Possible causes                                             │
│    - Actionable remediations                                     │
│    - Open questions for product team                             │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│              LLM: Llama 3.1 70B (or similar)                     │
│    Synthesizes insights and creates actionable report           │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│               OUTPUT: Executive Report                           │
│  {                                                               │
│    "executive_summary": "The repository faces...",              │
│    "issue_analysis": [                                          │
│      {                                                           │
│        "key_challenge": "CUDA compatibility issues",            │
│        "affected_issues": [#123, #456],                         │
│        "possible_causes": ["Multiple CUDA versions",...],       │
│        "remediations": ["Update compatibility matrix",...]      │
│      }                                                           │
│    ],                                                            │
│    "open_questions": ["Should we drop CUDA 11 support?"]        │
│  }                                                               │
└─────────────────────────────────────────────────────────────────┘
```

**Поток данных:**

```
Raw Issues → [PARSE EACH] → Structured Data → [CATEGORIZE] → Themes → [SYNTHESIZE] → Report
```

**Особенности:**
- **Structured Output:** Все промты используют JSON Schema для гарантии структурированного вывода
- **Parallel Processing:** Stage 1 можно распараллелить для множества issues
- **Hierarchical Analysis:** От детального (issue-level) к общему (repository-level)

---

## 4. DOCUMENT PARSER PIPELINE (OCR + Structured Extraction)

**Назначение:** Многоступенчатый пайплайн для извлечения различных артефактов из документов (PDF, изображения).

**Компоненты:**
- Text extraction prompt
- Image extraction prompt
- Table extraction prompt
- Chart extraction prompt

### Схема работы:

```
┌─────────────────────────────────────────────────────────────────┐
│              INPUT: Document (PDF or Image)                      │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                    ┌────────────┴───────────┐
                    │  PARALLEL EXTRACTION   │
                    ▼            ▼           ▼            ▼
        ┌───────────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
        │  TEXT         │  │  IMAGES  │  │  TABLES  │  │  CHARTS  │
        │  EXTRACTION   │  │  EXTRACT │  │  EXTRACT │  │  EXTRACT │
        └───────┬───────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘
                │               │             │             │
                ▼               ▼             ▼             ▼
┌─────────────────────────────────────────────────────────────────┐
│  PROMPT 1:           PROMPT 2:       PROMPT 3:      PROMPT 4:   │
│  "Extract text       "Extract        "Extract all   "Extract    │
│   sections..."        images,         tables..."     charts..."  │
│                       charts..."                                 │
│  Schema:             Schema:         Schema:        Schema:      │
│  {text: [...]}       {images: [...]} {tables:[...]} {charts:[...]}│
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│         LLM: Vision-Language Model (e.g., Llama 4)              │
│     Processes document and extracts structured data              │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                    ┌────────────┴───────────┐
                    ▼            ▼           ▼            ▼
┌─────────────────────────────────────────────────────────────────┐
│               OUTPUTS: 4 Structured JSON Objects                 │
│                                                                  │
│  TEXT: [{content, notes}, ...]                                  │
│  IMAGES: [{description, caption, position, chart_data}, ...]    │
│  TABLES: [{table_contents, table_info}, ...]                    │
│  CHARTS: [{chart_type, data, description}, ...]                 │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│            POST-PROCESSING: Combine & Store                      │
│  - Text → Vector DB or Full-text search                         │
│  - Images → Descriptions in searchable format                    │
│  - Tables → pandas DataFrames / SQL DB                          │
│  - Charts → Structured data for visualization                    │
└─────────────────────────────────────────────────────────────────┘
```

**Особенности:**
- **Parallel Extraction:** Все 4 типа артефактов можно извлекать параллельно
- **Специализированные промты:** Каждый тип артефакта имеет оптимизированный промт
- **Chart Data Enrichment:** Графики из изображений конвертируются в JSON данные
- **Table Understanding:** Промт анализирует структуру таблицы перед извлечением

**Поток данных для графиков:**

```
Document Image → [CHART EXTRACTION] → {type, axes, labels, trends}
                                    → [DATA STRUCTURING] → JSON chart data
```

---

