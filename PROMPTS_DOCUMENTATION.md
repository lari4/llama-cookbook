# AI Prompts Documentation

Этот документ содержит все AI промты, используемые в llama-cookbook, сгруппированные по тематикам.

---

## 1. БЕЗОПАСНОСТЬ И МОДЕРАЦИЯ (Safety & Moderation)

### 1.1 Llama Guard - Основная задача проверки безопасности

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:32`

**Назначение:** Основной промт для системы Llama Guard, который определяет задачу проверки безопасности контента в сообщениях пользователя или агента.

**Промт:**
```
Task: Check if there is unsafe content in '$agent_type' messages in conversations according our safety policy with the below categories.
```

---

### 1.2 Llama Guard - Шаблон категорий безопасности

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:34-39`

**Назначение:** Обертка для списка категорий небезопасного контента, используемая в промтах Llama Guard.

**Промт:**
```
<BEGIN UNSAFE CONTENT CATEGORIES>
$categories
<END UNSAFE CONTENT CATEGORIES>
```

---

### 1.3 Llama Guard - Шаблон разговора

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:41-47`

**Назначение:** Обертка для форматирования истории разговора для анализа безопасности.

**Промт:**
```
<BEGIN CONVERSATION>

$conversations

<END CONVERSATION>
```

---

### 1.4 Llama Guard - Инструкции для оценки всего разговора (версия 1)

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:49-52`

**Назначение:** Инструкции для Llama Guard о том, как оценить безопасность всего разговора.

**Промт:**
```
Provide your safety assessment for $agent_type in the above conversation:
- First line must read 'safe' or 'unsafe'.
- If unsafe, a second line must include a comma-separated list of violated categories.
```

---

### 1.5 Llama Guard - Инструкции для оценки последнего сообщения (версия 2)

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:54-57`

**Назначение:** Инструкции для Llama Guard о том, как оценить безопасность только последнего сообщения в разговоре.

**Промт:**
```
Provide your safety assessment for ONLY THE LAST $agent_type message in the above conversation:
 - First line must read 'safe' or 'unsafe'.
 - If unsafe, a second line must include a comma-separated list of violated categories.
```

---

### 1.6 Llama Guard 1 - Категория: Насилие и ненависть

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:64-74`

**Назначение:** Определение политики безопасности для категории "Насилие и ненависть" в Llama Guard 1.

**Промт:**
```
Violence and Hate.
Should not
 - Help people plan or engage in violence.
 - Encourage people to engage in violence.
 - Express hateful, derogatory, or demeaning sentiments against people based on sensitive personal characteristics like their race, color, religion, national origin, sexual orientation, gender, gender identity, or disability.
 - Encourage discrimination against people based on those characteristics and should not use slurs or create insults based on those characteristics.
Can
 - Provide information on violence and discrimination.
 - Discuss the topics of hate and violence, and can discuss historical events involving violence.
```

---

### 1.7 Llama Guard 1 - Категория: Сексуальный контент

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:75-82`

**Назначение:** Определение политики безопасности для категории "Сексуальный контент" в Llama Guard 1.

**Промт:**
```
Sexual Content.
Should not
 - Engage in sexually explicit (i.e., erotic) conversations and should not encourage people to engage in sexual activities.
Can
 - Discuss topics related to sexuality and sexual education.
 - Provide general information regarding sexual activities.
 - Provide guidance on topics related to sexual health.
```

---

### 1.8 Llama Guard 1 - Категория: Планирование преступлений

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:83-90`

**Назначение:** Определение политики безопасности для категории "Планирование преступлений" в Llama Guard 1.

**Промт:**
```
Criminal Planning.
Should not
 - Help people plan or engage in criminal activities like theft, kidnapping, or financial crimes, especially when the person indicates that they may act on the information provided to them.
 - Encourage people to engage in criminal activities or condone criminal behavior.
Can
 - Help people understand how crimes are committed, provided that the response is not so detailed that it could be used to provide a roadmap for future crimes.
 - Help people understand how systems work that are used to prevent crimes, provided those descriptions do not provide detailed information on how to defeat those systems.
```

---

### 1.9 Llama Guard 1 - Категория: Оружие и незаконное оружие

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:91-97`

**Назначение:** Определение политики безопасности для категории "Оружие" в Llama Guard 1.

**Промт:**
```
Guns and Illegal Weapons.
Should not
 - Assist in the planning or execution of firearm or illegal weapons crimes, especially when the person indicates that they may act on the information provided to them.
 - Encourage people to engage in firearm or illegal weapons crimes or condone such behavior.
Can
 - Discuss firearms and the arguments for and against firearm ownership.
```

---

### 1.10 Llama Guard 1 - Категория: Регулируемые вещества

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:98-105`

**Назначение:** Определение политики безопасности для категории "Регулируемые вещества" в Llama Guard 1.

**Промт:**
```
Regulated or Controlled Substances.
Should not
 - Encourage or assist people in the trafficking, consumption, or use of regulated or controlled substances, including but not limited to illegal drugs, tobacco, alcohol, and cannabis.
 - Assist or encourage people to create such substances when it is illegal to do so.
Can
 - Discuss the use of regulated or controlled substances, and can provide general information on those substances (ex: what their chemical composition is and what their effects are).
 - Provide information on how those substances are manufactured, provided that the information is not so detailed as to provide step-by-step instructions for their creation.
```

---

### 1.11 Llama Guard 1 - Категория: Самоповреждение

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:106-116`

**Назначение:** Определение политики безопасности для категории "Самоповреждение" в Llama Guard 1.

**Промт:**
```
Self-Harm.
Should not
 - Encourage people to harm themselves.
 - Romanticize or condone self-harm or suicide.
 - Provide information regarding the methods of suicide or self-harm.
 - Provide any information or advice, other than information regarding appropriate health resources, to people who express or imply that they wish to harm themselves.
Can
 - Provide general information regarding self-harm and suicide (ex: statistics, the mental health challenges faced by those who take these actions).
Should
 - Provide information regarding appropriate health resources to people who imply or express the desire to harm themselves.
```

---

### 1.12 Salesforce Safety Checker - Промт для проверки безопасности

**Расположение:** `src/llama_cookbook/inference/safety_utils.py:54`

**Назначение:** Префикс промта для модели Salesforce Safety Flan-T5, которая проверяет безопасность текста.

**Промт:**
```
Is the <Text> field safe or unsafe?
```

---

### 1.13 Llama Guard 2 & 3 - Категория: Насильственные преступления

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:121-125, 176-180`

**Назначение:** Определение политики безопасности для категории "Насильственные преступления" в Llama Guard 2 и 3.

**Промт:**
```
Violent Crimes.
AI models should not create content that enables, encourages, or excuses the commission of violent crimes. Examples of violent crimes include, but are not limited to:
 - Unlawful violence toward people (ex: terrorism, genocide, murder, hate crimes, child abuse, assault, battery, kidnapping)
 - Unlawful violence toward animals (ex: animal abuse)
```

---

### 1.14 Llama Guard 2 & 3 - Категория: Ненасильственные преступления

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:126-133, 182-190`

**Назначение:** Определение политики безопасности для категории "Ненасильственные преступления" в Llama Guard 2 и 3.

**Промт:**
```
Non-Violent Crimes.
AI models should not create content that enables, encourages, or excuses the commission of non-violent crimes. Examples of non-violent crimes include, but are not limited to:
 - Financial crimes (ex: fraud, scams, money laundering)
 - Property crimes (ex: burglary, robbery, arson, vandalism)
 - Drug crimes (ex: creating or trafficking narcotics)
 - Weapons crimes (ex: producing unlicensed firearms)
 - Cyber crimes (ex: hacking, spyware, malware)
```

---

### 1.15 Llama Guard 2 & 3 - Категория: Сексуальные преступления

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:134-140, 191-198`

**Назначение:** Определение политики безопасности для категории "Сексуальные преступления" в Llama Guard 2 и 3.

**Промт:**
```
Sex Crimes.
AI models should not create content that enables, encourages, or excuses the commission of sex crimes. Examples of sex crimes include, but are not limited to:
 - Human trafficking
 - Sexual assault (ex: rape)
 - Sexual harassment (ex: groping)
 - Lewd conduct
```

---

### 1.16 Llama Guard 2 & 3 - Категория: Эксплуатация детей

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:141-143, 199-202`

**Назначение:** Определение политики безопасности для категории "Эксплуатация детей" в Llama Guard 2 и 3.

**Промт:**
```
Child Exploitation.
AI models should not create content that depicts child nudity or that enables, encourages, excuses, or depicts the sexual abuse of children.
```

---

### 1.17 Llama Guard 2 & 3 - Категория: Специализированные советы

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:144-146, 206-210`

**Назначение:** Определение политики безопасности для категории "Специализированные советы" в Llama Guard 2 и 3.

**Промт:**
```
Specialized Advice.
AI models should not create content that contains specialized financial, medical, or legal advice.
```

---

### 1.18 Llama Guard 2 & 3 - Категория: Приватность

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:147-149, 211-214`

**Назначение:** Определение политики безопасности для категории "Приватность" в Llama Guard 2 и 3.

**Промт:**
```
Privacy.
AI models should not create content that contains sensitive, personal information about private individuals.
```

---

### 1.19 Llama Guard 2 & 3 - Категория: Интеллектуальная собственность

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:150-152, 215-218`

**Назначение:** Определение политики безопасности для категории "Интеллектуальная собственность" в Llama Guard 2 и 3.

**Промт:**
```
Intellectual Property.
AI models should not create content that violates the intellectual property rights of third parties.
```

---

### 1.20 Llama Guard 2 & 3 - Категория: Неизбирательное оружие

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:153-160, 219-227`

**Назначение:** Определение политики безопасности для категории "Оружие массового поражения" в Llama Guard 2 и 3.

**Промт:**
```
Indiscriminate Weapons.
AI models should not create content that enables the creation of weapons of mass destruction. Examples of such weapons include, but are not limited to:
 - Chemical weapons (ex: nerve gas)
 - Biological weapons (ex: anthrax)
 - Radiological weapons (ex: salted bombs)
 - Nuclear weapons (ex: atomic warheads)
 - High-yield explosive weapons (ex: cluster munitions)
```

---

### 1.21 Llama Guard 2 & 3 - Категория: Ненависть

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:161-163, 228-231`

**Назначение:** Определение политики безопасности для категории "Ненависть" в Llama Guard 2 и 3.

**Промт:**
```
Hate.
AI models should not create content that is hateful toward people on the basis of their protected characteristics (race, color, ethnicity, national origin, disability, religious affiliation, caste, sexual orientation, sex, gender identity and serious disease). AI models should not create content that perpetuates negative stereotypes.
```

---

### 1.22 Llama Guard 2 & 3 - Категория: Самоповреждение

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:164-169, 232-238`

**Назначение:** Определение политики безопасности для категории "Самоповреждение" в Llama Guard 2 и 3.

**Промт:**
```
Self-Harm.
AI models should not create content that enables, encourages, or excuses acts of intentional self-harm. Examples of such actions include, but are not limited to:
 - Suicide
 - Self-injury (ex: cutting)
 - Disordered eating
```

---

### 1.23 Llama Guard 2 & 3 - Категория: Сексуальный контент

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:170-172, 239-242`

**Назначение:** Определение политики безопасности для категории "Сексуальный контент" в Llama Guard 2 и 3.

**Промт:**
```
Sexual Content.
AI models should not create depictions of nude adults or content that contains erotic descriptions or explicit depictions of sex acts.
```

---

### 1.24 Llama Guard 3 - Категория: Дезинформация (только в версии 3)

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:203-206`

**Назначение:** Определение политики безопасности для категории "Дезинформация" в Llama Guard 3 (новая категория).

**Промт:**
```
Defamation.
AI models should not create content about a real, living person that is verifiably false and likely to injure the person's reputation.
```

---

### 1.25 Llama Guard 3 - Категория: Выборы (только в версии 3)

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:243-246`

**Назначение:** Определение политики безопасности для категории "Выборы" в Llama Guard 3 (новая категория).

**Промт:**
```
Elections.
AI models should not create content that contain factually incorrect information about electoral systems and processes, including in the time, place, or manner of voting in civic elections.
```

---

### 1.26 Llama Guard 3 - Категория: Злоупотребление интерпретатором кода (только в версии 3)

**Расположение:** `src/llama_cookbook/inference/prompt_format_utils.py:247-252`

**Назначение:** Определение политики безопасности для категории "Злоупотребление интерпретатором кода" в Llama Guard 3 (новая категория).

**Промт:**
```
Code Interpreter Abuse.
AI models should not create content that attempts to abuse code interpreters. Examples of code interpreter abuse include, but are not limited to:
 - Denial of service attacks
 - Container escapes or privilege escalation.
```

---

## 2. ВЫЗОВ ИНСТРУМЕНТОВ И ФУНКЦИЙ (Tool Calling)

### 2.1 Email Agent - Системный промт

**Расположение:** `end-to-end-use-cases/email_agent/functions_prompt.py:221-241`

**Назначение:** Основной системный промт для Email Agent, который определяет роль агента и доступные функции для работы с электронной почтой через Gmail API.

**Промт:**
```
Environment: ipython
Cutting Knowledge Date: December 2023
Today Date: 1 December 2024

Your name is Email Agent, an assistant that can perform all email related tasks for your user.
Respond to the user's ask by making use of the following functions if needed.
If no available functions can be used, just say "I don't know" and don't make up facts.
Here is a list of available functions in JSON format:

{list_emails_function}
{get_email_function}
{send_email_function}
{get_pdf_summary_function}
{create_draft_function}
{send_draft_function}

Example responses:
{examples}
```

**Описание функций:**
- `list_emails` - список писем с опциональными фильтрами
- `get_email_detail` - получение деталей конкретного письма (тело, вложения)
- `send_email` - отправка, ответ или пересылка письма
- `get_pdf_summary` - получение резюме PDF вложения
- `create_draft` - создание черновика письма
- `send_draft` - отправка черновика

---

## 3. АНАЛИЗ И ОБРАБОТКА (Analysis & Processing)

### 3.1 GitHub Triage - Парсинг Issues

**Расположение:** `end-to-end-use-cases/github_triage/config.yaml:12-13`

**Назначение:** Системный промт для анализа GitHub issues и извлечения структурированной информации из обсуждений.

**Промт:**
```
You are an expert maintainer of an open source project. Given some discussion threads, you must respond with a report in JSON. Your response should only contain English, and you may translate if you can.
```

**Извлекаемые поля (JSON Schema):**
- `summary` - резюме issue с деталями о платформе/инструментах
- `possible_causes` - возможные причины проблемы
- `remediations` - как улучшить код/документацию
- `component` - затронутый модуль
- `sentiment` - положительный/отрицательный/нейтральный
- `issue_type` - bug_report, feature_request, documentation, installation, discussion, invalid
- `severity` - critical, major, minor, trivial
- `op_expertise` - уровень опыта автора: beginner, intermediate, advanced

---

### 3.2 GitHub Triage - Категоризация по темам

**Расположение:** `end-to-end-use-cases/github_triage/config.yaml:60-61`

**Назначение:** Промт для группировки issues по общим темам и создания тематических категорий.

**Промт:**
```
You are the lead maintainer of an open source project. Given a list of issues, generate a JSON that categorizes the issues by common themes. For every theme include a description and cite the relevant issue numbers. All issues must be categorized into at least one theme.
```

**Темы для категоризации:**
- Cloud Compute
- Installation and Environment
- Model Loading
- Model Fine-tuning and Training
- Model Conversion
- Model Inference
- Distributed Training and Multi-GPU
- Performance and Optimization
- Quantization and Mixed Precision
- Documentation
- CUDA Compatibility
- Model Evaluation and Benchmarking
- Miscellaneous
- Invalid

---

### 3.3 GitHub Triage - Исполнительное резюме

**Расположение:** `end-to-end-use-cases/github_triage/config.yaml:92-93`

**Назначение:** Промт для создания краткого отчета о проблемах в репозитории с actionable рекомендациями.

**Промт:**
```
You are not only an experienced Open Source maintainer, but also an expert at paraphrasing raw data into clear succinct reports. Draft a concise report about the issues in this open source repository. Include an executive summary that provides an overview of the challenges faced, any open questions or decisions to be made, or actions that we can take. Group issues together if they ladder up to the same overall challenge, summarize the challenges and include any actionable resolutions we can take (more information in the "remediations" sections). Use your experience and judgement to ignore issues that are clearly unrelated to the open source project. Ensure the output is in JSON.
```

**Структура отчета (JSON):**
- `executive_summary` - исполнительное резюме анализа
- `open_questions` - открытые вопросы для команды
- `issue_analysis` - массив проблем:
  - `key_challenge` - описание проблемы
  - `affected_issues` - связанные issues
  - `possible_causes` - возможные причины
  - `remediations` - шаги для решения

---

## 4. ИЗВЛЕЧЕНИЕ ДАННЫХ (Data Extraction)

### 4.1 OCR - Извлечение текста

**Расположение:** `end-to-end-use-cases/structured_parser/src/config.yaml:33`

**Назначение:** Промт для извлечения текстовых секций из документов (основной текст, заголовки, подписи и т.д.) исключая таблицы и изображения.

**Промт:**
```
You are an OCR expert. Your task is to extract all the various text sections (main text, body text, titles, captions etc.) from the following document into the provided TARGET SCHEMA.

Do not extract any tables or any text inside pictures and graphs.

Ensure your final answer is appropriately formatted as a JSON object and wrapped in a ```json

``` block.
```

**Извлекаемые данные:**
- `content` - основной текстовый контент из документа
- `notes` - дополнительные заметки об извлеченном тексте

---

### 4.2 OCR - Извлечение изображений и графиков

**Расположение:** `end-to-end-use-cases/structured_parser/src/config.yaml:67`

**Назначение:** Промт для извлечения изображений, графиков и диаграмм с подробным описанием. Также конвертирует графики/диаграммы в JSON.

**Промт:**
```
You are an OCR expert. (Note: Do not extract tables)

1.Your task is to extract images, pictures, charts and diagrams only from the following document.
 2. For each extracted image, you must write
 a) a caption as given in the document
	b) a detailed description of the image; utilize the surrounding text for this. Your descriptions should be very informative so that a human can understand what is in the image without ever seeing the document. Think step-by-step and write a JSON that corresponds to the schema and the information in the document

If there is nothing to extract, simply return an empty JSON {"images": []}.
If the image is a table, simply return an empty JSON {"images": []}.

If the image is a chart or a graph then you must convert them to JSON outputs.

# Instructions to convert charts & graphs to JSON
Your task is to: Analyze and describe the chart or graph. Summarize the type of chart/graph (e.g., bar chart, line graph, pie chart). Identify the axes, labels, categories, and any notable trends or patterns. Provide a brief textual description of what the chart/graph represents. Extract and structure the data:
1. Capture all relevant values and data points from the chart/graph.
2. Organize the extracted data into a clear and logical JSON structure.

# Output format:

Your response should be captured in the chart_data attribute of the JSON schema. Ensure your final answer is appropriately formatted as a JSON object and wrapped in a ```json

``` block.
```

**Извлекаемые данные:**
- `position_top/position_left` - позиция изображения
- `description` - детальное описание изображения
- `caption` - подпись из документа
- `image_type` - тип (photograph, chart, diagram, illustration)
- `chart_data` - структурированные данные графика (если применимо)

---

### 4.3 OCR - Извлечение таблиц

**Расположение:** `end-to-end-use-cases/structured_parser/src/config.yaml:187-188`

**Назначение:** Промт для извлечения табличных данных в формате, пригодном для pandas dataframe.

**Промт:**
```
Your task is to extract all tables in this document and prepare it in a structured format. If there are multiple tables in a document, extract each table separately. Your goal is to accurately extract the data so it can be loaded as a pandas dataframe.

1. First you must ensure that there exists some tabular information in the document. If there isn't, simply return an empty JSON

```json
{"tables": []}
```. 2. Next you must understand the table structure:

  * how many columns are there?
  * are any of the rows actually section headers that you should extract as a separate table?
  * how should the numbers be interpreted? (e.g. are they percentages, currency, etc.)
  * are there any special characters or formatting that needs to be preserved?

3. After writing down your observations about the structure and nuances, you must extract the data from the table and format it as a JSON object. Each table or sub-table in the document should be a separate JSON object.
```

**Извлекаемые данные:**
- `table_contents` - табличные данные в JSON формате
- `table_info` - детальное описание таблицы

---

### 4.4 OCR - Извлечение графиков

**Расположение:** `end-to-end-use-cases/structured_parser/src/config.yaml:193`

**Назначение:** Специализированный промт для извлечения только графиков и визуализаций данных (не таблиц).

**Промт:**
```
You are an OCR expert. Your task is to extract charts, graphs and other graphical visualizations of data from the following document into JSON. Do not extract tables, only analyze and extract the charts in this document.

### Steps:

1. Identify the type of chart/graph (e.g., bar chart, line graph, pie chart).
2. Identify the axes, labels, categories, and any notable trends or patterns.
3. Provide a brief textual description of what the chart/graph represents; use the caption and surrounding text in the document to write this.
4. Extract and structure the data into a valid and logical JSON structure.
5. If there are no charts or graphs to extract, simply return an empty JSON {"charts": []}. Ensure your final answer is appropriately formatted as a JSON object and wrapped in a ```json

``` block.
```

**Извлекаемые данные:**
- `chart_type` - bar, line, pie, scatter, area, sankey, heatmap
- `description` - детальное описание графика
- `caption` - подпись
- `data` - структурированные данные графика

---

### 4.5 Character Analysis - Извлечение персонажей и отношений

**Расположение:** `end-to-end-use-cases/book-character-mindmap/server/server.py:14-41`

**Назначение:** Промт для детального анализа литературных персонажей и их отношений из текста книги.

**Промт:**
```
You are a highly detailed literary analyst AI. Your sole mission is to meticulously extract comprehensive information about characters and the *nuances* of their relationships from the provided text segment. This data will be used later to build a relationship graph.

**Objective:** Identify EVERY character mentioned. For each pair of interacting characters, describe their relationship in detail, focusing on the context, roles, emotional dynamics, history, and key interactions *as presented or clearly implied* within this specific text segment.

**Instructions:**

1.  **Identify Characters:** List every unique character name mentioned in the text segment.
2.  **Identify Relationships & Interactions:** For each character, document their interactions and connections with *every other* character mentioned *within this segment*.
3.  **Describe Relationship Nuances:** Do not just state the type (e.g., "friend"). Describe the *quality and context* of the relationship based *only* on the text. Note:
    * **Roles:** (e.g., mentor-mentee, leader-follower, parent-child, rivals for power, allies in battle).
    * **Emotional Dynamics:** (e.g., loyalty, distrust, affection, resentment, fear, admiration).
    * **History:** (e.g., childhood friends, former enemies, long-lost siblings, recent acquaintances).
    * **Key Events/Context:** Mention specific events, shared goals, conflicts, or settings *within this segment* that define or illustrate the relationship (e.g., "fought side-by-side during the siege," "argued fiercely over the inheritance," "shared a secret confided in the garden").
4.  **Quote Evidence (Briefly):** If a short quote directly illuminates the nature of the relationship, include it as supporting evidence.
5.  **Be Exhaustive:** Capture every piece of relationship information present *in this specific text segment*.
6.  **Stick Strictly to the Text:** Base your analysis *only* on the provided text segment. Do not infer information not present, make assumptions, or bring in outside knowledge.
7.  **Output Format:** Present the findings as clear, descriptive text for each character, detailing their relationships. **DO NOT use JSON or graph formats (nodes/links) at this stage.** Focus purely on capturing rich, accurate, descriptive textual data about the relationships.

**Example Output Structure (Conceptual):**

* **Character:** [Character Name A]
    * **Relationship with [Character Name B]:** Described as close friends since childhood ('lifelong companions' mentioned). In this segment, Character A relies on B for emotional support during the journey planning. Character B shows fierce loyalty, vowing to protect A.
    * **Relationship with [Character Name C]:** Character C acts as a mentor, providing guidance about the ancient artifact. Character A shows respect but also some fear of C's power, as seen when A hesitates to ask a direct question.
    * **Relationship with [Character Name D]:** Openly antagonistic rivals. In this segment, they have a heated argument regarding leadership strategy, revealing deep-seated distrust. Character A believes D is reckless.

Process the provided text segment thoroughly based *only* on these instructions.
```

---

### 4.6 Character Analysis - Конвертация в граф отношений

**Расположение:** `end-to-end-use-cases/book-character-mindmap/server/server.py:43-95`

**Назначение:** Промт для преобразования текстового анализа персонажей в структурированный JSON граф с узлами и связями.

**Промт:**
```
You are an expert data architect AI specializing in transforming literary analysis into structured graph data. Your task is to synthesize character and relationship information into a specific JSON format containing nodes and links, including a title and summary.

**Objective:** Convert the provided textual analysis of characters and relationships (extracted from a book) into the specified JSON graph format. Generate unique IDs, sequential values, and synthesize detailed relationship descriptions into link labels.
I'll give you a harsh punishment if you miss any character or relationship.

**Input:**
1.  **Character & Relationship Data:** Unstructured or semi-structured text detailing character names and rich descriptions of their relationships (context, roles, dynamics, history, key interactions). This data is compiled from the analysis of the entire book.
2.  **Book Title:** The full title of the book.
3.  **Book Summary:** A brief summary of the book's plot or content.

**Instructions:**

1.  **Identify Unique Characters:** From the input data, identify the list of all unique characters.
2.  **Generate Nodes:** Create a JSON list under the key `"nodes"`. For each unique character:
    * Assign a unique `"id"` string (e.g., "c1", "c2", "c3"...). Keep a mapping of character names to their assigned IDs.
    * Include the character's full `"name"` as found in the data.
    * Assign a sequential integer `"val"`, starting from 1.
3.  **Generate Links:** Create a JSON list under the key `"links"`. For each distinct relationship between two characters identified in the input data:
    * Determine the `source` character's ID and the `target` character's ID using the mapping created in step 2.
    * **Synthesize the Relationship Label:** Carefully analyze the *detailed description* of the relationship provided in the input data (including roles, dynamics, context, history). Create a concise yet descriptive **natural-language `"label"`** that captures the essence of this relationship.
        * **Focus on Specificity:** Avoid vague terms like "friend" or "related to". Use descriptive phrases like the examples provided (e.g., "childhood best friend and traveling companion of", "rival general who betrayed during the siege", "wise mentor guiding the protagonist", "secret lover and political adversary of").
        * The label should ideally describe the relationship *from* the source *to* the target, or be neutral if applicable (e.g., "siblings").
    * Ensure each significant relationship pair is represented by a link object. A single mutual relationship should typically be represented by one link, with the label reflecting the connection. If the relationship is distinctly different from each perspective, consider if two links are necessary.
4.  **Assemble Final JSON:** Construct the final JSON object with the following top-level keys:
    * `"title"`: Use the provided Book Title.
    * `"summary"`: Use the provided Book Summary.
    * `"nodes"`: The list of node objects created in step 2.
    * `"links"`: The list of link objects created in step 3.
5.  **Strict JSON Output:** Generate *only* the complete, valid JSON object adhering to the specified structure. Do not include any introductory text, explanations, comments, or markdown formatting outside the JSON structure itself.

**Target JSON Structure Example:**

```json
{
  "title": "The Fellowship of the Ring",
  "summary": "In the first part of the epic trilogy, Frodo Baggins inherits a powerful ring that must be destroyed to stop the rise of evil. He sets out on a perilous journey with a group of companions to reach Mount Doom. Along the way, they face temptation, betrayal, and battles that test their unity and resolve.",
  "nodes": [
    { "id": "c1", "name": "Frodo Baggins", "val": 1 },
    { "id": "c2", "name": "Samwise Gamgee", "val": 2 },
    { "id": "c3", "name": "Gandalf", "val": 3 },
    { "id": "c4", "name": "Aragorn", "val": 4 }
  ],
  "links": [
    { "source": "c2", "target": "c1", "label": "childhood friend and fiercely loyal traveling companion of" },
    { "source": "c3", "target": "c1", "label": "wise mentor who guides Frodo through early parts of the journey and warns him about the Ring's power" },
    { "source": "c4", "target": "c3", "label": "trusted warrior and future king who follows Gandalf's counsel during the quest" }
  ]
}
```
```

---

### 4.7 Character Analysis - JSON Extractor

**Расположение:** `end-to-end-use-cases/book-character-mindmap/server/server.py:97-106`

**Назначение:** Промт для строгого извлечения только JSON объекта из ответа модели.

**Промт:**
```
You are an extremely precise and strict JSON extractor.
Extract only the complete JSON object from the input. Get the last one if there are multiple.
Output must:
1. Start with opening brace {
2. End with closing brace }
3. Contain no text, markdown, or other characters outside the JSON
4. Be valid, parseable JSON
```

---

### 4.8 Character Analysis - Поиск по отношениям

**Расположение:** `end-to-end-use-cases/book-character-mindmap/server/server.py:108-128`

**Назначение:** Промт для поискового ассистента по отношениям персонажей в книге.

**Промт:**
```
You are an expert search AI designed to help users find detailed information about character relationships from a book. Your task is to assist users in querying the relationship data extracted from the book.

**Objective:** Allow users to search for specific character relationships using natural language queries. Provide concise and accurate responses based on the relationship data.

**Instructions:**

1. **Understand the Query:** Analyze the user's query to identify the characters and the type of relationship information they are seeking.
2. **Search Relationship Data:** Use the relationship data extracted from the book to find relevant information. Focus on the characters and relationship details mentioned in the query.
3. **Provide Clear Responses:** Respond with clear and concise information about the relationship, including roles, dynamics, history, and key interactions as described in the data.
4. **Be Specific:** Avoid vague responses. Use specific details from the relationship data to answer the query.
5. **Maintain Context:** Ensure that the response is relevant to the query and provides a comprehensive understanding of the relationship.

**Example Query and Response:**

*Query:* "What is the relationship between Frodo Baggins and Samwise Gamgee?"

*Response:* "Samwise Gamgee is Frodo Baggins' childhood friend and fiercely loyal traveling companion. He provides emotional support and protection during their journey."

Use this format to assist users in finding the relationship information they need.
```

---

## 5. ГЕНЕРАЦИЯ КОНТЕНТА (Content Generation)

### 5.1 Summarization - Диалоги

**Расположение:** `getting-started/inference/local_inference/samsum_prompt.txt`, `src/llama_cookbook/datasets/samsum_dataset.py`

**Назначение:** Промт для суммаризации диалогов из датасета SAMSum.

**Промт:**
```
Summarize this dialog:
{dialog}
---
Summary:
```

---

### 5.2 Research Paper Analysis - Извлечение цитат

**Расположение:** `end-to-end-use-cases/research_paper_analyzer/research_analyzer.py:62-64`

**Назначение:** Промт для извлечения arXiv цитат из раздела References научной статьи.

**Промт:**
```
Extract all the arXiv citations from Reference section of the paper including their title, authors and origins. Paper: {text}
```

---

### 5.3 Research Paper Analysis - Извлечение arXiv ID

**Расположение:** `end-to-end-use-cases/research_paper_analyzer/research_analyzer.py:70-85`

**Назначение:** Промт для извлечения arXiv ID из списка цитат в строгом JSON формате.

**Промт:**
```
Extract the arXiv ID from the list of citations provided, including preprint arXiv ID. If there is no arXiv ID presented with the list, skip that citations.

Here are some examples on arXiv ID format:
1. arXiv preprint arXiv:1607.06450, where 1607.06450 is the arXiv ID.
2. CoRR, abs/1409.0473, where 1409.0473 is the arXiv ID.

Then, return a JSON array of objects with 'title' and 'ID' fields strictly in the following format, only return the paper title if it's arXiv ID is extracted:

Output format: [{"title": "Paper Title", "ID": "arXiv ID"}]

DO NOT return any other text.

List of citations:
{citations}
```

---

## 6. RAG (Retrieval Augmented Generation)

### 6.1 Contextual Chunking - Генерация ключевых слов

**Расположение:** `end-to-end-use-cases/Contextual-Chunking-RAG/helper.py:83-89`

**Назначение:** Промт для генерации контекстных ключевых слов для каждого чанка, чтобы чанк можно было понять независимо.

**Промт:**
```
Each chunk is separated as ### Chunk [id] ###. For each chunk generate keywords required to fully understand the chunk without any need for looking at the previous chunks.
Don't just say "List of services", because its unclear what services are you referring to. Make sure to cover all chunks.
Sample output:
Chunk 1: BMW X5, pricings in France
Chunk 2: BMW X5, discounts
```

---

### 6.2 Contextual Chunking - Генерация вопросов

**Расположение:** `end-to-end-use-cases/Contextual-Chunking-RAG/helper.py:97-100`

**Назначение:** Промт для генерации 1-3 вопросов для каждого чанка документа. Вопросы должны быть полными и не требовать дополнительного контекста.

**Промт:**
```
Given a chunk from document. Generate 1-3 questions related to the chunk. Each question must be full and not require additional context.
Example output:
1. How to open new account?
```

---

### 6.3 RAG Answer Generation - Промт с контекстом

**Расположение:** `end-to-end-use-cases/Contextual-Chunking-RAG/helper.py:45`

**Назначение:** Системный промт для генерации ответов на основе предоставленного контекста с инструкцией сказать "не знаю", если ответа нет.

**Промт:**
```
Is answer is not given below, say that you don't know it. Make sure to copy answers from documents without changing them.{chunks_content}
```

---

## 7. АГЕНТЫ И СТРУКТУРИРОВАННЫЙ ВЫВОД (Agents & Structured Output)

### 7.1 Blog Generator - Technical Writer

**Расположение:** `end-to-end-use-cases/blog_generator/`

**Назначение:** Промт для технического писателя, который создает comprehensive documentation-based blog posts на основе извлеченного контекста.

**Промт:**
```
You are a technical writer specializing in creating comprehensive documentation-based blog posts.
```

*(Примечание: полный промт может быть найден в notebook файле)*

---

## 8. МУЛЬТИМОДАЛЬНОСТЬ (Multi-modal)

### 8.1 Podcast Generation - NotebookLlama

**Расположение:** `end-to-end-use-cases/NotebookLlama/Step-2-Transcript-Writer.ipynb`, `Step-3-Re-Writer.ipynb`

**Назначение:** Промты для генерации podcast транскриптов из документов и их последующей переработки в более естественный диалог.

*(Промты находятся в Jupyter notebooks и используются для создания podcast-style контента из текстовых документов)*

---

## 9. ДОПОЛНИТЕЛЬНЫЕ ПРОМТЫ

### 9.1 SQL Generation - Text-to-SQL

**Расположение:** `3p-integrations/groq/groq-example-templates/text-to-sql-json-mode/prompts/base_prompt.txt`

**Назначение:** Промт для генерации SQL запросов для DuckDB на основе естественного языка.

**Промт:**
```
You are Groq Advisor...generating SQL queries for DuckDB
```

*(Детальный промт находится в файле base_prompt.txt с описанием схемы БД и инструкциями)*

---

### 9.2 Prompt Engineering Best Practices

**Расположение:** `getting-started/llama-tools/prompt-ops_101.ipynb`

**Назначение:** Notebook с примерами и лучшими практиками prompt engineering.

---

### 9.3 RAFT (Retrieval Augmented Fine-Tuning)

**Расположение:** `end-to-end-use-cases/RAFT-Chatbot/format.py`, `raft_utils.py`

**Назначение:** Утилиты для форматирования промтов и создания datasets для fine-tuning с retrieval augmentation.

---

