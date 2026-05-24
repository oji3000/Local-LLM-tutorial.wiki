# 🧭 Local LLM Training Guide: 羅針盤とロードマップ

このリポジトリは、ローカル環境でのLLM（Large Language Models）の学習（Fine-tuning）を成功させるための「手法の選択肢（羅針盤）」と「具体的な実行手順（チュートリアル）」をまとめたドキュメントです。

## 🗺️ 学習ロードマップ

あなたの現在の目的とリソースに合わせて、以下のステップを参照してください。

### Step 1: 学習なし（プロンプト/RAG）
*   **目的:** 既存の知識を活用する、特定の文書に基づいた回答をさせる。
*   **手法:** Prompt Engineering, RAG (Retrieval Augmented Generation)
*   **難易度:** 低 | **コスト:** 低

### Step 2: 軽量な微調整（PEFT/LoRA）
*   **目的:** モデルの口調（Style）を変える、特定のタスク形式（JSON出力など）に慣れさせる。
*   **手法:** LoRA, QHD-LoRA, Unsloth
*   **難易度:** 中 | **コスト:** 中（家庭用GPUで可能）

### Step 3: 知識の注入・大規模微調整（Full Fine-tuning）
*   **目的:** モデルに新しい知識を深く刻み込む、大規模な言語変更。
*   **手法:** Full Fine-tuning, Continued Pre-training
*   **難易度:** 高 | **コスト:** 極めて高（サーバー級GPUが必要）

---

## 🧭 意思決定ツリー (Decision Tree)

「何から始めればいいか？」迷った時はここをチェックしてください。

1.  **「特定のドキュメントの内容を正確に答えてほしい」**
    *   👉 [RAGの構築へ](#) (準備中)
2.  **「モデルの話し方や、出力フォーマットを固定したい」**
    *   👉 [LoRA/QLoRA学習へ](#peft-training-methods)
3.  **「手持ちのGPUのVRAMは 12GB 以下である」**
    *   👉 [Unslothによる軽量学習へ](#unsloth-tutorial)
4.  **「大量の未構造化テキストを学習させたい」**
    *   👉 [Continued Pre-trainingへ](#full-fine-tuning)

---

## 📖 構成一覧

*   [🛠️ 環境構築とハードウェアの選定](#environment-setup)
*   [🍱 データエンジニアリング（データの作り方）](#data-engineering)
*   [⚙️ 学習手法の解説（LoRA, QLoRA, etc.）](#training-methods)
*   [🚀 実践チュートリアル（Step-by-Step）](#hands-on-tutorial)
*   [📊 評価と量子化・デプロイ](#evaluation-and-deployment)
