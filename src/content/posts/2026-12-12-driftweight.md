---
title: "【論文紹介】DriftWeight: Repulsive Drift in Mean-Flow Space for Neural Network Weight Generation"
date: 2026-12-12
summary: "MeanFlow に Drifting Model の反発ドリフトを組み合わせ、ニューラルネットワークの重みを 1 ステップで生成するモデルを作る。PCA で作った代理空間でドリフト損失をかけ、学習済みモデルと機能的に異なる重みをサンプリングできるようにする。MNIST・Fashion-MNIST・CIFAR-10 で、100 ステップの DeepWeightFlow と同程度以上の精度を 1 ステップで達成。"
paper:
  title: "DriftWeight: Repulsive Drift in Mean-Flow Space for Neural Network Weight Generation"
  authors: "Reo Iizuka, Hiroaki Shioya, Naoto Yokoya"
  venue: "NeurIPS"
  year: 2026
  url: "https://neurips.cc/virtual/2026/poster/153675"
tags: [Weight Generation, Generative Model, One-Step Generation]
draft: false
---

横矢先生がラストオーサーの論文。

## 一言で
MeanFlow（Flow-Matchingをベースとした、one-step生成モデル）と、Drifting Modelを組み合わせることで、
ニューラルネットワークの重み生成モデルを学習するための論文。

100個、独立な分類器を学習しておいて、それに対してモデルの生成モデルみたいなものを追加で学習する。
すると、その後はモデルをいくつでも生成(サンプル)することができるよ、というのが目的。(既存分野)

ただし、既存手法として、MeanFlowベースで学習された生成モデルは、
多様なモデルをサンプリングできず、機能的モード崩壊(functional mode collapse)に陥るという欠点がある。
(この話は、羅生門集合の多様性が低いという課題意識と一致するかもしれない。)

そこで、Drifting ModelとMeanFlowを組み合わせた学習方法をとることで、この課題を解決する。
論文では、one-step推論で既存の手法と同程度以上の精度が出るほか、
学習データに含まれるモデルと異なるようなモデルをサンプリングできていることを定量的に示している。

## 感想・疑問
- 羅生門集合の多様性の話に直結するかと思ったので面白がって読んだが、考え方が、100個などの複数のモデルを使うことを前提としているので、応用は利かないかもしれなくて、少し残念に感じた
- 評価においては、Drifting Modelを使っていることが直接的に効いているかというと、その線はあまり濃くない
  - むしろ、MeanFlowにおけるConsistency Lossを取り入れたことが効いている割合が大きい
  - ただし、Drifting Modelの併用によって、精度が上がっているのは事実である(おそらく有意だと思う)
- Drifting Lossを使う空間にPCAで作った素朴なものを採用しているのが面白い
  - ただし、(これが理由とは言い切れないものの、)単体では崩壊が起こってしまうため、MeanFlowと併用することを掲げている
  - Drifting Fieldの定義の仕方の参考にはなるかもしれないし、Drifting Modelの応用の仕方として参考になった気がする

