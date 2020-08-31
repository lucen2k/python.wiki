LambdaのLayerはローカル上でDeployされないように

* Deployフォルダの他にLayerフォルダ作成
* vscodeのlaunch.jsonに以下の作成したLayerパスを追加
```
            "env": {
                "PYTHONPATH": "C:\\Users\\harukawa\\AWS\\layer"
            },
```