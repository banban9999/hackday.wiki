# Requirement
以下は12/14時点の内容になります
- 開発環境：Mac
- 使用端末: Oculas Go 

# How to setup
[Unityのページ](https://store.unity.com/ja/#plans-individual)にアクセスして、ダウンロードします。

Oculus GoをUnityと組み合わせるため、
[Oculus Integration](https://assetstore.unity.com/packages/tools/integration/oculus-integration-82022)をインストールする。

なお、途中で「Open in Unity」を選択すること。また、ダウンロードの後、手動でimportボタンをクリックすること

また、今回はOculus Goを使用するため、下記が必要になると思われる
- [Preparing for Android Development](https://developer.oculus.com/documentation/unity/latest/concepts/unity-mobileprep/)
- [Device Setup - Oculus Go](https://developer.oculus.com/documentation/mobilesdk/latest/concepts/mobile-device-setup-go/)

下記の`Build Your Simple Application`セクションで実際のVR Appを作成できる
- [Tutorial: Build Your First VR App](https://developer.oculus.com/documentation/unity/latest/concepts/unity-tutorial/)
  - `Part 2: Add a control script to your Player`: speedを1にするする必要がある

[はじめてのOculus Quest 開発 with Unity](https://qiita.com/Ichitar0/items/42efd6d153bbd175de1c#unity%E5%81%B4%E3%81%AE%E8%A8%AD%E5%AE%9A)

# Unity API
[ScriptReference](https://docs.unity3d.com/ScriptReference/)

[ScriptReference(日本語)](https://docs.unity3d.com/ja/2017.4/ScriptReference/Transform.html)

# TroubeShooting
下記が参考になる


[【Unity】プロジェクトをOculus Go用にビルドするまでに個人的に詰まったところまとめ](https://qiita.com/riekure/items/e26b2fa93cfc56ca5da4)

# Note
OculusはOculus Quest, Oculus Rift S, Oculus Goの3種類がある。違いは[このページ](https://www.moguravr.com/oculus-rift-s-quest-go/)参照
