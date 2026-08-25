# AWS Machine Learning Services Overview (Domain(s): 2)

| Service | Purpose | Exam trigger keyword |
|---|---|---|
| **Amazon SageMaker (AI)** | Fully managed service for developers/data scientists to build, train, tune, and deploy ML models end-to-end | "build/train/deploy custom ML model", "no need to provision servers for ML" |
| **Amazon Rekognition** | Find objects, people, text, scenes in images/video; facial analysis, face search/verification, celebrity recognition, content moderation | "image/video analysis", "facial recognition", "content moderation", "pathing (sports)" |
| **Amazon Comprehend** | Serverless NLP — language detection, key phrases, sentiment, entities, topic organization | "sentiment analysis", "extract key phrases/entities from text", "topic modeling" |
| **Amazon Comprehend Medical** | NLP over unstructured clinical text (physician notes, discharge summaries); detects PHI via DetectPHI API | "protected health information (PHI)", "clinical text", "medical notes" |
| **Amazon Textract** | Extract text, handwriting, and data (forms/tables) from scanned documents | "extract data from scanned forms/tables/invoices/ID documents" |
| **Amazon Polly** | Turn text into lifelike speech (text-to-speech); Lexicons for custom pronunciation, SSML for speech markup | "text to speech", "custom pronunciation", "SSML" |
| **Amazon Transcribe** | Automatic speech recognition (ASR) — speech to text; PII redaction; automatic language identification | "speech to text", "transcribe calls", "closed captioning/subtitling" |
| **Amazon Translate** | Natural, accurate language translation for localizing content | "translate text/website content", "localization" |
| **Amazon Lex** | Conversational AI (same tech as Alexa) — ASR + NLU to build chatbots/call center bots | "build a chatbot", "conversational bot", "intent recognition" |
| **Amazon Kendra** | ML-powered document search — natural language search, extracts answers from documents (PDF, HTML, PPT, Word, FAQs) | "enterprise document search", "natural language Q&A over documents" |
| **Amazon Personalize** | Real-time personalized recommendations (same tech as Amazon.com) | "product recommendations", "personalized re-ranking", "customized marketing" |
| **Amazon Forecast** *(gk)* | Fully managed time-series forecasting using ML | "demand forecasting", "time-series prediction" |
| **Amazon Fraud Detector** *(gk)* | Fully managed service to identify potentially fraudulent activity using ML | "detect online fraud", "fraud risk scoring" |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Need custom ML model from scratch, not a pre-built API" | Rekognition/Comprehend/etc. are pre-trained APIs, not custom model builders | SageMaker |
| "Speech recognition" confused with "text to speech" | Transcribe converts speech→text; Polly converts text→speech (opposite directions) | Transcribe (speech-to-text) vs Polly (text-to-speech) — pick per direction |
| "Search" confused between structured SQL search and document search | Kendra is NLP document search, not SQL/structured query | Kendra (documents) vs Athena/OpenSearch (structured/log data) |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| N/A | N/A | Slides don't give hard numeric limits for the ML services; kept as a compact overview per instructions |

## Exam key points

- Direction matters: Transcribe = speech → text, Polly = text → speech. Getting this backwards is the single most common trap.
- Kendra = natural-language document search (unstructured PDFs/HTML/FAQs); it is NOT the answer for structured/SQL-like search over logs or tables — that's Athena or OpenSearch.
- Rekognition = images/video; Comprehend = text/NLP; Comprehend Medical = clinical/PHI-specific text — pick by input media type first.
- All of these (Rekognition, Comprehend, Textract, Polly, Transcribe, Translate, Lex, Kendra, Personalize, Forecast, Fraud Detector) are pre-trained/managed APIs you call, not custom model builders — the moment a question says "build/train/deploy a custom model," the answer is SageMaker.
- Lex is the same underlying tech as Alexa and is the go-to for building a conversational chatbot/call-center bot with intent recognition.

## Real-world use case

A media company uses Amazon Rekognition to automatically tag objects, scenes, and celebrities in its video archive, Amazon Transcribe to generate searchable transcripts and closed captions from the audio track, and Amazon Translate to localize the captions into multiple languages for international audiences — without training any custom ML models.
