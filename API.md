## エンジン
### ダジャレか判定するAPI
#### URI
/judge/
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
  status: String,
  message: String,
  is_dajare: Boolean,
  include_sensitive: Boolean,
  sensitive_tags: [String,],
}
```

- status : `OK` or `error`
- message : `success` or error message

### ダジャレを評価するAPI
#### URI
/eval/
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
  status: String,
  message: String,
  score: Number,
}
```

- status : `OK` or `error`
- message : `success` or error message

### ダジャレをカタカナに変換するAPI
#### URI
/reading/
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
  status: String,
  message: String,
  reading: String,
}
```

- status : `OK` or `error`
- message : `success` or error message