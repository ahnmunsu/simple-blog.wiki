## views 디렉토리 생성
```
ec2-user:~/environment/simpleBlog (master) $ mkdir views
```
## home.ejs 파일 생성
```
ec2-user:~/environment/simpleBlog (master) $ touch views/home.ejs
```
## home.ejs 파일 작성
```html
<h1>Hello home page!</h1>
```
## app.js 파일 수정
```javascript
var express = require("express");
var app = express();

app.set('view engine', 'ejs');

app.get("/", function(req, res) {
    res.render("home");
})

app.listen(process.env.PORT, "0.0.0.0", function() {
    console.log("Simple Blog Server Has Started!");
})
```
## 서버 재시작 후 웹 접속 결과
![web](https://github.com/ahnmunsu/simple-blog/blob/master/wiki_img/day1_home_ejs.png)