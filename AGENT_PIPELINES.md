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

## 5. CHARACTER ANALYSIS PIPELINE (Book → Knowledge Graph)

**Назначение:** Двухэтапный пайплайн для создания графа отношений персонажей из книги.

**Компоненты:**
- Character extraction prompt (детальный анализ)
- Graph transformation prompt (конвертация в JSON граф)
- JSON extractor prompt (очистка вывода)
- Search prompt (для поиска по графу)

### Схема работы:

```
┌─────────────────────────────────────────────────────────────────┐
│              INPUT: Book Text (chunked by segments)              │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                    ┌────────────┴────────────┐
                    │   FOR EACH CHUNK        │
                    ▼                         │
┌─────────────────────────────────────────────────────────────────┐
│          STAGE 1: CHARACTER & RELATIONSHIP EXTRACTION            │
│  PROMPT: "You are a highly detailed literary analyst AI..."     │
│  Task:                                                           │
│  1. Identify EVERY character mentioned                          │
│  2. Describe relationships with nuances:                         │
│     - Roles (mentor-mentee, rivals, allies)                     │
│     - Emotional dynamics (loyalty, distrust, affection)          │
│     - History (childhood friends, former enemies)                │
│     - Key events/context from THIS segment                       │
│  3. Quote evidence                                               │
│  Output: Descriptive text (NOT JSON yet)                        │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│         LLM: Llama 4 Maverick (large context model)             │
│    Extracts detailed character relationships from segment        │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│     OUTPUT STAGE 1: Rich textual descriptions (per chunk)       │
│  * Character: Frodo Baggins                                     │
│    - Relationship with Samwise: Described as close friends...   │
│      Sam shows fierce loyalty, vowing to protect Frodo.         │
│    - Relationship with Gandalf: Mentor figure, provides         │
│      guidance about ancient artifact. Frodo shows respect...    │
│  * Character: Samwise Gamgee                                    │
│    - Relationship with Frodo: Childhood companion...            │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                    ┌────────────┴────────────┐
                    │  AGGREGATE ALL CHUNKS   │
                    ▼                         │
┌─────────────────────────────────────────────────────────────────┐
│         STAGE 2: GRAPH TRANSFORMATION                            │
│  PROMPT: "You are an expert data architect AI..."               │
│  Input:                                                          │
│  1. All textual character relationship data                      │
│  2. Book title                                                   │
│  3. Book summary                                                 │
│  Task:                                                           │
│  1. Identify unique characters → Generate nodes                  │
│     {id: "c1", name: "Frodo", val: 1}                          │
│  2. Synthesize relationships → Generate links                    │
│     {source: "c2", target: "c1",                                │
│      label: "childhood friend and loyal companion of"}          │
│  3. Create JSON: {title, summary, nodes, links}                 │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│         LLM: Llama 4 Maverick                                    │
│    Transforms descriptions into structured graph format          │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│          STAGE 3: JSON EXTRACTION (cleanup)                      │
│  PROMPT: "You are an extremely precise JSON extractor..."       │
│  Task: Extract ONLY the valid JSON object                       │
│  Rules:                                                          │
│  1. Start with { end with }                                     │
│  2. No markdown, no extra text                                   │
│  3. Must be valid, parseable JSON                               │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│               OUTPUT: Knowledge Graph JSON                       │
│  {                                                               │
│    "title": "The Lord of the Rings",                           │
│    "summary": "...",                                            │
│    "nodes": [                                                    │
│      {id: "c1", name: "Frodo Baggins", val: 1},               │
│      {id: "c2", name: "Samwise Gamgee", val: 2}, ...          │
│    ],                                                            │
│    "links": [                                                    │
│      {source: "c2", target: "c1",                               │
│       label: "loyal companion and protector of"},              │
│      ...                                                         │
│    ]                                                             │
│  }                                                               │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│          USAGE: Search Interface                                 │
│  PROMPT: "You are an expert search AI..."                       │
│  Query: "What is relationship between Frodo and Sam?"           │
│  → Searches graph data → Returns natural language answer        │
└─────────────────────────────────────────────────────────────────┘
```

**Поток данных:**

```
Book Text → [CHUNK] → Segments → [EXTRACT per chunk] → Descriptions
         → [AGGREGATE] → Full character data → [TRANSFORM] → Graph JSON
         → [EXTRACT] → Clean JSON → [SEARCH] → Query responses
```

**Особенности:**
- **Two-phase approach:** Текст → Граф для минимизации потери деталей
- **Large context:** Использует Llama 4 Maverick (500K context) для обработки длинных книг
- **Relationship richness:** Фокус на нюансах отношений, а не просто типах
- **Strict JSON enforcement:** Отдельный этап для гарантии валидного JSON

---

## 6. RESEARCH PAPER ANALYSIS PIPELINE

**Назначение:** Рекурсивный пайплайн для анализа научной статьи и загрузки всех связанных arXiv статей.

**Компоненты:**
- arXiv citation extraction prompt
- arXiv ID extraction prompt (с JSON Schema)

### Схема работы:

```
┌─────────────────────────────────────────────────────────────────┐
│              INPUT: arXiv URL (main paper)                       │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                 DOWNLOAD: Main Paper PDF                         │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│              EXTRACT TEXT: PyPDF2 extraction                     │
│              (First 50K chars to avoid token limits)             │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│      STAGE 1: EXTRACT CITATIONS FROM REFERENCES SECTION          │
│  PROMPT: "Extract all arXiv citations from Reference section    │
│           including their title, authors and origins..."         │
│  Input: Full paper text                                          │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│         LLM: Llama 4 Maverick                                    │
│    Extracts citation list from References section                │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│  OUTPUT STAGE 1: Raw citation list (natural language)           │
│  - "Attention Is All You Need" by Vaswani et al., arXiv:...    │
│  - "BERT: Pre-training..." by Devlin et al., CoRR abs/...      │
│  - ...                                                           │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│         STAGE 2: EXTRACT arXiv IDs (Structured)                  │
│  PROMPT: "Extract arXiv ID from citations...                    │
│           Examples:                                              │
│           - arXiv:1607.06450 → ID: 1607.06450                  │
│           - CoRR abs/1409.0473 → ID: 1409.0473                 │
│           Return JSON: [{'title': '...', 'ID': '...'}]"        │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│         LLM: Llama 4 Maverick                                    │
│    Parses citations and extracts structured IDs                  │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│  OUTPUT STAGE 2: Structured Citation Data                       │
│  [                                                               │
│    {"title": "Attention Is All You Need", "ID": "1706.03762"}, │
│    {"title": "BERT...", "ID": "1810.04805"},                   │
│    ...                                                           │
│  ]                                                               │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                    ┌────────────┴────────────┐
                    │  FOR EACH CITATION      │
                    ▼                         │
┌─────────────────────────────────────────────────────────────────┐
│              VALIDATE: Check if valid arXiv ID                   │
│              Pattern: ^\d{4}\.\d{4,5}$ or ^\d{7}$              │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                        Valid?   │   Invalid → Skip
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│         DOWNLOAD: Reference paper PDF                            │
│         URL: https://arxiv.org/pdf/{ID}.pdf                     │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│              OUTPUT: Collection of PDFs                          │
│  - main_paper.pdf                                               │
│  - Attention_Is_All_You_Need.pdf                                │
│  - BERT_Pre-training.pdf                                        │
│  - ...                                                           │
└─────────────────────────────────────────────────────────────────┘
```

**Поток данных:**

```
arXiv URL → [DOWNLOAD PDF] → [EXTRACT TEXT] → [FIND CITATIONS] → Citation list
         → [EXTRACT IDs] → Structured IDs → [VALIDATE] → Valid IDs
         → [DOWNLOAD PDFs] → Collection of papers
```

**Особенности:**
- **Two-stage extraction:** Сначала естественный язык, потом структурирование
- **ID validation:** Проверка формата arXiv ID перед загрузкой
- **Error handling:** Пропуск невалидных или недоступных статей
- **Recursive potential:** Можно применить к каждой загруженной статье

**Применение:**
- Research assistant для изучения связанных работ
- Citation graph construction
- Literature review automation

---

## 7. CONTEXTUAL CHUNKING RAG PIPELINE

**Назначение:** Улучшенный RAG пайплайн с контекстными ключевыми словами и вопросами для каждого чанка.

**Компоненты:**
- Keyword generation prompt
- Question generation prompt
- RAG answer prompt with context

### Схема работы:

```
┌─────────────────────────────────────────────────────────────────┐
│              INPUT: Large Document                               │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│              PREPROCESSING: Split into chunks                    │
│              Format: ### Chunk 1 ### ... ### Chunk N ###        │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                    ┌────────────┴────────────┐
                    │  PARALLEL ENRICHMENT    │
                    ▼                         ▼
        ┌───────────────────────┐  ┌─────────────────────┐
        │  KEYWORD GENERATION   │  │ QUESTION GENERATION │
        └───────────┬───────────┘  └──────────┬──────────┘
                    │                         │
                    ▼                         ▼
┌─────────────────────────────────────────────────────────────────┐
│  PROMPT 1:                      PROMPT 2:                        │
│  "Generate keywords required    "Generate 1-3 questions          │
│   to fully understand chunk     related to chunk. Must be        │
│   WITHOUT previous chunks"      full and not require context"    │
│                                                                  │
│  Example:                       Example:                         │
│  Chunk 1: BMW X5, pricings     1. How to open new account?      │
│  Chunk 2: BMW X5, discounts    2. What documents are needed?    │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│         LLM: Llama 3.1 405B (via DeepInfra)                     │
│    Generates keywords + questions for each chunk                 │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│         ENRICHED CHUNKS: Chunk + Keywords + Questions            │
│  Chunk 1:                                                        │
│    Content: "BMW X5 is available in France for..."             │
│    Keywords: ["BMW X5", "pricings in France"]                  │
│    Questions: ["What is the price of BMW X5 in France?"]       │
│  Chunk 2:                                                        │
│    Content: "We offer special discounts..."                     │
│    Keywords: ["BMW X5", "discounts"]                           │
│    Questions: ["What discounts are available?"]                 │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│              INDEXING: Store in Vector DB                        │
│  - Embed chunk content                                           │
│  - Embed keywords (boost importance)                             │
│  - Embed questions                                               │
│  → Creates richer, more contextual embeddings                    │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│         USER QUERY: "What is the BMW X5 price?"                 │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│         RETRIEVAL: Semantic search in Vector DB                  │
│  - Match against content, keywords, questions                    │
│  - Returns top-k most relevant chunks                            │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│  Retrieved Chunks:                                               │
│  Chunk 1: "BMW X5 is available in France for €65,000..."       │
│  Keywords: BMW X5, pricings in France                           │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│         STAGE: ANSWER GENERATION                                 │
│  PROMPT: "If answer is not given below, say you don't know.    │
│           Make sure to copy answers without changing them.       │
│           {chunks_content}"                                      │
│  Input: User query + retrieved chunks                            │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│         LLM: Llama 3.1 405B                                      │
│    Generates answer based on retrieved context                   │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│  OUTPUT: "The BMW X5 is available in France for €65,000"       │
└─────────────────────────────────────────────────────────────────┘
```

**Поток данных:**

```
Document → [CHUNK] → Chunks → [ENRICH] → Keywords + Questions
        → [EMBED] → Vector DB → [QUERY] → Retrieval → [ANSWER] → Response
```

**Особенности:**
- **Contextual Independence:** Каждый чанк понятен без предыдущих
- **Multi-modal Retrieval:** Поиск по контенту, ключевым словам, вопросам
- **Copy-Faithful:** Промт инструктирует копировать ответы из документов
- **Hallucination Prevention:** "Say you don't know" если ответа нет

**Преимущества над обычным RAG:**
- Лучший recall за счет обогащенных embeddings
- Более точное соответствие intent пользователя
- Меньше проблем с boundary effects между чанками

---

## SUMMARY: Pipeline Categories

### По типу обработки:

1. **Sequential Pipelines:** Safety, Email Agent
2. **Multi-stage Hierarchical:** GitHub Triage, Character Analysis
3. **Parallel Extraction:** Document Parser
4. **Recursive/Iterative:** Research Paper Analysis
5. **Enrichment Pipelines:** Contextual Chunking RAG

### По паттерну промтов:

1. **Single Prompt:** Safety check
2. **Prompt Chain:** GitHub Triage (3 stages)
3. **Prompt + Post-processing:** Character Analysis (extract → transform → clean)
4. **Enrichment + Retrieval:** RAG pipelines
5. **Function Calling:** Email Agent

### По выходному формату:

1. **Classification:** Safety (safe/unsafe)
2. **Structured JSON:** GitHub Triage, Character Analysis, OCR
3. **Natural Language:** Email Agent, RAG answers
4. **File Collection:** Research Paper downloader

---

