## エンジン
### ダジャレか判定するAPI
#### URI
/dajare/judge/
#### method
GET
#### query
* dajare: String, // ダジャレと思われる１文
#### headers
```
'Content-Type':'application/json'
```
#### Response
```json
{
  is_dajare: Boolean,
  include_sensitive: Boolean,
  sensitive_tags: [String,],
  status: String,
}
```
statusは解析が成功したか否かの判別。OKで解析成功，NGで失敗。

### ダジャレを評価するAPI
#### URI
/dajare/eval/
#### method
GET
#### query
* dajare: String, // ダジャレ
#### headers
```
'Content-Type':'application/json'
```
#### Response
```json
{
  score: Number,
  status: String,
}
```
statusは解析が成功したか否かの判別。OKで解析成功，NGで失敗。

### ダジャレをカタカナに変換するAPI
#### URI
/dajare/reading/
#### method
GET
#### query
* dajare: String,
#### headers
```
'Content-Type':'application/json'
```
#### Response
```json
{
  reading: String,
  status: String,
}
```
statusは解析が成功したか否かの判別。OKで解析成功，NGで失敗。