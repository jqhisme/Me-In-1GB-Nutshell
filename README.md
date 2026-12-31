# Me in 1GB Nutshell
Fine tuning a small language model on all my resumes and cover letters, and put it on a single board computer with 1GB of RAM.

![Main Img](assets/main.gif)

# Dependencies

# Single Board Computer Setup Guide
Refer to [Setup Guide](setup.md) for setup instructions.

# Training
Training scripts locates in the \training folder. 

Dependencies
- ollama
- huggingface transformers
- huggingface trl
- huggingface datasets
- numpy
- pandas
- pytorch
- llama cpp

`preprocess.py` loads files from a local folder (pdfs, microsoft word, txt, markdown, latex), read the text and convert them to a huggingface dataset. It also conducts a dedupe to remove highly similar entries.

Ollama uses a local model, gemma4, for data cleaning and parsing, e.g. rewrite bullet points to full sentence and segment paragraphs.

`train_model.py` finetunes a SmolLM2-135M using sueprvised finetuning implemented by transformer reainforcement learning.

scripts in convert_to_llamacpp/ provided by llama.cpp,then converts the model into gguf formats adn store in the output folder

![Training Curve](assets/training-log.png)\
*Figure 1: Training curve for finetuning the language model.*

![Few shot examples](assets/fewshots.png)\
*Figure 2: Distribution of pairwise similarity in the fewshot examples*

## Fabrication
A 3D printable case can be found in the cad_files/ folder