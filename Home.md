# 仕様メモ

## Login

* facebook
* twitter
* google

## model

### douzou
* id
* name
* address
* pictures[]
* users[]
* comments[]
* recommends[]

### pictures
* id
* picture_link
* douzou_id

### users
* id
* user_name
* douzou_id

### comments
* id
* douzou_id
* comment
 
### recommends
* id
* douzou_id
* reco_points

## 遷移
# top
* recommendation
* link
    * new
    * user
# user

# new
* 遷移する際に座標を取得
* 座標から近くのdouzou情報を取得し、あればリストアップmodal。なければform
* formに座標(、そして選択したdouzou情報)が入っている
* registerボタンを押したらshowへ

# show
* douzou情報が入っている