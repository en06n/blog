---
layout: post
title: 
tags: Vercel
---

進めている個人開発とは別に、SlackのBotをVercel Functionsを用いて開発する機会がありました。

そこでVercel FunctionsでのAPI通信のやり方に苦戦したため、今回記事としてまとめてみました。

<!--excerpt-->

# Botの構成
リポジトリはこちらにあります。
https://github.com/en06n/anonymous-slack-bot

作ったBotは、Slackから届くリクエストをVercel Functionsが受け取り、署名の検証や利用権限の確認を行った後、投稿処理をSlack APIに依頼する構成です。

```mermaid
flowchart LR
    U[利用者] -->|/ano・フォーム送信| S[Slack]
    S -->|HTTPリクエスト| V[Vercel Functions]
    V -->|署名・権限・入力の確認| V
    V -->|受付応答| S
    V -->|メッセージ・画像の投稿| A[Slack API]
```

Slackから新規投稿や返信のリクエストが届くと、Botは対象のチャンネルやスレッドを特定します。利用者の権限やチャンネルの利用可否、本文や添付画像も確認し、問題がなければ匿名投稿用のフォームを表示します。

フォーム送信後は、テキストなら`chat.postMessage`、画像があるなら画像を取得して変換し、`files.completeUploadExternal`を使ってBot名義で投稿します。文字や画像をチャンネルに公開する処理と、Slackへの受付応答は別々に行います。処理の失敗時には、可能な範囲で操作した本人に通知します。

# VercelでのAPI通信について
[Vercel公式Doc](https://vercel.com/docs/functions/runtimes/node-js)が大変参考になりました。

ここに書いてあることを要約すると以下の通りです。

- フレームワークを使わない構成では、Vercel はプロジェクトルートの api/ にある対応ファイルを関数の入口として扱う

- 入口の書き方が2種類ある
    - `export default { fetch(request) { ... } }` ：届いたリクエストを1つの関数で受ける書き方。ここでのfetchは、Vercelに呼んでもらう関数の名前。
    - `export function GET(request) { ... }`：HTTP メソッドごとに関数を公開する書き方。今回採用したのはこっち。

- いずれにしても、`Request` を受け取り、`Response` を返す

- 関連するルートを1つの関数にまとめると良い
    - 関数の数を抑え、複数のルートで同じ実行環境を再利用しやすくするため
    - 今回のBotでは、`/ano` の実行もフォーム送信も同じ /api/slack に届き、`handler.ts` がリクエストの中身を読んで操作を判別

- Node.jsのversionや依存関係についても[このページ](https://vercel.com/docs/functions/runtimes/node-js#node.js-dependencies)を参考に指定の設定ファイルに書く

- Node.js Vercel Functionsで実行する場合、helper methodがあるので、リクエスト・レスポンスに関する処理はこれらを使うと良い
    - たとえば、`request.body`は送信元が Content-Type: application/json と本文 {"name":"Yuki"} を送ると、そのヘルパーは本文を解析して、`request.body.name` で`Yuki`を読める形にしてくれる
    - 今回のBotでは署名検証をするので、`request.arrayBuffer()`でSlack が送った本文をそのまま読み、署名を確認して、その後でフォームの中身を取り出しています

- 呼び出し元が接続を途中で切ったとき、サーバー側でもそれを検知して処理を止められる


# さいごに
Vercel FunctionでのAPI通信をやり方を簡単にまとめてみました。作る際はVercelの仕様を理解するのに時間がかかりました。

ただ、外部APIとの通信とVercel Function内での処理がディレクトリに分離されているので、コードを読み書きする際は理解しやすかったです。