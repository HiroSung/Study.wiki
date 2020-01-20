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

# javascript 소개
- javascript는 변수의 type을 알면 됨. 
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



# 참고
1. [웹 프론트엔드 기술스택 선택] (https://ingeec.tistory.com/107)






----
김순곤 강사. 1/20~22. 한국정보기술원.


