# 配信オーバーレイ by ROURYU

ゲーム配信者向けの OBS / Streamlabs 対応ブラウザソースオーバーレイです。
無料で自由にお使いください。

## 収録テーマ

| テーマ | 雰囲気 |
|--------|--------|
| cyber_neon | サイバーネオン・未来的 |
| gothic_dark | ゴシックダーク・幻想的 |
| mono_simple | モノクロ・シンプル |
| pastel_pop | パステルポップ・かわいい |
| wafuu_dark | 和風ダーク・侍 |
| natural_spring | ナチュラル春・ほのぼの |

各テーマに `opening.html` / `live.html` / `ending.html` / `brb.html` が含まれています。

## 使い方

1. このフォルダをそのまま PC に保存する
2. OBS の「ソースを追加」→「ブラウザ」を選択
3. 「ローカルファイル」にチェックを入れ、使いたい HTML ファイルを指定
4. 幅 `1920`・高さ `1080` に設定する
5. 各 HTML ファイルの先頭にある `OVERLAY_CONFIG` の値を書き換えて完成

```js
window.OVERLAY_CONFIG = {
  channelName: "あなたの名前",   // 配信者名
  twitter:     "@your_handle",  // X (Twitter)
  youtube:     "",
  twitch:      ""
};
```

## 利用規約

### 許可すること
- 個人・商用問わず配信での使用
- 自分用にカスタマイズして使用（色・テキスト・サイズなど）
- 友人・コミュニティへの共有（このリポジトリのリンクを共有する形で）

### お願いすること
- 配信画面や紹介の際にクレジット表記があると嬉しいです（任意）
  - 例：「オーバーレイ: ROURYU」

### 禁止すること
- 改変・そのままでの再配布・転売
- 自作発言

## 作者

**ROURYU**
- X (Twitter): [@ROURYU_game](https://x.com/ROURYU_game)
- お問い合わせ: haryuu210@gmail.com
