# TurboWarp-Photogrammetry

<img src="assets/block-icon.svg" alt="" width="48" height="48">

[English](README.md) | 日本語

`turbowarp-extension-template` v0.4.0を元にした初期雛形です。現時点ではサンプルの挨拶ブロックのみ動作し、以下の機能は未実装です。

## できること

現時点では、テンプレート由来の動作確認用ブロック `hello [NAME]`、Vite のバンドル、API manifest、テスト、CI だけを備えています。同期・追跡・再構成は行いません。

## 実装予定

### 目的

WebGPUによる逐次3D再構成を提供するTurboWarp拡張として開発する。

### 実装内容

- 校正済みステレオ画像を平行化し、信頼度付き深度を推定する。
- 推定姿勢を使って深度を逐次融合し、密な点群・局所メッシュを更新する。
- キーフレーム・メモリ上限・更新周期を管理し、保存・書き出しを提供する。

### パッケージ間の関係

- camera-source: 校正済み画像と撮影設定。
- time-space-sync: 時刻対応とrig配置。
- visual-tracking: 移動中の姿勢と疎な地図。
- photogrammetry-app: 移動撮影・品質案内・保存操作。aframe: 描画と投影設定の適用。

### 設計上の条件

最初は静止対象と固定ステレオrigを対象にする。COLMAP/OpenMVS全体の移植ではなく、WebGPUの深度・融合とWASMの幾何計算を組み合わせる。単眼、ループ補正後の再融合、全体最適化と高品質テクスチャは後続段階。

### 段階導入・受け入れ基準

1. 既存実装の所在・APIと校正形式を確認し、関連GitHub Issueでスコープを確定する。
2. 互換性を保った最小経路を実装する。新経路のフィーチャーフラグは既定OFFとし、導入時に設定場所を定義する。
3. 保存画像のオフライン再構成を比較基準に、深度誤差・形状誤差・処理遅延・長時間のメモリ使用量を測定する。追跡30Hz、形状更新5–10Hzは実機測定前の仮目標であり保証値ではない。
4. 単体検証に加えて実カメラによる統合検証を記録する。

### ロールバック

抽出元の旧経路を移行中は保持し、フラグOFFで切り戻す。保存済み校正形式の互換読取りを保持する。初期雛形にはアルゴリズムもフラグもまだ存在しない。

### タスク管理

この文書はローカルの提案草案。実装着手前に本リポジトリのGitHub Issuesへ依存・DoD・チェックリスト・start/done/blockedログを記録する。Issueの作成・投稿は今回の初期配置には含まない。

## アーキテクチャ案

```mermaid
flowchart TD
    Camera["camera-source: 画像・内部校正"] --> Sync["time-space-sync: 時刻・配置"]
    Camera --> Tracking["visual-tracking: 姿勢・疎な地図"]
    Sync --> Tracking
    Tracking --> AR["AR: セッション・アンカー"]
    Tracking --> Reconstruction["photogrammetry: 深度・形状"]
    Camera --> Reconstruction
    Sync --> Reconstruction
    Camera --> Motion["realtime-motion-capture: 身体姿勢"]
    Sync --> Motion
    AR --> Rendering["aframe: 描画"]
    Reconstruction --> Rendering
    Motion --> Rendering
```

矢印は provider → consumer を表します。これは提案であり、雛形ではこれらの連携は実装していません。

## 要件と安全性

Node.js 24 以上と pnpm 11.28.8 が必要です。現在のサンプルはサンドボックス内で動作します。将来のカメラ・WebGPU 連携には、明示的に実装したサンドボックス外のランタイムと capability の確認が必要です。この雛形の一部として、公開済みパッケージやホスティングされたドキュメントは提供していません。

## 開発

```bash
npm install --global corepack@latest
corepack enable
pnpm install --frozen-lockfile
pnpm run build
pnpm run typecheck
pnpm run lint
pnpm run test
pnpm run repo:check
```

パッケージ: `@kubohiroya/turbowarp-photogrammetry@0.6.0`（初期雛形。再構成アルゴリズムは未実装）。
バンドルは `dist/photogrammetry.js`、契約は `dist/extension-manifest.json` です。

`pnpm run check` は、生成物が Git と一致するかも検査します。最初のファイルをコミットしたあとで実行してください。雛形の生成では、最初のコミットもリモートへの公開も行いません。

## ブロック一覧

ブロック一覧は `src/block-definitions.json` から生成され、[README.md](README.md#block-reference) に載っています。

## ライセンス

MPL-2.0。
