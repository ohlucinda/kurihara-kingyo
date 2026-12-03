# 栗原金魚サイト 制作ルール

## 立ち話ページの会話ブロック配置

- 「花を買いました」は、現在うまく整っている配置を基準ページとして維持する。今後も変更しない。
- それ以外の立ち話ページは、ページごとの実際の会話文の長さに応じて、会話ブロック全体を画面の横方向・縦方向の中央に配置する。
- 会話ブロックの幅を固定しない。文字数や最長行に応じた自然な幅（max-content）を使い、そのブロック自体を画面中央に置く。
- 左端をページ間で揃えるための固定幅、ダミー文、不可視の幅参照文、個別の横ずらしは使わない。
- セリフは通常の短いやりとりを前提とする。長いセリフが右側へ伸びることは許容し、必要な場合は本文側で調整する。
- 新しい立ち話ページを追加するときも、この中央配置を標準とする。
- 日本語・英語のフォント指定はサイト共通ルールに従い、ページごとの追加指定をしない。

## English version

- The English version contains works only. Do not create or publish English versions of 「立ち話」.
- The English landing page does not display a dialogue sample. It introduces the site and links to Works.
- The English font is Adobe Caslon Pro, with Georgia and serif as fallbacks: `font-family: "adobe-caslon-pro", Georgia, serif;`.
- The Japanese font is Hiragino Mincho ProN: `font-family: "Hiragino Mincho ProN";`.
- These are the only two font families used on the site. Do not add page-specific font-family declarations or other fonts.
- Keep the shared typography declarations consistent across every English page and future English works.
