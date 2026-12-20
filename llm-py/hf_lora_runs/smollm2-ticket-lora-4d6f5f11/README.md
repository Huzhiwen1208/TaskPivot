---
base_model: HuggingFaceTB/SmolLM2-135M-Instruct
library_name: peft
pipeline_tag: text-generation
language: [en]
tags: [lora, text-generation, support-ticket]
license: apache-2.0
---

# 英文客服工单分单适配器

输入一条英文工单，输出 LOGIN、BILL 或 SHIP。使用 HuggingFaceTB/SmolLM2-135M-Instruct，底座版本为 `12fd25f77366fa6b3b4b768ec3050bf629380bac`。
样本为手写的合成工单（见 examples.json）。训练 24 条，留出 12 条。
LoRA 作用于 q_proj、v_proj，r=8，alpha=16，dropout=0.05。
训练轮数 4，批大小 4，学习率 0.001，随机种子 42。

在相同提示词和贪心生成条件下，留出集完全匹配率从 0.0% 变为 50.0%。
这是针对少量英文单一诉求工单的实验，表现不能直接外推到真实客服、多语言或多诉求场景。

## Python 使用示例

依赖 torch、transformers==4.55.4 和 peft==0.17.1。

```python
from transformers import AutoTokenizer, AutoModelForCausalLM
from peft import PeftModel

base_id = "HuggingFaceTB/SmolLM2-135M-Instruct"
revision = "12fd25f77366fa6b3b4b768ec3050bf629380bac"
tok = AutoTokenizer.from_pretrained(base_id, revision=revision)
base = AutoModelForCausalLM.from_pretrained(base_id, revision=revision)
model = PeftModel.from_pretrained(base, "ggbondxxjj/smollm2-ticket-lora-4d6f5f11").eval()
chat = [{"role": "system", "content": "Route the support ticket. Reply with one label only: LOGIN for account access, BILL for billing, or SHIP for delivery."},
        {"role": "user", "content": "Where is my parcel?"}]
ids = tok.apply_chat_template(chat, add_generation_prompt=True, return_tensors="pt")
out = model.generate(ids, attention_mask=ids.new_ones(ids.shape), max_new_tokens=8,
                     do_sample=False, pad_token_id=tok.eos_token_id)
print(tok.decode(out[0, ids.shape[1]:], skip_special_tokens=True).strip())
```
