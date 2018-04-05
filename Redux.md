### 概要
* Reduxについてまとめる

### FluxとRedux
* FluxとはFacebookが提唱しているアーキテクチャ
* FluxをよりシンプルにしたものがRedux

|Flux|Rdux|
|:--:|:--:|
|<img width="500" src="https://i0.wp.com/hogehuga.com/wp-content/uploads/2016/01/flux-diagram.png">|<img width="500" src="https://camo.qiitausercontent.com/0bc5198c84de1c3629eb0a5635f6530c344619b7/68747470733a2f2f63616d6f2e67697468756275736572636f6e74656e742e636f6d2f396465353237623934333263633932343464633630303837356234366234333331313931386235392f3638373437343730373333613266326637333333326536313664363137613666366536313737373332653633366636643266366436353634363936313264373032653733366336393634326536353733326637353730366336663631363437333266333333363334333833313332326636393664363136373635373332663332333433383334333733393330326634313532343334383264353236353634373537383332326436353738373436353665363436353634326437323635363136633264363436353633366336353732363137343639373636353265363736393636">|

### 参考
* [ReactのRedux非同期処理がサルでも分かる超解説](https://qiita.com/jabba/items/5ebea8d19809a4e0f8c6)
  * Reduxを使わないコードからReduxを使うコードの両方が載っているので違いがわかりやすい
* [Reduxの実装とReactとの連携を超シンプルなサンプルを使って解説](https://mae.chab.in/archives/2885)
* [ReactとFluxとReduxについて順を追って整理する](https://hogehuga.com/post-1095/)
* [React Native ~ Reduxの概念 ~](http://twins-tech.hatenablog.com/entry/2016/06/25/091209)
* [Redux入門【ダイジェスト版】10分で理解するReduxの基礎](https://qiita.com/kiita312/items/49a1f03445b19cf407b7)
  * Action,Reducersなどステップごとにまとまっているのでわかりやすい
* [Reduxオリジナルドキュメント](https://redux.js.org/)
* [React-Native導入（redux）](https://qiita.com/clocker/items/331f20c02cc0d01be062)
  * [サンプルコード](https://github.com/hoangvx/react-native-redux)
* react-navigation redux
  * [redux + react-navigation](https://qiita.com/kazuyuka76/items/6295e5ee282e5ba494a1)
  * [Redux integration · React Navigation](https://reactnavigation.org/docs/redux-integration.html)

### サンプルコード
* [Reduxの最小構成](https://github.com/maechabin/redux-sample/blob/master/src/app.jsx)

### インストール
```
$ npm install --save react-redux
$ npm install --save redux
```
※reduxはreact(react native)とは関係ないアーキテクチャ。それをreactで使えるようにする(viewと連動させる)のがreact-redux