### Users
|                               | Method |     URL        |    Abstract        |Implemented?|
|:-----------------------------:|:------:|:--------------:|:------------------:|:----------|
| [Users index](https://github.com/yuzupom/LightningThunder/wiki/api-v1-User#-ユーザー一覧の取得)   |  GET   | /users   | ユーザー一覧の取得 |o|
| [Users create](https://github.com/yuzupom/LightningThunder/wiki/api-v1-User#-新規ユーザーの作成ユーザーの名前の変更)   |  POST   | /users  | 新規ユーザーの作成/ユーザーの名前の変更 |o|

### User
|                               | Method |     URL        |    Abstract        |Implemented?|
|:-----------------------------:|:------:|:--------------:|:------------------:|:----------|
| [User detail](https://github.com/yuzupom/LightningThunder/wiki/api-v1-User#-ログイン済みの自分自身の情報の取得)     |  GET   | /user   | (ログイン済みの)自分自身の情報の取得 |o|

### Rooms
|                               | Method |     URL        |    Abstract        |Implemented?|
|:-----------------------------:|:------:|:--------------:|:------------------:|:----------|
| [Rooms index](https://github.com/yuzupom/LightningThunder/wiki/api-v1-Room#-ルーム一覧の取得)   |  GET   | /rooms   | ルーム一覧の取得 |o|
| [Rooms create](https://github.com/yuzupom/LightningThunder/wiki/api-v1-Room#-新規ルームの作成)     |  POST   | /rooms   | 新規ルームの作成 |o|
| [Rooms seat take](https://github.com/yuzupom/LightningThunder/wiki/api-v1-Room#-ルームへの入室)   |  POST   | /rooms/seats/take   | ルームへの入室 |o|
| [Rooms seat leave](https://github.com/yuzupom/LightningThunder/wiki/api-v1-Room#-ルームからの退室)   |  POST   | /rooms/seats/leave   | ルームからの退室 |o|

### Room
|                               | Method |     URL        |    Abstract        |Implemented?|
|:-----------------------------:|:------:|:--------------:|:------------------:|:----------|
| [Room detail](https://github.com/yuzupom/LightningThunder/wiki/api-v1-Room#-入室しているルームの情報の取得)   |  GET   | /room   | 入室しているルームの情報の取得 |o|
| [Room start](https://github.com/yuzupom/LightningThunder/wiki/api-v1-Room#-npcを入れて開始)   |  POST   | /room/start   | NPCを入れて開始 |×(廃止)|

### Game
|                               | Method |     URL        |    Abstract        |Implemented?|
|:-----------------------------:|:------:|:--------------:|:------------------:|:----------|
| Game start   |  POST   | /game/start   | NPCを入れて開始 |?|
| Game finger   |  POST   | /game/finger   | 指の数を指定 |?|
| Game name   |  POST   | /game/name   | 推理時にドラゴンの名前を指定する |?|
| Game ok   |  POST   | /game/ok   | ラウンド終了を了解する |?|

### Dragons
|                               | Method |     URL        |    Abstract        |Implemented?|
|:-----------------------------:|:------:|:--------------:|:------------------:|:----------|
| Dragons index  |  GET   | /dragons   | ドラゴン一覧の取得 |?|


**Notes**
* game関連のAPI作成完了してたらImplementedに丸入れてリンクしといてください(2015-04-26 07:00 @gozagoza)

**変更履歴**
* Dragonsを追記(2015-04-26 07:40 @gozagoza)
* API一覧が欲しかったので作成(2015-04-26 07:00 @gozagoza)