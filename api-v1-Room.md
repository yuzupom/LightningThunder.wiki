###緒言  
いずれのAPIもログインが必須です  
current_userとは自分自身のことです（言い換えると、APIのリクエストを飛ばしたひとのことです）  

#メニュー
* [新規ルームの作成](#1)
* [ルーム一覧の取得](#2)    
製作中
* [ルームへの入室](#3)
* [入室しているルームの情報の取得](#4)

#API
##<a name="1"> 新規ルームの作成
### 表記
POST rooms  
* required  
    * room[number_of_players]=integer  
      部屋の収容人数  
      今回は４人戦のみなので、必ず４を指定してください  
* option  
    * room[creater_id]=integer  
      製作者のid  
      省略した場合はcurrent_userのidになります  
    * room[name]=文字列  
      ルームの名前  
      省略した場合は"room\##{id}"になります  

### URL例  
POST https://lightning-thunder.herokuapp.com/api/v1/rooms?room[number_of_players]=4   
### 例の返り値
{
　"id": 45,  
　"creater_id": 1,  
　"room_status_id": 10,  
　"name": "room#45",  
　"number_of_players": 4,  
　"created_at": "2015-04-15T01:07:05.297Z",  
　"updated_at": "2015-04-15T01:07:05.327Z",  
　"room_status_name": "WaitingForPlayers",  
　"room_status_names":[  
　　"CreatingRoom",  
　　"WaitingForPlayers",  
　　"BeginingGame",  
　　"PlayingGame",  
　　"EndingGame",  
　　"Closed",  
　　"Error-Somthing happenes"  
　],  
　"creater":{  
　　"id": 1,  
　　"display_name": "ななしさんの国",  
　　"room_id": 45,  
　　"win_count": 0,  
　　"lose_count": 0,  
　　"created_at": "2015-04-13T06:17:19.780Z",  
　　"updated_at": "2015-04-13T06:17:19.786Z"  
　},  
　"entried_users":[  
　　{  
　　　"room_id": 46,  
　　　"id": 1,  
　　　"display_name": "ななしさんの国",  
　　　"win_count": 0,  
　　　"lose_count": 0,  
　　　"created_at": "2015-04-13T06:17:19.780Z",  
　　　"updated_at": "2015-04-15T01:12:51.117Z"  
　　}  
　]  
}   

### エラー  
！未製作です！  
すでに他のroomにエントリーしている場合   
### コメント  
entried_usersは、この部屋に入室しているuserの一覧です  
配列であることに注意してください　（この段階では要素は１つしかありません） 

room_status_nameは、部屋の状態です  

* "CreatingRoom"
    * 部屋が製作中であることを表します。
     現在は参照されることはありません。
* "WaitingForPlayers"  
    * 部屋が完成し、他プレイヤーを募集している状態です。  
* "BeginingGame"  
    * プレイヤーの募集を締め切った状態です。  
* "PlayingGame"  
    * ゲーム中です。
* "EndingGame"  
    * ゲームを終え、プレイヤーが（成績を見る等のために）残っている状態です。    
     将来、閲覧モードを作ったなら、この状態以降は閲覧することができません。  
* "Closed"  
    * 部屋がなくなった状態です。  
* "Error-Somthing happenes"  
    * なにかしらのエラーが起きてしまった状態です。  

***
##<a name="2"> ルーム一覧の取得
### 表記
GET rooms
* required  
    * (none)
* option  
    * (none)
  
### URL例  
GET https://lightning-thunder.herokuapp.com/api/v1/rooms  

### 例の返り値  
[  
　{  
　　"id": 43,  
　　"creater_id": 1,  
　　"room_status_id": 10,  
　　"name": "room#43",  
　　"number_of_players": 4,  
　　"created_at": "2015-04-13T07:00:02.883Z",  
　　"updated_at": "2015-04-13T07:00:02.895Z",  
　　"room_status_name": "WaitingForPlayers",    
　　"room_status_names":[  
　　　"CreatingRoom",   
　　　"WaitingForPlayers",   
　　　"BeginingGame",   
　　　"PlayingGame",   
　　　"EndingGame",     
     "Closed",   
　　　"Error-Somthing happenes"  
　　],    
　　"creater":{  
　　　"id": 1,   
　　　"display_name": "ななしさんの国",   
　　　"room_id": null,   
　　　"win_count": 0,   
　　　"lose_count": 0,  
　　　…  
　　},  
　　"users":[]  
　},  
　{  
　　"id": 44,  
　　"creater_id": 1,  
　　"room_status_id": 10,  
　　"name": "room#44",  
　　"number_of_players": 4,  
　　"created_at": "2015-04-13T07:00:41.257Z",  
　　"updated_at": "2015-04-13T07:00:41.263Z",  
　　"room_status_name": "WaitingForPlayers",  
　　"room_status_names":[  
　　　"CreatingRoom",   
　　　"WaitingForPlayers",   
　　　"BeginingGame",   
　　　"PlayingGame",   
　　　"EndingGame",     
     "Closed",   
　　　"Error-Somthing happenes"  
　　],    
　　"creater":{  
　　　"id": 1,   
　　　"display_name": "ななしさんの国",   
　　　"room_id": null,   
　　　"win_count": 0,   
　　　"lose_count": 0,  
　　　…  
　　},  
　　"users":[]  
　}  
]    

### コメント  
必要に応じてoptionを追加します。 
言ってね！   