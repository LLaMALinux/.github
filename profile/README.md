<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LLaMALinux/.github/main/profile/org-banner-dark.svg">
    <img src="https://raw.githubusercontent.com/LLaMALinux/.github/main/profile/org-banner-light.svg" alt="LLaMA Linux: we make a Linux desktop with a language model in it. It is delivered as an egg, a complete computer as a file, and one command opens it: egg run egg/ai. A chat window is already open, the model computes on your Mac's own GPU, and the egg sees none of your files unless you share a folder." width="100%">
  </picture>
</div>

<p align="center">
  <a href="https://github.com/LLaMALinux/ai"><img src="https://img.shields.io/badge/LLaMA%20Linux-the%20recipe-f5b81e?style=for-the-badge&logo=github&logoColor=black" alt="LLaMA Linux, the recipe"></a>
  <a href="https://github.com/LLaMALinux/ai#limits"><img src="https://img.shields.io/badge/Apple%20silicon-macOS-111111?style=for-the-badge&logo=apple&logoColor=white" alt="Apple silicon, macOS"></a>
  <a href="https://github.com/ggml-org/llama.cpp"><img src="https://img.shields.io/badge/engine-llama.cpp-c79874?style=for-the-badge" alt="The engine is llama.cpp"></a>
  <a href="https://huggingface.co/Qwen/Qwen3-4B-GGUF"><img src="https://img.shields.io/badge/ships%20with-Qwen3--4B-1a1f35?style=for-the-badge" alt="Ships with Qwen3-4B"></a>
  <a href="https://eggrun.ai"><img src="https://img.shields.io/badge/built%20with-EggRun-f5b81e?style=for-the-badge" alt="Built with EggRun"></a>
</p>

---

## Who we are

We make **LLaMA Linux**, a Linux distribution with a language model already in
it. With [Egg Run](https://eggrun.ai/download) installed, one command opens its
desktop in a window on your Mac, and a chat window is already open on the model. The model's computation runs on your Mac's own GPU,
from inside the egg. The egg sees none of your Mac's files unless you share a
folder with it.

LLaMA Linux is delivered as an **egg**: a complete computer as a file. It is the
egg `egg/ai` on the [EggRun](https://eggrun.ai) hub. Inside are Debian 13 with
GNOME, llama.cpp's own server and web UI, and Qwen3-4B, a 2.5 GB model under the
Apache-2.0 licence.

LLaMA Linux is named for [llama.cpp](https://github.com/ggml-org/llama.cpp), the
engine inside. It is built, packaged and delivered with EggRun by Camouflage
Networks Inc., and its recipe is released under the GPL-3.0.

## Repositories

| Repository | What it does |
|---|---|
| [**ai**](https://github.com/LLaMALinux/ai) | LLaMA Linux: the recipe for the egg and its configuration. `egg run egg/ai` runs the published egg; `egg build --egg ai .` builds it from the recipe. |
| [**assets**](https://github.com/LLaMALinux/assets) | The mark, the banners and the colours, with the script that draws them. |

## Run it

1. Install [Egg Run](https://eggrun.ai/download), the Mac app that runs eggs
   (Apple silicon, version 0.7.7 or later). Its installer also puts the `egg`
   command in your terminal.
2. Then one command:

```
egg run egg/ai
```

A desktop opens in a window on your Mac, with the chat already on it. Any GGUF
file you add is offered in the chat's model picker, and the same server answers
on port 8080 with an OpenAI-compatible API.

## How we work

- **We publish a figure only with its machine.** Each one names the Mac and the
  model and says that it was one run.
- **We state the limits.** The GPU path works on Apple silicon Macs only, and
  LLaMA Linux needs Egg Run 0.7.7 or later.
- **We keep the whole recipe in the repository.** The `Eggfile` builds the egg
  from Sandbox Linux, llama.cpp and the model, so anyone with EggRun installed
  can build it themselves.
- **We credit the work we stand on.** llama.cpp is an MIT project by Georgi
  Gerganov and contributors, and Qwen3-4B is Alibaba Cloud's model under the
  Apache-2.0 licence. The
  [credits](https://github.com/LLaMALinux/ai/blob/main/CREDITS.md) have
  the rest.

---

<p align="center">
  <img src="https://raw.githubusercontent.com/LLaMALinux/.github/main/profile/icon.svg" alt="The LLaMA Linux mark: a llama looking out of a cracked golden egg" width="72">
</p>

<p align="center">
  <sub>Llama is a trademark of Meta Platforms. LLaMA Linux is not affiliated with, sponsored by or endorsed by Meta.</sub>
</p>

<p align="center">
  <sub>© 2026 Camouflage Networks Inc. · LLaMA Linux is released under the <a href="https://github.com/LLaMALinux/ai/blob/main/LICENSE">GPL-3.0</a> · built with <a href="https://eggrun.ai">EggRun</a></sub>
</p>
