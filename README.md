# indic-asr-lab

Fine-tuning `openai/whisper-small` for Hindi speech-to-text.

## Results

Word error rate (WER) and character error rate (CER) in percent, on test data the model never trained on. Lower is better.

| Test set | Original WER / CER | Fine-tuned WER / CER |
|---|---|---|
| FLEURS Hindi (418 clips) | 67.40 / 37.37 | **28.68 / 11.58** |
| Lahaja, multi-accent (6,152 clips) | 80.96 / 54.15 | **24.20 / 9.39** |

Both models use the same decoding settings and the same Hindi-aware text normaliser, which keeps vowel signs.

The final model is full fine-tuning on 58.5 hours of [IndicVoices](https://huggingface.co/datasets/ai4bharat/IndicVoices) Hindi with speed and noise augmentation. I compared it on validation data with LoRA and with full fine-tuning without augmentation.

## Notebooks

| File | What it does |
|---|---|
| `notebooks/01_baseline.ipynb` | Scores the original model |
| `notebooks/02_train.ipynb` | Filters the data and trains |
| `notebooks/03_evaluate.ipynb` | Scores a saved model on validation or test sets |
| `notebooks/04_demo.ipynb` | Web page comparing both models on uploaded or recorded audio |

## Running them

The notebooks are written for Kaggle with a T4 GPU and Internet turned on.

1. IndicVoices and Lahaja are gated. Accept their terms on Hugging Face and add your token as a Kaggle secret named `HF_TOKEN`.
2. Run `01_baseline.ipynb`, then `02_train.ipynb`.
3. Add the training output as an input to `03_evaluate.ipynb` or `04_demo.ipynb`.

The model weights and datasets are not stored in this repository.

## Scores

`results/` holds the measured numbers: the baseline, each training run, the validation comparison, the final test and the Lahaja breakdown by native language.
