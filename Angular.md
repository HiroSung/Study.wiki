Angular SPA (Single Page Application)

# 개요
1. front-end
    - Angular, React, Vue.js  3파전.
2. front-end의 history
    - **웹표준**. 브라우저. Chrome. MVC pattern. 등 
    - 완전히 거듭나고 있음. 개발자 영역으로 넘어옴.
    - 웹표준 : HTML5: W3C Recommendation (https://html.spec.whatwg.org/multipage/)
3. Angular...
    - angular.io. 구글이 만듬
    - 2010년도 후반에 jquery의 모델과는 다른 mvc의 시작은 backbone.js 이다. (backbonejs.org). jQuery의 시작을 바꾼것.
    - 그 다음 embarjs
    - 그 다음으로 angularjs 나옴. Angular2와는 다름. 성능의 문제 발생. 
    - React : F/B은 사용자를 50억명 기반으로 만들겠다는 범위로 설계함. 그래서 만든것은 react임. O2O는 react로 가고 있음. why? 개발자가 많음.
    - Vue.js : 중국人 만든언어. 개발자 관점에서 쉬움.
    - **Angular는 TypeScript** 이다.
    - 배울 내용
        Web Application (Framework)
        HTML / CSS / Javascript
        EcmaScript6 / TypeScript / Node.js
        Angular CLI / NPM
        Angular 5.x (6.x)... 현재는 8.x : Components, Router, Service (Dependency Injection / Reactive Programming), Forms (Angular Form / Reactive Form)

# 시작하기.
- https://angular.io/ : 교재는 6버젼. 5이후부터 많이 바뀜
- https://poiemaweb.com/ 저자 이웅모. 포이에마. 사이트에 너무나~~~ 잘 정리되어 있음.

# 사전지식
- 웹의 발전. 2010년도 웹표준이 만들어진 시점.
- 웹표준. W3C. HTML5/CSS3/EcmaScript5
- Web Components : https://d2.naver.com/helloworld/188655, https://www.webcomponents.org/. 미래의 웹 환경을 바꿀것이라 예상. devide and concom. 화면을 분리하여 적용한다. (예. div 단위로 개발)
- Angular에는 web components 개념이 적용되어 있음. 
- 웹 컴포넌트 : 웹 페이지를 특정 뷰 단위로 분리 가능하게 해 줌.  Custom Elements, HTML Imports, Template, Shadow DOM 
- ECMA 스크립트에 대하여. (European Computer Manufacturers Association) 97년도에 중재를 시작함. ES5 완성. ES6 기능추가. 
- ECMAscript 2015, 2016 소개 : Modules, Classes, Arrow Functions(=>) 람다식 문법 지원, Let and Const 새로운 변수 선언 키워드, Default/Rest/Spread 함수파라미터 세 가지 새로운 기능.
- Angular ES6를 그대로 사용하지 않음. but  React는 그대로 사용해서 복잡.

# 개발환경
- vscode, nodejs 설치

# Javascript / ES6 / TypeScript
## Javascript
- javascript는 변수의 type을 알면 됨. (숫자, 문자, 배열, 함수, object)
- 데이터는 object 단위로 전달됨.

``` javascript
// 변수의 3가지 Type
// 1. 숫자
var my_number = 3;
var my_number2 = 3.14;
console.log( typeof my_number);
console.log( typeof my_number2);

// 2. 스트링 타입
var my_string = 'Hello World';

console.log( my_string);
console.log( my_string.replace('World', 'EXO'));

// 3. Object 타입
// 3.1 Object 타입 세 가지
// 3.1.1 배열 array - 데이터를 다루기 위함.
var my_arry = [1, 2, 3, 4, 5];

// 3.1.2 함수
var my_function = function ( a, b) { // 함수 표현식 - 선언전 사용 불가. 명확하여 선호함.
    return a + b;
};

// function 없애고 =>  적고 body 작성 : ES6 에서 나온것. 람다식 문법
var my_function3 = (a, b) => {
    return a + b;
};

function my_function2 (a, b) { // 함수 선언식 - 선언전에 사용가능. hoisting 가능.
    return a + b;
}

console.log( my_function( 1, 2));

// 3.1.3 Object 객체
var my_object = { // {} 중괄호 사용
    title: '오늘은 교육중',
    author: 'DO',
    likes: 100,
    tags: ['javascript', 'angular', 'education'],
    replys: [
        { author: 'Lee', content: '너는 왜'},
        { author: 'Gowang', content: '너나 잘 하세요'}
    ] 
}; 
```
## EM6
- let, const 추가됨.
    - const 처음 정의된 값을 변경할 수 없음
    - 재할당이 필요한 변수는 let으로 정의.

## TypeScript
- Type을 가지고 있는 스크립트임.
    - number, string, boolean, array, function, object
- **변수명: 타입명 = value**
- **const 함수명 = function(변수:타입): 리턴타입 { ...  };**
``` typescript
// 데이터타입
// number, string, boolean, array, function, object
// - 변수명: 타입명

const my_number_ts: number = 3;

const my_string_ts: string = 'hello world';

const my_array_ts: Array<number> = [1, 2, 3, 4];
const my_array2_ts: Array<number> = [1, 2, 3, 'kim'];  // -> error

const my_object_ts: Object = {
    title: 'hello',
    author: 'kim'
}

const my_object2_ts: any = {
    title: 'hello',
    author: 'kim'
} 

const my_func = function(a: number, b: number): number {
    return a + b;
};
```
- 코딩의 차이
    - 변수명을 이해할 수 있는 명칭으로 정의함. my_func_list... etc
    - stackoverfllow 많이 참조하였으면 함. 

# Angular CLI (https://cli.angular.io/)
- 배포환경과 개발환경이 상이해지고 있음. 
- 스캐폴딩 툴 : webpack 과 같은 툴로 통합되고 있음.

## angular CLI 설치 : 설치되는 CLI 버젼을 체크해야 함. 
- 설치
> npm install -g @angular/cli
- cli project 생성 (현재 디렉토리)
> ng new hello-angular 
> routing - NO
> CSS - SCSS
> // 관련된 파일들이 생성됨.
```
 vscode에서 오픈폴더 - 만든 폴더 선택
    - node_modules : library
    - root : 설정파일
    - e2e : test 관련 파일
    - src : 개발과 관련된 파일
```

## 개발환경 (웹 서버가 필요한)
- 개발환경 구성하기 위한 웹서버 구성.
> ng serve --open
``` typescript
D:\hello-angular>ng serve
10% building 3/3 modules 0 activei ｢wds｣: Project is running at http://localhost:4200/webpack-dev-server/
i ｢wds｣: webpack output is served from /
i ｢wds｣: 404s will fallback to //index.html

chunk {main} main.js, main.js.map (main) 47.8 kB [initial] [rendered]
chunk {polyfills} polyfills.js, polyfills.js.map (polyfills) 264 kB [initial] [rendered]
chunk {runtime} runtime.js, runtime.js.map (runtime) 6.15 kB [entry] [rendered]
chunk {styles} styles.js, styles.js.map (styles) 10 kB [initial] [rendered]
chunk {vendor} vendor.js, vendor.js.map (vendor) 3.81 MB [initial] [rendered]
Date: 2020-01-20T05:56:17.394Z - Hash: 3a64ed6363a44f91c693 - Time: 5445ms
** Angular Live Development Server is listening on **localhost:4200**, open your browser on http://localhost:4200/ **
i ｢wdm｣: Compiled successfully.
```
- chrome에서 http://localhost:4200 호출하면 페이지 조회됨.
- 소스를 수정하면 바로바로 반영됨.
- 배포는 별도로 있음.

## 컴포넌트
- 세부적으로 구성하는 것이 좋음.
- sample은 app 하나의 component 를 구성한것임. 컴포넌트 하나가 하나의 디렉토리이다 -- 그러면 중복되는 폴더가 많아지는데요?
- 컴포넌트(화면)는 계층적이다. 
        - 그래서 상단/메뉴/컨텐츠/바틈 으로 구성하더라도 root 의 컴포넌트가 필요하다. 
        - root/ top/left/content/footer. 그래서 5개의 컴포넌트가 최소 필요. 로긴은 top에 속한 컴포넌트.
        - 구성하기 나름.
- app/app.components. (아래의 3개의 파일이 하나의 set이 됨)
    - .html
    - .scss
    - .ts
- app/app.module.ts : 하나의 application과 관련된 모듈. 여러개의 모듈로 만들면 raise loading 을 구성할 수 있음.
- 대부분 소문자로 만듬.
- **컴포넌트명.components.* 로 생성됨.**

### ng generate
- 컴포넌트 추가 생성하기
> ng generate component 이름
``` typescript
D:\hello-angular>ng g c header
CREATE src/app/header/header.component.html (21 bytes)
CREATE src/app/header/header.component.spec.ts (628 bytes)
CREATE src/app/header/header.component.ts (270 bytes)
CREATE src/app/header/header.component.scss (0 bytes)
UPDATE src/app/app.module.ts (396 bytes)
```
- header.component.ts 파일이 중요함.  데이터가 위치하게 되는 파일. 클래스로 만들어지고 컴포넌트 이름을 카멜형태로 만들어짐.
``` typescript
import { Component, OnInit } from '@angular/core';

@Component({
  selector: **'app-header'**,  ==> **태그의 이름임**
  templateUrl: './header.component.html',
  styleUrls: ['./header.component.scss']
})
export class **HeaderComponent **implements OnInit {

  constructor() { }

  ngOnInit() {
  }

}
``` 
- app.component.html 안에
> <pre> <app-header></app-header>  추가</pre>
- 이런 식으로 ... 진행합니다. 쉽다!
- *.html 파일만 보더라도 어떠한 내용으로 구성되어 있는지 가독성이 있음.

### demo
- Front-end 개발은 종합적인 예술임.
- 만들어진 화면을 angular로 바꾸는 작업을 하고자 함. 
- bootstrap : 디자인 적인 관점의 컴포넌트

***
# Node.js & npm

## Node.js
- 2008년 chrome v8 발표. v8의 js 엔진이 200배 빨라짐에 따라 라이언달이 Node.js 발표.
- node.js 는 javascript을 OS로 포팅한 것임.
- node.js는 비동기식으로 동작하여 논블로킹I/O 처리.

## npm (https://npmjs.com)
- javascript library를 모아둔 centeral repository.
- 주로 이슈가 되는 javascript lib 찾아 볼 수 있음. 예) lodash. rxjs. ... 
- node.js 용 vs 브라우저용 js 또는 모두 지원하는 universal 라이브러리로 구분. rxjs는 모두 사용.
- npm으로 설치되면 project root에 package.json 파일이 있음.
    - package.json 은 javascript 프로젝트의 메인설정파일임.
- 설정파일...
    - .json 스타일로.
    - yaml : 최근에는 phthon의 문법을 사용하여 정의함. spring boot. 

# ECMAScript 6

## script
- 백틱이 생성됨('')
    - 스트링 이터폴레이션이 가능함.  '내 나이는 ${this.age} 입니다' 
- 객체를 사용하는 경우 : 아래 예제 1번과 2번은 동일한 결과
```typescript
  test(first: string, second:string): any {
    // 1번
    // const result = {
    //   first: first,
    //   second: second
    // }
    // return result;
    // 2번
    return {first, second};
  }
```
    - 함수를 value로 가능 : age, age2는 같은 것임.
```
  post = {
    title: '아이유',
    author: 'IU',
    likes: 30, 
    age: function (a, b) {
      return a + b;
    }, 
    age2 (a, b) {
      return a+b;
    }

  }
```
## 객체 디스트럭처링
```typescript
  test2(first: string, second:string):any {
    // 배열을 해체해서 담는 경우.
    const a = [1,2,3];
    const b = a[0];
    const c = a[1];
    const d = a[3];

    // 위의 코드를 아래와 같이 변경 가능
    const [e,f,g] = a;
  }
```

## 클래스 (3.9)
- 데이터와 메소드로 이루어짐

## 프로미스
- 자바스크립트는 비동기 처리를 위해 콜백 함수를 사용함.
- 콜백 패턴은 가독성이 나쁘고 비동기 처리 중 발생한 에러의 예외처리가 곤란

## 모듈 (3.14)

## Babel과 Webpack

### Babel (babeljs.io)
- 트랜스파일러

### Webpack  (webpack.js.org)
- 모듈 번들러


# TypeScript
- TypeScript > ES6 > ES5
- 데코레이터 형태(또는 어노테이션)으로 설정할 수 있음.

# Angular의 파일구조와 처리 흐름
- 폴더구조
- main.ts
```typescript
import { enableProdMode } from '@angular/core';
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';

import { AppModule } from './app/app.module';
import { environment } from './environments/environment';

if (environment.production) { // 개발/상용 구분 여부
  enableProdMode();
}

platformBrowserDynamic().bootstrapModule(AppModule) 
  .catch(err => console.error(err));
```
- polyfills.ts
    - 크로스 브라우징을 위한 웹표준을 제공 임포트 역할.
- app.module.ts
    - App에서 사용하는 콤포넌트 로딩 및 정의

# 컴포넌트
> > 컴포넌트는 화면이다. 
- typescript는 데이터를 가지고 있으며, view페이지에서 {{ }} 형태는 데이터가 바인딩 되어 있는 것임.
- 컴포넌트가 데이터를 주고 받는 방법.
- 데이터바인딩을 템플릿팅이라 함.

## 바인딩
- {{expression}}
- [property]="expression"
- (event)="handler"
- [(ngModel)]="property"

### 1. 인터폴레이션
### 2. 프로퍼티 바인딩
```html
<img [src]="imgSrc">
```
```typescript
export class AppComponent {
  imgSrc = '/assets/IU.jpg'
}  
```
### 3. 이벤트 바인딩
```html
<a (click)='btnSiginClicked()'>Sign In</a>
```
```typescript
export class AppComponent {
  title = '환영합니다.'
  name = '어밴저스'
  age = 30
  myString = `Hello! ${this.name}.`

  btnSiginClicked() {
    this.myString = '아이유';
  }
}
```
### 4. 양방향 바인딩 (p.231)
- 데이터가 바뀌어도 화면이 바뀌고 화면이 바뀌어도 데이터가 바뀌는 것.
- FormsModule를 module.ts 파일에 추가해야 함.
```app.module.ts
import { FormsModule } from '@angular/forms';
@NgModule({
  imports: [
    FormsModule 
  ],
})
```
```html
<input type='text' [(ngModel)]='initInputString'>
<span>{{initInputString}}</span>
```
```typescript
export class AppComponent {
  initInputString = '이름을 입력하세요.'
}
```
- input text에 값을 입력하면 span 안의 {{initInputString}} 값도 함께 변경됨.
- 반복해서 보여지는 데이터
    - ngFor
    - ngIf

## 컴포넌트간 상태공유
### 룰
- 부모가 자식에게만 공유할 수 있음.
- 할아버지가 자식에게 주려면, 할아버지 - 아버지 - 자식 에게 전달해야 함.
- 자식은 부모에게만 전달할 수 있음.
- Service 처리함
### 부모가 자식에게
- 부모가 자식을 호출하는 html에 [자식이 받을 변수명]='부모 컴포넌트에 정의된 넘길 값' 
```html
<app-content [colors]='objFavoriteColors'></app-content>
```
- 자식의 components.ts 파일에 정의함
```typescript
export class ContentComponent implements OnInit {
  @Input()
  colors:any = {}
}
```

### 자식 데이터를 부모에게 (p.267)

### Stateful 컴포넌트와 Stateless 컴포넌트
#### Stateful 컴포넌트
- 데이터를 가지고 있는 컴포넌트
- 그때 그때 다르다

#### Stateless 컴포넌트
- 데이터를 가지고 있지 않는 컴포넌트



# 참고
1. [웹 프론트엔드 기술스택 선택] (https://ingeec.tistory.com/107)
2. [Angular 저자 - 이웅모. 포이에마웹] (https://poiemaweb.com)
3. Angular F/B 동호회 - 리쿠루팅.
4. 사내포탈에서 사용할 수 있을지는 고민해야 함. **Angular는 SPA 모듈이다.**
5. StackBlitz







----
HuCloud 김순곤 강사. 1/20~22. 한국정보기술원.


