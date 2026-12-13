This repository contains the first large-scale dataset for the task of Persian table-to-text generation. The dataset consists of 128k table-text pairs across diverse topics relevant to Persian language production. The tables cover statistical information, entity comparisons, general facts and knowledge, and more.

The corresponding descriptive texts demonstrate how such tables can be expressed in fluent natural language, providing crucial training data to learn this challenging language generation task. This is positioning to serve as a benchmark Persian table-to-text dataset to enable further progress in few-shot, cross-lingual, and low-resource data-to-text research.

We provide the dataset in easy-to-parse JSON format as well as accompanying source code to load and analyze the examples. Potential applications include automatic descriptive writing, summarization systems, assistive interfaces, and more. This contribution helps close the gap between English and Persian data-driven language generation capabilities.

## License

The dataset is released under the [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/) licence (see [LICENSE](LICENSE)). The texts are derived from Persian Wikipedia, whose content is licensed under CC BY-SA 4.0; adaptations of the dataset must carry the same licence and credit both this dataset and Wikipedia.

## Citation

If you use this dataset, please cite the paper (see also [CITATION.cff](CITATION.cff)):

```bibtex
@article{mohammadalizadeh2025wikifa,
  title   = {A Novel Benchmark for {Persian} Table-to-Text Generation: A New Dataset and Baseline Experiments},
  author  = {Mohammadalizadeh, Parman and Safari, Leila},
  journal = {ACM Transactions on Asian and Low-Resource Language Information Processing},
  volume  = {24},
  number  = {8},
  pages   = {1--17},
  year    = {2025},
  doi     = {10.1145/3748648}
}
```
