# Large Language Models (LLMs)

## Overview of LLMs

### What is a Language Model?
A language model predicts the next word or token in a sequence of text. It does this by learning patterns from enormous amounts of text data through training.

### Core Functionality
- **Predicts next token**: The model only predicts what comes next in a sequence
- **No database lookups**: Unlike traditional systems, it doesn't access databases or external sources for information
- **Pattern recognition**: It learns grammar, facts, styles, and reasoning patterns from reading vast amounts of text

### Why LLMs Work
LLMs work because they've learned general patterns of language and knowledge. When you ask a question they haven't seen before, they're not looking up answers—they're combining learned patterns to generate a response that sounds reasonable.

## The Three Steps of Model Training

### 1. Pre-training
- **Process**: Model reads enormous amounts of text billions of times
- **Training method**: Uses gradient descent with weights being nudged when predictions are wrong
- **Duration**: Takes weeks using thousands of graphics cards
- **Cost**: Millions of dollars
- **Result**: A model that knows language and has a lot of facts, but isn't yet an assistant

### 2. Instruction Tuning
- **Process**: Model is trained further on examples of instructions and good answers (written by people)
- **Goal**: Learn to answer questions and follow instructions properly
- **Result**: Model becomes more useful as an assistant

### 3. Human Feedback (RLHF - Reinforcement Learning from Human Feedback)
- **Process**: People compare different answers and say which is better
- **Training**: Model learns to give answers people prefer (more helpful, polite, etc.)
- **Goal**: Teach the model to refuse harmful requests and produce better quality responses

## Tokenization

### What are Tokens?
Tokens are pieces of text that the model actually processes. They're not exactly words but rather:
- Whole short words (e.g., "the", "bike")
- Parts of longer words (e.g., "shop" split into multiple tokens)
- Spaces or punctuation marks
- Common words = 1 token, rare words = multiple tokens

### Token Counting Rules
- **English**: About 3/4 of a word per token
- **Example**: 100 words ≈ 130 tokens
- **Other languages**: Usually require more tokens for the same text

### Why Tokens Matter
Everything in LLMs is counted in tokens:
- Context window size (how much text can be processed at once)
- Processing speed
- Cost calculations (especially with cloud APIs)

## Next Token Prediction Process

### How It Works
1. Model receives input text
2. For every possible token, model assigns a probability
3. One token is selected based on these probabilities
4. Selected token is added to text
5. Entire process repeats to predict next token
6. Each token in the final answer represents one run through the network

### Example Process
For "I rented a bike and rode it to the beach":
- Model assigns probabilities to possible next tokens (e.g., "park" = 18%, "station" = 9%)
- Most likely token is selected
- Process repeats until complete answer is generated

## Training Methodology

### Model Parameters
- **Definition**: Number of weights in the neural network
- **Example**: Llama 3.2 has 3 billion parameters (about 2GB on disk)
- **Size relationship**: Larger = better at reasoning and knowledge, but slower and more expensive

### Knowledge Cutoff
- **Definition**: Date until which model was trained on data
- **Example**: Llama 3.2 trained on data ending in 2023
- **Implication**: Model doesn't know about events after its cutoff date
- **Problem**: Model may produce outdated or fabricated information

## Context Window

### Definition and Function
The context window is the model's working memory - maximum amount of text it can process at once.

### What It Includes
- Instructions
- Your question
- Entire conversation so far
- Any documents you paste in
- Answer being generated

### Size Considerations
- **Modern models**: Can handle very long texts (over a novel's length)
- **Local models (like Llama 3.2)**: Use smaller default windows due to memory requirements
- **Memory impact**: Longer conversations = more tokens sent each time

### Handling Long Contexts
When text exceeds context window:
- Oldest part is cut off
- Model doesn't warn about this
- Results in forgetting earlier parts of conversation

## Temperature Control

### What It Controls
Temperature controls how the model picks from probabilities when selecting tokens.

### Temperature Settings
- **Low temperature (0)**: Always picks most likely token
  - Result: Predictable, consistent answers
  - Best for: Extracting exact data, consistent tasks
- **High temperature**: Gives more chance to less likely tokens
  - Result: More varied, creative answers
  - Risk: May produce nonsense at very high values
- **Medium temperature**: Balanced approach

### Practical Applications
- **Low temperature (0)**: Data extraction from invoices
- **Higher temperature (1.5)**: Creative tasks like story writing or shop name ideas

## Model Limitations and Weaknesses

### Key Limitations
1. **No fact-checking capability**: Can't verify if information is true
2. **Poor at exact facts**: May fabricate details
3. **Weak in math/counting**: Not reliable for precise calculations
4. **Cannot say "I don't know"**: Often produces confident but incorrect answers
5. **Inconsistent responses**: Same question can get different answers

### Why These Limitations Exist
These limitations exist because:
- LLMs are trained to predict likely text, not check what's true
- They're trained once and then frozen (no updates after training)
- They have no memory between interactions
- They don't know about events after their training cutoff date

## Memory and Conversation History

### Model Memory Characteristics
- **No inherent memory**: Each call starts from zero
- **Conversation tracking**: App must send entire conversation history each time
- **Processing method**: Model reads everything from start and predicts next answer

### Implications for Development
This means:
- Memory is your code's responsibility when building chatbots
- Long conversations get increasingly expensive due to token count growth
- Each message sends more tokens, increasing costs and processing time

## Local vs Cloud Usage

### Cloud Approach
- **Process**: Send text to company's API, receive answer
- **Advantages**: Best models available, fast processing
- **Disadvantages**: Cost per token, data leaves your computer
- **Privacy concerns**: Sensitive data may be processed by third parties

### Local Approach (using Ollama)
- **Process**: Download model and run on own computer
- **Advantages**: Free, private, no data leaving computer
- **Disadvantages**: Smaller models available, hardware dependent
- **Cost**: No per-token costs

## Using Ollama

### Installation and Setup
- **Requirements**: Windows 10+, Mac OS 14+, or Linux
- **Commands**:
  - `ollama pull` - downloads model
  - `ollama run` - starts chat in terminal
  - `ollama list` - shows available models

### Python Integration
```python
import ollama

response = ollama.chat(
    model='llama3.2',
    messages=[
        {'role': 'user', 'content': 'What is the capital of Sweden?'}
    ]
)
print(response.message.content)
```

### Message Structure
Each message has:
- **Role**: 'user', 'assistant', or 'system'
- **Content**: The actual text content

## Privacy and Security Considerations

### Data Protection Issues
When a hospital wants to summarize patient records with LLMs, they must consider:
- **GDPR compliance**: Patient data is highly sensitive
- **Privacy concerns**: Need to ensure data doesn't leave secure environment
- **Options**: Local models or cloud providers with strict agreements

### Best Practices
- Use local models for sensitive data
- Ensure cloud providers have proper data handling agreements
- Understand where your data goes when using APIs

## Summary of Key Concepts

### Core Principles
1. **Next token prediction** - Models predict what comes next in text
2. **Tokens are fundamental units** - Everything is counted in tokens
3. **Training phases** - Pre-training → Instruction tuning → Human feedback
4. **Context window limitations** - Model has limited working memory
5. **Temperature controls creativity vs consistency**
6. **No built-in memory or knowledge cutoff** - Model must be told to remember and updates are impossible

### Important Takeaways
- LLMs are excellent at language tasks but not at verifying facts
- Understanding how they work explains their limitations
- Token counting is crucial for costs and performance
- Local vs cloud approaches offer different trade-offs in privacy and capability
- The model itself is just a prediction engine - it doesn't truly "understand" or remember

This foundational knowledge will help you understand why certain prompts work, when models might fail, and how to build effective applications with LLMs while being aware of their inherent limitations.