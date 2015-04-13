https://lightning-thunder.herokuapp.com/api/v1/~~~

* [to header5](#header5)
* [to](#1)

### header5
### create new user
##<a id="#1">新規ユーザーの作成/ユーザーの名前の変更</a>
##<a id="1">新規ユーザーの作成/ユーザーの名前の変更</a>
### 例
POST /users?user[display_name]=小柳の国
### return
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