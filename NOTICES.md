# Ateliê do Pip for Linux 0.4.1

This independent workshop uses the account holder’s Codex subscription. OpenAI, the Godot project and the model authors do not sponsor this application. Use of the hosted service is subject to the provider’s [terms](https://openai.com/policies/terms-of-use/). The local distributor must confirm distribution rights for the application and third-party materials before public release.

The installation directory contains the following notices. The `notices/inputs.json` and `notices/models.json` records contain pinned source URLs and digests. The installed `manifest.json` identifies the bundled files. The separate `models.json` identifies the four optional data files by name, HTTPS URL, revision, byte count and SHA-256.

## Runtime and helpers

- [Godot 4.8](https://github.com/godotengine/godot/tree/4.8-stable) is distributed under the MIT license. See `notices/godot-LICENSE.txt`, `notices/godot-AUTHORS.md` and `notices/godot-COPYRIGHT.txt`. The workshop and live games use a release player. A separate editor imports assets and runs headless tests. Both Linux builds limit the wait in the Wayland event thread on shutdown. The exact source release, build recipe, AccessKit notices and patch are identified in `notices/engine/`.
- [Codex CLI 0.177.4](https://github.com/openai/codex/tree/rust-v0.177.4) is distributed under Apache 2.0. The CLI and app-server helpers are included as standalone programs. Unused voice and search resources were omitted. See `notices/codex-LICENSE` and `notices/codex-NOTICE`.
- [CPython 3.13.18](https://github.com/astral-sh/python-build-standalone/releases/tag/20261215) is a standalone build with development files, package manager and unused components removed. See `notices/cpython/` and `python/lib/python3.13/LICENSE.txt`. NumPy and Pillow licenses, including notices for their bundled libraries, are in the respective `.dist-info/licenses` folders under `python/lib/python3.13/site-packages`.
- The private Wayland test display uses Sway, wlroots and support libraries. A Bubblewrap fallback runs only if the host lacks the command. The Cairo window decoration plugin is a fallback too. Pinned Ubuntu package copyright records and common license texts are in `notices/ubuntu/`. Corresponding source archives, Debian packaging and changes for the redistributed Ubuntu binaries are included under `notices/sources/`. Recipients may exercise their rights under each component's own license.
- [transcribe.cpp](https://github.com/handy-computer/transcribe.cpp/tree/fcdf11ce393741db1bf7a84c9d3b6d74c6684866) and [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp/tree/c48ce01) use the MIT license. The build script and upstream notices are in `notices/pip/build-asr.sh`, `notices/transcribe.txt`, `notices/transcribe-third-party.md`, `notices/sd-LICENSE` and `notices/sd/`.

## Local weights

The small installer retrieves these four files directly from Hugging Face when the adult chooses to install the creation tools. The complete installer ships unmodified copies of the same four files. The compiled speech, graphics and audio tools are included in both editions. Their publishers identify them under Apache License 2.0, a copy of which is included as `notices/codex-LICENSE`.

- [Qwen3-ASR 1.7B, Q8_0](https://huggingface.co/handy-computer/Qwen3-ASR-1.7B-gguf/tree/0e0a596e3959c3f3f2ab7d443a5b6f0f4a4bba6f) from Qwen, quantized for local transcription.
- [FLUX.2 Klein 4B, Q4_0](https://huggingface.co/leejet/FLUX.2-klein-4B-GGUF/tree/3b1f5a9dc3abb32238b053aeb3d823c30afdacbd) from Black Forest Labs, GGUF distribution by leejet.
- [Qwen3 4B, Q4_K_M](https://huggingface.co/unsloth/Qwen3-4B-GGUF/tree/22c9fc8a8c7700b76a1789366280a6a5a1ad1120) from Qwen, GGUF distribution by Unsloth.
- [FLUX.2 small decoder](https://huggingface.co/black-forest-labs/FLUX.2-small-decoder/tree/a3efc24f613ef42d9428af62fdbd6f5fd8856c4a) from Black Forest Labs.

## Workshop

Pip is an original articulated dragon. The visual production record is in `notices/pip/RIGHTS.md`. The Fredoka font comes with its own OFL text at `app/game/media/OFL.txt`. The workshop synthesizes sound and music locally. No child recordings, personal projects, account keys or login data are supplied.
