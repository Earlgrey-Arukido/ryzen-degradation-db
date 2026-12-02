# Ryzen 5 5600X - BG 2242SUS

## 個体情報
- CPU: AMD Ryzen 5 5600X（IHS: 100-000000065）
- 製造時期・バッチ: 2022年42週製造、BG 2242SUS
- 入手経路・価格: メルカリ、ジャンク扱い ¥9,900（Wraith Stealth 付き）
- 前歴: 不明。出品者環境では Memtest86+ 通過、実使用で不安定との申告あり

## 定格（ブースト有効）での症状
- Windows 10 インストール中に BSOD（0x1E KMODE_EXCEPTION_NOT_HANDLED、0x3B SYSTEM_SERVICE_EXCEPTION など、停止コードは毎回異なる）
- デスクトップ到達後もブースト有効で数分以内に BSOD（0x3B / 0xC0000005）
- 後期にはブースト有効（Auto）では起動段階で失敗するようになった
- 出品者環境と全く異なるマザー／メモリ／電源／SSD でも症状が再現 → 故障は CPU 個体側と確定

## 検証環境
- マザーボード: ASRock B550 Phantom Gaming 4（BIOS P3.90）
- メモリ: Crucial DDR4-3200 16GB（8GB×2、JEDEC CL22）
- 電源: mouse computer MCH850AT 850W Bronze
- クーラー: Wraith Stealth

## 実測結果
### 完全安定設定
- Core Performance Boost 無効（3.7GHz 固定相当）: Windows 10／11 インストール完走、常用安定

### 単コア負荷の限界（固定クロック、VID 1.25V）
- CoreCycler（Prime95 SSE Huge FFT、各コア6分）: **4400MHz で全6コア通過** → 特定の「死んだコア」は存在しない
- 起動・軽負荷の壁: 4425MHz OK / 4450MHz 起動後すぐ落ちる / 4500MHz 起動中に落ちる

### 全コア負荷の限界（Cinebench マルチ）
- 4400MHz: 回した瞬間に落ちる（1.25V / 1.275V、LLC Level 2 / Level 1 すべて不可）
- 4300MHz: 途中まで回って落ちる
- 4100MHz: 1.25V / LLC Level 2 条件で途中凍結（熱が主因ではないことを確認済み）
- 全コアの天井は 4300MHz 未満（調査継続中）

### 実用
- VRChat（VIVE Cosmos Elite、90Hz）: 固定 4.1〜4.4GHz で 90fps 張り付き。ゲーム系のバースト負荷では問題なし

## 判定
- コア単体の故障ではなく、**チップ全体のタイミング余裕が劣化で削れている**タイプ
- 落ちる条件は「速く・同時に・激しく動かす」ほど強くなる（ブースト ＞ 全コア ＞ 単コア）
- シリコン内部の劣化のため修理は不可。電圧と冷却で余裕を買い戻しながら使う延命運用が現実解
