<h1 align="center">
  <a href="https://www.youtube.com/watch?v=W07AMCh4CQ4">Loop Transformer: Explained, Implemented, and Trained from Scratch</a>
</h1>

<p align="center">
  <a href="https://www.youtube.com/watch?v=W07AMCh4CQ4">
    <img src="./assets/Thumbnail.png" width="85%" alt="Watch the tutorial on YouTube. The diagram compares four separate transformer blocks with one shared block used four times.">
  </a>
</p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=W07AMCh4CQ4"><img src="https://img.shields.io/badge/Watch_on_YouTube-DC2626?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="Watch on YouTube"></a>
  <a href="https://ko-fi.com/uygarkurt"><img src="https://img.shields.io/badge/Support_on_Ko--fi-0077B6?style=for-the-badge&amp;logo=kofi&amp;logoColor=white" alt="Support me on Ko-fi"></a>
</p>

A looped transformer reuses the same block across multiple passes. Each pass adds depth without adding new weights.

In this [PyTorch notebook](./looped-transformers-implement-train.ipynb), we build a small looped transformer language model and train it on a short story about a fox. We use the same prompt, `The fox woke`, before and after training to see how the model’s output changes.

## Run the notebook with uv

Install [uv](https://docs.astral.sh/uv/getting-started/installation/), then run these commands from the repository root.

```bash
uv sync --locked
uv run --with jupyter jupyter lab looped-transformers-implement-train.ipynb
```

In JupyterLab, run the cells in order. The first run downloads the ByT5 tokenizer from Hugging Face.

If this tutorial helped you, give the repository a ⭐ on GitHub.

## Citation

If you use this implementation in your research, please cite this repository.

```bibtex
@misc{kurt2026loopedtransformer,
  author       = {Kurt, Uygar},
  title        = {{Looped Transformer Implementation}},
  year         = {2026},
  howpublished = {GitHub repository},
  url          = {https://github.com/uygarkurt/looped-transformer-implementation}
}
```
