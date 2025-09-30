# Fine-Tuning Whisper-Small for Hindi ASR

This repository documents the process of fine-tuning the `openai/whisper-small` model for Automatic Speech Recognition (ASR) in Hindi. The model was trained on a custom 10-hour Hindi speech dataset, leading to a significant improvement in transcription accuracy compared to the zero-shot baseline performance on the FLEURS benchmark.

## 1. Data Preprocessing

A comprehensive preprocessing pipeline was developed to prepare the 10-hour Hindi speech dataset for training. The key steps are outlined below.

* **Data Ingestion & Validation**: The initial dataset, consisting of 104 recordings from 102 unique speakers, was downloaded and validated to ensure there were no missing files or duplicate entries.
* **Audio Standardization**: All audio files were standardized to a **16 kHz mono-channel WAV format**. This matches the audio format Whisper was originally trained on, ensuring model compatibility.
* **Transcription Normalization**: The ground-truth transcriptions were cleaned and normalized:
    * Converted all text to lowercase.
    * Removed all punctuation marks.
    * Standardized whitespace to single spaces.
    * Applied Unicode normalization (NFC) for Devanagari script consistency.
* **Audio Segmentation**: Recordings were segmented into non-overlapping chunks of **30 seconds or less** to align with the Whisper model's input constraints. This process yielded 5,941 training samples.
* **Dataset Splitting**: The final processed dataset was split into a **90% training set** and a **10% validation set** to monitor for overfitting.

---

## 2. Model Fine-Tuning

The fine-tuning process was carried out using the Hugging Face ecosystem.

* **Base Model**: `openai/whisper-small`
* **Target Language**: Hindi (`hi`)
* **Frameworks**: `transformers`, `datasets`, and `accelerate`
* **Configuration**: The model was trained using the **AdamW optimizer** with mixed-precision training (`FP16`) to accelerate the process. The target language was explicitly set to "hindi" to guide the model's tokenizer and initial layers.

---

## 3. Evaluation and Results

The model's performance was evaluated against the pretrained baseline on the Hindi split of the **FLEURS benchmark**. The primary metric used was Word Error Rate (WER), where a lower value indicates better performance.

| Model                                 | WER on FLEURS (Hindi) |
| ------------------------------------- | --------------------- |
| Whisper-small (Pretrained Baseline)   | 84.16%                |
| **Whisper-small (Fine-tuned on 10h)** | **42.01%** |

### Analysis

The fine-tuning process resulted in a **relative WER reduction of 50.1%**, a substantial improvement over the zero-shot performance. This demonstrates the model's enhanced ability to understand Hindi phonetics, vocabulary, and grammar after being exposed to the custom dataset.

---

## 4. Sample Predictions

The examples below highlight the model's improvements and remaining challenges. While the fine-tuned model captures the core message more accurately, it can still struggle with proper nouns and less common vocabulary.

> **Reference:** `कुछ अणुओं में अस्थिर केंद्रक होता है जिसका मतलब यह है कि…`
> **Prediction:** `कुछ आड़ूम्यों में अस्त केंड्रक होता है जिसका मतलब यहां कि…`

> **Reference:** `ग्रीनलैंड को बहुत कम जगह बसाया गया था…`
> **Prediction:** `ग्रीनलेंड लेंड को बहुत कम जगह बसाया गया था…`

> **Reference:** `ऐसी कोई वैश्विक परिभाषा नहीं है…`
> **Prediction:** `आईसी कोई वो एस पीक परिवाशा नहीं है…`

> **Reference:** `टेलीविजन रिपोर्टों में प्लांट से निकलने वाला सफेद धुआं…`
> **Prediction:** `टेलीविजन रिपोटों में प्लांट से निकलने वाला सफे दुवां…`

> **Reference:** `इंटरनेट पर यह खोज शत्रुतापूर्ण पर्यावरण पाठ्यक्रम के लिए…`
> **Prediction:** `इंटरनेट परिये खोज सत्रुता पुर्न परियावरन पार्ट्करम के लिए…`
