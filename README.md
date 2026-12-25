# Bangla & English Named Entity Recognition (NER) with MISTRAL, BERT, and FLAN T5

> **Credit:** This is not my original work. Copyright belongs to Md Bikasuzzaman ([Bikas0](https://github.com/Bikas0)). The code comes from [Bikas0/Name-Entity-Recognition-with-Mistral-BERT-FLAN-LLModels](https://github.com/Bikas0/Name-Entity-Recognition-with-Mistral-BERT-FLAN-LLModels) and [polok-dev98/NameEntityRecognition-with-Mistral-BERT-FLAN-LLModels](https://github.com/polok-dev98/NameEntityRecognition-with-Mistral-BERT-FLAN-LLModels). MIT License, see [LICENSE](LICENSE).

This repository contains a Name Entity Recognition (NER) system implemented using <b>MISTRAL, BERT, and FLAN T5</b> models. The system can identify and classify:
1. For English: Software and Security Entities such as Software Versions, Programming Languages, Files or Functions, Applications or Software Names, Operating Systems etc.
2. For Bangla:  Persons name, Organizations, and Locations, Email, Phone number, Digit, Objects.

<h2>Features</h2>
MISTRAL: Multi-task Intent, Slot, for robust NER.<br>
BERT: Bidirectional Encoder Representations from Transformers, for contextual word representations.<br>
FLAN T5: Fine-tuned Language-Agnostic NER with Text-To-Text Transfer Transformer.<br>

Load these model from  <a href="https://huggingface.co/models">Hugging Face</a>
```bash
# LLModel's
google-bert/bert-base-uncased # For English
sagorsarker/bangla-bert-base # For Benglai
google/flan-t5-base #For English
mistralai/Mistral-7B-v0.1 #For English
```
To fine-tune Mistral has used <a href="https://github.com/unslothai/unsloth">Unsloth</a> for faster training.

# #ML #GENAI #LLM #BERT #DL #CV #NLP #PROMPT #MB
