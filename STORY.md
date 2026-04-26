# Day060 Story — Reminder Tone Untangler

## Why
毎日使う小さな課題を、1ページで即解決できる形にしたかったため。

## Requirements
- Webブラウザだけで完結すること
- 1画面で主要操作が終わること
- GitHub Pagesで公開できること

## Design highlights
- Day060専用にテーマをseed固定して再生成時の見た目を安定化
- productivity用途に寄せた単機能UIで迷いを減らす
- 出力をそのまま再利用できるテキスト構造
- Family: reminder_tone_balance
- Mechanic: tone_slider
- Input/Output: context_fields -> text_variants
- Audience Promise: 送れる催促文を短時間で決められる。
- Publish Hook: 相手・目的・期限を自分で入れると、強さ違いの文案と不足情報が同時に出て送る判断が早くなる。
- Complexity Tier: small
- Selected components: none
- Complexity hint: Implement the locked brief with one clear hero interaction and keep the main screenshot readable.

## Trade-offs / Known issues
- ローカル保存機能は未実装
- 複雑な入力バリデーションは最小限

## Next ideas
- 履歴保存
- プリセット追加
- エクスポート形式拡張

## Social copy
Day060｜催促ひと言ほどき
催促文の強さを整えやすくするためのツールです。
