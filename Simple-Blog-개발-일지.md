# 1일차
## ejs와 express 모듈이 설치된 기본 node.js 앱 작성

#### 디렉토리 만들기
```
ec2-user:~/environment $ mkdir simpleBlog
ec2-user:~/environment $ cd simpleBlog
ec2-user:~/environment/simpleBlog $
```
#### npm 초기화
```
ec2-user:~/environment/simpleBlog $ npm init
This utility will walk you through creating a package.json file.
It only covers the most common items, and tries to guess sensible defaults.

See `npm help json` for definitive documentation on these fields
and exactly what they do.

Use `npm install <pkg> --save` afterwards to install a package and
save it as a dependency in the package.json file.

Press ^C at any time to quit.
name: (simpleBlog) 
Sorry, name can no longer contain capital letters.
name: (simpleBlog) simpleblog
version: (1.0.0) 
description: Simple Blog
entry point: (index.js) app.js
test command: 
git repository: 
keywords: 
author: Munsu Ahn
license: (ISC) 
About to write to /home/ec2-user/environment/simpleBlog/package.json:

{
  "name": "simpleblog",
  "version": "1.0.0",
  "description": "Simple Blog",
  "main": "app.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "Munsu Ahn",
  "license": "ISC"
}


Is this ok? (yes)
```
#### ejs, express 모듈 설치
```
ec2-user:~/environment/simpleBlog $ npm install ejs express --save
simpleblog@1.0.0 /home/ec2-user/environment/simpleBlog
├── ejs@2.6.1 
└─┬ express@4.16.4 
  ├─┬ accepts@1.3.5 
  │ ├─┬ mime-types@2.1.21 
  │ │ └── mime-db@1.37.0 
  │ └── negotiator@0.6.1 
  ├── array-flatten@1.1.1 
  ├─┬ body-parser@1.18.3 
  │ ├── bytes@3.0.0 
  │ ├─┬ http-errors@1.6.3 
  │ │ └── inherits@2.0.3 
  │ ├─┬ iconv-lite@0.4.23 
  │ │ └── safer-buffer@2.1.2 
  │ └── raw-body@2.3.3 
  ├── content-disposition@0.5.2 
  ├── content-type@1.0.4 
  ├── cookie@0.3.1 
  ├── cookie-signature@1.0.6 
  ├─┬ debug@2.6.9 
  │ └── ms@2.0.0 
  ├── depd@1.1.2 
  ├── encodeurl@1.0.2 
  ├── escape-html@1.0.3 
  ├── etag@1.8.1 
  ├─┬ finalhandler@1.1.1 
  │ └── unpipe@1.0.0 
  ├── fresh@0.5.2 
  ├── merge-descriptors@1.0.1 
  ├── methods@1.1.2 
  ├─┬ on-finished@2.3.0 
  │ └── ee-first@1.1.1 
  ├── parseurl@1.3.2 
  ├── path-to-regexp@0.1.7 
  ├─┬ proxy-addr@2.0.4 
  │ ├── forwarded@0.1.2 
  │ └── ipaddr.js@1.8.0 
  ├── qs@6.5.2 
  ├── range-parser@1.2.0 
  ├── safe-buffer@5.1.2 
  ├─┬ send@0.16.2 
  │ ├── destroy@1.0.4 
  │ └── mime@1.4.1 
  ├── serve-static@1.13.2 
  ├── setprototypeof@1.1.0 
  ├── statuses@1.4.0 
  ├─┬ type-is@1.6.16 
  │ └── media-typer@0.3.0 
  ├── utils-merge@1.0.1 
  └── vary@1.1.2 

npm WARN simpleblog@1.0.0 No repository field.

```
#### 여기까지 완료 후에 아래와 같이 확인
```
ec2-user:~/environment/simpleBlog $ cat package.json 
{
  "name": "simpleblog",
  "version": "1.0.0",
  "description": "Simple Blog",
  "main": "app.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "Munsu Ahn",
  "license": "ISC",
  "dependencies": {
    "ejs": "^2.6.1",
    "express": "^4.16.4"
  }
}
```
#### app.js 생성
```
ec2-user:~/environment/simpleBlog $ touch app.js
```
#### 에디터에서 app.js 파일 열고 아래와 같이 작성
```javascript
var express = require("express");
var app = express();

app.get("/", function(req, res) {
    res.send("this will be the blog page soon!");
})

app.listen(process.env.PORT, "0.0.0.0", function() {
    console.log("Simple Blog Server Has Started!");
})
```
#### app.js 실행
```
ec2-user:~/environment/simpleBlog (master) $ node app.js
Simple Blog Server Has Started!
```
#### 웹 브라우저로 서버에 접속
자신의 PORT 환경 변수는 아래 명령어로 확인 가능
```
ec2-user:~/environment $ echo $PORT
8080
```
#### 웹 페이지 확인
![web](https://github.com/ahnmunsu/simple-blog/blob/master/wiki_img/day1_web_test.png)
**AWS EC2를 외부에서 접근하려면 security group 설정에서 허용해줘야 한다. 기본 설정은 Cloud9 쪽 접속을 제외하고 모두 drop이다.**

## home.ejs 추가
#### views 디렉토리 생성
```
ec2-user:~/environment/simpleBlog (master) $ mkdir views
```
#### home.ejs 파일 생성
```
ec2-user:~/environment/simpleBlog (master) $ touch views/home.ejs
```
#### home.ejs 파일 작성
```html
<h1>Hello home page!</h1>
```
#### app.js 파일 수정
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
#### 서버 재시작 후 웹 접속 결과
![web](https://github.com/ahnmunsu/simple-blog/blob/master/wiki_img/day1_home_ejs.png)

## header.ejs footer.ejs 추가
모든 페이지에 고정적으로 상하단에 들어갈 작업을 header, footer로 분리한다.
#### home.ejs 수정
```html
<% include ./partials/header %>

<h1>Hello home page!</h1>

<% include ./partials/footer %>
```
#### header.ejs footer.ejs 작성
```
ec2-user:~/environment/simpleBlog (master) $ mkdir views/partials
ec2-user:~/environment/simpleBlog (master) $ touch views/partials/header.ejs
ec2-user:~/environment/simpleBlog (master) $ touch views/partials/footer.ejs
```
header.ejs
```html
<!DOCTYPE html>
<html>
    <head>
        <title>Simple-Blog</title>
    </head>
    
    <body>
```
footer.ejs
```html
    <p>TradeMark Simple-Blog 2018</p>
    </body>
</html>
```
#### 서버 재시작 후 웹 접속 결과
![web](https://github.com/ahnmunsu/simple-blog/blob/master/wiki_img/day1_header_footer.png)

## 부트스트랩 Bootstrap 4 추가
HTML, CSS, JS 라이브러리인 Bootstrap 추가
#### header.ejs 수정
```html
<!DOCTYPE html>
<html>
    <head>
        <title>Simple-Blog</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css" integrity="sha384-Gn5384xqQ1aoWXA+058RXPxPg6fy4IWvTNh0E263XmFcJlSAwiGgFAW/dAiS6JXm" crossorigin="anonymous">
    </head>
    
    <body>
```
#### footer.ejs 수정
```html
        <p>TradeMark Simple-Blog 2018</p>
        
        <script src="https://code.jquery.com/jquery-3.2.1.slim.min.js" integrity="sha384-KJ3o2DKtIkvYIK3UENzmM7KCkRr/rE9/Qpg6aAZGJwFDMVNA/GpGFF93hXpG5KkN" crossorigin="anonymous"></script>
        <script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.12.9/umd/popper.min.js" integrity="sha384-ApNbgh9B+Y1QKtv3Rn7W3mgPxhU9K/ScQsAP7hUibX39j7fakFPskvXusvfa0b4Q" crossorigin="anonymous"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/js/bootstrap.min.js" integrity="sha384-JZR6Spejh4U02d8jOt6vLEHfe/JQGiRRSQQxSfFWpi1MquVdAyjUar5+76PVCmYl" crossorigin="anonymous"></script>
    </body>
</html>
```
상세한 내용은 [부트스트랩 공식 페이지](https://getbootstrap.com/docs/4.0/getting-started/introduction/)에서 확인한다.

#### 서버 재시작 후 웹 접속 결과
![web](https://github.com/ahnmunsu/simple-blog/blob/master/wiki_img/day1_bootstrap.png)
적용 후 폰트에 변화가 생겼다.

## navbar 추가
메뉴 선택, 가입, 로그인, 로그아웃 등을 선택할 수 있는 navbar를 추가한다.  
일단은 디자인만 기능 연결은 나중에...  
웹 브라우저 사이즈가 작아지면 메뉴를 압축해서 보여주는 햄버거 아이콘을 표시한다.  

#### header.ejs 수정
```html
<!DOCTYPE html>
<html>
    <head>
        <title>Simple-Blog</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css" integrity="sha384-Gn5384xqQ1aoWXA+058RXPxPg6fy4IWvTNh0E263XmFcJlSAwiGgFAW/dAiS6JXm" crossorigin="anonymous">
    </head>
    
    <body>
        <nav class="navbar navbar-expand-lg navbar-light bg-light">
            <a class="text-secondary navbar-brand" href="#">Simple-Blog</a>
            <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
                <span class="navbar-toggler-icon"></span>
            </button>
            
            <div class="collapse navbar-collapse" id="navbarText">
                <ul class="navbar-nav mr-auto">
                    <li class="nav-item">
                        <a class="nav-link" href="#">Posts</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#">About</a>
                    </li>
                </ul>
               <ul class="navbar-nav ml-auto">
                    <li class="nav-item">
                        <a class="nav-link" href="#">Sign in</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#">Login</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#">Logout</a>
                    </li>                    
                </ul>                
            </div>
        </nav>
```

#### 서버 재시작 후 웹 접속 결과
브라우저 크기 large 기준
![web](https://github.com/ahnmunsu/simple-blog/blob/master/wiki_img/day1_navbar_lg.png)
브라우저 크기 middle 기준 (메뉴 선택이 없어지고 오른쪽에 햄버거가 생긴다.)
![web](https://github.com/ahnmunsu/simple-blog/blob/master/wiki_img/day1_navbar_md.png)

#### 참고 References
* https://stackoverflow.com/questions/19733447/bootstrap-navbar-with-left-center-or-right-aligned-items
* https://getbootstrap.com/docs/4.0/components/navbar/

## navbar 하단 이미지 추가
#### 배너 이미지 복사
```
ec2-user:~/environment/simpleBlog (master) $ mkdir public
ec2-user:~/environment/simpleBlog (master) $ mkdir public/images
ec2-user:~/environment/simpleBlog (master) $ cp <배너 이미지 파일 이름> public/images/banner-image.jpg
```
#### app.js 수정
app.use(express... 부터 추가한다.
```javascript
var express = require("express");
var app = express();

app.use(express.static("public"));
......
```
#### header.ejs 수정
마지막 부분에 <img src=... 부터 추가한다.
```html
.......
                    <li class="nav-item">
                        <a class="nav-link" href="#">Logout</a>
                    </li>                    
                </ul>                
            </div>
        </nav>
        <img src="/images/banner-image.jpg" class="img-fluid" alt="banner-image">
```
#### 웹 접속 결과
![web](https://github.com/ahnmunsu/simple-blog/blob/master/wiki_img/day1_banner_image.png)
