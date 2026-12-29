# 🥣 Healthy Breakfast Ideas Generator with LangChain

A beginner-friendly Python project that uses **LangChain** and **OpenAI's ChatOpenAI** to generate exactly five healthy breakfast ideas. This assignment focuses on understanding model invocation, response objects, prompt engineering, and output consistency.

## 🎯 Learning Objectives

- Initialize a chat model using `ChatOpenAI`.
- Call the model using `invoke()`.
- Understand the difference between an `AIMessage` object and its `.content`.
- Design prompts with clear health criteria and output formatting.
- Experiment with `temperature` and compare repeated runs.
- Keep API credentials out of source code.

## 🛠️ Tech Stack

- Python
- LangChain (`langchain`, `langchain-openai`)
- OpenAI API
- VS Code / Windows Command Prompt

## 📁 Project Structure

```text
breakfast/
├── breakfast.py
├── README.md
└── venv/              # Local virtual environment; do not commit
```

## ⚙️ Setup (Windows CMD)

```cmd
mkdir breakfast
cd breakfast
python -m venv venv
venv\Scriptsctivate
python -m pip install langchain langchain-openai
```

Set your OpenAI API key in the **same CMD session**:

```cmd
set OPENAI_API_KEY=your_api_key_here
```

> Never hard-code or commit your API key. The `set` command above applies to the current CMD session.

## 🧠 Step 1: Inspect the Full Response

Before extracting the generated text, try:

```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model="gpt-4o-mini", temperature=0.7)
response = llm.invoke("Suggest exactly 5 healthy breakfast ideas.")
print(response)
```

**Observation:** `invoke()` returns an `AIMessage`, not just a plain string. Printing it exposes the content along with message-related metadata.

## ✅ Step 2: Final `breakfast.py`

```python
import os
from langchain_openai import ChatOpenAI

if not os.getenv("OPENAI_API_KEY"):
    raise ValueError("OPENAI_API_KEY is not set")

llm = ChatOpenAI(model="gpt-4o-mini", temperature=0.7)

prompt = """Suggest exactly 5 healthy breakfast ideas.

Health criteria:
- Include a source of protein and fiber in each idea.
- Prefer fruits, vegetables, or whole grains.
- Avoid excessive added sugar.
- Use commonly available ingredients.

Output rules:
- Number the ideas from 1 to 5.
- Write exactly one idea per line.
- No preamble, explanations, or conclusion.
"""

response = llm.invoke(prompt)
print(response.content)
```

The key improvement is **`response.content`**, which prints the generated reply rather than the full message object.

## ▶️ Run the Project

```cmd
python breakfast.py
python breakfast.py
```

Compare the two runs and note any differences in the ideas or their order.

### Example Output (Illustrative, Not an Actual API Run)

```text
1. Oatmeal with banana, almonds, and Greek yogurt
2. Whole-grain toast with avocado and boiled eggs
3. Vegetable omelette with whole-wheat toast
4. Greek yogurt with berries and chia seeds
5. Moong dal chilla with vegetable filling
```

### 📸 Terminal Screenshot

After running the script locally, save a screenshot as `screenshots/breakfast-output.png` and uncomment this line:

<!-- ![Five breakfast ideas in terminal](screenshots/breakfast-output.png) -->

## 🔍 Key Concepts Learned

### 1. `invoke()` vs. `.content`

| Expression | Result |
|---|---|
| `llm.invoke(prompt)` | Returns an `AIMessage` object |
| `print(response)` | Prints the message representation, including metadata |
| `print(response.content)` | Prints the response content |

### 2. Why Prompt Specificity Matters

A vague request like “Give me healthy breakfasts” leaves both the meaning of *healthy* and the output format to the model. Explicit criteria (protein, fiber, limited added sugar) and formatting rules (five numbered lines, no introduction) make the result more useful and consistent.

### 3. What Does Temperature Do?

- `temperature=0.7`: Allows more variation in the generated ideas.
- `temperature=0`: Generally reduces randomness, but does **not** guarantee identical results.
- For **exactly the same five ideas every run**, save a fixed list or cache a previous response rather than relying only on temperature.

### 4. API Key Security

`ChatOpenAI` reads `OPENAI_API_KEY` from the environment. Do not include the key in `breakfast.py`, screenshots, or GitHub commits.

## 🧪 Experiment Log

Fill this in after running the script with your own API key:

| Experiment | Temperature | Observation |
|---|---:|---|
| Run 1 | 0.7 | _Record generated ideas_ |
| Run 2 | 0.7 | _Compare with Run 1_ |
| Optional Run 3 | 0 | _Check whether results are more consistent_ |

**Conclusion:** _Add your actual observations here after testing._

## 📦 Assignment Submission Checklist

- [x] Single-file implementation in `breakfast.py` documented
- [x] `ChatOpenAI` used instead of the OpenAI SDK directly
- [x] Prompt requests exactly five healthy ideas
- [x] Only response text is printed in the final version
- [x] API key read from environment
- [ ] Run the script twice with a real API key
- [ ] Record the comparison
- [ ] Add a real terminal screenshot
- [ ] Upload `breakfast.py` and `README.md` to GitHub

## 📚 References

- [LangChain ChatOpenAI documentation](https://docs.langchain.com/oss/python/integrations/chat/openai)
- [LangChain chat models](https://docs.langchain.com/oss/python/integrations/chat)

---

**Learning takeaway:** A small LangChain application teaches three foundational habits: inspect model return types, write precise prompts, and test output consistency rather than assuming it.
