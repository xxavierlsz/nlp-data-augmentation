# NLP Data Augmentation

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/Python-3.9%2B-blue)](https://www.python.org/)

Tools and techniques for augmenting text data to improve NLP model performance and robustness. This repository provides various data augmentation strategies for natural language processing tasks, helping to increase dataset size and diversity.

## ✨ Features

-   **Text Transformations:** Synonym replacement, random insertion, random deletion, random swap.
-   **Back Translation:** Augmenting data using machine translation.
-   **Contextual Word Embeddings:** Generating new sentences with contextual word replacements.
-   **Easy Integration:** Simple functions to integrate into existing NLP pipelines.

## 🚀 Getting Started

### Installation

```bash
git clone https://github.com/xxavierlsz/nlp-data-augmentation.git
cd nlp-data-augmentation
pip install -r requirements.txt
```

### Usage

Example of using synonym replacement for data augmentation:

```python
# augment.py
import random
from nltk.corpus import wordnet
from nltk.tokenize import word_tokenize

def synonym_replacement(words, n):
    new_words = words.copy()
    random_word_list = list(set([word for word in words if word.isalpha()]))
    random.shuffle(random_word_list)
    num_replaced = 0
    for random_word in random_word_list:
        synonyms = get_synonyms(random_word)
        if len(synonyms) >= 1:
            synonym = random.choice(list(synonyms))
            new_words = [synonym if word == random_word else word for word in new_words]
            num_replaced += 1
        if num_replaced >= n:
            break

    return new_words

def get_synonyms(word):
    synonyms = set()
    for syn in wordnet.synsets(word):
        for lemma in syn.lemmas():
            synonyms.add(lemma.name())
    return synonyms

def random_insertion(words, n):
    new_words = words.copy()
    for _ in range(n):
        add_word(new_words)
    return new_words

def add_word(new_words):
    synonyms = []
    counter = 0
    while len(synonyms) < 1 and counter < 10:
        random_word = new_words[random.randint(0, len(new_words)-1)]
        synonyms = get_synonyms(random_word)
        counter += 1
    if len(synonyms) >= 1:
        random_synonym = random.choice(list(synonyms))
        random_idx = random.randint(0, len(new_words)-1)
        new_words.insert(random_idx, random_synonym)

def random_deletion(words, p):
    if len(words) == 1:
        return words
    new_words = []
    for word in words:
        r = random.uniform(0, 1)
        if r > p:
            new_words.append(word)
    if len(new_words) == 0:
        return [random.choice(words)]
    return new_words

def random_swap(words, n):
    new_words = words.copy()
    for _ in range(n):
        new_words = swap_word(new_words)
    return new_words

def swap_word(new_words):
    random_idx_1 = random.randint(0, len(new_words)-1)
    random_idx_2 = random_idx_1
    counter = 0
    while random_idx_2 == random_idx_1 and counter < 10:
        random_idx_2 = random.randint(0, len(new_words)-1)
        counter += 1
    new_words[random_idx_1], new_words[random_idx_2] = new_words[random_idx_2], new_words[random_idx_1]
    return new_words

if __name__ == \"__main__\":
    import nltk
    try:
        nltk.data.find("corpora/wordnet")
    except nltk.downloader.DownloadError:
        nltk.download("wordnet")
    try:
        nltk.data.find("tokenizers/punkt")
    except nltk.downloader.DownloadError:
        nltk.download("punkt")

    text = "The quick brown fox jumps over the lazy dog."
    words = word_tokenize(text)

    print(f"Original: {\" \".join(words)}")

    # Synonym Replacement
    augmented_words_sr = synonym_replacement(words, 1)
    print(f"Synonym Replacement: {\" \".join(augmented_words_sr)}")

    # Random Insertion
    augmented_words_ri = random_insertion(words, 1)
    print(f"Random Insertion: {\" \".join(augmented_words_ri)}")

    # Random Deletion
    augmented_words_rd = random_deletion(words, 0.2)
    print(f"Random Deletion: {\" \".join(augmented_words_rd)}")

    # Random Swap
    augmented_words_rs = random_swap(words, 1)
    print(f"Random Swap: {\" \".join(augmented_words_rs)}")
```

To run the example:

```bash
python augment.py
```

## 🤝 Contributing

Contributions are welcome! Please see `CONTRIBUTING.md` for details.

## 📄 License

This project is licensed under the MIT License - see the `LICENSE` file for details.

## 📞 Contact

Alexander Thorne - [alex.thorne.ai@example.com](mailto:alex.thorne.ai@example.com)
Project Link: [https://github.com/xxavierlsz/nlp-data-augmentation](https://github.com/xxavierlsz/nlp-data-augmentation)
