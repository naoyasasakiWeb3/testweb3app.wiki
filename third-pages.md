## Tokenization and Vectorization Processes in Natural Language Processing
> Date: 2024-03-27

### Topic of Knowledge:
- **Tokenization**:
  - Tokenization is the process of breaking down text into smaller units such as words, subwords, or characters, making the text more manageable for models to process. Various methods of tokenization exist, and the optimal method is chosen based on the model and task at hand.
- **Vectorization**:
  - After tokenization, each token (or sequence of tokens) is vectorized, turning it into a fixed-length numerical vector. This process captures the semantic properties or context of the tokens. Pre-trained embedding models like Word2Vec, GloVe, and BERT are commonly used for vectorization, although some models, like BERT, perform tokenization and vectorization simultaneously.

### Key Points:
- **Process Flow**:
  - The general process in natural language processing (NLP) first involves tokenizing the text data, followed by vectorizing the tokens. This two-stage process transforms text data into a numerical format that machine learning models can process.
- **Implementation Example**:
  - In code, `tokenizer("Hello, my dog is cute", return_tensors="pt")` performs tokenization, and `outputs = model(**inputs)` conducts vectorization. This is seen in the use of `AutoTokenizer.from_pretrained("bert-base-uncased")` and `AutoModel.from_pretrained("bert-base-uncased")`, where the former tokenizes input text and the latter vectorizes the tokens into high-dimensional space vectors.
- **Model-specific Vectorization**:
  - Different models (e.g., BERT, GPT) have unique mechanisms for vectorization, influenced by their architecture and training processes. This means that vectorized data from one model might not be directly compatible with another model due to differences in how they understand and encode tokens and context.
- **Compatibility Considerations**:
  - Sharing vector representations between different models (e.g., from BERT to Llama2) requires additional steps to ensure compatibility, such as using intermediate representations or adapter modules to convert vectorized data into a format that another model can process effectively.

This summary explains the sequential processes of tokenization and vectorization in NLP, illustrating their importance in making text data understandable and usable by machine learning models. It also highlights the challenges and considerations when attempting to use vectorized data across different models, emphasizing the need for compatibility adjustments.


## Build Package Overview

### Topic of Knowledge:
- **Package build**: Utilizes build tags and the package testing API to determine the environment for which a binary targets.
  - **Prod**: The default environment.
  - **Test**: Set automatically in test binaries, such as when using `go test`.
  - **Dev**: Can be manually set with the 'dev' build tag, applicable for both standard builds or test binaries.

### Key Points:
- **Variables and Functions**:
  - **`mode` variable**: Stores the current environment mode (`Prod`, `Dev`, `Test`).
  - **`Mode()` function**: Returns the current mode as a string.
  - **`IsDev()` function**: Returns `true` if the current mode is `Dev`.
  - **`IsTest()` function**: Returns `true` if the current mode is `Test`.
  - **`IsProd()` function**: Returns `true` if the current mode is `Prod`.
