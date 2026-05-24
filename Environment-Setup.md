# 🛠️ 環境構築とハードウェアの選定

LLMの学習において、最大のボトルネックは **VRAM（ビデオメモリ）** です。

## 💻 ハードウェア・スペックの目安

学習したいモデルのパラメータ数（7B, 14B, 70B...）と、使用する手法によって必要なVRAMが劇的に変わります。

| モデルサイズ | 手法 | 推奨VRAM | GPUの目安 |
| :--- | :---| :--- | :--- |
| **7B / 8B** | QLoRA (4-bit) | 8GB - 12GB | RTX 3GB/4060 Ti, 3060 |
| **7B / 8B** | LoRA (16-bit) | 16GB - 24GB | RTX 3090, 4090 |
| **14B / 30B** | QLoRA (4-bit) | 24GB+ | RTX 3090, 4090 |
| **70B+** | QLoRA (4-bit) | 48GB+ | A6000, A100 (Cloud) |

## 🔌 ソフトウェア・スタック

学習環境を構築するために必要な要素です。

1.  **OS:** Linux (Ubuntu推奨) または Windows + WSL2
2.  **Driver:** NVIDIA CUDA Toolkit (最新版を推奨)
3.  **Language:** Python 3.10+
4.  **Library:**
    *   `PyTorch`: 深層学習の基盤
    *   `Hugging Face Transformers`: モデルの操作
    *   `BitsandBytes`: 量子化（4-bit/8-bit）に必須
    *   `PEFT`: LoRAなどの効率的学習に必須

## ☁️ クラウドGPUの活用
ローカルにGPUがない場合、以下のサービスを利用して「必要な時だけ」借りるのが賢明です。
*   **RunPod / Lambda Labs:** 安価で強力なGPU（A100, H100）を貸し出してくれる。
*   **Google Colab:** 初心者の入門に最適（無料枠は制限が厳しい）。
