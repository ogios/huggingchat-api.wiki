# ⚠️ This is an under testing feature, with no guarantee that it works

> There's the official custom prompt api for the models, thus no needed for this.


The prompt style for each model is different from one another, collected from huggingface. 

- `PromptFalcon` for `tiiuae/falcon-180B-chat`
- `PromptLlama` for `codellama/CodeLlama-34b-Instruct-hf` & `meta-llama/Llama-2-70b-chat-hf`

**Better off to just use it at the beginning of each conversation**

# Screenshot
<img alt="Screenshot_2023-09-30-21-33-09_23821" src="https://github.com/ogios/huggingchat-api/assets/96933655/37f9881d-844f-4e46-b9a5-26e3a69a6db5" width=700/>



# Usage

## Code
import it with:
```python
from hugchat_api.core import ListBots

ListBots.PromptFalcon   # or
ListBots.PromptLlama
```
Create and send to [`Bot.chat()`](https://github.com/ogios/huggingchat-api/wiki/Bot#chat)
```python
prompt = ListBots.PromptFalcon(system="...", user="...")
message: Message = bot.chat(text=prompt, ...)
...
```

## Terminal
1. `/new` to create a new conversation
2. type `/pro`
3. input system prompt
4. input user prompt