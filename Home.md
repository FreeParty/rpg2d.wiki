Welcome to the Unity2017-b 2D Manual!!

# Unityの雑な使い方マニュアル
ここではプロジェクトの使い方や見方を雑に紹介していきます。  
わからない単語とかあったらその都度ググってください。  
まずはじめにUnity自体の使い方をマスターしましょう。  
[ドットインストールさん](http://dotinstall.com/lessons/basic_unity)  
次にUnity公式の2dSTGをチュートリアルにそって作ることがおすすめです。  

[UnitySTG公式チュートリアル](https://unity3d.com/jp/learn/tutorials/projects/2d-shooting-game-jp)


### プロジェクト構成
構成といっても、重要な部分は一つしかなく、それはAssets以下です。  

##### 最初にAnimatorディレクトリを見てみます。  
このディレクトリはアニメータ（アニメーションを束ねたものとイメージしてね）を格納しています。  
BaseCharacterMotionとplayermotionがありますね。  
もしUnityを開ける環境にあるなら、playerオブジェクトのAnimatorコンポーネントを見てください。
このコンポーネントの"Controller"にはBaseCharacterMotionがアタッチされています。  
このアタッチによって、playerオブジェクトはBaseCharacterMotionに従ってアニメーションします。  
試しに"Controller"右端のボタンを押して、playermotionをアタッチしてみましょう。  
すると、先程と異なった挙動をplayerがすると思います。

Q. なんで２つあんの？  
A. テスト用。そのうち削除します。

*まとめ*
```
* Animatorはアニメーションを扱うディレクトリだよ
* ゲームオブジェクトのanimatorコンポーネントの"Controller"と参照をもってるよ
* この"Controller"でアニメーションを切り替えることができるよ
```

##### 次にPlayerAnimeについて
このディレクトリは実際のアニメーションを格納しています。
アニメーションの作り方は別のページで。  
ファイル名の通り、各方向のアニメーションです。  
大まかな流れは次の通り。  
*アニメーションの作り方*
1. 歩行用素材を用意する。
2. 歩行用素材をsprite editorでスライスする  
**参考**  
[Unity公式リファレンス](https://unity3d.com/jp/learn/tutorials/projects/2d-shooting-game/creating-sprites-and-sprite-animations)  
[ひよこの卵さん](http://hiyotama.hatenablog.com/entry/2015/05/26/090000)

このあたりをやっとけば理解できるはず



##### Resources (一番重要)
なんかディレクトリ内が乱雑ですが、詳しく見ていきましょう。  
###### Prefabs
Prefabをまとめてつっこむ場所。
要はゲームオブジェクトをPrefab化すると、別のシーンを跨いでも同じオブジェクト作れるし、複数のオブジェクトに対してPrefabのオブジェクトを変更すれば、複数にも変更が適用される便利な機能。  
例えばStrongBox(宝箱)っていうprefabがあるけど同じシーンに複数の宝箱を設置したとき、あとで宝箱の画像を変更したいなって思った時にこのprefabのSprite rendererコンポーネントのspriteを変更すればすでに設置してある宝箱の画像も変えることができる。便利。
###### Scripts
スクリプト群。  
別ページで詳しく解説予定。
###### Sprites
スプライト群。  
この2dテクスチャからキャラのアニメーション、mapを作ることができる。  

###### StandardAssets
Unityの外部モジュール。  
Joystickのスクリプトとかテクスチャとか入ってる。
###### tile
Unityの新機能、2dタイルマップエディタで使うオブジェクトをまとめるディレクトリ。  
[Tile解説](http://assetsale.hateblo.jp/entry/Unity2017.2.0b2)
