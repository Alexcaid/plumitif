---
license: openmdw-1.1
language:
- lb
base_model:
- openai/whisper-medium
pipeline_tag: automatic-speech-recognition
---

# unilux/whisper-medium-v2-luxembourgish

Whisper medium (769M parameters) fine-tuned for Luxembourgish by the LuxASR project, University of Luxembourg.
Successor of [unilux/whisper-medium-v1-luxembourgish](https://huggingface.co/unilux/whisper-medium-v1-luxembourgish).

## Differences to v1
- Trained on the cleaned LuxASR dataset (clean_v2).
- **Output convention:** the model was trained with the apostrophe separated from the next word
  (`d' Leit`, `D' Kanner`). Join it after decoding for the usual spelling (`d'Leit`):

```python
import re
def glue_dprime(text):
    return re.sub(r"(?<![\w])([dD]['’])[ \t]+(?=\w)", r"\1", text)
```

## Usage
```python
from transformers import pipeline
pipe = pipeline("automatic-speech-recognition", model="unilux/whisper-medium-v2-luxembourgish")
print(pipe("example.wav", generate_kwargs={"language": "luxembourgish", "task": "transcribe"})["text"])
```

## Evaluation (greedy decoding, normalised WER, lower is better)

| Test set | WER % |
|---|---|
| LuxASR validation set (1,865 clips, 9.1 h) | 15.47 |

## Training
10 epochs, effective batch 640, no SpecAugment, no context prompts; best checkpoint selected on validation WER.
Developed by the LuxASR team, University of Luxembourg ([luxasr.uni.lu](https://luxasr.uni.lu/)).
