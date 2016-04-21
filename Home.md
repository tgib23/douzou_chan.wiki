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

