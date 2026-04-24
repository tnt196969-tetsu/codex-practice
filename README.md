# codex-practice

## Aqua Window MVP

PC画面で常時表示して楽しめる、軽量なブラウザ向けAquariumデモです。

### 機能
- 3テーマ切り替え（Coral Reef / Deep Blue / Freshwater）
- 品質プリセット（Auto / Low / Medium / High）
- 低〜中スペック向けの自動品質調整
- 環境音・BGMの個別ON/OFFと音量調整
- ウィンドウ表示での長時間観賞に配慮したアニメーション

### 起動方法
```bash
python -m http.server 8000
```

ブラウザで `http://localhost:8000` を開いてください（Chrome推奨）。
