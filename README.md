# LLaMAX2.0: Your Translation-Enhanced Model also Performs Well in Reasoning

[**HuggingFace**](https://huggingface.co/collections/LLaMAX/llamax20-68ad1c154fcf2623b75a068c) | [**Arxiv**](https://arxiv.org/pdf/2510.09189) | [**Citation**](#citation)

LLaMAX2.0 proposes a simple but effective multilingual training pipeline, Layer-Selective Tuning, and a model family Qwen3-XPlus that excels both in massive multilingual translation and general reasoning tasks.
The models are based on the Qwen3 series and are finetuned with parallel data in 17 languages.
With Layer-Selective Tuning on around 0.8B token parallel data, Qwen3-XPlus reveals state-of-the-art translation performance on both trained and some untrained data, 
while keeping the general reasoning ability close to or even better than the starting model Qwen3.
Our results also show that the training pipeline can be applied to a broader range of languages, backbones and tasks.

## News
**📢[Oct 9, 2025] The 17-language versions of Qwen3-XPlus-8B and Qwen3-XPlus-14B are launched!**

**🔥[Oct 9, 2025] Released the multilingual translation and reasoning models [Qwen3-XPlus-17langs-8B](https://huggingface.co/LLaMAX/Qwen3-XPlus-17langs-8B), [Qwen3-XPlus-17langs-14B](https://huggingface.co/LLaMAX/Qwen3-XPlus-17langs-14B)**

## Model Download
We implement multiple versions of the LLaMAX model, the model links are as follows:

| Model                      | Description                            | HuggingFace Model Path                                                               |
|:--------------------------:|:--------------------------------------:|:------------------------------------------------------------------------------------:|
| Qwen3-XPlus-17langs-8B     | translation & instruction model        | [Qwen3-XPlus-17langs-8B](https://huggingface.co/LLaMAX/Qwen3-XPlus-17langs-8B)       |
| Qwen3-XPlus-17langs-14B    | translation & instruction model        | [Qwen3-XPlus-17langs-14B](https://huggingface.co/LLaMAX/Qwen3-XPlus-17langs-14B)     |

## Results

The Qwen3-XPlus models show steady improvement in average spBLEU scores compared to the already strong Qwen3 models on the Flores-101 dataset.
Meanwhile, the general reasoning abilities of Qwen3-XPlus on challenging math and code tasks and multilingual NLP tasks, though untrained in our process, are kept close or even improved compared with Qwen-3. 
For a detailed analysis, please refer to Table 1,2 and Figure 7 in [our paper](https://arxiv.org/pdf/2510.09189).

![general flores results](./images/introduction.jpg "general flores results")

![general reasoning results](./images/complex_problem.jpg "general flores results")

![multilingual NLP results](./images/multilingual_nlp.png "multilingual NLP results")

We also evaluate 11 representative languages from Flores-200 that are not covered in our training data, where our model still shows significant improvements.

![unseen languages results](./images/figure_unseen_languages.jpg "unseen language results")

Experiments on another backbone (LLaMA-3.1-Instruct) and another task (code generation) also witness the effectiveness of our training pipeline.

<p float="left">
  <img src="./images/llama3.1_next.jpg" alt="llama results" width="45%" />
  <img src="./images/code_generation.png" alt="code generation results" width="45.5%" />
</p>

## Supported Languages
[language list](./supported_languages.csv)

<a name="citation"></a>

## Citation

If our model helps your work, please cite this paper:
```
@misc{gaoLLaMAX2YourTranslationEnhanced2025,
  title = {{{LLaMAX2}}: {{Your Translation-Enhanced Model}} Also {{Performs Well}} in {{Reasoning}}},
  shorttitle = {{{LLaMAX2}}},
  author = {Gao, Changjiang and Huang, Zixian and Gong, Jingyang and Huang, Shujian and Li, Lei and Yuan, Fei},
  year = {2025},
  month = oct,
  number = {arXiv:2510.09189},
  eprint = {2510.09189},
  primaryclass = {cs},
  publisher = {arXiv},
  doi = {10.48550/arXiv.2510.09189},
  archiveprefix = {arXiv}
}
```
