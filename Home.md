# 🍎 Local LLM Training Guide: Mac-First Edition

このリポジトリは、**Apple Silicon (M1/M2/M3/M4) を主軸**に、ローカル環境でのLLM（Large Language Models）の学習（Fine-tuning）を成功させるための「手法の選択肢（羅針盤）」と「具体的な実行手順（チュートリアル）」をまとめたドキュメントです。

## 🗺️ 学習ロードマップ

あなたの現在のデバイスとリソースに合わせて、以下のステップを参照してください。

### Step 1: 学習なし（プロンプト/RAG）
*   **目的:** 既存の知識を活用する、特定の文書に基づいた回答をさせる。
*   **手法:** Prompt Engineering, R/RAG (Retrieval Augmented Generation)
*   **難易度:** 低 | **コスト:** 低

### Step 2: Apple Siliconによる軽量微調整（MLX / LoRA）
*   **目的:** モデルの口調（Style）を変える、特定のタスク形式（JSON出力など）に慣れさせる。
*   **手法:** **MLX (Apple公式フレームワーク)**, LoRA, QLoRA
*   **難易度:** 中 | **コスト:** 中（Macのユニファイドメモリを活用）

### Step 3: 高度な微調整・大規模学習（NVIDIA/Cloud）
*   **目的:** モデルに新しい知識を深く刻み込む、大規模な言語変更。
*   **手法:** Full Fine-tuning, Continued Pre-training
*   **難易度:** 高 | **コスト:** 極めて高（NVIDIA GPU または クラウドGPU）

---

## 🧭 意思決定ツリー (Decision Tree)

### 1. 「Mac (Apple Silicon) を持っている」
*   👉 **MLXフレームワーク**を使用してください。[MLX学習へ](#mlx-training)
*   👉 目的が「特定の知識の注入」なら、まずはRAGを検討してください。

### 2. 「NVIDIA GPU (RTX 3090/4090等) を持っている」
*   👉 **Unsloth** または **Axolotl** を使用してください。[NVIDIA学習へ](#nvidia-training)

### 3. 「GPUメモリが足りない・強力な計算資源が欲しい」
*   👉 **RunPod** や **Lambda Labs** などのクラウドGPUを利用してください。

---

## 📖 構成一覧

*   [🛠️ 環境構築：Mac vs NVIDIA](#environment-setup)
*   [🍱 データエンジニアリング（データの作り方）](#data-engineering)
*   [⚙️ 学習手法の解説（MLX, LoRA, QLoRA）](#training-methods)
*   [🚀 実践チュートリアル（MLX / PyTorch）](#hands-on-tutorial)
*   [📊 評価と量子化・デプロイ](#evaluation-and-deployment)
