# Amazon Polly

![[Pasted image 20221031140904.png]]

> [!NOTE] What is Amazon Polly?
> Amazon Polly is a Text-to-Speech (TTS) service that uses advanced deep learning technologies to synthesize natural-sounding human speech. It turns text into lifelike speech, allowing you to create applications that talk.

> [!TIP] TLDR
> Polly is a Text-to-Speech AI service. It reads text and turns it into audio.

---

## I. Core Concepts for a Solutions Architect

-   **Text-to-Speech (TTS):** The core function of Polly is to convert input text into an audio stream.
-   **Variety of Voices and Languages:** Polly provides a large portfolio of voices across dozens of languages.
-   **Real-Time & Asynchronous:** You can stream audio back from Polly in real time or use its asynchronous synthesis feature to convert long-form text (like an article) and store the output in an S3 bucket.
-   **Serverless & Managed:** Polly is a fully managed service, scaling automatically with no infrastructure to manage.

---

## II. Key Features

### 1. Neural and Standard Voices
-   **Standard Voices:** Use traditional concatenative synthesis methods. They are clear and understandable.
-   **Neural Voices (NTTS):** Use a neural network to produce speech that is significantly more natural and human-like. They can even adopt a speaking style, such as a newscaster or conversational tone. For the exam, know that Neural voices provide higher quality at a slightly higher cost.

### 2. Speech Synthesis Markup Language (SSML)
-   Polly supports SSML, an XML-based markup language that allows you to control various aspects of speech synthesis. With SSML, you can:
    -   Adjust pronunciation, volume, pitch, and speech rate.
    -   Add pauses, emphasize words, or even make the voice whisper.
    -   Use phonetic pronunciation for words with unusual spellings.

### 3. Custom Vocabularies (Lexicons)
-   You can create custom "lexicons" to specify the pronunciation of specific words or phrases that are unique to your business or domain, such as company names, acronyms, or technical jargon. For example, you can tell Polly to pronounce "AWS" as "Amazon Web Services."

---

## III. Well-Architected Framework for a Solutions Architect

### 1. Performance Efficiency
-   **Low Latency:** Polly is designed to provide a fast, real-time response, enabling you to build responsive, voice-enabled applications.
-   **High-Quality Output:** The Neural TTS voices provide a superior user experience compared to robotic-sounding, traditional TTS systems.

### 2. Cost Optimization
-   **Pay-per-use:** You pay only for the number of characters of text that you convert to speech. The free tier makes it easy to get started.
-   **Caching:** A key best practice is to generate the audio once and cache it (e.g., in an S3 bucket or a CDN like CloudFront). You should not call the Polly API every time the same text needs to be read. This significantly reduces costs for frequently accessed content.

### 3. Reliability
-   **Managed Service:** As a managed AWS service, Polly is highly available and scalable, removing the operational burden of running your own TTS system.

### 4. Operational Excellence
-   **Simple API:** Polly provides a simple API, making it easy for developers to integrate voice capabilities into any application.
-   **Asynchronous Synthesis:** The ability to process large amounts of text asynchronously and store the output in S3 simplifies the architecture for converting long-form content. You can trigger this process with a Lambda function and get notified upon completion via SNS.