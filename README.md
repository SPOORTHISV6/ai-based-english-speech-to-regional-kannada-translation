
# AI-Based Translation of English Speech into Regional Kannada Dialect

<p align="center">
  <strong>Bridging the Language Gap Through AI-Powered Translation</strong>
</p>

<p align="center">
  English → Standard Kannada → Dharwad Kannada
</p>

---

## 📌 Project Overview

This project presents a two-stage AI-based translation system that converts English speech transcripts into the regional Dharwad Kannada dialect.

The system combines pretrained neural machine translation with a fine-tuned sequence-to-sequence language model to generate region-specific Kannada translations.

Unlike conventional translation systems that stop at standard Kannada, this project focuses on preserving regional vocabulary, expressions, and linguistic characteristics of Dharwad Kannada.

**A key contribution of this project is the creation of our own parallel dataset**, containing aligned English, Standard Kannada, and Dharwad Kannada sentences. This dataset was prepared by our team to support dialect-specific model training.

## 🎯 Objectives

- Translate English transcripts into Standard Kannada
- Convert Standard Kannada translations into Dharwad Kannada
- Develop a custom parallel dataset for regional dialect translation
- Fine-tune a multilingual transformer model for dialect adaptation
- Evaluate translation quality using multiple NLP evaluation metrics
- Explore the application of AI in preserving and promoting regional languages

## ⚙️ System Architecture

The project follows a two-stage translation pipeline.

```text
        English Speech Transcripts
                   |
                   v
          Text Preprocessing
                   |
                   v
      Punctuation Restoration
                   |
                   v
        Sentence Segmentation
                   |
                   v
          IndicTrans2 Model
                   |
                   v
         Standard Kannada
                   |
                   v
       Fine-Tuned mT5 Model
                   |
                   v
          Dharwad Kannada
                   |
                   v
           Final Output
```

## 🧠 Models Used

### 1. IndicTrans2

- Developed by AI4Bharat
- Used for English-to-Standard Kannada translation
- Provides multilingual neural machine translation capabilities
- Acts as the first stage of the translation pipeline

### 2. mT5 (Multilingual T5)

- Based on the Text-to-Text Transfer Transformer architecture
- Fine-tuned on our custom Standard Kannada–Dharwad Kannada dataset
- Learns regional vocabulary, sentence patterns, and dialect-specific expressions
- Generates the final Dharwad Kannada translation

## 📚 Dataset Creation

One of the major contributions of this project is the development of a **custom parallel dataset by our team**.

Instead of depending entirely on an existing dialect dataset, we prepared our own data to support Dharwad Kannada translation.

### Dataset Structure

Our dataset contains three aligned language fields:

| Field | Description |
|---|---|
| English | Original English sentence |
| Standard Kannada | Corresponding Standard Kannada translation |
| Dharwad Kannada | Regional Dharwad Kannada translation |

### Dataset Preparation Process

1. Collected and prepared English text samples.
2. Generated corresponding Standard Kannada translations.
3. Prepared regional Dharwad Kannada translations.
4. Cleaned text and normalized sentence formatting.
5. Removed duplicate records.
6. Examined vocabulary and dialect-specific expressions.
7. Structured the aligned records in JSON format.
8. Prepared the dataset for model fine-tuning.

**Dataset format:** JSON

The custom dataset was used to train the second-stage dialect translation model.

## 🔄 Project Workflow

| Stage | Process | Technology |
|---|---|---|
| 1 | English transcript input | Text processing |
| 2 | Text cleaning | Python, Pandas |
| 3 | Punctuation restoration | Deep Multilingual Punctuation |
| 4 | Sentence segmentation | Python |
| 5 | English to Standard Kannada | IndicTrans2 |
| 6 | Standard Kannada to Dharwad Kannada | Fine-tuned mT5 |
| 7 | Translation evaluation | BLEU, chrF, BERTScore |

## 📊 Model Evaluation

The translation system was evaluated using three NLP evaluation metrics.

| Evaluation Metric | Score |
|---|---:|
| BLEU | 0.2708 |
| chrF | 52.0744 |
| BERTScore Precision | 0.9939 |
| BERTScore Recall | 0.9930 |
| BERTScore F1 | 0.9934 |

These metrics provide different perspectives on translation quality:

- **BLEU:** Measures n-gram overlap between generated and reference translations.
- **chrF:** Evaluates character-level n-gram similarity, which is useful for morphologically rich languages.
- **BERTScore:** Measures semantic similarity using contextual embeddings.

*Note: Evaluation scores should be interpreted in the context of the test dataset and its reference translations.*

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Development Environment | Google Colab |
| Deep Learning Framework | PyTorch |
| NLP Framework | Hugging Face Transformers |
| Translation Model | IndicTrans2 |
| Fine-Tuned Model | mT5 |
| Data Processing | Pandas, NumPy |
| Text Processing | Deep Multilingual Punctuation |
| Evaluation | BLEU, chrF, BERTScore |
| Version Control | Git, GitHub |

## 🚀 Running the Project

The complete implementation is available in the Google Colab notebook.

### Requirements

- Google account
- Google Colab
- Internet connection
- GPU runtime recommended for model execution

### Steps

1. Clone or download this repository.
2. Open the `.ipynb` notebook in Google Colab.
3. Install the required dependencies using the installation cells.
4. Load the custom parallel dataset.
5. Execute the preprocessing steps.
6. Run the IndicTrans2 translation stage.
7. Load the fine-tuned mT5 model.
8. Generate Dharwad Kannada translations.
9. Evaluate the generated translations.

**Note:** The notebook contains the implementation and execution workflow. Model checkpoints and datasets may need to be loaded separately if they are not included in the repository.

## 🌍 Applications

- Regional language translation
- Kannada dialect preservation
- Educational language technology
- Multilingual NLP research
- Development of AI tools for regional communities

## ⚠️ Limitations

- Translation quality depends on the coverage and diversity of the custom dataset.
- Regional expressions may vary across speakers and locations.
- Unseen dialect vocabulary can affect translation accuracy.
- The current implementation works with text transcripts rather than directly processing raw audio.

## 🔮 Future Enhancements

- Expand the custom dataset with more regional expressions and sentence variations.
- Improve dialect accuracy through additional model fine-tuning.
- Extend support to other Kannada regional dialects.
- Integrate automatic speech recognition for direct audio input.
- Develop a user-friendly web application for real-time translation.

## 👥 Team Members

This project was developed collaboratively by a team of four members.

**Team Size:** 4

Each team member contributed to different aspects of the project, including dataset preparation, preprocessing, model development, fine-tuning, and evaluation.

## 📌 Conclusion

This project demonstrates a two-stage neural machine translation approach for converting English transcripts into Dharwad Kannada.

By combining IndicTrans2 with a fine-tuned mT5 model and developing a custom parallel dataset, the system explores how deep learning can support regional dialect translation.

The project aims to contribute to regional language accessibility and the preservation of linguistic diversity through artificial intelligence.

---

<p align="center">
  <strong>Built with Python, Transformers, and a passion for regional language technology.</strong>
</p>
