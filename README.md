# Fine-tuning GPT-2 on OpenWebText

This project fine-tunes GPT-2 (124M parameters) on 200 web articles with the Hugging Face `Trainer`, then checks on 100 unseen articles whether the model improved.

**Result:** perplexity on the unseen articles fell from **22.83 to 21.43**, which is 6.1% lower. Perplexity shows how surprised a model is by real text, so lower is better.

## Results

| | Base GPT-2 | Fine-tuned GPT-2 |
|---|---|---|
| Perplexity on 100 unseen articles | 22.83 | **21.43** |

- The fine-tuned model did better on 65 of the 100 articles and worse on 35.
- The gain does not come from a few articles. Without the 5 most improved ones, perplexity is still 5.3% lower.
- Resampling the 100 articles 5,000 times gives a 95% range of 4.7% to 7.7% lower.

![Line chart: validation loss falls from 3.144 to 3.104 over 50 training steps, with most of the drop in the first 20](images/validation_loss.png)

The chart uses 40 other articles that were also kept out of training.

## Sample text

Both models got the same prompt and the same random seed. Samples stop after 60 tokens.

**Prompt:** The benefits of healthy eating are

| Base GPT-2 | Fine-tuned GPT-2 |
|---|---|
| The benefits of healthy eating are more than just a physical activity in terms of improving our overall health. In fact, it's also a mental health issue. For most people, health matters and there's no better time to go healthy than when you're having a healthy eating plan. [...] | The benefits of healthy eating are more than just a physical activity component. The science is clear: Eating less calories, exercising less, eating fewer calories, taking less time off from work, and not consuming more alcohol or tobacco can improve health and behavior, a new study published Monday in the journal Frontiers in Endocrinology |

The fine-tuned text sounds more like a news article, but it is not more accurate. It even says that exercising less improves health. The notebook shows the output for all three prompts. They are too few to say which model writes better.

## How it works

1. **Load:** stream 340 articles from [OpenWebText](https://huggingface.co/datasets/Skylion007/openwebtext) instead of downloading all 24 GB.
2. **Split:** 200 for training, 40 for validation and 100 for the final test, with no overlap.
3. **Measure:** score base GPT-2 on the test articles.
4. **Train:** 2 epochs, learning rate 5e-5, effective batch size 8, articles cut to 512 tokens.
5. **Measure again:** score the fine-tuned model on the same articles with the same function.

Padding is left out of the loss and the scores, so they cover real text only.

## Run it

Tested with Python 3.12 on Windows.

```
git clone https://github.com/Mohammed-Alkhumayri/gpt2-finetuning-openwebtext.git
cd gpt2-finetuning-openwebtext
pip install -r requirements.txt
jupyter notebook FineTuning_GPT2.ipynb
```

The full run took about 50 minutes on a laptop without a GPU. For a quick check, set `QUICK_TEST = True` in the first code cell.

## Limits

- 200 articles is a very small training set, and this is one run with one random seed.
- The result covers articles from the same dataset. Other kinds of text were not tested.
- OpenWebText is an open copy of the kind of data GPT-2 was first trained on, so a large gain is not expected.

**Next step:** train on a few thousand articles with a GPU.

## Files

- `FineTuning_GPT2.ipynb`: the full workflow, with saved outputs
- `results.json`: the scores from the saved run
- `requirements.txt`: the package versions used

## Earlier numbers

An earlier version of this README reported perplexity going from 32.5 to 18.4. That was not a fair comparison: the base score was an estimate, and the fine-tuned score was measured on the training articles. The results above replace it.
