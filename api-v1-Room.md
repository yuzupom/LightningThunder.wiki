#注意  
いずれのAPIもログインが必須です  
#メニュー
* [新規ルームの作成](#1)

#POST
##<a name="1"> 新規ルームの作成
### 表記
POST rooms

* required  
    * room[number_of_players]=integer  
      部屋の収容人数  
      今回は４人戦のみなので、４を指定してください  
* option  
    * room[creater_id]=integer  
      製作者のid  
      省略した場合はcurrent_userのidになります  
    * room[name]=文字列  
      ルームの名前  
      省略した場合は"room\##{id}"になります  
### URL例
POST https://lightning-thunder.herokuapp.com/api/v1/room
### 例の返り値
{  
"id": 1,  
"display_name": "小柳の国",  
"room_id": null,  
"win_count": 0,  
"lose_count": 0,  
"remember_token": "8d9833381ae4db02e1d86a09e459d81429fb2607",  
"created_at": "2015-04-12T08:43:50.658Z",  
"updated_at": "2015-04-12T08:43:50.667Z"  
}
### コメント
この初めてAPIを呼ぶとremember_tokenがcookieに保存されます
２回目以降は単にdisplay_nameが更新されるだけです
このAPIを呼ぶことでセッションが確立し、cookieが破棄されるまで、ログインが継続します

***

#作成中
#GET
##<a name="10"> ユーザーの情報
### 表記
GET /users/find
* required

(none)

* option
user[id]
　id番号から探します

　user[display_name]

　display_nameから探します
### 例の返り値
{
"id": 1,
"display_name": "小柳の国",
"room_id": null,
"win_count": 0,
"lose_count": 0,
"remember_token": "8d9833381ae4db02e1d86a09e459d81429fb2607",
"created_at": "2015-04-12T08:43:50.658Z",
"updated_at": "2015-04-12T08:43:50.667Z"
}
### コメント
+追加情報#MENU
* [新規ユーザーの作成/ユーザーの名前の変更](#1)

#POST
##<a name="1"> 新規ユーザーの作成/ユーザーの名前の変更  
### 表記
POST users

* required  
(none)
* option  
    * user[display_name]  
      ユーザーの表示名前  
      「国」まで書いて送ってください  
      これが空ならデフォルトのものになります  

### URL例
POST https://lightning-thunder.herokuapp.com/api/v1/users?user[display_name]=小柳の国
### 例の返り値
{  
"id": 1,  
"display_name": "小柳の国",  
"room_id": null,  
"win_count": 0,  
"lose_count": 0,  
"remember_token": "8d9833381ae4db02e1d86a09e459d81429fb2607",  
"created_at": "2015-04-12T08:43:50.658Z",  
"updated_at": "2015-04-12T08:43:50.667Z"  
}
### コメント
この初めてAPIを呼ぶとremember_tokenがcookieに保存されます
２回目以降は単にdisplay_nameが更新されるだけです
このAPIを呼ぶことでセッションが確立し、cookieが破棄されるまで、ログインが継続します

***

#作成中
#GET
##<a name="10"> ユーザーの情報
### 表記
GET /users/find
* required

(none)

* option
user[id]
　id番号から探します

　user[display_name]

　display_nameから探します
### 例の返り値
{
"id": 1,
"display_name": "小柳の国",
"room_id": null,
"win_count": 0,
"lose_count": 0,
"remember_token": "8d9833381ae4db02e1d86a09e459d81429fb2607",
"created_at": "2015-04-12T08:43:50.658Z",
"updated_at": "2015-04-12T08:43:50.667Z"
}
### コメント
+追加情報