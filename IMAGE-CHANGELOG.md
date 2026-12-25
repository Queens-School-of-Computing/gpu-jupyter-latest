# QSC Image Changelog

Build and deployment history for the Lobot JupyterLab images. See
[IMAGE-COMPONENTS.md](IMAGE-COMPONENTS.md) for what's in each image and
[component-versions.json](component-versions.json) for current versions.

<!-- GENERATED FILE — do not edit. Edit changelog-data.json and run
     generate_image_changelog.py instead. -->

---

## 2026-12-25

**Build:** 20260313 nightly ✅ 9m 52s · 20260424 nightly ✅ 15m 25s — warnings in build log: 4
**Changed:** `ollama` 0.40.25 → 0.40.26
**Known issues (for the versions in this build):**
- `ollama` 0.40.26 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.26) — none listed in release notes

<details>
<summary>Full component list (2026-12-25)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 159.0.8154.112 | nightly tools |
| `chromedriver` | 159.0.8154.112 | nightly tools |
| `claude_code` | 2.1.358 | nightly tools |
| `code_server` | 4.151.0 | nightly tools |
| `ollama` | 0.40.26 | nightly tools |
| `opencode` | 2.6.7 | nightly tools |
| `selenium` | 4.55.0 | nightly tools |
| `uv` | 0.14.0 | nightly tools |
| `vscode` | 1.151.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-12-24

**Build:** 20260313 nightly ✅ 4m 50s · 20260424 nightly ✅ 7m 1s
**Changed:** `claude_code` 2.1.357 → 2.1.358
**Known issues (for the versions in this build):**
- `claude_code` 2.1.358 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)

<details>
<summary>Full component list (2026-12-24)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 159.0.8154.112 | nightly tools |
| `chromedriver` | 159.0.8154.112 | nightly tools |
| `claude_code` | 2.1.358 | nightly tools |
| `code_server` | 4.151.0 | nightly tools |
| `ollama` | 0.40.25 | nightly tools |
| `opencode` | 2.6.7 | nightly tools |
| `selenium` | 4.55.0 | nightly tools |
| `uv` | 0.14.0 | nightly tools |
| `vscode` | 1.151.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-12-23

**Build:** 20260313 nightly ✅ 4m 39s · 20260424 nightly ✅ 5m 50s
**Changed:** `claude_code` 2.1.355 → 2.1.357 · `opencode` 2.6.6 → 2.6.7
**Known issues (for the versions in this build):**
- `claude_code` 2.1.357 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `opencode` 2.6.7 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v2.6.7) — none listed in release notes

<details>
<summary>Full component list (2026-12-23)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 159.0.8154.112 | nightly tools |
| `chromedriver` | 159.0.8154.112 | nightly tools |
| `claude_code` | 2.1.357 | nightly tools |
| `code_server` | 4.151.0 | nightly tools |
| `ollama` | 0.40.25 | nightly tools |
| `opencode` | 2.6.7 | nightly tools |
| `selenium` | 4.55.0 | nightly tools |
| `uv` | 0.14.0 | nightly tools |
| `vscode` | 1.151.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-12-22

**Build:** 20260313 nightly ✅ 5m 44s · 20260424 nightly ✅ 4m 42s
**Changed:** `claude_code` 2.1.353 → 2.1.355
**Known issues (for the versions in this build):**
- `claude_code` 2.1.355 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)

<details>
<summary>Full component list (2026-12-22)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 159.0.8154.112 | nightly tools |
| `chromedriver` | 159.0.8154.112 | nightly tools |
| `claude_code` | 2.1.355 | nightly tools |
| `code_server` | 4.151.0 | nightly tools |
| `ollama` | 0.40.25 | nightly tools |
| `opencode` | 2.6.6 | nightly tools |
| `selenium` | 4.55.0 | nightly tools |
| `uv` | 0.14.0 | nightly tools |
| `vscode` | 1.151.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-12-21

**Build:** 20260313 nightly ✅ 4m 38s · 20260424 nightly ✅ 8m 48s
**Changed:** `opencode` 2.6.5 → 2.6.6
**Known issues (for the versions in this build):**
- `opencode` 2.6.6 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v2.6.6) — none listed in release notes

<details>
<summary>Full component list (2026-12-21)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 159.0.8154.112 | nightly tools |
| `chromedriver` | 159.0.8154.112 | nightly tools |
| `claude_code` | 2.1.353 | nightly tools |
| `code_server` | 4.151.0 | nightly tools |
| `ollama` | 0.40.25 | nightly tools |
| `opencode` | 2.6.6 | nightly tools |
| `selenium` | 4.55.0 | nightly tools |
| `uv` | 0.14.0 | nightly tools |
| `vscode` | 1.151.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-12-20

**Build:** 20260313 nightly ✅ 5m 52s · 20260424 nightly ✅ 19m 19s — warnings in build log: 4
**Changed:** `ollama` 0.40.24 → 0.40.25 · `opencode` 2.6.4 → 2.6.5
**Known issues (for the versions in this build):**
- `ollama` 0.40.25 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.25) — none listed in release notes
- `opencode` 2.6.5 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v2.6.5) — none listed in release notes

<details>
<summary>Full component list (2026-12-20)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 159.0.8154.112 | nightly tools |
| `chromedriver` | 159.0.8154.112 | nightly tools |
| `claude_code` | 2.1.353 | nightly tools |
| `code_server` | 4.151.0 | nightly tools |
| `ollama` | 0.40.25 | nightly tools |
| `opencode` | 2.6.5 | nightly tools |
| `selenium` | 4.55.0 | nightly tools |
| `uv` | 0.14.0 | nightly tools |
| `vscode` | 1.151.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-12-19

**Build:** 20260313 nightly ✅ 12m 23s · 20260424 nightly ✅ 25m 34s — warnings in build log: 8
**Changed:** `claude_code` 2.1.352 → 2.1.353 · `opencode` 2.6.3 → 2.6.4 · `vscode` 1.151.0 → 1.151.1
**Known issues (for the versions in this build):**
- `claude_code` 2.1.353 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `opencode` 2.6.4 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v2.6.4) — none listed in release notes
- `vscode` 1.151.1 — [release notes](https://code.visualstudio.com/updates/v1_151) — see VS Code release notes

<details>
<summary>Full component list (2026-12-19)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 159.0.8154.112 | nightly tools |
| `chromedriver` | 159.0.8154.112 | nightly tools |
| `claude_code` | 2.1.353 | nightly tools |
| `code_server` | 4.151.0 | nightly tools |
| `ollama` | 0.40.24 | nightly tools |
| `opencode` | 2.6.4 | nightly tools |
| `selenium` | 4.55.0 | nightly tools |
| `uv` | 0.14.0 | nightly tools |
| `vscode` | 1.151.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-12-18

**Build:** 20260313 nightly ✅ 8m 24s · 20260424 nightly ✅ 19m 22s — warnings in build log: 4
**Changed:** `chrome` 159.0.8154.107 → 159.0.8154.112 · `chromedriver` 159.0.8154.107 → 159.0.8154.112 · `claude_code` 2.1.351 → 2.1.352 · `ollama` 0.40.23 → 0.40.24 · `opencode` process-daemon-v0.6.1 → 2.6.3 · `uv` 0.13.17 → 0.14.0
**Known issues (for the versions in this build):**
- `chrome` 159.0.8154.112 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 159.0.8154.112 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.352 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.40.24 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.24) — none listed in release notes
- `opencode` 2.6.3 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v2.6.3) — none listed in release notes
- `uv` 0.14.0 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.14.0) — none listed in release notes

<details>
<summary>Full component list (2026-12-18)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 159.0.8154.112 | nightly tools |
| `chromedriver` | 159.0.8154.112 | nightly tools |
| `claude_code` | 2.1.352 | nightly tools |
| `code_server` | 4.151.0 | nightly tools |
| `ollama` | 0.40.24 | nightly tools |
| `opencode` | 2.6.3 | nightly tools |
| `selenium` | 4.55.0 | nightly tools |
| `uv` | 0.14.0 | nightly tools |
| `vscode` | 1.151.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-12-17

**Build:** 20260313 nightly ✅ 9m 14s · 20260424 nightly ✅ 20m 24s — warnings in build log: 8
**Changed:** `claude_code` 2.1.348 → 2.1.351 · `code_server` 4.150.0 → 4.151.0 · `ollama` 0.40.22 → 0.40.23 · `opencode` 2.5.1 → process-daemon-v0.6.1 · `uv` 0.13.16 → 0.13.17
**Known issues (for the versions in this build):**
- `claude_code` 2.1.351 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `code_server` 4.151.0 — [release notes](https://github.com/coder/code-server/releases/tag/v4.151.0) — none listed in release notes
- `ollama` 0.40.23 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.23) — none listed in release notes
- `opencode` process-daemon-v0.6.1 — [release notes](https://github.com/sst/opencode/releases) — release notes not found for this version
- `uv` 0.13.17 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.13.17) — none listed in release notes

<details>
<summary>Full component list (2026-12-17)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 159.0.8154.107 | nightly tools |
| `chromedriver` | 159.0.8154.107 | nightly tools |
| `claude_code` | 2.1.351 | nightly tools |
| `code_server` | 4.151.0 | nightly tools |
| `ollama` | 0.40.23 | nightly tools |
| `opencode` | process-daemon-v0.6.1 | nightly tools |
| `selenium` | 4.55.0 | nightly tools |
| `uv` | 0.13.17 | nightly tools |
| `vscode` | 1.151.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-12-16

**Build:** 20260313 nightly ✅ 12m 47s · 20260424 nightly ✅ 17m 6s — warnings in build log: 8
**Changed:** `chrome` 159.0.8154.59 → 159.0.8154.107 · `chromedriver` 159.0.8154.59 → 159.0.8154.107 · `claude_code` 2.1.347 → 2.1.348 · `uv` 0.13.15 → 0.13.16 · `vscode` 1.150.0 → 1.151.0
**Known issues (for the versions in this build):**
- `chrome` 159.0.8154.107 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 159.0.8154.107 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.348 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `uv` 0.13.16 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.13.16) — none listed in release notes
- `vscode` 1.151.0 — [release notes](https://code.visualstudio.com/updates/v1_151) — see VS Code release notes

<details>
<summary>Full component list (2026-12-16)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 159.0.8154.107 | nightly tools |
| `chromedriver` | 159.0.8154.107 | nightly tools |
| `claude_code` | 2.1.348 | nightly tools |
| `code_server` | 4.150.0 | nightly tools |
| `ollama` | 0.40.22 | nightly tools |
| `opencode` | 2.5.1 | nightly tools |
| `selenium` | 4.55.0 | nightly tools |
| `uv` | 0.13.16 | nightly tools |
| `vscode` | 1.151.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-12-15

**Build:** 20260313 nightly ✅ 5m 56s · 20260424 nightly ✅ 5m 9s
**Changed:** `claude_code` 2.1.346 → 2.1.347
**Known issues (for the versions in this build):**
- `claude_code` 2.1.347 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)

<details>
<summary>Full component list (2026-12-15)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 159.0.8154.59 | nightly tools |
| `chromedriver` | 159.0.8154.59 | nightly tools |
| `claude_code` | 2.1.347 | nightly tools |
| `code_server` | 4.150.0 | nightly tools |
| `ollama` | 0.40.22 | nightly tools |
| `opencode` | 2.5.1 | nightly tools |
| `selenium` | 4.55.0 | nightly tools |
| `uv` | 0.13.15 | nightly tools |
| `vscode` | 1.150.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-12-13

**Build:** 20260313 nightly ✅ 4m 13s · 20260424 nightly ✅ 7m 50s
**Changed:** `uv` 0.13.14 → 0.13.15
**Known issues (for the versions in this build):**
- `uv` 0.13.15 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.13.15) — none listed in release notes

<details>
<summary>Full component list (2026-12-13)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 159.0.8154.59 | nightly tools |
| `chromedriver` | 159.0.8154.59 | nightly tools |
| `claude_code` | 2.1.346 | nightly tools |
| `code_server` | 4.150.0 | nightly tools |
| `ollama` | 0.40.22 | nightly tools |
| `opencode` | 2.5.1 | nightly tools |
| `selenium` | 4.55.0 | nightly tools |
| `uv` | 0.13.15 | nightly tools |
| `vscode` | 1.150.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-12-12

**Build:** 20260313 nightly ✅ 7m 25s · 20260424 nightly ✅ 16m 16s — warnings in build log: 4
**Changed:** `claude_code` 2.1.341 → 2.1.346 · `ollama` 0.40.21 → 0.40.22
**Known issues (for the versions in this build):**
- `claude_code` 2.1.346 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.40.22 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.22) — none listed in release notes

<details>
<summary>Full component list (2026-12-12)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 159.0.8154.59 | nightly tools |
| `chromedriver` | 159.0.8154.59 | nightly tools |
| `claude_code` | 2.1.346 | nightly tools |
| `code_server` | 4.150.0 | nightly tools |
| `ollama` | 0.40.22 | nightly tools |
| `opencode` | 2.5.1 | nightly tools |
| `selenium` | 4.55.0 | nightly tools |
| `uv` | 0.13.14 | nightly tools |
| `vscode` | 1.150.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-12-11

**Build:** 20260313 nightly ✅ 13m 59s · 20260424 nightly ✅ 23m 42s — warnings in build log: 88
**Changed:** `chrome` 160.0.8195.19 → 159.0.8154.59 · `chromedriver` 160.0.8195.19 → 159.0.8154.59 · `claude_code` 2.1.337 → 2.1.341 · `selenium` 4.54.0 → 4.55.0 · `uv` 0.13.13 → 0.13.14
**Known issues (for the versions in this build):**
- `chrome` 159.0.8154.59 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 159.0.8154.59 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.341 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `selenium` 4.55.0 — [release notes](https://github.com/SeleniumHQ/selenium/releases/tag/selenium-4.55.0) — none listed in release notes
- `uv` 0.13.14 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.13.14) — none listed in release notes

<details>
<summary>Full component list (2026-12-11)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 159.0.8154.59 | nightly tools |
| `chromedriver` | 159.0.8154.59 | nightly tools |
| `claude_code` | 2.1.341 | nightly tools |
| `code_server` | 4.150.0 | nightly tools |
| `ollama` | 0.40.21 | nightly tools |
| `opencode` | 2.5.1 | nightly tools |
| `selenium` | 4.55.0 | nightly tools |
| `uv` | 0.13.14 | nightly tools |
| `vscode` | 1.150.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-12-10

**Build:** 20260313 nightly ✅ 12m 35s · 20260424 nightly ✅ 24m 50s — warnings in build log: 18
**Changed:** `chrome` 159.0.8154.59 → 160.0.8195.19 · `chromedriver` 159.0.8154.59 → 160.0.8195.19 · `code_server` 4.149.1 → 4.150.0 · `opencode` 2.5.0 → 2.5.1 · `vscode` 1.149.1 → 1.150.0
**Known issues (for the versions in this build):**
- `chrome` 160.0.8195.19 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 160.0.8195.19 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `code_server` 4.150.0 — [release notes](https://github.com/coder/code-server/releases/tag/v4.150.0) — none listed in release notes
- `opencode` 2.5.1 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v2.5.1) — none listed in release notes
- `vscode` 1.150.0 — [release notes](https://code.visualstudio.com/updates/v1_150) — see VS Code release notes

<details>
<summary>Full component list (2026-12-10)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 160.0.8195.19 | nightly tools |
| `chromedriver` | 160.0.8195.19 | nightly tools |
| `claude_code` | 2.1.337 | nightly tools |
| `code_server` | 4.150.0 | nightly tools |
| `ollama` | 0.40.21 | nightly tools |
| `opencode` | 2.5.1 | nightly tools |
| `selenium` | 4.54.0 | nightly tools |
| `uv` | 0.13.13 | nightly tools |
| `vscode` | 1.150.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-12-09

**Build:** 20260313 nightly ✅ 14m 37s · 20260424 nightly ✅ 24m 6s — warnings in build log: 18
**Changed:** `chrome` 158.0.8127.107 → 159.0.8154.59 · `chromedriver` 158.0.8127.107 → 159.0.8154.59 · `code_server` 4.149.0 → 4.149.1 · `opencode` 2.4.6 → 2.5.0 · `vscode` 1.149.0 → 1.149.1
**Known issues (for the versions in this build):**
- `chrome` 159.0.8154.59 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 159.0.8154.59 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `code_server` 4.149.1 — [release notes](https://github.com/coder/code-server/releases/tag/v4.149.1) — none listed in release notes
- `opencode` 2.5.0 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v2.5.0) — none listed in release notes
- `vscode` 1.149.1 — [release notes](https://code.visualstudio.com/updates/v1_149) — see VS Code release notes

<details>
<summary>Full component list (2026-12-09)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 159.0.8154.59 | nightly tools |
| `chromedriver` | 159.0.8154.59 | nightly tools |
| `claude_code` | 2.1.337 | nightly tools |
| `code_server` | 4.149.1 | nightly tools |
| `ollama` | 0.40.21 | nightly tools |
| `opencode` | 2.5.0 | nightly tools |
| `selenium` | 4.54.0 | nightly tools |
| `uv` | 0.13.13 | nightly tools |
| `vscode` | 1.149.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-12-08

**Build:** 20260313 nightly ✅ 6m 5s · 20260424 nightly ✅ 6m 45s — warnings in build log: 10
**Changed:** `opencode` 2.4.5 → 2.4.6
**Known issues (for the versions in this build):**
- `opencode` 2.4.6 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v2.4.6) — none listed in release notes

<details>
<summary>Full component list (2026-12-08)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 158.0.8127.107 | nightly tools |
| `chromedriver` | 158.0.8127.107 | nightly tools |
| `claude_code` | 2.1.337 | nightly tools |
| `code_server` | 4.149.0 | nightly tools |
| `ollama` | 0.40.21 | nightly tools |
| `opencode` | 2.4.6 | nightly tools |
| `selenium` | 4.54.0 | nightly tools |
| `uv` | 0.13.13 | nightly tools |
| `vscode` | 1.149.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-12-07

**Build:** 20260313 nightly ✅ 12m 57s · 20260424 nightly ✅ 15m 57s — warnings in build log: 18
**Changed:** `code_server` 4.146.0 → 4.149.0
**Known issues (for the versions in this build):**
- `code_server` 4.149.0 — [release notes](https://github.com/coder/code-server/releases/tag/v4.149.0) — none listed in release notes

<details>
<summary>Full component list (2026-12-07)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 158.0.8127.107 | nightly tools |
| `chromedriver` | 158.0.8127.107 | nightly tools |
| `claude_code` | 2.1.337 | nightly tools |
| `code_server` | 4.149.0 | nightly tools |
| `ollama` | 0.40.21 | nightly tools |
| `opencode` | 2.4.5 | nightly tools |
| `selenium` | 4.54.0 | nightly tools |
| `uv` | 0.13.13 | nightly tools |
| `vscode` | 1.149.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-12-05

**Build:** 20260313 nightly ✅ 7m 11s · 20260424 nightly ✅ 6m 24s — warnings in build log: 10
**Changed:** `claude_code` 2.1.336 → 2.1.337 · `opencode` 2.4.4 → 2.4.5 · `uv` 0.13.12 → 0.13.13
**Known issues (for the versions in this build):**
- `claude_code` 2.1.337 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `opencode` 2.4.5 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v2.4.5) — none listed in release notes
- `uv` 0.13.13 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.13.13) — none listed in release notes

<details>
<summary>Full component list (2026-12-05)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 158.0.8127.107 | nightly tools |
| `chromedriver` | 158.0.8127.107 | nightly tools |
| `claude_code` | 2.1.337 | nightly tools |
| `code_server` | 4.146.0 | nightly tools |
| `ollama` | 0.40.21 | nightly tools |
| `opencode` | 2.4.5 | nightly tools |
| `selenium` | 4.54.0 | nightly tools |
| `uv` | 0.13.13 | nightly tools |
| `vscode` | 1.149.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-12-04

**Build:** 20260313 nightly ✅ 8m 28s · 20260424 nightly ✅ 14m 11s — warnings in build log: 14
**Changed:** `claude_code` 2.1.335 → 2.1.336 · `ollama` 0.40.19 → 0.40.21 · `opencode` 1.19.6 → 2.4.4
**Known issues (for the versions in this build):**
- `claude_code` 2.1.336 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.40.21 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.21) — none listed in release notes
- `opencode` 2.4.4 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v2.4.4) — none listed in release notes

<details>
<summary>Full component list (2026-12-04)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 158.0.8127.107 | nightly tools |
| `chromedriver` | 158.0.8127.107 | nightly tools |
| `claude_code` | 2.1.336 | nightly tools |
| `code_server` | 4.146.0 | nightly tools |
| `ollama` | 0.40.21 | nightly tools |
| `opencode` | 2.4.4 | nightly tools |
| `selenium` | 4.54.0 | nightly tools |
| `uv` | 0.13.12 | nightly tools |
| `vscode` | 1.149.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-12-03

**Build:** 20260313 nightly ✅ 11m 47s · 20260424 nightly ✅ 23m 14s — warnings in build log: 18
**Changed:** `chrome` 158.0.8127.91 → 158.0.8127.107 · `chromedriver` 158.0.8127.91 → 158.0.8127.107 · `claude_code` 2.1.334 → 2.1.335 · `vscode` 1.148.0 → 1.149.0
**Known issues (for the versions in this build):**
- `chrome` 158.0.8127.107 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 158.0.8127.107 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.335 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `vscode` 1.149.0 — [release notes](https://code.visualstudio.com/updates/v1_149) — see VS Code release notes

<details>
<summary>Full component list (2026-12-03)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 158.0.8127.107 | nightly tools |
| `chromedriver` | 158.0.8127.107 | nightly tools |
| `claude_code` | 2.1.335 | nightly tools |
| `code_server` | 4.146.0 | nightly tools |
| `ollama` | 0.40.19 | nightly tools |
| `opencode` | 1.19.6 | nightly tools |
| `selenium` | 4.54.0 | nightly tools |
| `uv` | 0.13.12 | nightly tools |
| `vscode` | 1.149.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-12-02

**Build:** 20260313 nightly ✅ 6m 53s · 20260424 nightly ✅ 12m 49s — warnings in build log: 14
**Changed:** `chrome` 158.0.8127.88 → 158.0.8127.91 · `chromedriver` 158.0.8127.88 → 158.0.8127.91 · `claude_code` 2.1.333 → 2.1.334 · `uv` 0.13.10 → 0.13.12
**Known issues (for the versions in this build):**
- `chrome` 158.0.8127.91 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 158.0.8127.91 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.334 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `uv` 0.13.12 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.13.12) — none listed in release notes

<details>
<summary>Full component list (2026-12-02)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 158.0.8127.91 | nightly tools |
| `chromedriver` | 158.0.8127.91 | nightly tools |
| `claude_code` | 2.1.334 | nightly tools |
| `code_server` | 4.146.0 | nightly tools |
| `ollama` | 0.40.19 | nightly tools |
| `opencode` | 1.19.6 | nightly tools |
| `selenium` | 4.54.0 | nightly tools |
| `uv` | 0.13.12 | nightly tools |
| `vscode` | 1.148.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-12-01

**Build:** 20260313 nightly ✅ 4m 29s · 20260424 nightly ✅ 5m 21s — warnings in build log: 10
**Changed:** `claude_code` 2.1.332 → 2.1.333
**Known issues (for the versions in this build):**
- `claude_code` 2.1.333 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)

<details>
<summary>Full component list (2026-12-01)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 158.0.8127.88 | nightly tools |
| `chromedriver` | 158.0.8127.88 | nightly tools |
| `claude_code` | 2.1.333 | nightly tools |
| `code_server` | 4.146.0 | nightly tools |
| `ollama` | 0.40.19 | nightly tools |
| `opencode` | 1.19.6 | nightly tools |
| `selenium` | 4.54.0 | nightly tools |
| `uv` | 0.13.10 | nightly tools |
| `vscode` | 1.148.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-11-28

**Build:** 20260313 nightly ✅ 8m 43s · 20260424 nightly ✅ 13m 38s — warnings in build log: 14
**Changed:** `ollama` 0.40.18 → 0.40.19
**Known issues (for the versions in this build):**
- `ollama` 0.40.19 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.19) — none listed in release notes

<details>
<summary>Full component list (2026-11-28)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 158.0.8127.88 | nightly tools |
| `chromedriver` | 158.0.8127.88 | nightly tools |
| `claude_code` | 2.1.332 | nightly tools |
| `code_server` | 4.146.0 | nightly tools |
| `ollama` | 0.40.19 | nightly tools |
| `opencode` | 1.19.6 | nightly tools |
| `selenium` | 4.54.0 | nightly tools |
| `uv` | 0.13.10 | nightly tools |
| `vscode` | 1.148.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-11-26

**Build:** 20260313 nightly ✅ 13m 14s · 20260424 nightly ✅ 19m 24s — warnings in build log: 18
**Changed:** `vscode` 1.147.0 → 1.148.0
**Known issues (for the versions in this build):**
- `vscode` 1.148.0 — [release notes](https://code.visualstudio.com/updates/v1_148) — see VS Code release notes

<details>
<summary>Full component list (2026-11-26)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 158.0.8127.88 | nightly tools |
| `chromedriver` | 158.0.8127.88 | nightly tools |
| `claude_code` | 2.1.332 | nightly tools |
| `code_server` | 4.146.0 | nightly tools |
| `ollama` | 0.40.18 | nightly tools |
| `opencode` | 1.19.6 | nightly tools |
| `selenium` | 4.54.0 | nightly tools |
| `uv` | 0.13.10 | nightly tools |
| `vscode` | 1.148.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-11-25

**Build:** 20260313 nightly ✅ 9m 48s · 20260424 nightly ✅ 15m 0s — warnings in build log: 14
**Changed:** `claude_code` 2.1.331 → 2.1.332 · `ollama` 0.40.17 → 0.40.18 · `uv` 0.13.9 → 0.13.10
**Known issues (for the versions in this build):**
- `claude_code` 2.1.332 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.40.18 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.18) — none listed in release notes
- `uv` 0.13.10 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.13.10) — none listed in release notes

<details>
<summary>Full component list (2026-11-25)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 158.0.8127.88 | nightly tools |
| `chromedriver` | 158.0.8127.88 | nightly tools |
| `claude_code` | 2.1.332 | nightly tools |
| `code_server` | 4.146.0 | nightly tools |
| `ollama` | 0.40.18 | nightly tools |
| `opencode` | 1.19.6 | nightly tools |
| `selenium` | 4.54.0 | nightly tools |
| `uv` | 0.13.10 | nightly tools |
| `vscode` | 1.147.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-11-24

**Build:** 20260313 nightly ✅ 11m 5s · 20260424 nightly ✅ 17m 40s — warnings in build log: 88
**Changed:** `chrome` 158.0.8127.36 → 158.0.8127.88 · `chromedriver` 158.0.8127.36 → 158.0.8127.88 · `claude_code` 2.1.330 → 2.1.331 · `selenium` 4.53.0 → 4.54.0
**Known issues (for the versions in this build):**
- `chrome` 158.0.8127.88 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 158.0.8127.88 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.331 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `selenium` 4.54.0 — [release notes](https://github.com/SeleniumHQ/selenium/releases/tag/selenium-4.54.0) — none listed in release notes

<details>
<summary>Full component list (2026-11-24)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 158.0.8127.88 | nightly tools |
| `chromedriver` | 158.0.8127.88 | nightly tools |
| `claude_code` | 2.1.331 | nightly tools |
| `code_server` | 4.146.0 | nightly tools |
| `ollama` | 0.40.17 | nightly tools |
| `opencode` | 1.19.6 | nightly tools |
| `selenium` | 4.54.0 | nightly tools |
| `uv` | 0.13.9 | nightly tools |
| `vscode` | 1.147.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-11-21

**Build:** 20260313 nightly ✅ 10m 22s · 20260424 nightly ✅ 14m 8s — warnings in build log: 18
**Changed:** `claude_code` 2.1.329 → 2.1.330 · `code_server` 4.145.2 → 4.146.0 · `ollama` 0.40.16 → 0.40.17
**Known issues (for the versions in this build):**
- `claude_code` 2.1.330 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `code_server` 4.146.0 — [release notes](https://github.com/coder/code-server/releases/tag/v4.146.0) — none listed in release notes
- `ollama` 0.40.17 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.17) — none listed in release notes

<details>
<summary>Full component list (2026-11-21)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 158.0.8127.36 | nightly tools |
| `chromedriver` | 158.0.8127.36 | nightly tools |
| `claude_code` | 2.1.330 | nightly tools |
| `code_server` | 4.146.0 | nightly tools |
| `ollama` | 0.40.17 | nightly tools |
| `opencode` | 1.19.6 | nightly tools |
| `selenium` | 4.53.0 | nightly tools |
| `uv` | 0.13.9 | nightly tools |
| `vscode` | 1.147.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-11-20

**Build:** 20260313 nightly ✅ 4m 44s · 20260424 nightly ✅ 5m 40s — warnings in build log: 10
**Changed:** `claude_code` 2.1.328 → 2.1.329
**Known issues (for the versions in this build):**
- `claude_code` 2.1.329 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)

<details>
<summary>Full component list (2026-11-20)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 158.0.8127.36 | nightly tools |
| `chromedriver` | 158.0.8127.36 | nightly tools |
| `claude_code` | 2.1.329 | nightly tools |
| `code_server` | 4.145.2 | nightly tools |
| `ollama` | 0.40.16 | nightly tools |
| `opencode` | 1.19.6 | nightly tools |
| `selenium` | 4.53.0 | nightly tools |
| `uv` | 0.13.9 | nightly tools |
| `vscode` | 1.147.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-11-19

**Build:** 20260313 nightly ✅ 13m 40s · 20260424 nightly ✅ 15m 39s — warnings in build log: 18
**Changed:** `claude_code` 2.1.327 → 2.1.328 · `vscode` 1.146.0 → 1.147.0
**Known issues (for the versions in this build):**
- `claude_code` 2.1.328 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `vscode` 1.147.0 — [release notes](https://code.visualstudio.com/updates/v1_147) — see VS Code release notes

<details>
<summary>Full component list (2026-11-19)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 158.0.8127.36 | nightly tools |
| `chromedriver` | 158.0.8127.36 | nightly tools |
| `claude_code` | 2.1.328 | nightly tools |
| `code_server` | 4.145.2 | nightly tools |
| `ollama` | 0.40.16 | nightly tools |
| `opencode` | 1.19.6 | nightly tools |
| `selenium` | 4.53.0 | nightly tools |
| `uv` | 0.13.9 | nightly tools |
| `vscode` | 1.147.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-11-18

**Build:** 20260313 nightly ✅ 13m 16s · 20260424 nightly ✅ 13m 54s — warnings in build log: 88
**Changed:** `chrome` 157.0.8103.78 → 158.0.8127.36 · `chromedriver` 157.0.8103.78 → 158.0.8127.36 · `claude_code` 2.1.326 → 2.1.327 · `opencode` 1.19.5 → 1.19.6 · `selenium` 4.52.0 → 4.53.0 · `uv` 0.13.8 → 0.13.9
**Known issues (for the versions in this build):**
- `chrome` 158.0.8127.36 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 158.0.8127.36 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.327 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `opencode` 1.19.6 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.19.6) — none listed in release notes
- `selenium` 4.53.0 — [release notes](https://github.com/SeleniumHQ/selenium/releases/tag/selenium-4.53.0) — none listed in release notes
- `uv` 0.13.9 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.13.9) — none listed in release notes

<details>
<summary>Full component list (2026-11-18)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 158.0.8127.36 | nightly tools |
| `chromedriver` | 158.0.8127.36 | nightly tools |
| `claude_code` | 2.1.327 | nightly tools |
| `code_server` | 4.145.2 | nightly tools |
| `ollama` | 0.40.16 | nightly tools |
| `opencode` | 1.19.6 | nightly tools |
| `selenium` | 4.53.0 | nightly tools |
| `uv` | 0.13.9 | nightly tools |
| `vscode` | 1.146.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-11-17

**Build:** 20260313 nightly ✅ 4m 30s · 20260424 nightly ✅ 7m 46s — warnings in build log: 10
**Changed:** `claude_code` 2.1.325 → 2.1.326
**Known issues (for the versions in this build):**
- `claude_code` 2.1.326 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)

<details>
<summary>Full component list (2026-11-17)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 157.0.8103.78 | nightly tools |
| `chromedriver` | 157.0.8103.78 | nightly tools |
| `claude_code` | 2.1.326 | nightly tools |
| `code_server` | 4.145.2 | nightly tools |
| `ollama` | 0.40.16 | nightly tools |
| `opencode` | 1.19.5 | nightly tools |
| `selenium` | 4.52.0 | nightly tools |
| `uv` | 0.13.8 | nightly tools |
| `vscode` | 1.146.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-11-14

**Build:** 20260313 nightly ✅ 5m 8s · 20260424 nightly ✅ 5m 42s — warnings in build log: 10
**Changed:** `claude_code` 2.1.323 → 2.1.325
**Known issues (for the versions in this build):**
- `claude_code` 2.1.325 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)

<details>
<summary>Full component list (2026-11-14)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 157.0.8103.78 | nightly tools |
| `chromedriver` | 157.0.8103.78 | nightly tools |
| `claude_code` | 2.1.325 | nightly tools |
| `code_server` | 4.145.2 | nightly tools |
| `ollama` | 0.40.16 | nightly tools |
| `opencode` | 1.19.5 | nightly tools |
| `selenium` | 4.52.0 | nightly tools |
| `uv` | 0.13.8 | nightly tools |
| `vscode` | 1.146.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-11-13

**Build:** 20260313 nightly ✅ 6m 23s · 20260424 nightly ✅ 6m 49s — warnings in build log: 10
**Changed:** `claude_code` 2.1.322 → 2.1.323 · `uv` 0.13.7 → 0.13.8
**Known issues (for the versions in this build):**
- `claude_code` 2.1.323 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `uv` 0.13.8 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.13.8) — none listed in release notes

<details>
<summary>Full component list (2026-11-13)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 157.0.8103.78 | nightly tools |
| `chromedriver` | 157.0.8103.78 | nightly tools |
| `claude_code` | 2.1.323 | nightly tools |
| `code_server` | 4.145.2 | nightly tools |
| `ollama` | 0.40.16 | nightly tools |
| `opencode` | 1.19.5 | nightly tools |
| `selenium` | 4.52.0 | nightly tools |
| `uv` | 0.13.8 | nightly tools |
| `vscode` | 1.146.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-11-12

**Build:** 20260313 nightly ✅ 13m 17s · 20260424 nightly ✅ 12m 22s — warnings in build log: 18
**Changed:** `chrome` 157.0.8103.50 → 157.0.8103.78 · `chromedriver` 157.0.8103.50 → 157.0.8103.78 · `vscode` 1.145.3 → 1.146.0
**Known issues (for the versions in this build):**
- `chrome` 157.0.8103.78 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 157.0.8103.78 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `vscode` 1.146.0 — [release notes](https://code.visualstudio.com/updates/v1_146) — see VS Code release notes

<details>
<summary>Full component list (2026-11-12)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 157.0.8103.78 | nightly tools |
| `chromedriver` | 157.0.8103.78 | nightly tools |
| `claude_code` | 2.1.322 | nightly tools |
| `code_server` | 4.145.2 | nightly tools |
| `ollama` | 0.40.16 | nightly tools |
| `opencode` | 1.19.5 | nightly tools |
| `selenium` | 4.52.0 | nightly tools |
| `uv` | 0.13.7 | nightly tools |
| `vscode` | 1.146.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-11-11

**Build:** 20260313 nightly ✅ 9m 55s · 20260424 nightly ✅ 15m 48s — warnings in build log: 18
**Changed:** `vscode` 1.145.2 → 1.145.3
**Known issues (for the versions in this build):**
- `vscode` 1.145.3 — [release notes](https://code.visualstudio.com/updates/v1_145) — see VS Code release notes

<details>
<summary>Full component list (2026-11-11)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 157.0.8103.50 | nightly tools |
| `chromedriver` | 157.0.8103.50 | nightly tools |
| `claude_code` | 2.1.322 | nightly tools |
| `code_server` | 4.145.2 | nightly tools |
| `ollama` | 0.40.16 | nightly tools |
| `opencode` | 1.19.5 | nightly tools |
| `selenium` | 4.52.0 | nightly tools |
| `uv` | 0.13.7 | nightly tools |
| `vscode` | 1.145.3 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-11-10

**Build:** 20260313 nightly ✅ 8m 35s · 20260424 nightly ✅ 14m 9s — warnings in build log: 14
**Changed:** `chrome` 157.0.8103.38 → 157.0.8103.50 · `chromedriver` 157.0.8103.38 → 157.0.8103.50 · `claude_code` 2.1.319 → 2.1.322 · `ollama` 0.40.15 → 0.40.16
**Known issues (for the versions in this build):**
- `chrome` 157.0.8103.50 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 157.0.8103.50 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.322 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.40.16 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.16) — none listed in release notes

<details>
<summary>Full component list (2026-11-10)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 157.0.8103.50 | nightly tools |
| `chromedriver` | 157.0.8103.50 | nightly tools |
| `claude_code` | 2.1.322 | nightly tools |
| `code_server` | 4.145.2 | nightly tools |
| `ollama` | 0.40.16 | nightly tools |
| `opencode` | 1.19.5 | nightly tools |
| `selenium` | 4.52.0 | nightly tools |
| `uv` | 0.13.7 | nightly tools |
| `vscode` | 1.145.2 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-11-07

**Build:** 20260313 nightly ✅ 11m 47s · 20260424 nightly ✅ 12m 25s — warnings in build log: 18
**Changed:** `claude_code` 2.1.318 → 2.1.319 · `code_server` 4.145.0 → 4.145.2 · `vscode` 1.145.1 → 1.145.2
**Known issues (for the versions in this build):**
- `claude_code` 2.1.319 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `code_server` 4.145.2 — [release notes](https://github.com/coder/code-server/releases/tag/v4.145.2) — none listed in release notes
- `vscode` 1.145.2 — [release notes](https://code.visualstudio.com/updates/v1_145) — see VS Code release notes

<details>
<summary>Full component list (2026-11-07)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 157.0.8103.38 | nightly tools |
| `chromedriver` | 157.0.8103.38 | nightly tools |
| `claude_code` | 2.1.319 | nightly tools |
| `code_server` | 4.145.2 | nightly tools |
| `ollama` | 0.40.15 | nightly tools |
| `opencode` | 1.19.5 | nightly tools |
| `selenium` | 4.52.0 | nightly tools |
| `uv` | 0.13.7 | nightly tools |
| `vscode` | 1.145.2 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-11-06

**Build:** 20260313 nightly ✅ 10m 23s · 20260424 nightly ✅ 17m 5s — warnings in build log: 18
**Changed:** `ollama` 0.40.14 → 0.40.15 · `vscode` 1.145.0 → 1.145.1
**Known issues (for the versions in this build):**
- `ollama` 0.40.15 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.15) — none listed in release notes
- `vscode` 1.145.1 — [release notes](https://code.visualstudio.com/updates/v1_145) — see VS Code release notes

<details>
<summary>Full component list (2026-11-06)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 157.0.8103.38 | nightly tools |
| `chromedriver` | 157.0.8103.38 | nightly tools |
| `claude_code` | 2.1.318 | nightly tools |
| `code_server` | 4.145.0 | nightly tools |
| `ollama` | 0.40.15 | nightly tools |
| `opencode` | 1.19.5 | nightly tools |
| `selenium` | 4.52.0 | nightly tools |
| `uv` | 0.13.7 | nightly tools |
| `vscode` | 1.145.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-11-05

**Build:** 20260313 nightly ✅ 10m 25s · 20260424 nightly ✅ 12m 40s — warnings in build log: 18
**Changed:** `code_server` 4.144.0 → 4.145.0 · `vscode` 1.144.1 → 1.145.0
**Known issues (for the versions in this build):**
- `code_server` 4.145.0 — [release notes](https://github.com/coder/code-server/releases/tag/v4.145.0) — none listed in release notes
- `vscode` 1.145.0 — [release notes](https://code.visualstudio.com/updates/v1_145) — see VS Code release notes

<details>
<summary>Full component list (2026-11-05)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 157.0.8103.38 | nightly tools |
| `chromedriver` | 157.0.8103.38 | nightly tools |
| `claude_code` | 2.1.318 | nightly tools |
| `code_server` | 4.145.0 | nightly tools |
| `ollama` | 0.40.14 | nightly tools |
| `opencode` | 1.19.5 | nightly tools |
| `selenium` | 4.52.0 | nightly tools |
| `uv` | 0.13.7 | nightly tools |
| `vscode` | 1.145.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-11-04

**Build:** 20260313 nightly ✅ 11m 50s · 20260424 nightly ✅ 9m 27s — warnings in build log: 14
**Changed:** `chrome` 156.0.8078.80 → 157.0.8103.38 · `chromedriver` 156.0.8078.80 → 157.0.8103.38 · `claude_code` 2.1.317 → 2.1.318
**Known issues (for the versions in this build):**
- `chrome` 157.0.8103.38 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 157.0.8103.38 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.318 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)

<details>
<summary>Full component list (2026-11-04)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 157.0.8103.38 | nightly tools |
| `chromedriver` | 157.0.8103.38 | nightly tools |
| `claude_code` | 2.1.318 | nightly tools |
| `code_server` | 4.144.0 | nightly tools |
| `ollama` | 0.40.14 | nightly tools |
| `opencode` | 1.19.5 | nightly tools |
| `selenium` | 4.52.0 | nightly tools |
| `uv` | 0.13.7 | nightly tools |
| `vscode` | 1.144.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-11-03

**Build:** 20260313 nightly ✅ 11m 2s · 20260424 nightly ✅ 17m 58s — warnings in build log: 18
**Changed:** `claude_code` 2.1.316 → 2.1.317 · `ollama` 0.40.13 → 0.40.14 · `uv` 0.13.6 → 0.13.7 · `vscode` 1.144.0 → 1.144.1
**Known issues (for the versions in this build):**
- `claude_code` 2.1.317 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.40.14 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.14) — none listed in release notes
- `uv` 0.13.7 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.13.7) — none listed in release notes
- `vscode` 1.144.1 — [release notes](https://code.visualstudio.com/updates/v1_144) — see VS Code release notes

<details>
<summary>Full component list (2026-11-03)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 156.0.8078.80 | nightly tools |
| `chromedriver` | 156.0.8078.80 | nightly tools |
| `claude_code` | 2.1.317 | nightly tools |
| `code_server` | 4.144.0 | nightly tools |
| `ollama` | 0.40.14 | nightly tools |
| `opencode` | 1.19.5 | nightly tools |
| `selenium` | 4.52.0 | nightly tools |
| `uv` | 0.13.7 | nightly tools |
| `vscode` | 1.144.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-31

**Build:** 20260313 nightly ✅ 6m 0s · 20260424 nightly ✅ 5m 46s — warnings in build log: 10
**Changed:** `claude_code` 2.1.314 → 2.1.316
**Known issues (for the versions in this build):**
- `claude_code` 2.1.316 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)

<details>
<summary>Full component list (2026-10-31)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 156.0.8078.80 | nightly tools |
| `chromedriver` | 156.0.8078.80 | nightly tools |
| `claude_code` | 2.1.316 | nightly tools |
| `code_server` | 4.144.0 | nightly tools |
| `ollama` | 0.40.13 | nightly tools |
| `opencode` | 1.19.5 | nightly tools |
| `selenium` | 4.52.0 | nightly tools |
| `uv` | 0.13.6 | nightly tools |
| `vscode` | 1.144.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-30

**Build:** 20260313 nightly ✅ 16m 41s · 20260424 nightly ✅ 11m 27s — warnings in build log: 88
**Changed:** `chrome` 156.0.8078.73 → 156.0.8078.80 · `chromedriver` 156.0.8078.73 → 156.0.8078.80 · `claude_code` 2.1.312 → 2.1.314 · `code_server` 4.143.1 → 4.144.0 · `selenium` 4.51.0 → 4.52.0
**Known issues (for the versions in this build):**
- `chrome` 156.0.8078.80 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 156.0.8078.80 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.314 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `code_server` 4.144.0 — [release notes](https://github.com/coder/code-server/releases/tag/v4.144.0) — none listed in release notes
- `selenium` 4.52.0 — [release notes](https://github.com/SeleniumHQ/selenium/releases/tag/selenium-4.52.0) — none listed in release notes

<details>
<summary>Full component list (2026-10-30)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 156.0.8078.80 | nightly tools |
| `chromedriver` | 156.0.8078.80 | nightly tools |
| `claude_code` | 2.1.314 | nightly tools |
| `code_server` | 4.144.0 | nightly tools |
| `ollama` | 0.40.13 | nightly tools |
| `opencode` | 1.19.5 | nightly tools |
| `selenium` | 4.52.0 | nightly tools |
| `uv` | 0.13.6 | nightly tools |
| `vscode` | 1.144.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-29

**Build:** 20260313 nightly ✅ 13m 20s · 20260424 nightly ✅ 12m 55s — warnings in build log: 18
**Changed:** `ollama` 0.40.12 → 0.40.13 · `opencode` 1.19.4 → 1.19.5 · `vscode` 1.143.1 → 1.144.0
**Known issues (for the versions in this build):**
- `ollama` 0.40.13 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.13) — none listed in release notes
- `opencode` 1.19.5 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.19.5) — none listed in release notes
- `vscode` 1.144.0 — [release notes](https://code.visualstudio.com/updates/v1_144) — see VS Code release notes

<details>
<summary>Full component list (2026-10-29)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 156.0.8078.73 | nightly tools |
| `chromedriver` | 156.0.8078.73 | nightly tools |
| `claude_code` | 2.1.312 | nightly tools |
| `code_server` | 4.143.1 | nightly tools |
| `ollama` | 0.40.13 | nightly tools |
| `opencode` | 1.19.5 | nightly tools |
| `selenium` | 4.51.0 | nightly tools |
| `uv` | 0.13.6 | nightly tools |
| `vscode` | 1.144.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-28

**Build:** 20260313 nightly ✅ 6m 56s · 20260424 nightly ✅ 8m 30s — warnings in build log: 14
**Changed:** `chrome` 156.0.8078.47 → 156.0.8078.73 · `chromedriver` 156.0.8078.47 → 156.0.8078.73 · `claude_code` 2.1.311 → 2.1.312 · `ollama` 0.40.11 → 0.40.12
**Known issues (for the versions in this build):**
- `chrome` 156.0.8078.73 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 156.0.8078.73 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.312 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.40.12 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.12) — none listed in release notes

<details>
<summary>Full component list (2026-10-28)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 156.0.8078.73 | nightly tools |
| `chromedriver` | 156.0.8078.73 | nightly tools |
| `claude_code` | 2.1.312 | nightly tools |
| `code_server` | 4.143.1 | nightly tools |
| `ollama` | 0.40.12 | nightly tools |
| `opencode` | 1.19.4 | nightly tools |
| `selenium` | 4.51.0 | nightly tools |
| `uv` | 0.13.6 | nightly tools |
| `vscode` | 1.143.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-27

**Build:** 20260313 nightly ✅ 4m 17s · 20260424 nightly ✅ 5m 33s — warnings in build log: 10
**Changed:** `claude_code` 2.1.310 → 2.1.311 · `uv` 0.13.5 → 0.13.6
**Known issues (for the versions in this build):**
- `claude_code` 2.1.311 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `uv` 0.13.6 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.13.6) — none listed in release notes

<details>
<summary>Full component list (2026-10-27)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 156.0.8078.47 | nightly tools |
| `chromedriver` | 156.0.8078.47 | nightly tools |
| `claude_code` | 2.1.311 | nightly tools |
| `code_server` | 4.143.1 | nightly tools |
| `ollama` | 0.40.11 | nightly tools |
| `opencode` | 1.19.4 | nightly tools |
| `selenium` | 4.51.0 | nightly tools |
| `uv` | 0.13.6 | nightly tools |
| `vscode` | 1.143.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-25

**Build:** 20260313 nightly ✅ 6m 11s · 20260424 nightly ✅ 10m 6s — warnings in build log: 14
**Changed:** `ollama` 0.40.10 → 0.40.11
**Known issues (for the versions in this build):**
- `ollama` 0.40.11 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.11) — none listed in release notes

<details>
<summary>Full component list (2026-10-25)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 156.0.8078.47 | nightly tools |
| `chromedriver` | 156.0.8078.47 | nightly tools |
| `claude_code` | 2.1.310 | nightly tools |
| `code_server` | 4.143.1 | nightly tools |
| `ollama` | 0.40.11 | nightly tools |
| `opencode` | 1.19.4 | nightly tools |
| `selenium` | 4.51.0 | nightly tools |
| `uv` | 0.13.5 | nightly tools |
| `vscode` | 1.143.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-24

**Build:** 20260313 nightly ✅ 9m 15s · 20260424 nightly ✅ 8m 40s — warnings in build log: 18
**Changed:** `claude_code` 2.1.309 → 2.1.310 · `code_server` 4.141.0 → 4.143.1 · `ollama` 0.40.9 → 0.40.10
**Known issues (for the versions in this build):**
- `claude_code` 2.1.310 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `code_server` 4.143.1 — [release notes](https://github.com/coder/code-server/releases/tag/v4.143.1) — none listed in release notes
- `ollama` 0.40.10 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.10) — none listed in release notes

<details>
<summary>Full component list (2026-10-24)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 156.0.8078.47 | nightly tools |
| `chromedriver` | 156.0.8078.47 | nightly tools |
| `claude_code` | 2.1.310 | nightly tools |
| `code_server` | 4.143.1 | nightly tools |
| `ollama` | 0.40.10 | nightly tools |
| `opencode` | 1.19.4 | nightly tools |
| `selenium` | 4.51.0 | nightly tools |
| `uv` | 0.13.5 | nightly tools |
| `vscode` | 1.143.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-23

**Build:** 20260313 nightly ✅ 10m 24s · 20260424 nightly ✅ 15m 26s — warnings in build log: 18
**Changed:** `claude_code` 2.1.308 → 2.1.309 · `ollama` 0.40.8 → 0.40.9 · `opencode` 1.19.3 → 1.19.4 · `vscode` 1.143.0 → 1.143.1
**Known issues (for the versions in this build):**
- `claude_code` 2.1.309 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.40.9 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.9) — none listed in release notes
- `opencode` 1.19.4 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.19.4) — none listed in release notes
- `vscode` 1.143.1 — [release notes](https://code.visualstudio.com/updates/v1_143) — see VS Code release notes

<details>
<summary>Full component list (2026-10-23)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 156.0.8078.47 | nightly tools |
| `chromedriver` | 156.0.8078.47 | nightly tools |
| `claude_code` | 2.1.309 | nightly tools |
| `code_server` | 4.141.0 | nightly tools |
| `ollama` | 0.40.9 | nightly tools |
| `opencode` | 1.19.4 | nightly tools |
| `selenium` | 4.51.0 | nightly tools |
| `uv` | 0.13.5 | nightly tools |
| `vscode` | 1.143.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-22

**Build:** 20260313 nightly ✅ 13m 46s · 20260424 nightly ✅ 11m 0s — warnings in build log: 18
**Changed:** `claude_code` 2.1.306 → 2.1.308 · `ollama` 0.40.7 → 0.40.8 · `uv` 0.13.4 → 0.13.5 · `vscode` 1.142.0 → 1.143.0
**Known issues (for the versions in this build):**
- `claude_code` 2.1.308 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.40.8 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.8) — none listed in release notes
- `uv` 0.13.5 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.13.5) — none listed in release notes
- `vscode` 1.143.0 — [release notes](https://code.visualstudio.com/updates/v1_143) — see VS Code release notes

<details>
<summary>Full component list (2026-10-22)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 156.0.8078.47 | nightly tools |
| `chromedriver` | 156.0.8078.47 | nightly tools |
| `claude_code` | 2.1.308 | nightly tools |
| `code_server` | 4.141.0 | nightly tools |
| `ollama` | 0.40.8 | nightly tools |
| `opencode` | 1.19.3 | nightly tools |
| `selenium` | 4.51.0 | nightly tools |
| `uv` | 0.13.5 | nightly tools |
| `vscode` | 1.143.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-21

**Build:** 20260313 nightly ✅ 7m 38s · 20260424 nightly ✅ 8m 58s — warnings in build log: 14
**Changed:** `chrome` 155.0.8059.84 → 156.0.8078.47 · `chromedriver` 155.0.8059.84 → 156.0.8078.47 · `claude_code` 2.1.304 → 2.1.306 · `ollama` 0.40.6 → 0.40.7 · `uv` 0.13.3 → 0.13.4
**Known issues (for the versions in this build):**
- `chrome` 156.0.8078.47 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 156.0.8078.47 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.306 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.40.7 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.7) — none listed in release notes
- `uv` 0.13.4 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.13.4) — none listed in release notes

<details>
<summary>Full component list (2026-10-21)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 156.0.8078.47 | nightly tools |
| `chromedriver` | 156.0.8078.47 | nightly tools |
| `claude_code` | 2.1.306 | nightly tools |
| `code_server` | 4.141.0 | nightly tools |
| `ollama` | 0.40.7 | nightly tools |
| `opencode` | 1.19.3 | nightly tools |
| `selenium` | 4.51.0 | nightly tools |
| `uv` | 0.13.4 | nightly tools |
| `vscode` | 1.142.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-20

**Build:** 20260313 nightly ✅ 4m 51s · 20260424 nightly ✅ 5m 0s — warnings in build log: 10
**Changed:** `claude_code` 2.1.303 → 2.1.304 · `uv` 0.13.1 → 0.13.3
**Known issues (for the versions in this build):**
- `claude_code` 2.1.304 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `uv` 0.13.3 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.13.3) — none listed in release notes

<details>
<summary>Full component list (2026-10-20)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 155.0.8059.84 | nightly tools |
| `chromedriver` | 155.0.8059.84 | nightly tools |
| `claude_code` | 2.1.304 | nightly tools |
| `code_server` | 4.141.0 | nightly tools |
| `ollama` | 0.40.6 | nightly tools |
| `opencode` | 1.19.3 | nightly tools |
| `selenium` | 4.51.0 | nightly tools |
| `uv` | 0.13.3 | nightly tools |
| `vscode` | 1.142.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-19

**Build:** 20260313 nightly ✅ 4m 47s · 20260424 nightly ✅ 5m 43s — warnings in build log: 10
**Changed:** `claude_code` 2.1.302 → 2.1.303
**Known issues (for the versions in this build):**
- `claude_code` 2.1.303 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)

<details>
<summary>Full component list (2026-10-19)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 155.0.8059.84 | nightly tools |
| `chromedriver` | 155.0.8059.84 | nightly tools |
| `claude_code` | 2.1.303 | nightly tools |
| `code_server` | 4.141.0 | nightly tools |
| `ollama` | 0.40.6 | nightly tools |
| `opencode` | 1.19.3 | nightly tools |
| `selenium` | 4.51.0 | nightly tools |
| `uv` | 0.13.1 | nightly tools |
| `vscode` | 1.142.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-18

**Build:** 20260313 nightly ✅ 7m 44s · 20260424 nightly ✅ 7m 3s — warnings in build log: 14
**Changed:** `ollama` 0.40.5 → 0.40.6
**Known issues (for the versions in this build):**
- `ollama` 0.40.6 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.6) — none listed in release notes

<details>
<summary>Full component list (2026-10-18)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 155.0.8059.84 | nightly tools |
| `chromedriver` | 155.0.8059.84 | nightly tools |
| `claude_code` | 2.1.302 | nightly tools |
| `code_server` | 4.141.0 | nightly tools |
| `ollama` | 0.40.6 | nightly tools |
| `opencode` | 1.19.3 | nightly tools |
| `selenium` | 4.51.0 | nightly tools |
| `uv` | 0.13.1 | nightly tools |
| `vscode` | 1.142.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-17

**Build:** 20260313 nightly ✅ 3m 38s · 20260424 nightly ✅ 4m 54s — warnings in build log: 10
**Changed:** `claude_code` 2.1.301 → 2.1.302 · `opencode` 1.19.2 → 1.19.3
**Known issues (for the versions in this build):**
- `claude_code` 2.1.302 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `opencode` 1.19.3 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.19.3) — none listed in release notes

<details>
<summary>Full component list (2026-10-17)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 155.0.8059.84 | nightly tools |
| `chromedriver` | 155.0.8059.84 | nightly tools |
| `claude_code` | 2.1.302 | nightly tools |
| `code_server` | 4.141.0 | nightly tools |
| `ollama` | 0.40.5 | nightly tools |
| `opencode` | 1.19.3 | nightly tools |
| `selenium` | 4.51.0 | nightly tools |
| `uv` | 0.13.1 | nightly tools |
| `vscode` | 1.142.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-16

**Build:** 20260313 nightly ✅ 10m 8s · 20260424 nightly ✅ 10m 30s — warnings in build log: 14
**Changed:** `chrome` 155.0.8059.79 → 155.0.8059.84 · `chromedriver` 155.0.8059.79 → 155.0.8059.84 · `claude_code` 2.1.300 → 2.1.301 · `ollama` 0.40.4 → 0.40.5 · `opencode` 1.19.0 → 1.19.2
**Known issues (for the versions in this build):**
- `chrome` 155.0.8059.84 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 155.0.8059.84 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.301 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.40.5 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.5) — none listed in release notes
- `opencode` 1.19.2 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.19.2) — none listed in release notes

<details>
<summary>Full component list (2026-10-16)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 155.0.8059.84 | nightly tools |
| `chromedriver` | 155.0.8059.84 | nightly tools |
| `claude_code` | 2.1.301 | nightly tools |
| `code_server` | 4.141.0 | nightly tools |
| `ollama` | 0.40.5 | nightly tools |
| `opencode` | 1.19.2 | nightly tools |
| `selenium` | 4.51.0 | nightly tools |
| `uv` | 0.13.1 | nightly tools |
| `vscode` | 1.142.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-15

**Build:** 20260313 nightly ✅ 11m 30s · 20260424 nightly ✅ 11m 7s — warnings in build log: 18
**Changed:** `claude_code` 2.1.299 → 2.1.300 · `vscode` 1.141.1 → 1.142.0
**Known issues (for the versions in this build):**
- `claude_code` 2.1.300 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `vscode` 1.142.0 — [release notes](https://code.visualstudio.com/updates/v1_142) — see VS Code release notes

<details>
<summary>Full component list (2026-10-15)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 155.0.8059.79 | nightly tools |
| `chromedriver` | 155.0.8059.79 | nightly tools |
| `claude_code` | 2.1.300 | nightly tools |
| `code_server` | 4.141.0 | nightly tools |
| `ollama` | 0.40.4 | nightly tools |
| `opencode` | 1.19.0 | nightly tools |
| `selenium` | 4.51.0 | nightly tools |
| `uv` | 0.13.1 | nightly tools |
| `vscode` | 1.142.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-14

**Build:** 20260313 nightly ✅ 10m 44s · 20260424 nightly ✅ 14m 6s — warnings in build log: 18
**Changed:** `chrome` 155.0.8059.39 → 155.0.8059.79 · `chromedriver` 155.0.8059.39 → 155.0.8059.79 · `claude_code` 2.1.296 → 2.1.299 · `ollama` 0.40.3 → 0.40.4 · `uv` 0.13.0 → 0.13.1 · `vscode` 1.141.0 → 1.141.1
**Known issues (for the versions in this build):**
- `chrome` 155.0.8059.79 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 155.0.8059.79 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.299 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.40.4 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.4) — none listed in release notes
- `uv` 0.13.1 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.13.1) — none listed in release notes
- `vscode` 1.141.1 — [release notes](https://code.visualstudio.com/updates/v1_141) — see VS Code release notes

<details>
<summary>Full component list (2026-10-14)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 155.0.8059.79 | nightly tools |
| `chromedriver` | 155.0.8059.79 | nightly tools |
| `claude_code` | 2.1.299 | nightly tools |
| `code_server` | 4.141.0 | nightly tools |
| `ollama` | 0.40.4 | nightly tools |
| `opencode` | 1.19.0 | nightly tools |
| `selenium` | 4.51.0 | nightly tools |
| `uv` | 0.13.1 | nightly tools |
| `vscode` | 1.141.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-12

**Build:** 20260313 nightly ✅ 7m 58s · 20260424 nightly ✅ 7m 50s — warnings in build log: 14
**Changed:** `ollama` 0.40.2 → 0.40.3
**Known issues (for the versions in this build):**
- `ollama` 0.40.3 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.3) — none listed in release notes

<details>
<summary>Full component list (2026-10-12)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 155.0.8059.39 | nightly tools |
| `chromedriver` | 155.0.8059.39 | nightly tools |
| `claude_code` | 2.1.296 | nightly tools |
| `code_server` | 4.141.0 | nightly tools |
| `ollama` | 0.40.3 | nightly tools |
| `opencode` | 1.19.0 | nightly tools |
| `selenium` | 4.51.0 | nightly tools |
| `uv` | 0.13.0 | nightly tools |
| `vscode` | 1.141.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-11

**Build:** 20260313 nightly ✅ 4m 59s · 20260424 nightly ✅ 4m 50s — warnings in build log: 10
**Changed:** `opencode` 1.18.35 → 1.19.0
**Known issues (for the versions in this build):**
- `opencode` 1.19.0 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.19.0) — none listed in release notes

<details>
<summary>Full component list (2026-10-11)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 155.0.8059.39 | nightly tools |
| `chromedriver` | 155.0.8059.39 | nightly tools |
| `claude_code` | 2.1.296 | nightly tools |
| `code_server` | 4.141.0 | nightly tools |
| `ollama` | 0.40.2 | nightly tools |
| `opencode` | 1.19.0 | nightly tools |
| `selenium` | 4.51.0 | nightly tools |
| `uv` | 0.13.0 | nightly tools |
| `vscode` | 1.141.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-10

**Build:** 20260313 nightly ✅ 13m 4s · 20260424 nightly ✅ 13m 45s — warnings in build log: 78
**Changed:** `claude_code` 2.1.295 → 2.1.296 · `selenium` 4.50.0 → 4.51.0 · `uv` 0.12.24 → 0.13.0
**Known issues (for the versions in this build):**
- `claude_code` 2.1.296 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `selenium` 4.51.0 — [release notes](https://github.com/SeleniumHQ/selenium/releases/tag/selenium-4.51.0) — none listed in release notes
- `uv` 0.13.0 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.13.0) — none listed in release notes

<details>
<summary>Full component list (2026-10-10)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 155.0.8059.39 | nightly tools |
| `chromedriver` | 155.0.8059.39 | nightly tools |
| `claude_code` | 2.1.296 | nightly tools |
| `code_server` | 4.141.0 | nightly tools |
| `ollama` | 0.40.2 | nightly tools |
| `opencode` | 1.18.35 | nightly tools |
| `selenium` | 4.51.0 | nightly tools |
| `uv` | 0.13.0 | nightly tools |
| `vscode` | 1.141.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-09

**Build:** 20260313 nightly ✅ 7m 23s · 20260424 nightly ✅ 11m 30s — warnings in build log: 18
**Changed:** `claude_code` 2.1.293 → 2.1.295 · `code_server` 4.140.0 → 4.141.0 · `ollama` 0.40.1 → 0.40.2 · `uv` 0.12.23 → 0.12.24
**Known issues (for the versions in this build):**
- `claude_code` 2.1.295 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `code_server` 4.141.0 — [release notes](https://github.com/coder/code-server/releases/tag/v4.141.0) — none listed in release notes
- `ollama` 0.40.2 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.2) — none listed in release notes
- `uv` 0.12.24 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.24) — none listed in release notes

<details>
<summary>Full component list (2026-10-09)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 155.0.8059.39 | nightly tools |
| `chromedriver` | 155.0.8059.39 | nightly tools |
| `claude_code` | 2.1.295 | nightly tools |
| `code_server` | 4.141.0 | nightly tools |
| `ollama` | 0.40.2 | nightly tools |
| `opencode` | 1.18.35 | nightly tools |
| `selenium` | 4.50.0 | nightly tools |
| `uv` | 0.12.24 | nightly tools |
| `vscode` | 1.141.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-08

**Build:** 20260313 nightly ✅ 11m 20s · 20260424 nightly ✅ 12m 47s — warnings in build log: 18
**Changed:** `claude_code` 2.1.292 → 2.1.293 · `ollama` 0.40.0 → 0.40.1 · `vscode` 1.140.0 → 1.141.0
**Known issues (for the versions in this build):**
- `claude_code` 2.1.293 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.40.1 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.1) — none listed in release notes
- `vscode` 1.141.0 — [release notes](https://code.visualstudio.com/updates/v1_141) — see VS Code release notes

<details>
<summary>Full component list (2026-10-08)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 155.0.8059.39 | nightly tools |
| `chromedriver` | 155.0.8059.39 | nightly tools |
| `claude_code` | 2.1.293 | nightly tools |
| `code_server` | 4.140.0 | nightly tools |
| `ollama` | 0.40.1 | nightly tools |
| `opencode` | 1.18.35 | nightly tools |
| `selenium` | 4.50.0 | nightly tools |
| `uv` | 0.12.23 | nightly tools |
| `vscode` | 1.141.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-07

**Build:** 20260313 nightly ✅ 8m 52s · 20260424 nightly ✅ 7m 46s — warnings in build log: 14
**Changed:** `chrome` 154.0.8037.92 → 155.0.8059.39 · `chromedriver` 154.0.8037.92 → 155.0.8059.39 · `claude_code` 2.1.291 → 2.1.292 · `ollama` 0.35.1 → 0.40.0 · `opencode` 1.18.34 → 1.18.35
**Known issues (for the versions in this build):**
- `chrome` 155.0.8059.39 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 155.0.8059.39 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.292 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.40.0 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.40.0) — none listed in release notes
- `opencode` 1.18.35 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.35) — none listed in release notes

<details>
<summary>Full component list (2026-10-07)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 155.0.8059.39 | nightly tools |
| `chromedriver` | 155.0.8059.39 | nightly tools |
| `claude_code` | 2.1.292 | nightly tools |
| `code_server` | 4.140.0 | nightly tools |
| `ollama` | 0.40.0 | nightly tools |
| `opencode` | 1.18.35 | nightly tools |
| `selenium` | 4.50.0 | nightly tools |
| `uv` | 0.12.23 | nightly tools |
| `vscode` | 1.140.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-06

**Build:** 20260313 nightly ✅ 4m 16s · 20260424 nightly ✅ 4m 40s — warnings in build log: 10
**Changed:** `claude_code` 2.1.289 → 2.1.291
**Known issues (for the versions in this build):**
- `claude_code` 2.1.291 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)

<details>
<summary>Full component list (2026-10-06)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 154.0.8037.92 | nightly tools |
| `chromedriver` | 154.0.8037.92 | nightly tools |
| `claude_code` | 2.1.291 | nightly tools |
| `code_server` | 4.140.0 | nightly tools |
| `ollama` | 0.35.1 | nightly tools |
| `opencode` | 1.18.34 | nightly tools |
| `selenium` | 4.50.0 | nightly tools |
| `uv` | 0.12.23 | nightly tools |
| `vscode` | 1.140.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-04

**Build:** 20260313 nightly ✅ 4m 13s · 20260424 nightly ✅ 6m 18s — warnings in build log: 10
**Changed:** `claude_code` 2.1.288 → 2.1.289 · `uv` 0.12.22 → 0.12.23
**Known issues (for the versions in this build):**
- `claude_code` 2.1.289 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `uv` 0.12.23 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.23) — none listed in release notes

<details>
<summary>Full component list (2026-10-04)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 154.0.8037.92 | nightly tools |
| `chromedriver` | 154.0.8037.92 | nightly tools |
| `claude_code` | 2.1.289 | nightly tools |
| `code_server` | 4.140.0 | nightly tools |
| `ollama` | 0.35.1 | nightly tools |
| `opencode` | 1.18.34 | nightly tools |
| `selenium` | 4.50.0 | nightly tools |
| `uv` | 0.12.23 | nightly tools |
| `vscode` | 1.140.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-03

**Build:** 20260313 nightly ✅ 6m 55s · 20260424 nightly ✅ 7m 56s — warnings in build log: 14
**Changed:** `claude_code` 2.1.287 → 2.1.288 · `ollama` 0.35.0 → 0.35.1
**Known issues (for the versions in this build):**
- `claude_code` 2.1.288 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.35.1 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.35.1) — none listed in release notes

<details>
<summary>Full component list (2026-10-03)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 154.0.8037.92 | nightly tools |
| `chromedriver` | 154.0.8037.92 | nightly tools |
| `claude_code` | 2.1.288 | nightly tools |
| `code_server` | 4.140.0 | nightly tools |
| `ollama` | 0.35.1 | nightly tools |
| `opencode` | 1.18.34 | nightly tools |
| `selenium` | 4.50.0 | nightly tools |
| `uv` | 0.12.22 | nightly tools |
| `vscode` | 1.140.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-02

**Build:** 20260313 nightly ✅ 8m 27s · 20260424 nightly ✅ 7m 47s — warnings in build log: 18
**Changed:** `claude_code` 2.1.286 → 2.1.287 · `code_server` 4.139.1 → 4.140.0 · `uv` 0.12.21 → 0.12.22
**Known issues (for the versions in this build):**
- `claude_code` 2.1.287 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `code_server` 4.140.0 — [release notes](https://github.com/coder/code-server/releases/tag/v4.140.0) — none listed in release notes
- `uv` 0.12.22 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.22) — none listed in release notes

<details>
<summary>Full component list (2026-10-02)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 154.0.8037.92 | nightly tools |
| `chromedriver` | 154.0.8037.92 | nightly tools |
| `claude_code` | 2.1.287 | nightly tools |
| `code_server` | 4.140.0 | nightly tools |
| `ollama` | 0.35.0 | nightly tools |
| `opencode` | 1.18.34 | nightly tools |
| `selenium` | 4.50.0 | nightly tools |
| `uv` | 0.12.22 | nightly tools |
| `vscode` | 1.140.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-10-01

**Build:** 20260313 nightly ✅ 10m 32s · 20260424 nightly ✅ 11m 26s — warnings in build log: 78
**Changed:** `claude_code` 2.1.285 → 2.1.286 · `opencode` 1.18.33 → 1.18.34 · `selenium` 4.49.0 → 4.50.0 · `vscode` 1.139.1 → 1.140.0
**Known issues (for the versions in this build):**
- `claude_code` 2.1.286 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `opencode` 1.18.34 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.34) — none listed in release notes
- `selenium` 4.50.0 — [release notes](https://github.com/SeleniumHQ/selenium/releases/tag/selenium-4.50.0) — none listed in release notes
- `vscode` 1.140.0 — [release notes](https://code.visualstudio.com/updates/v1_140) — see VS Code release notes

<details>
<summary>Full component list (2026-10-01)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 154.0.8037.92 | nightly tools |
| `chromedriver` | 154.0.8037.92 | nightly tools |
| `claude_code` | 2.1.286 | nightly tools |
| `code_server` | 4.139.1 | nightly tools |
| `ollama` | 0.35.0 | nightly tools |
| `opencode` | 1.18.34 | nightly tools |
| `selenium` | 4.50.0 | nightly tools |
| `uv` | 0.12.21 | nightly tools |
| `vscode` | 1.140.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-09-30

**Build:** 20260313 nightly ✅ 7m 42s · 20260424 nightly ✅ 6m 58s — warnings in build log: 14
**Changed:** `chrome` 154.0.8037.57 → 154.0.8037.92 · `chromedriver` 154.0.8037.57 → 154.0.8037.92 · `claude_code` 2.1.284 → 2.1.285 · `ollama` 0.34.4 → 0.35.0 · `uv` 0.12.20 → 0.12.21
**Known issues (for the versions in this build):**
- `chrome` 154.0.8037.92 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 154.0.8037.92 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.285 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.35.0 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.35.0) — none listed in release notes
- `uv` 0.12.21 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.21) — none listed in release notes

<details>
<summary>Full component list (2026-09-30)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 154.0.8037.92 | nightly tools |
| `chromedriver` | 154.0.8037.92 | nightly tools |
| `claude_code` | 2.1.285 | nightly tools |
| `code_server` | 4.139.1 | nightly tools |
| `ollama` | 0.35.0 | nightly tools |
| `opencode` | 1.18.33 | nightly tools |
| `selenium` | 4.49.0 | nightly tools |
| `uv` | 0.12.21 | nightly tools |
| `vscode` | 1.139.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-09-29

**Build:** 20260313 nightly ✅ 3m 33s · 20260424 nightly ✅ 4m 26s — warnings in build log: 10
**Changed:** `claude_code` 2.1.283 → 2.1.284 · `uv` 0.12.19 → 0.12.20
**Known issues (for the versions in this build):**
- `claude_code` 2.1.284 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `uv` 0.12.20 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.20) — none listed in release notes

<details>
<summary>Full component list (2026-09-29)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 154.0.8037.57 | nightly tools |
| `chromedriver` | 154.0.8037.57 | nightly tools |
| `claude_code` | 2.1.284 | nightly tools |
| `code_server` | 4.139.1 | nightly tools |
| `ollama` | 0.34.4 | nightly tools |
| `opencode` | 1.18.33 | nightly tools |
| `selenium` | 4.49.0 | nightly tools |
| `uv` | 0.12.20 | nightly tools |
| `vscode` | 1.139.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-09-28

**Build:** 20260313 nightly ✅ 7m 33s · 20260424 nightly ✅ 5m 32s — warnings in build log: 14
**Changed:** `opencode` 1.18.32 → 1.18.33
**Known issues (for the versions in this build):**
- `opencode` 1.18.33 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.33) — none listed in release notes

<details>
<summary>Full component list (2026-09-28)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 154.0.8037.57 | nightly tools |
| `chromedriver` | 154.0.8037.57 | nightly tools |
| `claude_code` | 2.1.283 | nightly tools |
| `code_server` | 4.139.1 | nightly tools |
| `ollama` | 0.34.4 | nightly tools |
| `opencode` | 1.18.33 | nightly tools |
| `selenium` | 4.49.0 | nightly tools |
| `uv` | 0.12.19 | nightly tools |
| `vscode` | 1.139.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-09-26

**Build:** 20260313 nightly ✅ 11m 32s · 20260424 nightly ✅ 13m 1s — warnings in build log: 18
**Changed:** `claude_code` 2.1.281 → 2.1.283 · `code_server` 4.138.0 → 4.139.1 · `uv` 0.12.18 → 0.12.19 · `vscode` 1.139.0 → 1.139.1
**Known issues (for the versions in this build):**
- `claude_code` 2.1.283 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `code_server` 4.139.1 — [release notes](https://github.com/coder/code-server/releases/tag/v4.139.1) — none listed in release notes
- `uv` 0.12.19 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.19) — none listed in release notes
- `vscode` 1.139.1 — [release notes](https://code.visualstudio.com/updates/v1_139) — see VS Code release notes

<details>
<summary>Full component list (2026-09-26)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 154.0.8037.57 | nightly tools |
| `chromedriver` | 154.0.8037.57 | nightly tools |
| `claude_code` | 2.1.283 | nightly tools |
| `code_server` | 4.139.1 | nightly tools |
| `ollama` | 0.34.4 | nightly tools |
| `opencode` | 1.18.32 | nightly tools |
| `selenium` | 4.49.0 | nightly tools |
| `uv` | 0.12.19 | nightly tools |
| `vscode` | 1.139.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-09-24

**Build:** 20260313 nightly ✅ 9m 55s · 20260424 nightly ✅ 12m 2s — warnings in build log: 18
**Changed:** `claude_code` 2.1.280 → 2.1.281 · `ollama` 0.34.3 → 0.34.4 · `vscode` 1.138.0 → 1.139.0
**Known issues (for the versions in this build):**
- `claude_code` 2.1.281 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.34.4 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.34.4) — none listed in release notes
- `vscode` 1.139.0 — [release notes](https://code.visualstudio.com/updates/v1_139) — see VS Code release notes

<details>
<summary>Full component list (2026-09-24)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 154.0.8037.57 | nightly tools |
| `chromedriver` | 154.0.8037.57 | nightly tools |
| `claude_code` | 2.1.281 | nightly tools |
| `code_server` | 4.138.0 | nightly tools |
| `ollama` | 0.34.4 | nightly tools |
| `opencode` | 1.18.32 | nightly tools |
| `selenium` | 4.49.0 | nightly tools |
| `uv` | 0.12.18 | nightly tools |
| `vscode` | 1.139.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-09-23

**Build:** 20260313 nightly ✅ 6m 52s · 20260424 nightly ✅ 7m 37s — warnings in build log: 14
**Changed:** `chrome` 153.0.8010.52 → 154.0.8037.57 · `chromedriver` 153.0.8010.52 → 154.0.8037.57 · `claude_code` 2.1.278 → 2.1.280 · `ollama` 0.34.2 → 0.34.3 · `uv` 0.12.17 → 0.12.18
**Known issues (for the versions in this build):**
- `chrome` 154.0.8037.57 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 154.0.8037.57 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.280 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.34.3 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.34.3) — none listed in release notes
- `uv` 0.12.18 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.18) — none listed in release notes

<details>
<summary>Full component list (2026-09-23)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 154.0.8037.57 | nightly tools |
| `chromedriver` | 154.0.8037.57 | nightly tools |
| `claude_code` | 2.1.280 | nightly tools |
| `code_server` | 4.138.0 | nightly tools |
| `ollama` | 0.34.3 | nightly tools |
| `opencode` | 1.18.32 | nightly tools |
| `selenium` | 4.49.0 | nightly tools |
| `uv` | 0.12.18 | nightly tools |
| `vscode` | 1.138.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-09-22

**Build:** 20260313 nightly ✅ 4m 36s · 20260424 nightly ✅ 5m 18s — warnings in build log: 10
**Changed:** `opencode` 1.18.31 → 1.18.32
**Known issues (for the versions in this build):**
- `opencode` 1.18.32 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.32) — none listed in release notes

<details>
<summary>Full component list (2026-09-22)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 153.0.8010.52 | nightly tools |
| `chromedriver` | 153.0.8010.52 | nightly tools |
| `claude_code` | 2.1.278 | nightly tools |
| `code_server` | 4.138.0 | nightly tools |
| `ollama` | 0.34.2 | nightly tools |
| `opencode` | 1.18.32 | nightly tools |
| `selenium` | 4.49.0 | nightly tools |
| `uv` | 0.12.17 | nightly tools |
| `vscode` | 1.138.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-09-20

**Build:** 20260313 nightly ✅ 8m 19s · 20260424 nightly ✅ 8m 57s — warnings in build log: 18
**Changed:** `code_server` 4.137.0 → 4.138.0
**Known issues (for the versions in this build):**
- `code_server` 4.138.0 — [release notes](https://github.com/coder/code-server/releases/tag/v4.138.0) — none listed in release notes

<details>
<summary>Full component list (2026-09-20)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 153.0.8010.52 | nightly tools |
| `chromedriver` | 153.0.8010.52 | nightly tools |
| `claude_code` | 2.1.278 | nightly tools |
| `code_server` | 4.138.0 | nightly tools |
| `ollama` | 0.34.2 | nightly tools |
| `opencode` | 1.18.31 | nightly tools |
| `selenium` | 4.49.0 | nightly tools |
| `uv` | 0.12.17 | nightly tools |
| `vscode` | 1.138.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-09-19

**Build:** 20260313 nightly ✅ 4m 22s · 20260424 nightly ✅ 4m 15s — warnings in build log: 10
**Changed:** `claude_code` 2.1.276 → 2.1.278 · `uv` 0.12.16 → 0.12.17
**Known issues (for the versions in this build):**
- `claude_code` 2.1.278 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `uv` 0.12.17 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.17) — none listed in release notes

<details>
<summary>Full component list (2026-09-19)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 153.0.8010.52 | nightly tools |
| `chromedriver` | 153.0.8010.52 | nightly tools |
| `claude_code` | 2.1.278 | nightly tools |
| `code_server` | 4.137.0 | nightly tools |
| `ollama` | 0.34.2 | nightly tools |
| `opencode` | 1.18.31 | nightly tools |
| `selenium` | 4.49.0 | nightly tools |
| `uv` | 0.12.17 | nightly tools |
| `vscode` | 1.138.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-09-18

**Build:** 20260313 nightly ✅ 6m 7s · 20260424 nightly ✅ 7m 32s — warnings in build log: 14
**Changed:** `chrome` 153.0.8010.47 → 153.0.8010.52 · `chromedriver` 153.0.8010.47 → 153.0.8010.52 · `claude_code` 2.1.274 → 2.1.276 · `ollama` 0.34.1 → 0.34.2 · `uv` 0.12.15 → 0.12.16
**Known issues (for the versions in this build):**
- `chrome` 153.0.8010.52 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 153.0.8010.52 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.276 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.34.2 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.34.2) — none listed in release notes
- `uv` 0.12.16 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.16) — none listed in release notes

<details>
<summary>Full component list (2026-09-18)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 153.0.8010.52 | nightly tools |
| `chromedriver` | 153.0.8010.52 | nightly tools |
| `claude_code` | 2.1.276 | nightly tools |
| `code_server` | 4.137.0 | nightly tools |
| `ollama` | 0.34.2 | nightly tools |
| `opencode` | 1.18.31 | nightly tools |
| `selenium` | 4.49.0 | nightly tools |
| `uv` | 0.12.16 | nightly tools |
| `vscode` | 1.138.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-09-17

**Build:** 20260313 nightly ✅ 9m 48s · 20260424 nightly ✅ 10m 43s — warnings in build log: 18
**Changed:** `claude_code` 2.1.273 → 2.1.274 · `vscode` 1.137.0 → 1.138.0
**Known issues (for the versions in this build):**
- `claude_code` 2.1.274 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `vscode` 1.138.0 — [release notes](https://code.visualstudio.com/updates/v1_138) — see VS Code release notes

<details>
<summary>Full component list (2026-09-17)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 153.0.8010.47 | nightly tools |
| `chromedriver` | 153.0.8010.47 | nightly tools |
| `claude_code` | 2.1.274 | nightly tools |
| `code_server` | 4.137.0 | nightly tools |
| `ollama` | 0.34.1 | nightly tools |
| `opencode` | 1.18.31 | nightly tools |
| `selenium` | 4.49.0 | nightly tools |
| `uv` | 0.12.15 | nightly tools |
| `vscode` | 1.138.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-09-16

**Build:** 20260313 nightly ✅ 8m 29s · 20260424 nightly ✅ 6m 50s — warnings in build log: 14
**Changed:** `chrome` 153.0.8010.36 → 153.0.8010.47 · `chromedriver` 153.0.8010.36 → 153.0.8010.47 · `claude_code` 2.1.272 → 2.1.273 · `ollama` 0.34.0 → 0.34.1 · `uv` 0.12.14 → 0.12.15
**Known issues (for the versions in this build):**
- `chrome` 153.0.8010.47 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 153.0.8010.47 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.273 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.34.1 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.34.1) — none listed in release notes
- `uv` 0.12.15 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.15) — none listed in release notes

<details>
<summary>Full component list (2026-09-16)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 153.0.8010.47 | nightly tools |
| `chromedriver` | 153.0.8010.47 | nightly tools |
| `claude_code` | 2.1.273 | nightly tools |
| `code_server` | 4.137.0 | nightly tools |
| `ollama` | 0.34.1 | nightly tools |
| `opencode` | 1.18.31 | nightly tools |
| `selenium` | 4.49.0 | nightly tools |
| `uv` | 0.12.15 | nightly tools |
| `vscode` | 1.137.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-09-15

**Build:** 20260313 nightly ✅ 4m 25s · 20260424 nightly ✅ 5m 34s — warnings in build log: 10
**Changed:** `claude_code` 2.1.270 → 2.1.272 · `opencode` 1.18.30 → 1.18.31 · `uv` 0.12.13 → 0.12.14
**Known issues (for the versions in this build):**
- `claude_code` 2.1.272 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `opencode` 1.18.31 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.31) — none listed in release notes
- `uv` 0.12.14 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.14) — none listed in release notes

<details>
<summary>Full component list (2026-09-15)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 153.0.8010.36 | nightly tools |
| `chromedriver` | 153.0.8010.36 | nightly tools |
| `claude_code` | 2.1.272 | nightly tools |
| `code_server` | 4.137.0 | nightly tools |
| `ollama` | 0.34.0 | nightly tools |
| `opencode` | 1.18.31 | nightly tools |
| `selenium` | 4.49.0 | nightly tools |
| `uv` | 0.12.14 | nightly tools |
| `vscode` | 1.137.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-09-13

**Build:** 20260313 nightly ✅ 5m 33s · 20260424 nightly ✅ 3m 50s — warnings in build log: 10
**Changed:** `claude_code` 2.1.269 → 2.1.270
**Known issues (for the versions in this build):**
- `claude_code` 2.1.270 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)

<details>
<summary>Full component list (2026-09-13)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 153.0.8010.36 | nightly tools |
| `chromedriver` | 153.0.8010.36 | nightly tools |
| `claude_code` | 2.1.270 | nightly tools |
| `code_server` | 4.137.0 | nightly tools |
| `ollama` | 0.34.0 | nightly tools |
| `opencode` | 1.18.30 | nightly tools |
| `selenium` | 4.49.0 | nightly tools |
| `uv` | 0.12.13 | nightly tools |
| `vscode` | 1.137.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-09-12

**Build:** 20260313 nightly ✅ 4m 15s · 20260424 nightly ✅ 3m 59s — warnings in build log: 10
**Changed:** `claude_code` 2.1.268 → 2.1.269
**Known issues (for the versions in this build):**
- `claude_code` 2.1.269 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)

<details>
<summary>Full component list (2026-09-12)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 153.0.8010.36 | nightly tools |
| `chromedriver` | 153.0.8010.36 | nightly tools |
| `claude_code` | 2.1.269 | nightly tools |
| `code_server` | 4.137.0 | nightly tools |
| `ollama` | 0.34.0 | nightly tools |
| `opencode` | 1.18.30 | nightly tools |
| `selenium` | 4.49.0 | nightly tools |
| `uv` | 0.12.13 | nightly tools |
| `vscode` | 1.137.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-09-11

**Build:** 20260313 nightly ✅ 7m 42s · 20260424 nightly ✅ 8m 2s — warnings in build log: 18
**Changed:** `claude_code` 2.1.267 → 2.1.268 · `code_server` 4.136.2 → 4.137.0 · `ollama` 0.33.3 → 0.34.0 · `uv` 0.12.12 → 0.12.13
**Known issues (for the versions in this build):**
- `claude_code` 2.1.268 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `code_server` 4.137.0 — [release notes](https://github.com/coder/code-server/releases/tag/v4.137.0) — none listed in release notes
- `ollama` 0.34.0 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.34.0) — none listed in release notes
- `uv` 0.12.13 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.13) — none listed in release notes

<details>
<summary>Full component list (2026-09-11)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 153.0.8010.36 | nightly tools |
| `chromedriver` | 153.0.8010.36 | nightly tools |
| `claude_code` | 2.1.268 | nightly tools |
| `code_server` | 4.137.0 | nightly tools |
| `ollama` | 0.34.0 | nightly tools |
| `opencode` | 1.18.30 | nightly tools |
| `selenium` | 4.49.0 | nightly tools |
| `uv` | 0.12.13 | nightly tools |
| `vscode` | 1.137.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-09-10

**Build:** 20260313 nightly ✅ 9m 46s · 20260424 nightly ✅ 10m 37s — warnings in build log: 78
**Changed:** `claude_code` 2.1.266 → 2.1.267 · `selenium` 4.48.0 → 4.49.0 · `uv` 0.12.11 → 0.12.12 · `vscode` 1.136.2 → 1.137.0
**Known issues (for the versions in this build):**
- `claude_code` 2.1.267 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `selenium` 4.49.0 — [release notes](https://github.com/SeleniumHQ/selenium/releases/tag/selenium-4.49.0) — none listed in release notes
- `uv` 0.12.12 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.12) — none listed in release notes
- `vscode` 1.137.0 — [release notes](https://code.visualstudio.com/updates/v1_137) — see VS Code release notes

<details>
<summary>Full component list (2026-09-10)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 153.0.8010.36 | nightly tools |
| `chromedriver` | 153.0.8010.36 | nightly tools |
| `claude_code` | 2.1.267 | nightly tools |
| `code_server` | 4.136.2 | nightly tools |
| `ollama` | 0.33.3 | nightly tools |
| `opencode` | 1.18.30 | nightly tools |
| `selenium` | 4.49.0 | nightly tools |
| `uv` | 0.12.12 | nightly tools |
| `vscode` | 1.137.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-09-09

**Build:** 20260313 nightly ✅ 9m 22s · 20260424 nightly ✅ 10m 35s — warnings in build log: 18
**Changed:** `chrome` 152.0.7977.82 → 153.0.8010.36 · `chromedriver` 152.0.7977.82 → 153.0.8010.36 · `claude_code` 2.1.263 → 2.1.266 · `code_server` 4.135.0 → 4.136.2 · `opencode` 1.18.29 → 1.18.30 · `uv` 0.12.10 → 0.12.11 · `vscode` 1.136.1 → 1.136.2
**Known issues (for the versions in this build):**
- `chrome` 153.0.8010.36 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 153.0.8010.36 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.266 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `code_server` 4.136.2 — [release notes](https://github.com/coder/code-server/releases/tag/v4.136.2) — none listed in release notes
- `opencode` 1.18.30 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.30) — none listed in release notes
- `uv` 0.12.11 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.11) — none listed in release notes
- `vscode` 1.136.2 — [release notes](https://code.visualstudio.com/updates/v1_136) — see VS Code release notes

<details>
<summary>Full component list (2026-09-09)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 153.0.8010.36 | nightly tools |
| `chromedriver` | 153.0.8010.36 | nightly tools |
| `claude_code` | 2.1.266 | nightly tools |
| `code_server` | 4.136.2 | nightly tools |
| `ollama` | 0.33.3 | nightly tools |
| `opencode` | 1.18.30 | nightly tools |
| `selenium` | 4.48.0 | nightly tools |
| `uv` | 0.12.11 | nightly tools |
| `vscode` | 1.136.2 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-09-06

**Build:** 20260313 nightly ✅ 3m 44s · 20260424 nightly ✅ 4m 55s — warnings in build log: 10
**Changed:** `claude_code` 2.1.261 → 2.1.263
**Known issues (for the versions in this build):**
- `claude_code` 2.1.263 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)

<details>
<summary>Full component list (2026-09-06)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 152.0.7977.82 | nightly tools |
| `chromedriver` | 152.0.7977.82 | nightly tools |
| `claude_code` | 2.1.263 | nightly tools |
| `code_server` | 4.135.0 | nightly tools |
| `ollama` | 0.33.3 | nightly tools |
| `opencode` | 1.18.29 | nightly tools |
| `selenium` | 4.48.0 | nightly tools |
| `uv` | 0.12.10 | nightly tools |
| `vscode` | 1.136.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-09-05

**Build:** 20260313 nightly ✅ 3m 48s · 20260424 nightly ✅ 5m 26s — warnings in build log: 10
**Changed:** `claude_code` 2.1.260 → 2.1.261 · `opencode` 1.18.27 → 1.18.29 · `uv` 0.12.9 → 0.12.10
**Known issues (for the versions in this build):**
- `claude_code` 2.1.261 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `opencode` 1.18.29 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.29) — none listed in release notes
- `uv` 0.12.10 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.10) — none listed in release notes

<details>
<summary>Full component list (2026-09-05)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 152.0.7977.82 | nightly tools |
| `chromedriver` | 152.0.7977.82 | nightly tools |
| `claude_code` | 2.1.261 | nightly tools |
| `code_server` | 4.135.0 | nightly tools |
| `ollama` | 0.33.3 | nightly tools |
| `opencode` | 1.18.29 | nightly tools |
| `selenium` | 4.48.0 | nightly tools |
| `uv` | 0.12.10 | nightly tools |
| `vscode` | 1.136.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-09-04

**Build:** 20260313 nightly ✅ 10m 45s · 20260424 nightly ✅ 9m 24s — warnings in build log: 18
**Changed:** `chrome` 152.0.7977.75 → 152.0.7977.82 · `chromedriver` 152.0.7977.75 → 152.0.7977.82 · `claude_code` 2.1.259 → 2.1.260 · `ollama` 0.33.2 → 0.33.3 · `vscode` 1.136.0 → 1.136.1
**Known issues (for the versions in this build):**
- `chrome` 152.0.7977.82 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 152.0.7977.82 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.260 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.33.3 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.33.3) — none listed in release notes
- `vscode` 1.136.1 — [release notes](https://code.visualstudio.com/updates/v1_136) — see VS Code release notes

<details>
<summary>Full component list (2026-09-04)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 152.0.7977.82 | nightly tools |
| `chromedriver` | 152.0.7977.82 | nightly tools |
| `claude_code` | 2.1.260 | nightly tools |
| `code_server` | 4.135.0 | nightly tools |
| `ollama` | 0.33.3 | nightly tools |
| `opencode` | 1.18.27 | nightly tools |
| `selenium` | 4.48.0 | nightly tools |
| `uv` | 0.12.9 | nightly tools |
| `vscode` | 1.136.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-09-03

**Build:** 20260313 nightly ✅ 10m 40s · 20260424 nightly ✅ 10m 51s — warnings in build log: 18
**Changed:** `claude_code` 2.1.258 → 2.1.259 · `opencode` 1.18.26 → 1.18.27 · `vscode` 1.135.0 → 1.136.0
**Known issues (for the versions in this build):**
- `claude_code` 2.1.259 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `opencode` 1.18.27 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.27) — none listed in release notes
- `vscode` 1.136.0 — [release notes](https://code.visualstudio.com/updates/v1_136) — see VS Code release notes

<details>
<summary>Full component list (2026-09-03)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 152.0.7977.75 | nightly tools |
| `chromedriver` | 152.0.7977.75 | nightly tools |
| `claude_code` | 2.1.259 | nightly tools |
| `code_server` | 4.135.0 | nightly tools |
| `ollama` | 0.33.2 | nightly tools |
| `opencode` | 1.18.27 | nightly tools |
| `selenium` | 4.48.0 | nightly tools |
| `uv` | 0.12.9 | nightly tools |
| `vscode` | 1.136.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-09-02

**Build:** 20260313 nightly ✅ 7m 31s · 20260424 nightly ✅ 6m 58s — warnings in build log: 14
**Changed:** `chrome` 152.0.7977.64 → 152.0.7977.75 · `chromedriver` 152.0.7977.64 → 152.0.7977.75 · `claude_code` 2.1.252 → 2.1.258 · `opencode` 1.18.25 → 1.18.26 · `uv` 0.12.8 → 0.12.9
**Known issues (for the versions in this build):**
- `chrome` 152.0.7977.75 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 152.0.7977.75 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.258 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `opencode` 1.18.26 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.26) — none listed in release notes
- `uv` 0.12.9 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.9) — none listed in release notes

<details>
<summary>Full component list (2026-09-02)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 152.0.7977.75 | nightly tools |
| `chromedriver` | 152.0.7977.75 | nightly tools |
| `claude_code` | 2.1.258 | nightly tools |
| `code_server` | 4.135.0 | nightly tools |
| `ollama` | 0.33.2 | nightly tools |
| `opencode` | 1.18.26 | nightly tools |
| `selenium` | 4.48.0 | nightly tools |
| `uv` | 0.12.9 | nightly tools |
| `vscode` | 1.135.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-09-01

**Build:** 20260313 nightly ✅ 3m 48s · 20260424 nightly ✅ 4m 8s — warnings in build log: 10
**Changed:** `claude_code` 2.1.251 → 2.1.252 · `uv` 0.12.7 → 0.12.8
**Known issues (for the versions in this build):**
- `claude_code` 2.1.252 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `uv` 0.12.8 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.8) — none listed in release notes

<details>
<summary>Full component list (2026-09-01)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 152.0.7977.64 | nightly tools |
| `chromedriver` | 152.0.7977.64 | nightly tools |
| `claude_code` | 2.1.252 | nightly tools |
| `code_server` | 4.135.0 | nightly tools |
| `ollama` | 0.33.2 | nightly tools |
| `opencode` | 1.18.25 | nightly tools |
| `selenium` | 4.48.0 | nightly tools |
| `uv` | 0.12.8 | nightly tools |
| `vscode` | 1.135.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-08-29

**Build:** 20260313 nightly ✅ 6m 40s · 20260424 nightly ✅ 6m 21s — warnings in build log: 14
**Changed:** `claude_code` 2.1.250 → 2.1.251 · `ollama` 0.33.1 → 0.33.2
**Known issues (for the versions in this build):**
- `claude_code` 2.1.251 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.33.2 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.33.2) — none listed in release notes

<details>
<summary>Full component list (2026-08-29)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 152.0.7977.64 | nightly tools |
| `chromedriver` | 152.0.7977.64 | nightly tools |
| `claude_code` | 2.1.251 | nightly tools |
| `code_server` | 4.135.0 | nightly tools |
| `ollama` | 0.33.2 | nightly tools |
| `opencode` | 1.18.25 | nightly tools |
| `selenium` | 4.48.0 | nightly tools |
| `uv` | 0.12.7 | nightly tools |
| `vscode` | 1.135.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-08-28

**Build:** 20260313 nightly ✅ 11m 21s · 20260424 nightly ✅ 12m 5s — warnings in build log: 78
**Changed:** `claude_code` 2.1.247 → 2.1.250 · `code_server` 4.134.0 → 4.135.0 · `opencode` 1.18.23 → 1.18.25 · `selenium` 4.47.0 → 4.48.0 · `uv` 0.12.6 → 0.12.7
**Known issues (for the versions in this build):**
- `claude_code` 2.1.250 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `code_server` 4.135.0 — [release notes](https://github.com/coder/code-server/releases/tag/v4.135.0) — none listed in release notes
- `opencode` 1.18.25 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.25) — none listed in release notes
- `selenium` 4.48.0 — [release notes](https://github.com/SeleniumHQ/selenium/releases/tag/selenium-4.48.0) — none listed in release notes
- `uv` 0.12.7 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.7) — none listed in release notes

<details>
<summary>Full component list (2026-08-28)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 152.0.7977.64 | nightly tools |
| `chromedriver` | 152.0.7977.64 | nightly tools |
| `claude_code` | 2.1.250 | nightly tools |
| `code_server` | 4.135.0 | nightly tools |
| `ollama` | 0.33.1 | nightly tools |
| `opencode` | 1.18.25 | nightly tools |
| `selenium` | 4.48.0 | nightly tools |
| `uv` | 0.12.7 | nightly tools |
| `vscode` | 1.135.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-08-27

**Build:** 20260313 nightly ✅ 10m 11s · 20260424 nightly ✅ 11m 37s — warnings in build log: 18
**Changed:** `claude_code` 2.1.246 → 2.1.247 · `ollama` 0.33.0 → 0.33.1 · `vscode` 1.134.0 → 1.135.0
**Known issues (for the versions in this build):**
- `claude_code` 2.1.247 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.33.1 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.33.1) — none listed in release notes
- `vscode` 1.135.0 — [release notes](https://code.visualstudio.com/updates/v1_135) — see VS Code release notes

<details>
<summary>Full component list (2026-08-27)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 152.0.7977.64 | nightly tools |
| `chromedriver` | 152.0.7977.64 | nightly tools |
| `claude_code` | 2.1.247 | nightly tools |
| `code_server` | 4.134.0 | nightly tools |
| `ollama` | 0.33.1 | nightly tools |
| `opencode` | 1.18.23 | nightly tools |
| `selenium` | 4.47.0 | nightly tools |
| `uv` | 0.12.6 | nightly tools |
| `vscode` | 1.135.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-08-26

**Build:** 20260313 nightly ✅ 6m 7s · 20260424 nightly ✅ 6m 5s — warnings in build log: 10
**Changed:** `chrome` 152.0.7977.54 → 152.0.7977.64 · `chromedriver` 152.0.7977.54 → 152.0.7977.64 · `claude_code` 2.1.245 → 2.1.246 · `ollama` 0.32.15 → 0.33.0 · `opencode` 1.18.22 → 1.18.23 · `uv` 0.12.5 → 0.12.6
**Known issues (for the versions in this build):**
- `chrome` 152.0.7977.64 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 152.0.7977.64 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.246 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.33.0 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.33.0) — none listed in release notes
- `opencode` 1.18.23 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.23) — none listed in release notes
- `uv` 0.12.6 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.6) — none listed in release notes

<details>
<summary>Full component list (2026-08-26)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 152.0.7977.64 | nightly tools |
| `chromedriver` | 152.0.7977.64 | nightly tools |
| `claude_code` | 2.1.246 | nightly tools |
| `code_server` | 4.134.0 | nightly tools |
| `ollama` | 0.33.0 | nightly tools |
| `opencode` | 1.18.23 | nightly tools |
| `selenium` | 4.47.0 | nightly tools |
| `uv` | 0.12.6 | nightly tools |
| `vscode` | 1.134.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-08-25

**Build:** 20260313 nightly ✅ 9m 25s · 20260424 nightly ✅ 7m 56s — warnings in build log: 18
**Changed:** `claude_code` 2.1.241 → 2.1.245 · `code_server` 4.133.0 → 4.134.0 · `opencode` 1.18.21 → 1.18.22
**Known issues (for the versions in this build):**
- `claude_code` 2.1.245 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `code_server` 4.134.0 — [release notes](https://github.com/coder/code-server/releases/tag/v4.134.0) — none listed in release notes
- `opencode` 1.18.22 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.22) — none listed in release notes

<details>
<summary>Full component list (2026-08-25)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 152.0.7977.54 | nightly tools |
| `chromedriver` | 152.0.7977.54 | nightly tools |
| `claude_code` | 2.1.245 | nightly tools |
| `code_server` | 4.134.0 | nightly tools |
| `ollama` | 0.32.15 | nightly tools |
| `opencode` | 1.18.22 | nightly tools |
| `selenium` | 4.47.0 | nightly tools |
| `uv` | 0.12.5 | nightly tools |
| `vscode` | 1.134.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-08-23

**Build:** 20260313 nightly ✅ 4m 46s · 20260424 nightly ✅ 4m 30s — warnings in build log: 10
**Changed:** `claude_code` 2.1.239 → 2.1.241
**Known issues (for the versions in this build):**
- `claude_code` 2.1.241 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)

<details>
<summary>Full component list (2026-08-23)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 152.0.7977.54 | nightly tools |
| `chromedriver` | 152.0.7977.54 | nightly tools |
| `claude_code` | 2.1.241 | nightly tools |
| `code_server` | 4.133.0 | nightly tools |
| `ollama` | 0.32.15 | nightly tools |
| `opencode` | 1.18.21 | nightly tools |
| `selenium` | 4.47.0 | nightly tools |
| `uv` | 0.12.5 | nightly tools |
| `vscode` | 1.134.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-08-22

**Build:** 20260313 nightly ✅ 5m 15s · 20260424 nightly ✅ 5m 21s — warnings in build log: 10
**Changed:** `claude_code` 2.1.238 → 2.1.239 · `opencode` 1.18.19 → 1.18.21
**Known issues (for the versions in this build):**
- `claude_code` 2.1.239 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `opencode` 1.18.21 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.21) — none listed in release notes

<details>
<summary>Full component list (2026-08-22)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 152.0.7977.54 | nightly tools |
| `chromedriver` | 152.0.7977.54 | nightly tools |
| `claude_code` | 2.1.239 | nightly tools |
| `code_server` | 4.133.0 | nightly tools |
| `ollama` | 0.32.15 | nightly tools |
| `opencode` | 1.18.21 | nightly tools |
| `selenium` | 4.47.0 | nightly tools |
| `uv` | 0.12.5 | nightly tools |
| `vscode` | 1.134.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-08-21

**Build:** 20260313 nightly ✅ 6m 14s · 20260424 nightly ✅ 6m 14s — warnings in build log: 14
**Changed:** `claude_code` 2.1.237 → 2.1.238 · `ollama` 0.32.14 → 0.32.15 · `opencode` 1.18.18 → 1.18.19
**Known issues (for the versions in this build):**
- `claude_code` 2.1.238 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.32.15 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.32.15) — none listed in release notes
- `opencode` 1.18.19 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.19) — none listed in release notes

<details>
<summary>Full component list (2026-08-21)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 152.0.7977.54 | nightly tools |
| `chromedriver` | 152.0.7977.54 | nightly tools |
| `claude_code` | 2.1.238 | nightly tools |
| `code_server` | 4.133.0 | nightly tools |
| `ollama` | 0.32.15 | nightly tools |
| `opencode` | 1.18.19 | nightly tools |
| `selenium` | 4.47.0 | nightly tools |
| `uv` | 0.12.5 | nightly tools |
| `vscode` | 1.134.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-08-20

**Build:** 20260313 nightly ✅ 9m 55s · 20260424 nightly ✅ 16m 0s — warnings in build log: 22
**Changed:** `chrome` 152.0.7977.42 → 152.0.7977.54 · `chromedriver` 152.0.7977.42 → 152.0.7977.54 · `claude_code` 2.1.235 → 2.1.237 · `vscode` 1.133.0 → 1.134.0
**Known issues (for the versions in this build):**
- `chrome` 152.0.7977.54 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 152.0.7977.54 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.237 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `vscode` 1.134.0 — [release notes](https://code.visualstudio.com/updates/v1_134) — see VS Code release notes

<details>
<summary>Full component list (2026-08-20)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 152.0.7977.54 | nightly tools |
| `chromedriver` | 152.0.7977.54 | nightly tools |
| `claude_code` | 2.1.237 | nightly tools |
| `code_server` | 4.133.0 | nightly tools |
| `ollama` | 0.32.14 | nightly tools |
| `opencode` | 1.18.18 | nightly tools |
| `selenium` | 4.47.0 | nightly tools |
| `uv` | 0.12.5 | nightly tools |
| `vscode` | 1.134.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-08-19

**Build:** 20260313 nightly ✅ 6m 10s · 20260424 nightly ✅ 5m 39s — warnings in build log: 12
**Changed:** `claude_code` 2.1.234 → 2.1.235
**Known issues (for the versions in this build):**
- `claude_code` 2.1.235 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)

<details>
<summary>Full component list (2026-08-19)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 152.0.7977.42 | nightly tools |
| `chromedriver` | 152.0.7977.42 | nightly tools |
| `claude_code` | 2.1.235 | nightly tools |
| `code_server` | 4.133.0 | nightly tools |
| `ollama` | 0.32.14 | nightly tools |
| `opencode` | 1.18.18 | nightly tools |
| `selenium` | 4.47.0 | nightly tools |
| `uv` | 0.12.5 | nightly tools |
| `vscode` | 1.133.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-08-18

**Build:** 20260313 nightly ✅ 15m 46s · 20260424 nightly ✅ 14m 57s — warnings in build log: 18
**Changed:** `claude_code` 2.1.233 → 2.1.234 · `code_server` 4.132.0 → 4.133.0
**Known issues (for the versions in this build):**
- `claude_code` 2.1.234 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `code_server` 4.133.0 — [release notes](https://github.com/coder/code-server/releases/tag/v4.133.0) — none listed in release notes

<details>
<summary>Full component list (2026-08-18)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 152.0.7977.42 | nightly tools |
| `chromedriver` | 152.0.7977.42 | nightly tools |
| `claude_code` | 2.1.234 | nightly tools |
| `code_server` | 4.133.0 | nightly tools |
| `ollama` | 0.32.14 | nightly tools |
| `opencode` | 1.18.18 | nightly tools |
| `selenium` | 4.47.0 | nightly tools |
| `uv` | 0.12.5 | nightly tools |
| `vscode` | 1.133.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-08-17

**Build:** 20260313 nightly ✅ 7m 51s · 20260424 nightly ✅ 7m 55s — warnings in build log: 14
**Changed:** `ollama` 0.32.13 → 0.32.14
**Known issues (for the versions in this build):**
- `ollama` 0.32.14 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.32.14) — none listed in release notes

<details>
<summary>Full component list (2026-08-17)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 152.0.7977.42 | nightly tools |
| `chromedriver` | 152.0.7977.42 | nightly tools |
| `claude_code` | 2.1.233 | nightly tools |
| `code_server` | 4.132.0 | nightly tools |
| `ollama` | 0.32.14 | nightly tools |
| `opencode` | 1.18.18 | nightly tools |
| `selenium` | 4.47.0 | nightly tools |
| `uv` | 0.12.5 | nightly tools |
| `vscode` | 1.133.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-08-15

**Build:** 20260313 nightly ✅ 7m 46s · 20260424 nightly ✅ 7m 41s — warnings in build log: 14
**Changed:** `claude_code` 2.1.232 → 2.1.233 · `ollama` 0.32.9 → 0.32.13 · `uv` 0.12.4 → 0.12.5
**Known issues (for the versions in this build):**
- `claude_code` 2.1.233 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.32.13 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.32.13) — none listed in release notes
- `uv` 0.12.5 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.5) — none listed in release notes

<details>
<summary>Full component list (2026-08-15)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 152.0.7977.42 | nightly tools |
| `chromedriver` | 152.0.7977.42 | nightly tools |
| `claude_code` | 2.1.233 | nightly tools |
| `code_server` | 4.132.0 | nightly tools |
| `ollama` | 0.32.13 | nightly tools |
| `opencode` | 1.18.18 | nightly tools |
| `selenium` | 4.47.0 | nightly tools |
| `uv` | 0.12.5 | nightly tools |
| `vscode` | 1.133.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-08-14

**Build:** 20260313 nightly ✅ 4m 50s · 20260424 nightly ✅ 4m 45s — warnings in build log: 10
**Changed:** `claude_code` 2.1.229 → 2.1.232 · `uv` 0.12.3 → 0.12.4
**Known issues (for the versions in this build):**
- `claude_code` 2.1.232 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `uv` 0.12.4 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.4) — none listed in release notes

<details>
<summary>Full component list (2026-08-14)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 152.0.7977.42 | nightly tools |
| `chromedriver` | 152.0.7977.42 | nightly tools |
| `claude_code` | 2.1.232 | nightly tools |
| `code_server` | 4.132.0 | nightly tools |
| `ollama` | 0.32.9 | nightly tools |
| `opencode` | 1.18.18 | nightly tools |
| `selenium` | 4.47.0 | nightly tools |
| `uv` | 0.12.4 | nightly tools |
| `vscode` | 1.133.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-08-13

**Build:** 20260313 nightly ✅ 11m 30s · 20260424 nightly ✅ 11m 45s — warnings in build log: 18
**Changed:** `chrome` 151.0.7922.138 → 152.0.7977.42 · `chromedriver` 151.0.7922.138 → 152.0.7977.42 · `claude_code` 2.1.228 → 2.1.229 · `opencode` 1.18.16 → 1.18.18 · `vscode` 1.132.1 → 1.133.0
**Known issues (for the versions in this build):**
- `chrome` 152.0.7977.42 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 152.0.7977.42 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.229 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `opencode` 1.18.18 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.18) — none listed in release notes
- `vscode` 1.133.0 — [release notes](https://code.visualstudio.com/updates/v1_133) — see VS Code release notes

<details>
<summary>Full component list (2026-08-13)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 152.0.7977.42 | nightly tools |
| `chromedriver` | 152.0.7977.42 | nightly tools |
| `claude_code` | 2.1.229 | nightly tools |
| `code_server` | 4.132.0 | nightly tools |
| `ollama` | 0.32.9 | nightly tools |
| `opencode` | 1.18.18 | nightly tools |
| `selenium` | 4.47.0 | nightly tools |
| `uv` | 0.12.3 | nightly tools |
| `vscode` | 1.133.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-08-12

**Build:** 20260313 nightly ✅ 11m 37s · 20260424 nightly ✅ 11m 26s — warnings in build log: 18
**Changed:** `chrome` 151.0.7922.77 → 151.0.7922.138 · `chromedriver` 151.0.7922.77 → 151.0.7922.138 · `claude_code` 2.1.227 → 2.1.228 · `ollama` 0.32.8 → 0.32.9 · `vscode` 1.132.0 → 1.132.1
**Known issues (for the versions in this build):**
- `chrome` 151.0.7922.138 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 151.0.7922.138 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.228 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.32.9 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.32.9) — none listed in release notes
- `vscode` 1.132.1 — [release notes](https://code.visualstudio.com/updates/v1_132) — see VS Code release notes

<details>
<summary>Full component list (2026-08-12)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 151.0.7922.138 | nightly tools |
| `chromedriver` | 151.0.7922.138 | nightly tools |
| `claude_code` | 2.1.228 | nightly tools |
| `code_server` | 4.132.0 | nightly tools |
| `ollama` | 0.32.9 | nightly tools |
| `opencode` | 1.18.16 | nightly tools |
| `selenium` | 4.47.0 | nightly tools |
| `uv` | 0.12.3 | nightly tools |
| `vscode` | 1.132.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-08-11

**Build:** 20260313 nightly ✅ 11m 57s · 20260424 nightly ✅ 12m 36s — warnings in build log: 18
**Changed:** `claude_code` 2.1.226 → 2.1.227 · `code_server` 4.131.0 → 4.132.0 · `ollama` 0.32.6 → 0.32.8 · `opencode` 1.18.15 → 1.18.16 · `selenium` 4.46.0 → 4.47.0
**Known issues (for the versions in this build):**
- `claude_code` 2.1.227 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `code_server` 4.132.0 — [release notes](https://github.com/coder/code-server/releases/tag/v4.132.0) — none listed in release notes
- `ollama` 0.32.8 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.32.8) — none listed in release notes
- `opencode` 1.18.16 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.16) — none listed in release notes
- `selenium` 4.47.0 — [release notes](https://github.com/SeleniumHQ/selenium/releases/tag/selenium-4.47.0) — none listed in release notes

<details>
<summary>Full component list (2026-08-11)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 151.0.7922.77 | nightly tools |
| `chromedriver` | 151.0.7922.77 | nightly tools |
| `claude_code` | 2.1.227 | nightly tools |
| `code_server` | 4.132.0 | nightly tools |
| `ollama` | 0.32.8 | nightly tools |
| `opencode` | 1.18.16 | nightly tools |
| `selenium` | 4.47.0 | nightly tools |
| `uv` | 0.12.3 | nightly tools |
| `vscode` | 1.132.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-08-08

**Build:** 20260313 nightly ✅ 5m 19s · 20260424 nightly ✅ 5m 15s — warnings in build log: 10
**Changed:** `claude_code` 2.1.224 → 2.1.226 · `opencode` 1.18.14 → 1.18.15 · `uv` 0.12.2 → 0.12.3
**Known issues (for the versions in this build):**
- `claude_code` 2.1.226 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `opencode` 1.18.15 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.15) — none listed in release notes
- `uv` 0.12.3 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.3) — none listed in release notes

<details>
<summary>Full component list (2026-08-08)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 151.0.7922.77 | nightly tools |
| `chromedriver` | 151.0.7922.77 | nightly tools |
| `claude_code` | 2.1.226 | nightly tools |
| `code_server` | 4.131.0 | nightly tools |
| `ollama` | 0.32.6 | nightly tools |
| `opencode` | 1.18.15 | nightly tools |
| `selenium` | 4.46.0 | nightly tools |
| `uv` | 0.12.3 | nightly tools |
| `vscode` | 1.132.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-08-07

**Build:** 20260313 nightly ✅ 8m 50s · 20260424 nightly ✅ 8m 28s — warnings in build log: 14
**Changed:** `chrome` 151.0.7922.76 → 151.0.7922.77 · `chromedriver` 151.0.7922.76 → 151.0.7922.77 · `claude_code` 2.1.223 → 2.1.224
**Known issues (for the versions in this build):**
- `chrome` 151.0.7922.77 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 151.0.7922.77 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.224 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)

<details>
<summary>Full component list (2026-08-07)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 151.0.7922.77 | nightly tools |
| `chromedriver` | 151.0.7922.77 | nightly tools |
| `claude_code` | 2.1.224 | nightly tools |
| `code_server` | 4.131.0 | nightly tools |
| `ollama` | 0.32.6 | nightly tools |
| `opencode` | 1.18.14 | nightly tools |
| `selenium` | 4.46.0 | nightly tools |
| `uv` | 0.12.2 | nightly tools |
| `vscode` | 1.132.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-08-06

**Build:** 20260313 nightly ✅ 11m 35s · 20260424 nightly ✅ 11m 25s — warnings in build log: 18
**Changed:** `claude_code` 2.1.222 → 2.1.223 · `ollama` 0.32.5 → 0.32.6 · `opencode` 1.18.13 → 1.18.14 · `uv` 0.12.1 → 0.12.2 · `vscode` 1.131.0 → 1.132.0
**Known issues (for the versions in this build):**
- `claude_code` 2.1.223 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `ollama` 0.32.6 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.32.6) — none listed in release notes
- `opencode` 1.18.14 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.14) — none listed in release notes
- `uv` 0.12.2 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.2) — none listed in release notes
- `vscode` 1.132.0 — [release notes](https://code.visualstudio.com/updates/v1_132) — see VS Code release notes

<details>
<summary>Full component list (2026-08-06)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 151.0.7922.76 | nightly tools |
| `chromedriver` | 151.0.7922.76 | nightly tools |
| `claude_code` | 2.1.223 | nightly tools |
| `code_server` | 4.131.0 | nightly tools |
| `ollama` | 0.32.6 | nightly tools |
| `opencode` | 1.18.14 | nightly tools |
| `selenium` | 4.46.0 | nightly tools |
| `uv` | 0.12.2 | nightly tools |
| `vscode` | 1.132.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-08-05

**Build:** 20260313 nightly ✅ 8m 56s · 20260424 nightly ✅ 8m 51s — warnings in build log: 14
**Changed:** `chrome` 151.0.7922.71 → 151.0.7922.76 · `chromedriver` 151.0.7922.71 → 151.0.7922.76 · `claude_code` 2.1.221 → 2.1.222 · `opencode` 1.18.12 → 1.18.13
**Known issues (for the versions in this build):**
- `chrome` 151.0.7922.76 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 151.0.7922.76 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.222 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `opencode` 1.18.13 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.13) — none listed in release notes

<details>
<summary>Full component list (2026-08-05)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 151.0.7922.76 | nightly tools |
| `chromedriver` | 151.0.7922.76 | nightly tools |
| `claude_code` | 2.1.222 | nightly tools |
| `code_server` | 4.131.0 | nightly tools |
| `ollama` | 0.32.5 | nightly tools |
| `opencode` | 1.18.13 | nightly tools |
| `selenium` | 4.46.0 | nightly tools |
| `uv` | 0.12.1 | nightly tools |
| `vscode` | 1.131.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-08-04

**Build:** 20260313 nightly ✅ 5m 24s · 20260424 nightly ✅ 5m 16s — warnings in build log: 10
**Changed:** `claude_code` 2.1.220 → 2.1.221 · `opencode` 1.18.11 → 1.18.12
**Known issues (for the versions in this build):**
- `claude_code` 2.1.221 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `opencode` 1.18.12 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.12) — none listed in release notes

<details>
<summary>Full component list (2026-08-04)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 151.0.7922.71 | nightly tools |
| `chromedriver` | 151.0.7922.71 | nightly tools |
| `claude_code` | 2.1.221 | nightly tools |
| `code_server` | 4.131.0 | nightly tools |
| `ollama` | 0.32.5 | nightly tools |
| `opencode` | 1.18.12 | nightly tools |
| `selenium` | 4.46.0 | nightly tools |
| `uv` | 0.12.1 | nightly tools |
| `vscode` | 1.131.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-08-02

**Build:** 20260313 nightly ✅ 13m 0s · 20260424 nightly ✅ 12m 56s — warnings in build log: 10
**Changed:** `opencode` 1.18.10 → 1.18.11
**Known issues (for the versions in this build):**
- `opencode` 1.18.11 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.11) — none listed in release notes

<details>
<summary>Full component list (2026-08-02)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 151.0.7922.71 | nightly tools |
| `chromedriver` | 151.0.7922.71 | nightly tools |
| `claude_code` | 2.1.220 | nightly tools |
| `code_server` | 4.131.0 | nightly tools |
| `ollama` | 0.32.5 | nightly tools |
| `opencode` | 1.18.11 | nightly tools |
| `selenium` | 4.46.0 | nightly tools |
| `uv` | 0.12.1 | nightly tools |
| `vscode` | 1.131.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-08-01

**Build:** 20260313 nightly ✅ 5m 10s · 20260424 nightly ✅ 4m 59s — warnings in build log: 10
**Changed:** `uv` 0.12.0 → 0.12.1
**Known issues (for the versions in this build):**
- `uv` 0.12.1 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.1) — none listed in release notes

<details>
<summary>Full component list (2026-08-01)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 151.0.7922.71 | nightly tools |
| `chromedriver` | 151.0.7922.71 | nightly tools |
| `claude_code` | 2.1.220 | nightly tools |
| `code_server` | 4.131.0 | nightly tools |
| `ollama` | 0.32.5 | nightly tools |
| `opencode` | 1.18.10 | nightly tools |
| `selenium` | 4.46.0 | nightly tools |
| `uv` | 0.12.1 | nightly tools |
| `vscode` | 1.131.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-07-31

**Build:** 20260313 nightly ✅ 9m 39s · 20260424 nightly ✅ 9m 33s — warnings in build log: 18
**Changed:** `code_server` 4.130.0 → 4.131.0 · `opencode` 1.18.9 → 1.18.10
**Known issues (for the versions in this build):**
- `code_server` 4.131.0 — [release notes](https://github.com/coder/code-server/releases/tag/v4.131.0) — none listed in release notes
- `opencode` 1.18.10 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.10) — none listed in release notes

<details>
<summary>Full component list (2026-07-31)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 151.0.7922.71 | nightly tools |
| `chromedriver` | 151.0.7922.71 | nightly tools |
| `claude_code` | 2.1.220 | nightly tools |
| `code_server` | 4.131.0 | nightly tools |
| `ollama` | 0.32.5 | nightly tools |
| `opencode` | 1.18.10 | nightly tools |
| `selenium` | 4.46.0 | nightly tools |
| `uv` | 0.12.0 | nightly tools |
| `vscode` | 1.131.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-07-30

**Build:** 20260313 nightly ✅ 11m 42s · 20260424 nightly ✅ 11m 41s — warnings in build log: 18
**Changed:** `chrome` 151.0.7922.47 → 151.0.7922.71 · `chromedriver` 151.0.7922.47 → 151.0.7922.71 · `vscode` 1.130.0 → 1.131.0
**Known issues (for the versions in this build):**
- `chrome` 151.0.7922.71 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 151.0.7922.71 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `vscode` 1.131.0 — [release notes](https://code.visualstudio.com/updates/v1_131) — see VS Code release notes

<details>
<summary>Full component list (2026-07-30)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 151.0.7922.71 | nightly tools |
| `chromedriver` | 151.0.7922.71 | nightly tools |
| `claude_code` | 2.1.220 | nightly tools |
| `code_server` | 4.130.0 | nightly tools |
| `ollama` | 0.32.5 | nightly tools |
| `opencode` | 1.18.9 | nightly tools |
| `selenium` | 4.46.0 | nightly tools |
| `uv` | 0.12.0 | nightly tools |
| `vscode` | 1.131.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-07-29

**Build:** 20260313 nightly ✅ 4m 57s · 20260424 nightly ✅ 5m 13s — warnings in build log: 10
**Changed:** `opencode` 1.18.7 → 1.18.9 · `uv` 0.11.32 → 0.12.0
**Known issues (for the versions in this build):**
- `opencode` 1.18.9 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.9) — none listed in release notes
- `uv` 0.12.0 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.12.0) — none listed in release notes

<details>
<summary>Full component list (2026-07-29)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 151.0.7922.47 | nightly tools |
| `chromedriver` | 151.0.7922.47 | nightly tools |
| `claude_code` | 2.1.220 | nightly tools |
| `code_server` | 4.130.0 | nightly tools |
| `ollama` | 0.32.5 | nightly tools |
| `opencode` | 1.18.9 | nightly tools |
| `selenium` | 4.46.0 | nightly tools |
| `uv` | 0.12.0 | nightly tools |
| `vscode` | 1.130.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-07-28

**Build:** 20260313 nightly ✅ 8m 0s · 20260424 nightly ✅ 8m 6s — warnings in build log: 14
**Changed:** `ollama` 0.32.4 → 0.32.5 · `opencode` 1.18.6 → 1.18.7
**Known issues (for the versions in this build):**
- `ollama` 0.32.5 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.32.5) — none listed in release notes
- `opencode` 1.18.7 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.7) — none listed in release notes

<details>
<summary>Full component list (2026-07-28)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 151.0.7922.47 | nightly tools |
| `chromedriver` | 151.0.7922.47 | nightly tools |
| `claude_code` | 2.1.220 | nightly tools |
| `code_server` | 4.130.0 | nightly tools |
| `ollama` | 0.32.5 | nightly tools |
| `opencode` | 1.18.7 | nightly tools |
| `selenium` | 4.46.0 | nightly tools |
| `uv` | 0.11.32 | nightly tools |
| `vscode` | 1.130.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-07-27

**Build:** 20260313 nightly ✅ 5m 6s · 20260424 nightly ✅ 5m 19s — warnings in build log: 10
**Changed:** `opencode` 1.18.5 → 1.18.6
**Known issues (for the versions in this build):**
- `opencode` 1.18.6 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.6) — none listed in release notes

<details>
<summary>Full component list (2026-07-27)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 151.0.7922.47 | nightly tools |
| `chromedriver` | 151.0.7922.47 | nightly tools |
| `claude_code` | 2.1.220 | nightly tools |
| `code_server` | 4.130.0 | nightly tools |
| `ollama` | 0.32.4 | nightly tools |
| `opencode` | 1.18.6 | nightly tools |
| `selenium` | 4.46.0 | nightly tools |
| `uv` | 0.11.32 | nightly tools |
| `vscode` | 1.130.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-07-26

**Build:** 20260313 nightly ✅ 7m 39s · 20260424 nightly ✅ 7m 55s — warnings in build log: 14
**Changed:** `ollama` 0.32.3 → 0.32.4
**Known issues (for the versions in this build):**
- `ollama` 0.32.4 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.32.4) — none listed in release notes

<details>
<summary>Full component list (2026-07-26)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 151.0.7922.47 | nightly tools |
| `chromedriver` | 151.0.7922.47 | nightly tools |
| `claude_code` | 2.1.220 | nightly tools |
| `code_server` | 4.130.0 | nightly tools |
| `ollama` | 0.32.4 | nightly tools |
| `opencode` | 1.18.5 | nightly tools |
| `selenium` | 4.46.0 | nightly tools |
| `uv` | 0.11.32 | nightly tools |
| `vscode` | 1.130.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-07-25

**Build:** 20260313 nightly ✅ 5m 11s · 20260424 nightly ✅ 5m 7s — warnings in build log: 10
**Changed:** `claude_code` 2.1.218 → 2.1.220 · `opencode` 1.18.4 → 1.18.5
**Known issues (for the versions in this build):**
- `claude_code` 2.1.220 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `opencode` 1.18.5 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.5) — none listed in release notes

<details>
<summary>Full component list (2026-07-25)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 151.0.7922.47 | nightly tools |
| `chromedriver` | 151.0.7922.47 | nightly tools |
| `claude_code` | 2.1.220 | nightly tools |
| `code_server` | 4.130.0 | nightly tools |
| `ollama` | 0.32.3 | nightly tools |
| `opencode` | 1.18.5 | nightly tools |
| `selenium` | 4.46.0 | nightly tools |
| `uv` | 0.11.32 | nightly tools |
| `vscode` | 1.130.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-07-24

**Build:** 20260313 nightly ✅ 9m 30s · 20260424 nightly ✅ 8m 40s — warnings in build log: 18
**Changed:** `code_server` 4.129.0 → 4.130.0 · `ollama` 0.32.1 → 0.32.3 · `uv` 0.11.31 → 0.11.32
**Known issues (for the versions in this build):**
- `code_server` 4.130.0 — [release notes](https://github.com/coder/code-server/releases/tag/v4.130.0) — none listed in release notes
- `ollama` 0.32.3 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.32.3) — none listed in release notes
- `uv` 0.11.32 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.11.32) — none listed in release notes

<details>
<summary>Full component list (2026-07-24)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 151.0.7922.47 | nightly tools |
| `chromedriver` | 151.0.7922.47 | nightly tools |
| `claude_code` | 2.1.218 | nightly tools |
| `code_server` | 4.130.0 | nightly tools |
| `ollama` | 0.32.3 | nightly tools |
| `opencode` | 1.18.4 | nightly tools |
| `selenium` | 4.46.0 | nightly tools |
| `uv` | 0.11.32 | nightly tools |
| `vscode` | 1.130.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-07-23

**Build:** 20260313 nightly ✅ 10m 53s · 20260424 nightly ✅ 11m 0s — warnings in build log: 18
**Changed:** `chrome` 151.0.7922.34 → 151.0.7922.47 · `chromedriver` 151.0.7922.34 → 151.0.7922.47 · `claude_code` 2.1.217 → 2.1.218 · `vscode` 1.129.1 → 1.130.0
**Known issues (for the versions in this build):**
- `chrome` 151.0.7922.47 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 151.0.7922.47 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.218 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `vscode` 1.130.0 — [release notes](https://code.visualstudio.com/updates/v1_130) — see VS Code release notes

<details>
<summary>Full component list (2026-07-23)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 151.0.7922.47 | nightly tools |
| `chromedriver` | 151.0.7922.47 | nightly tools |
| `claude_code` | 2.1.218 | nightly tools |
| `code_server` | 4.129.0 | nightly tools |
| `ollama` | 0.32.1 | nightly tools |
| `opencode` | 1.18.4 | nightly tools |
| `selenium` | 4.46.0 | nightly tools |
| `uv` | 0.11.31 | nightly tools |
| `vscode` | 1.130.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-07-22

**Build:** 20260313 nightly ✅ 4m 46s · 20260424 nightly ✅ 4m 42s — warnings in build log: 10
**Changed:** `claude_code` 2.1.216 → 2.1.217 · `uv` 0.11.30 → 0.11.31
**Known issues (for the versions in this build):**
- `claude_code` 2.1.217 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `uv` 0.11.31 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.11.31) — none listed in release notes

<details>
<summary>Full component list (2026-07-22)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 151.0.7922.34 | nightly tools |
| `chromedriver` | 151.0.7922.34 | nightly tools |
| `claude_code` | 2.1.217 | nightly tools |
| `code_server` | 4.129.0 | nightly tools |
| `ollama` | 0.32.1 | nightly tools |
| `opencode` | 1.18.4 | nightly tools |
| `selenium` | 4.46.0 | nightly tools |
| `uv` | 0.11.31 | nightly tools |
| `vscode` | 1.129.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-07-21

**Build:** 20260313 nightly ✅ 4m 48s · 20260424 nightly ✅ 4m 40s — warnings in build log: 10
**Changed:** `claude_code` 2.1.215 → 2.1.216 · `opencode` 1.18.3 → 1.18.4 · `uv` 0.11.29 → 0.11.30
**Known issues (for the versions in this build):**
- `claude_code` 2.1.216 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `opencode` 1.18.4 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.4) — none listed in release notes
- `uv` 0.11.30 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.11.30) — none listed in release notes

<details>
<summary>Full component list (2026-07-21)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 151.0.7922.34 | nightly tools |
| `chromedriver` | 151.0.7922.34 | nightly tools |
| `claude_code` | 2.1.216 | nightly tools |
| `code_server` | 4.129.0 | nightly tools |
| `ollama` | 0.32.1 | nightly tools |
| `opencode` | 1.18.4 | nightly tools |
| `selenium` | 4.46.0 | nightly tools |
| `uv` | 0.11.30 | nightly tools |
| `vscode` | 1.129.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-07-19

**Build:** 20260313 nightly ✅ 12m 6s · 20260424 nightly ✅ 12m 21s — warnings in build log: 18
**Changed:** `chrome` 149.0.7827.155 → 151.0.7922.34 · `chromedriver` 149.0.7827.155 → 151.0.7922.34 · `claude_code` 2.1.179 → 2.1.215 · `code_server` 4.124.2 → 4.129.0 · `ollama` 0.30.9 → 0.32.1 · `opencode` 1.17.7 → 1.18.3 · `selenium` 4.45.0 → 4.46.0 · `uv` 0.11.21 → 0.11.29 · `vscode` 1.124.2 → 1.129.1
**Known issues (for the versions in this build):**
- `chrome` 151.0.7922.34 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 151.0.7922.34 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.215 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `code_server` 4.129.0 — [release notes](https://github.com/coder/code-server/releases/tag/v4.129.0) — none listed in release notes
- `ollama` 0.32.1 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.32.1) — none listed in release notes
- `opencode` 1.18.3 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.18.3) — none listed in release notes
- `selenium` 4.46.0 — [release notes](https://github.com/SeleniumHQ/selenium/releases/tag/selenium-4.46.0) — none listed in release notes
- `uv` 0.11.29 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.11.29) — none listed in release notes
- `vscode` 1.129.1 — [release notes](https://code.visualstudio.com/updates/v1_129) — see VS Code release notes

<details>
<summary>Full component list (2026-07-19)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 151.0.7922.34 | nightly tools |
| `chromedriver` | 151.0.7922.34 | nightly tools |
| `claude_code` | 2.1.215 | nightly tools |
| `code_server` | 4.129.0 | nightly tools |
| `ollama` | 0.32.1 | nightly tools |
| `opencode` | 1.18.3 | nightly tools |
| `selenium` | 4.46.0 | nightly tools |
| `uv` | 0.11.29 | nightly tools |
| `vscode` | 1.129.1 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-06-17

**Build:** 20260313 nightly ✅ 8m 17s · 20260424 nightly ✅ 8m 15s — warnings in build log: 8
**Changed:** `chrome` 149.0.7827.115 → 149.0.7827.155 · `chromedriver` 149.0.7827.115 → 149.0.7827.155 · `claude_code` 2.1.178 → 2.1.179 · `code_server` 4.123.0 → 4.124.2 · `ollama` 0.30.8 → 0.30.9
**Known issues (for the versions in this build):**
- `chrome` 149.0.7827.155 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 149.0.7827.155 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.179 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `code_server` 4.124.2 — [release notes](https://github.com/coder/code-server/releases/tag/v4.124.2) — none listed in release notes
- `ollama` 0.30.9 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.30.9) — none listed in release notes

<details>
<summary>Full component list (2026-06-17)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 149.0.7827.155 | nightly tools |
| `chromedriver` | 149.0.7827.155 | nightly tools |
| `claude_code` | 2.1.179 | nightly tools |
| `code_server` | 4.124.2 | nightly tools |
| `ollama` | 0.30.9 | nightly tools |
| `opencode` | 1.17.7 | nightly tools |
| `selenium` | 4.45.0 | nightly tools |
| `uv` | 0.11.21 | nightly tools |
| `vscode` | 1.124.2 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-06-16

**Build:** 20260313 nightly ✅ 11m 34s · 20260424 nightly ✅ 11m 43s — warnings in build log: 8
**Changed:** `claude_code` 2.1.177 → 2.1.178 · `selenium` 4.44.0 → 4.45.0
**Known issues (for the versions in this build):**
- `claude_code` 2.1.178 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `selenium` 4.45.0 — [release notes](https://github.com/SeleniumHQ/selenium/releases) — release notes not found for this version

<details>
<summary>Full component list (2026-06-16)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 149.0.7827.115 | nightly tools |
| `chromedriver` | 149.0.7827.115 | nightly tools |
| `claude_code` | 2.1.178 | nightly tools |
| `code_server` | 4.123.0 | nightly tools |
| `ollama` | 0.30.8 | nightly tools |
| `opencode` | 1.17.7 | nightly tools |
| `selenium` | 4.45.0 | nightly tools |
| `uv` | 0.11.21 | nightly tools |
| `vscode` | 1.124.2 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-06-15

**Build:** 20260313 nightly ✅ 4m 50s · 20260424 nightly ✅ 5m 20s
**Changed:** `opencode` 1.17.6 → 1.17.7
**Known issues (for the versions in this build):**
- `opencode` 1.17.7 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.17.7) — none listed in release notes

<details>
<summary>Full component list (2026-06-15)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 149.0.7827.115 | nightly tools |
| `chromedriver` | 149.0.7827.115 | nightly tools |
| `claude_code` | 2.1.177 | nightly tools |
| `code_server` | 4.123.0 | nightly tools |
| `ollama` | 0.30.8 | nightly tools |
| `opencode` | 1.17.7 | nightly tools |
| `selenium` | 4.44.0 | nightly tools |
| `uv` | 0.11.21 | nightly tools |
| `vscode` | 1.124.2 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-06-14

**Build:** 20260313 nightly ✅ 4m 58s · 20260424 nightly ✅ 5m 22s
**Changed:** `opencode` 1.17.4 → 1.17.6
**Known issues (for the versions in this build):**
- `opencode` 1.17.6 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.17.6) — none listed in release notes

<details>
<summary>Full component list (2026-06-14)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 149.0.7827.115 | nightly tools |
| `chromedriver` | 149.0.7827.115 | nightly tools |
| `claude_code` | 2.1.177 | nightly tools |
| `code_server` | 4.123.0 | nightly tools |
| `ollama` | 0.30.8 | nightly tools |
| `opencode` | 1.17.6 | nightly tools |
| `selenium` | 4.44.0 | nightly tools |
| `uv` | 0.11.21 | nightly tools |
| `vscode` | 1.124.2 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-06-13

**Build:** 20260313 nightly ✅ 7m 32s · 20260424 nightly ✅ 7m 53s — warnings in build log: 4
**Changed:** `claude_code` 2.1.175 → 2.1.177 · `ollama` 0.30.7 → 0.30.8
**Known issues (for the versions in this build):**
- `claude_code` 2.1.177 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — changelog entry not found for this version
- `ollama` 0.30.8 — [release notes](https://github.com/ollama/ollama/releases/tag/v0.30.8) — none listed in release notes

<details>
<summary>Full component list (2026-06-13)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 149.0.7827.115 | nightly tools |
| `chromedriver` | 149.0.7827.115 | nightly tools |
| `claude_code` | 2.1.177 | nightly tools |
| `code_server` | 4.123.0 | nightly tools |
| `ollama` | 0.30.8 | nightly tools |
| `opencode` | 1.17.4 | nightly tools |
| `selenium` | 4.44.0 | nightly tools |
| `uv` | 0.11.21 | nightly tools |
| `vscode` | 1.124.2 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-06-12

**Build:** 20260313 nightly ✅ 10m 31s · 20260424 nightly ✅ 10m 4s — warnings in build log: 8
**Changed:** `claude_code` 2.1.174 → 2.1.175 · `vscode` 1.124.0 → 1.124.2
**Known issues (for the versions in this build):**
- `claude_code` 2.1.175 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `vscode` 1.124.2 — [release notes](https://code.visualstudio.com/updates/v1_124) — see VS Code release notes

<details>
<summary>Full component list (2026-06-12)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 149.0.7827.115 | nightly tools |
| `chromedriver` | 149.0.7827.115 | nightly tools |
| `claude_code` | 2.1.175 | nightly tools |
| `code_server` | 4.123.0 | nightly tools |
| `ollama` | 0.30.7 | nightly tools |
| `opencode` | 1.17.4 | nightly tools |
| `selenium` | 4.44.0 | nightly tools |
| `uv` | 0.11.21 | nightly tools |
| `vscode` | 1.124.2 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

---

## 2026-06-11

**Build:** 20260313 full-nightly ✅ 1h 1m · 20260424 full-nightly ✅ 1h 0m — warnings in build log: 200
**Changed:** `chrome` 149.0.7827.55 → 149.0.7827.115 · `chrome (full nightly)` 149.0.7827.55 → 149.0.7827.115 · `chromedriver` 149.0.7827.55 → 149.0.7827.115 · `chromedriver (full nightly)` 149.0.7827.55 → 149.0.7827.115 · `claude_code` 2.1.173 → 2.1.174 · `claude_code (full nightly)` 2.1.173 → 2.1.174 · `opencode` 1.17.3 → 1.17.4 · `opencode (full nightly)` 1.17.3 → 1.17.4 · `uv` 0.11.20 → 0.11.21 · `uv (full nightly)` 0.11.20 → 0.11.21
**Known issues (for the versions in this build):**
- `chrome` 149.0.7827.115 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `chromedriver` 149.0.7827.115 — [release notes](https://chromereleases.googleblog.com/search/label/Stable%20updates) — see Chrome stable release blog
- `claude_code` 2.1.174 — [release notes](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — see changelog entry (no known-issues section)
- `opencode` 1.17.4 — [release notes](https://github.com/anomalyco/opencode/releases/tag/v1.17.4) — none listed in release notes
- `uv` 0.11.21 — [release notes](https://github.com/astral-sh/uv/releases/tag/0.11.21) — none listed in release notes

<details>
<summary>Full component list (2026-06-11)</summary>

| Component | Version | Scope |
|-----------|---------|-------|
| `chrome` | 149.0.7827.115 | nightly tools |
| `chromedriver` | 149.0.7827.115 | nightly tools |
| `claude_code` | 2.1.174 | nightly tools |
| `code_server` | 4.123.0 | nightly tools |
| `ollama` | 0.30.7 | nightly tools |
| `opencode` | 1.17.4 | nightly tools |
| `selenium` | 4.44.0 | nightly tools |
| `uv` | 0.11.21 | nightly tools |
| `vscode` | 1.124.0 | nightly tools |
| `ipyleaflet` | 0.19.2 | pinned, all images |
| `ipywidgets` | 8.1.5 | pinned, all images |
| `jupyterlab_git` | 0.51.3 | pinned, all images |
| `jupyterlab_spellchecker` | 0.8.4 | pinned, all images |
| `matlab` | R2024b | pinned, all images |
| `plotly` | 5.24.1 | pinned, all images |
| `turbovnc` | 3.3 | pinned, all images |
| `cuda` | 13.0.2 | pinned, 20260313 |
| `keras` | 3.13.0 | pinned, 20260313 |
| `python` | 3.12 | pinned, 20260313 |
| `pytorch` | 2.9.1 | pinned, 20260313 |
| `tensorflow` | 2.20.0 | pinned, 20260313 |
| `torch_cuda_line` | cu126 | pinned, 20260313 |
| `torchaudio` | 2.9.1 | pinned, 20260313 |
| `torchvision` | 0.24.1 | pinned, 20260313 |
| `ubuntu` | 24.04 | pinned, 20260313 |
| `cuda` | 13.2.1 | pinned, 20260424 |
| `keras` | 3.13.0 | pinned, 20260424 |
| `python` | 3.12 | pinned, 20260424 |
| `pytorch` | 2.11.0 | pinned, 20260424 |
| `tensorflow` | 2.20.0 | pinned, 20260424 |
| `torch_cuda_line` | cu126 | pinned, 20260424 |
| `torchaudio` | 2.11.0 | pinned, 20260424 |
| `torchvision` | 0.26.0 | pinned, 20260424 |
| `ubuntu` | 24.04 | pinned, 20260424 |

</details>

<details>
<summary>Layers &amp; base images</summary>

Base images downloaded:
- `docker.io/nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04`
- `docker.io/nvidia/cuda:13.2.1-cudnn-runtime-ubuntu24.04`

</details>

