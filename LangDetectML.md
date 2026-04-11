## ML Language Assistant

> This project is an intelligent Language Detection and Translation Assistant that utilizes Machine Learning to identify the language of a given text and provides automated translation with voice output. It is designed to be an interactive tool for academic or practical use-cases in NLP (Natural Language Processing).
> Technical Architecture
> The application is built using a combination of traditional Machine Learning and modern API integrations:
> Core Model: A Multinomial Naive Bayes algorithm is used for the classification task.
> Vectorization: Text data is processed using CountVectorizer to convert raw strings into a numerical matrix.
> Dataset: The model is trained on a dataset containing 22 different languages, including Turkish, English, Japanese, and Latin, with 1,000 samples per language to ensure balance.
Translation: Real-time translation is handled by the deep-translator library.
> Speech Synthesis: The gTTS (Google Text-to-Speech) library is used to generate an MP3 audio file of the translated text.

## Functional Workflow
> Input: The user enters a sentence or paragraph in any supported language.
> Detection: The ML model predicts the source language (e.g., "Turkish" or "Spanish").
> Target Selection: The user chooses a target language (Turkish, English, or German).
> Translation & Audio: The system translates the text and automatically generates a voice-over, which can be played directly within the environment.

## **Key Features**
> High Diversity: Supports 22 different languages for detection.
> Interactive Interface: Designed to run seamlessly in Jupyter Notebooks or as a standalone script.
> Multi-Modal: Combines text analysis, translation, and audio synthesis in a single pipeline.

<img width="1028" height="806" alt="image" src="https://github.com/user-attachments/assets/6485ac8c-fa86-4085-b160-c08b631100c7" />
