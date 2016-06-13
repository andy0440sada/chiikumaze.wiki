Welcome to the chiikumaze wiki!

# 初期設定
## EditorをVSCodeに変更する。
以下の公式サイト参照。

[Visual Studio Code and Unity](https://code.visualstudio.com/Docs/runtimes/unity)

# 開発Tips
## オブジェクトがカメラの外に出たら削除したい。
カメラと同じ大きさのColliderを配置すると良い。詳細は以下のチュートリアル。

[はじめてのUnity](https://github.com/unity3d-jp-tutorials/2d-shooting-game/wiki/第05回-当たり判定とアニメーションイベントとレイヤー)

## 複数のSpriteを同じクラスにまとめたい。
Spriteをスライスすると同じクラスにまとまる。

> Spriteはオフセットが利用できないので注意！

## スマートフォン上でオブジェクトをスライドして動かしたい。
オブジェクトに以下のスクリプトを実装することで実現できます。

```c#
	void OnMouseDrag() {
		Vector3 objectPointInScreen = Camera.main.WorldToScreenPoint(this.transform.position);
		Vector3 mousePointInScreen = new Vector3(Input.mousePosition.x, Input.mousePosition.y, objectPointInScreen.z);
		Vector3 mousePointInWorld = Camera.main.ScreenToWorldPoint(mousePointInScreen);
		mousePointInWorld.z = this.transform.position.z;
		this.transform.position = mousePointInWorld;
	}
```

もしくは以下のコード。

```c#
	void Update() {
		if (Input.GetMouseButton(0)) {
			Vector3 pos = Input.mousePosition;
			pos.z = this.distanceFromCamera;
			pos = Camera.main.ScreenToWorldPoint (pos);
			this.rigidbody.velocity = (pos - this.transform.position) * 10;
		}
	}
```

> オブジェクトとの衝突判定はInput.GetMouseButtonの方がうまくやってくれる。理由は謎。

## 実機でのデバッグ方法
### iPhone & iPad
1. iOSサポートをダウンロードしてインストールする。
1. Edit - Project Settings - Editor
1. Unity Remote - Device - iPhone or iPad を選択する。
1. Default Behavior Mode - 2D
1. iPhoneアプリ「Unity Remote 4」を起動する。
1. iPhoneを横向きにする。
1. Unityの再生ボタンを押下してアプリを実行。

[Unity Remote 4 の使い方はこちら](http://docs.unity3d.com/ja/current/Manual/UnityRemote4.html)

## 複数の解像度への対応方法
1. File - Build Settings - Switch Platform

  ![](https://github.com/andy0440sada/chiikumaze/blob/master/wiki/image/BuildSettings_ios.png)

1. Gameビューでアスペクト比を指定する。

  [iPhoneのアスペクト比はこちら](http://hacknote.jp/archives/5193/)

1. 黒帯の追加等

  [チュートリアル参照](https://github.com/unity3d-jp-tutorials/2d-shooting-game/wiki/第01回-複数の解像度に対応する（黒帯を追加する）)

# 用語集
## ViewPort
カメラが映している範囲のこと。
> [はじめてのUnity](https://github.com/unity3d-jp-tutorials/2d-shooting-game/wiki/第09回-プレイヤーの移動制限と様々な修正)
