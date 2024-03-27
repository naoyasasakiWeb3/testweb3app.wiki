## Tokenization and Vectorization Process in NLP
> date

### Topic of Knowledge:
- **Tokenization**:
  - The process of breaking down text (e.g., sentences, documents) into smaller units (e.g., words, subwords, characters). This step organizes text into a format that models can more easily process. Various methods exist for tokenization, and the best method is chosen based on the model and task at hand.
- **Vectorization**:
  - After tokenization, each token (or sequence of tokens) is vectorized, meaning it is converted into a fixed-length numeric vector. These vectors are designed to capture the semantic properties and context of the tokens. Pre-trained embedding models like Word2Vec, GloVe, and BERT are commonly used for vectorization, though some models (e.g., BERT) perform tokenization and vectorization simultaneously.

### Key Points:
- **Process Flow**:
  - The general process in natural language processing (NLP) first involves tokenizing text data and then vectorizing the tokens. Through this two-stage process, text data is converted into a numerical format that machine learning models can process.
- **Implementation Example**:
  - In the provided code example, the `tokenizer("Hello, my dog is cute", return_tensors="pt")` part performs text tokenization, and the `outputs = model(**inputs)` part handles the vectorization of those tokens.
- **Model Specific Vectorization**:
  - The approach to vectorization is not standardized across all models (e.g., BERT, GPT). Different models employ distinct mechanisms for vectorizing text, influenced by their design, purpose, and training data. This means that vectorized data from one model (e.g., BERT) might not be directly compatible with another model (e.g., Llama2) without additional steps to ensure compatibility.
- **Compatibility Considerations**:
  - When sharing text vector representations between different models, techniques such as using intermediate representations or adapter modules can be employed to mitigate compatibility issues. Understanding and adapting to the differences in how models process text data and generate vector representations is crucial for integrating diverse models into an effective NLP system.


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
