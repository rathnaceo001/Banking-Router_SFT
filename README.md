# 🏦 Banking Question Router

**I trained a small AI model to sort bank customers' questions into 77 topics. Its accuracy rose from 29% to 91%.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)

> 💬 "I still haven't received my new card" → `card_arrival`

## Why it matters

Bank support teams receive many short messages, and sorting them by hand is slow. This model is small enough to run on a bank's own computers, so customer messages can stay private.

## Results

Tested once on 3,080 questions the model had never seen:

| System | Accuracy | Time per question |
| --- | --- | --- |
| Original AI model (Qwen2.5-0.5B) | 28.7% | 144 ms (GPU) |
| Simple classifier, no language model | 88.8% | 3 ms (CPU) |
| **My fine-tuned model** | **91.0%** | 143 ms (GPU) |

**My conclusion:** the fine-tuned model is the most accurate, but the simple classifier is close behind, much faster and cheaper. I would start with the simple one unless the extra accuracy is worth the cost.

## What I did

- **Cleaned the data** and found 25 hidden repeats between training and test questions that an exact comparison missed
- **Fine-tuned a language model** with LoRA, training only 0.44% of it in about 10 minutes on one GPU
- **Compared three systems fairly** on the same test questions
- **Built a small demo** where you type a question and see its topic

## Look inside

| Notebook | What you will see |
| --- | --- |
| [1. Explore the data](1_explore_data.ipynb) | Real questions, charts and a quiz |
| [2. Train and compare](2_pipeline.ipynb) | Training, results, mistakes and the demo |

<details>
<summary><b>Run it yourself</b></summary>

1. Import the notebooks into [Kaggle](https://www.kaggle.com) and turn **Internet** on. Notebook 1 needs no GPU.
2. For notebook 2, choose **GPU T4 x2** and add a Hugging Face write token in **Add-ons > Secrets** as `HF_TOKEN`.
3. Follow the three runs in the table at the top of notebook 2. The saved copy has the **final test** settings, so change them before your first run.

</details>

<details>
<summary><b>Limits</b></summary>

- English only, and not ready for use in a real bank.
- It always chooses a topic, even when none fits.
- Some topics overlap, and some labels in the dataset look wrong.
- The original model gets the list of topics in its instructions; the fine-tuned model gets only the question.

</details>

## Credits

Data: [Banking77](https://huggingface.co/datasets/PolyAI/banking77) by PolyAI (CC BY 4.0), [Casanueva et al., 2020](https://arxiv.org/abs/2003.04807). Model: [Qwen2.5-0.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct) (Apache 2.0).
