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

