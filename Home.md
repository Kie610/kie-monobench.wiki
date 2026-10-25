# kieMonoBench

kieMonoBench は設計したモデルをそのまま加工へ回せるパラメトリック 3D CAD・CAM です。スケッチに拘束と寸法を付けて形を作り、同じタイムラインでツールパスまで作ります。寸法を変えると、形とツールパスの両方が作り直されます。

*kieMonoBench is a parametric 3D CAD and CAM. The model you design goes straight to machining: change a dimension, and both the shape and the toolpaths are rebuilt.*

この Wiki では画面ごとにできることと始め方を説明します。CAD か CAM のソフトを使ったことがある人に向けて書いています。

## 初めての方は 3 つの頁から読んでください

1. [[画面の配置]]: ツールバー・ブラウザ・タイムライン・編集パネルの役割と、3D のビューの動かし方
2. [[ホームと文書]]: デザインを開く、新しく作る、前の版に戻す
3. [[設計]] と [[加工]]: 形を作ってから G-code を書き出すまでの流れ

## 作業の種類は「作業空間」で切り替えます

画面の左上にある「作業空間」の一覧で、作業の種類を選びます。選ぶと、上のツールバーの道具が入れ替わります。

| 頁 | できること |
| --- | --- |
| [[スケッチ]] | 平面の図を拘束と寸法で描く |
| [[設計]] | スケッチから立体を作り、あとから直す |
| [[組立]] | 部品をジョイントでつなぎ、動きと当たりを確かめる |
| [[加工]] | ツールパスを作り、G-code を書き出す |
| [[解析]] | 強度、熱、流れを調べる |
| [[レンダリング]] | 外観と光を付け、静止画と動画を描く |
| [[アニメーション]] | 分解と動きの動画を作る |

スケッチと組立は、設計の作業空間の中で行います。

## ほかの資料はリポジトリにあります

| 知りたいこと | 資料 |
| --- | --- |
| ダウンロードと入れ方 | [README](https://github.com/Kie610/kie-monobench#readme) |
| 操作の流れを順に | [使い方](https://github.com/Kie610/kie-monobench/blob/main/docs/使い方.md) |
| できないことと今後の予定 | [できないことと予定](https://github.com/Kie610/kie-monobench/blob/main/docs/できないことと予定.md) |
| 画面の言葉の一覧 | [用語表](https://github.com/Kie610/kie-monobench/blob/main/docs/用語表.md) |
| 起動しない、描画がおかしい | [使い方の「困った時」](https://github.com/Kie610/kie-monobench/blob/main/docs/使い方.md#困った時) |

困ったことや欲しい機能は、[Issue](https://github.com/Kie610/kie-monobench/issues) で知らせてください。
