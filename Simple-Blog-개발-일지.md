# 1일차
#### ejs와 express 모듈이 설치된 기본 node.js 앱을 만듭니다.

디렉토리 만들기
```
$ mkdir simpleBlog
$ cd simpleBlog
```
npm 초기화
```
simpleBlog$ npm init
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
ejs, express 모듈 설치
```
simpleBlog $ npm install ejs express --save
simpleblog@1.0.0 /home/ec2-user/environment/temp/simpleBlog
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
여기까지 완료 후에 아래와 같이 확인
```
simpleBlog $ cat package.json 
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