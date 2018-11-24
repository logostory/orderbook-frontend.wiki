# Frontend의 Test에 대하여

* 작성자: 김성빈
* 작성일: 2018-11-24 PM 9:00~, 11-25 AM 6:20~

## 목차
* [Test](#test)
    * [우리가 말하는 Test란 무엇인가](#우리가-말하는-Test란-무엇인가)
    * [왜 테스트가 필요한가](#왜-테스트가-필요한가)
    * [Test Framework](#test-framework)
* [Javascript Test](#javascript-test)
    * [Javascript 코드를 테스트하는 방법](#javascript-코드를-테스트하는-방법)
    * [ReactJS 컴포넌트를 테스트하는 방법](#reactjs-컴포넌트를-테스트하는-방법)
* [TDD](#tdd)
    * [TDD란 무엇인가](#TDD란-무엇인가)
    * [TDD를 사용하는 이유](#TDD를-사용하는-이유)
    * [TDD 수행 방법 for JS](#tdd-수행-방법-for-js)
        * [무엇을 개발할 지 생각하고 테스트 케이스를 만드는 것이 우선](#무엇을-개발할-지-생각하고-테스트-케이스를-만드는-것이-우선)
        * [가장 쉬운 방법으로 테스트를 구현하기](#가장-쉬운-방법으로-테스트를-구현하기)
        * [소스코드, 테스트코드 리팩토링하기](#소스코드-테스트코드-리팩토링하기)
        * [테스트를 추가해서 기능성을 만족하기](#테스트를-추가해서-기능성을-만족하기)
    * [vs BDD](#vs-bdd)
* [React TDD](#react-tdd)
    * [TDD란 무엇인가](#TDD란-무엇인가)
    * [TDD를 사용하는 이유](#TDD를-사용하는-이유)

## Test

1. 결함을 찾아내기 위해 소프트웨어를 작동시키는 일련의 행위와 절차

2. 테스트는 프로그램이나 시스템이 예상대로 작동할 것이라는 확신을 증진시키는 과정이다.

3. 설계 : 개발 : 테스트 = 30 : 30 : 40 정도의 노력이 들어가야 한다고 함

4. 테스트마다 목표가 다르다. 크게 둘로 나뉜다.

    1. 단위테스트: 의미있는 코드 단위(묶음)이 적절히 기능을 수행할 수 있는지 확인

    2. 인수테스트/통합테스트: 전체 컴포넌트가 조합된 애플리케이션이 실제로 특정 기능을 잘 수행하는지 확인

### 우리가 말하는 Test란 무엇인가

1. 테스트를 효과적으로 진행하기 위해, 코드로 테스트를 작성한다. 덕분에 이후 테스트를 자동화시킬 수 있다.

2. 테스트 케이스에는 `입력 값(when)`, `실행 환경(given)`, `예상된 결과와의 비교(then)` 등이 포함된다.

3. 예시
    ```js
    // 개발 코드
    function sum(a, b) {
      return a + b;
    }
    
    // 테스트 코드 (Jasmine)
    describe('sum()', function() {
      it('두 인자의 합을 반환.', function() {
        expect(sum(3, 5)).toBe(8);
      });
    });
    ```

### 왜 테스트가 필요한가

1. 코드로 작성한 테스트 케이스가 없으면 변경을 일으키는 코드의 side effect를 알기 위해 수동으로 검사해야 한다.

2. `(1)`의 공수가 커도 너무 크고, 지식 노동의 형태보다는 단순 노동 측면이 큰 작업이며 이를 매번 변경이 있을 때마다 수행해야 한다. 

3. 당연하게도 `(2)`의 세 가지의 부작용 모두 프로젝트 일정 지연에 기여한다.

4. `(3)`에 의해 테스트의 효율을 높이기 위해 테스트 케이스가 필요하다.

5. 추가적으로, 코드로 작성된 테스트는 수동 테스트보다 신뢰도가 높고 중복 실행할 확률도 낮으며 테스트의 조합과 순서를 바꾸는 데도 비용이 거의 들지 않는다.

### Test Framework

테스트를 쉽게 할 수 있도록 여러 테스트를 실행하고, 테스트용 함수 및 Hook(Setup, Teardown, Before, After 등)을 제공하고, 단언(assert) 함수를 제공한다.

1. [Jasmine](https://jasmine.github.io/)

    Jasmine은 BDD(behavior-driven development) 프로세스를 지원하는 JS 테스트 프레임워크이다.
    
    ```js
    // 출처: jasmine 공식 홈페이지
    describe("A suite is just a function", function() {
      var a;
    
      it("and so is a spec", function() {
        a = true;
    
        expect(a).toBe(true);
      });
    });
    ```

    설정 방법은 아래와 같다.
    
    ```bash
    npm install --save-dev jasmine # 설치 
    
    node node_modules/jasmine/bin/jasmine init # Jasmine 초기화..? (잘모름) 
    
    "scripts": { "test": "jasmine" } # Jasmine을 테스트 스크립트로 지정 
    
    npm test # 테스트 실행 
    ```

2. [Mocha](https://mochajs.org/)

    Mocha는 비동기 테스트를 쉽게 할 수 있다는 슬로건을 걸고 있다. (안써봐서 모름) 
    
    ```js
    // 출처: Mocha 공식 홈페이지
    beforeEach(function() {
      return db.clear()
        .then(function() {
          return db.save([tobi, loki, jane]);
        });
    });
    
    describe('#find()', function() {
      it('respond with matching records', function() {
        return db.find({ type: 'User' }).should.eventually.have.length(3);
      });
    });
    ```
    
    다른 프레임워크에서 비동기 테스트를 어떻게 지원하는지 안봐서 모르겠지만, 확실히 편하긴 할 것 같다. [추가]: [Chai](https://www.chaijs.com/)의 기능인 것 같다. Chai는 BDD/TDD을 위한 단언(assert) 라이브러리로 기존의 Test Framework과 같이 사용되어 확장 기능을 제공하는 듯 하다. [추가]: 이건 Chai의 기능에서 플러그인으로 확장된 기능인 [Chai As Promised](https://www.chaijs.com/plugins/chai-as-promised/)의 기능이다.

    놀랍게도 async, await도 가능하다. 이건 편한듯. 인정
    
    ```js
    beforeEach(async function() {
      await db.clear();
      await db.save([tobi, loki, jane]);
    });
    
    describe('#find()', function() {
      it('responds with matching records', async function() {
        const users = await db.find({ type: 'User' });
        users.should.have.length(3);
      });
    });
    ```

3. [Jest](https://jestjs.io/) (기다렸던?ㅋㅋ)

Jest는 스냅샷 테스트, 무설정, 병렬 테스트, 빌트-인 코드 커버리지 리포트, mock 생성 등의 기능을 지원한다고 홈페이지에 나와있다. 다른 프레임워크가 이 기능이 없는가? 하면 잘 모르겠음. (아침이라 시간이 없네요. 이 부분은 저번에 @Dylan님이 보여주신 Js Test Framework Comparison 자료 봐야 할 듯) 아, 그리고 facebook에서 만들었네요.

```js
// sum.js
function sum(a, b) {
  return a + b;
}

module.exports = sum;

// sum.test.js
const sum = require('./sum');

test('adds 1 + 2 to equal 3', () => {
  expect(sum(1, 2)).toBe(3);
});
```

Jest에서도 비동기 테스트를 지원합니다. 여러 방법이 있네요.

```js
// 방법 1
// Promise를 반환하고 then에서 단언
test('the data is peanut butter', () => {
  expect.assertions(1);
  return fetchData().then(data => {
    expect(data).toBe('peanut butter');
  });
});

// 방법 2
// expect를 반환하고, resolves, rejects 를 사용해서 단언
test('the data is peanut butter', () => {
  expect.assertions(1);
  return expect(fetchData()).resolves.toBe('peanut butter');
});

// 방법 3
// async, await도 쓸 수 있습니다.
test('the data is peanut butter', async () => {
  expect.assertions(1);
  const data = await fetchData();
  expect(data).toBe('peanut butter');
});

// 방법 3-1
// async + resolves/rejects
test('the data is peanut butter', async () => {
  expect.assertions(1);
  await expect(fetchData()).resolves.toBe('peanut butter');
});
```

## Javascript Test

Javascript 기반의 프로젝트를 테스트하는 방법을 소개합니다.

* 온라인 에디터 목록 - 공통적으로 간편하게 의존성 추가가 가능함
    1. [JSBin](https://jsbin.com/)
    2. [JSFiddle](https://jsfiddle.net/)
    3. [Codepen](https://codepen.io/)
    4. [CodeSandBox](https://codesandbox.io/) - 가장 추천 - 환경이 미리 설정돼있음

### Javascript 코드를 테스트하는 방법

### ReactJS 컴포넌트를 테스트하는 방법

## TDD

### TDD란 무엇인가

### TDD를 사용하는 이유

### TDD 수행 방법 for JS

#### 무엇을 개발할 지 생각하고 테스트 케이스를 만드는 것이 우선

#### 가장 쉬운 방법으로 테스트를 구현하기

#### 소스코드, 테스트코드 리팩토링하기

#### 테스트를 추가해서 기능성을 만족하기

### vs BDD

## React TDD

### TDD란 무엇인가

### TDD를 사용하는 이유