# 🛠️ 環境構築とハードウェアの選定

LLM学習において、最も重要なのは「メモリ容量」です。

## 🍎 Option 1: Apple Silicon (Mac) - **推奨**
Apple Siliconの最大の特徴は、**CPUとGPUがメモリを共有する「ユニファイドメモリ」**です。これにより、大容量RAMを積んだMacでは、高価なNVIDIA GPUでも困難な「巨大なモデルの推論・微調整」が可能です。

| スペック | 向いている作業 | メリット |
| :--- | :--- | :--- |
| **M1/M2/M3/M4 (8GB-16GB)** | 小規模モデルの推論、極小規模のLoRA | 低消費電力、静音 |
| **M1/M2/M3/M4 (32GB-64GB)** | **7B/14BモデルのLoRA学習・推論** | 高いコストパフォーマンス |
| **M1/M2/M3/M4 Max/Ultra (128GB+)** | **70Bクラスの推論・大規模微調整** | **最強のローカル環境** |

*   **主要フレームワーク:** `MLX` (Apple公式), `PyTorch (MPS)`
*   **注意点:** 学習速度（Tokens/sec）は、同価格帯のNVIDIA GPUには及びません。

## 🎮 Option 2: NVIDIA GPU (Linux / Windows WSL2)
業界標準の環境です。CUDAによる最適化が進んでおり、学習速度は圧倒的です。


| スペック | 向いている作業 | メリット |
| :--- | :--- | :--- Man |
| **RTX 3060/4060 (12GB)** | 7BモデルのQLoRA学習 | 安価に開始可能 |
| **RTX 3090/4090 (24GB)** | 7B-30BモデルのLoRA学習 | **ローカル学習の黄金スペック** |
| **A100/H100 (Cloud)** | 大規模モデルのFull Fine-tuning | 圧倒的な計算速度 |


*   **主要フレームワーク:** `Unsloth`, `Axolotl`, `PyTorch (CUDA)`

## ☁️ Option 3: Cloud GPU
手元に環境がない場合の選択肢です。
*   **RunPod / Lambda Labs:** NVIDIA GPUを従量課金で利用。
