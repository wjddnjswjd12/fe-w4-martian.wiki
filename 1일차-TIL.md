# 자바스크립트 타이머

```jsx

function yo(){
	setTimeout(function(){
		console.log("1.5초 타이머 끝!");
	},1500);
	
	for(let i=0; i<3; i++){
		doSomething();//가정: 매번 1초가 걸리는 일
		console.log(i);
	}
	console.log("3초 걸리는 for문 끝!");

}

yo();
```

### `console.log("1.5초 타이머 끝!");` 이건 언제 찍힐까?

뭔가... setTImeout 1.5초니까 1.5초 뒤에 찍히지 않을까? 라고 생각할수있는데 그게 아니다.

 약 3초후에 찍힐것이다. 왜냐? 자바스크립트는 싱글스레드로 작동하기때문이다.

자바스크립트에는 할일들을 저장하는 큐, 콜스택, 그리고 이벤트 루프가 있다.

이벤트루프는 큐에 할 일들이 있는지 계속해서 확인한다.

콜스택은 하나라서 하던일을 멈추지 못한다. 자바스크립트 타이머는 1.5초 뒤에 큐에다가 타이머에 넣어준 콜백함수를 넣어줄 뿐이다.

### **위의 코드를 자세히 설명하자면,**

1. yo 라는 함수가 태스크 큐로 옮겨졌다가 콜스택으로 추가된다
2. `setTimeout`을 마주하면 `setTimeout`을 콜스택에 추가하고, Web Api가 처리하기 때문에 `setTimeout`에 담긴 콜백함수를 전달함과 동시에 `setTimeout` 작업을 요청한다. (1.5초)
3. 콜스택에서는 모든 작업이 완료되었으니 `setTimeout`을 콜스택에서 제거하고 다음 for문으로 넘어간다.
4. for문에서의 `doSomething()`이 1초동안 실행되고 `console.log(i)` 하고나서 또 다시 두번째 `doSomething()` 이 실행될때쯤 1.5초후 `setTimeout`에 담겨있던 콜백함수가 태스크큐에 전달된다.
5. 이벤트루프는 계속해서 태스크큐에 작업이 남아있는지, 콜스택이 비어있는지 확인한다.
6. 세번째 `doSomething()`까지 완료된 후 콜스택에서 제거한 후 `console.log("3초 걸리는 for문 끝!");` 를 콜스택으로 불러와 실행하고 또 콜스택에서 제거한다`
7. 모든 작업을 마친 `yo()` 도 콜스택에서 제거된다.
8. 콜스택이 비어있는것을 확인한 이벤트루프는 태스크큐에 있는 콜백함수를 실행시킨다.


---

# Promise

### 예제를 보면서 이해해보자

```jsx
function delay(sec, callback) {
  setTimeout(() => {
    callback(new Date().toISOString());
  }, sec * 1000);
}

console.log("start", new Date().toISOString());
delay(1, (result) => {
  console.log(1, result);
});

console.log("hello");
```

실행결과:

```jsx
start 2021-03-02T13:24:12.464Z
hello
1 2021-03-02T13:24:13.480Z
```

```jsx

function delay(sec, callback) {
  setTimeout(() => {
    callback(new Date().toISOString());
  }, sec * 1000);
}

console.log("start", new Date().toISOString());

delay(1, (result) => {
  console.log(1, result);
});
delay(1, (result) => {
  console.log(2, result);
});

delay(1, (result) => {
  console.log(3, result);
});

console.log("hello");
```

실행결과:

```jsx
start 2021-03-02T13:25:29.102Z
hello
1 2021-03-02T13:25:30.119Z
2 2021-03-02T13:25:30.120Z
3 2021-03-02T13:25:30.120Z
```

비동기적으로 실행되기 때문에 1초텀이 아닌 비슷한 시간내에 1,2,3이 찍히는것을 볼수있다. 하지만 정확히 1초텀을 두고 저 세개를 찍고싶다면?

```jsx
delay(1, (result) => {
  console.log(1, result);
  delay(1, (result) => {
    delay(1, (result) => {
      console.log(3, result);
    });
		console.log(2, result);
  });
});
```

이런 콜백지옥 함수를 만들어야 할 것이다. 물론결과는 1, 2, 3 각각 1초텀을 두고 실행되긴 한다.

```jsx
1 2021-03-02T13:27:49.410Z
2 2021-03-02T13:27:50.412Z
3 2021-03-02T13:27:51.427Z
```

하지만 가독성도 떨어지고 언제 console.log가 찍히는지도 확 눈에 들어오지 않는다. 이걸 해결해줄 아이가 Promise이다.

위의 코드를 Promise를 사용하여 구현하면 아래와 같다.

```jsx
function delayP(sec) {
  return new Promise((resolve, reject) => {
    //resolve: 할일 다하면 호출되는거 reject: error났을때 호출
    setTimeout(() => {
      resolve(new Date().toISOString());
      //resolve를 통해 결과값을 넘기면, then에서 그걸 받는다.
    }, sec * 1000);
  });
}

// Promise의 instance가 then이라는 메소드를 가지고있는것
delayP(1)
  .then((result) => {
    console.log(1, result);
    return delayP(1);
  })
  .then((result) => {
    console.log(2, result);
    return delayP(1);
  })
  .then((result) => {
    console.log(3, result);
  });
```

할 일이 정상적으로 완료되면 resolve를 호출한다. resolve(then에 넘길 값); 를 통해 then에 값을 넘겨주면, then은 그 값을 받아 일을 처리해준다.

이때 콜백을 사용하지 않고 그냥 다시 Promise를 리턴해주면 거기서 resolve한 값을 그 다음 then이 result로 받아 함수를 실행시키고, 또 `return delayP(1);`를 통해 다음 then에 resolve한 값을 넘긴다.

## 나만의 Promise 객체 만들어보기 미션

이번주에 크롱이 내주신 미션중 하나가 직접 Promise객체를 만들어보는거였다. 그니까.. Promise객체 역할을 해주는 MyPromise class를 하나 만들어야했다.

분명 나는 Promise가 어떻게 작동하는지, javascript에서 Promise가 등장하면 어떤식으로 일들을 처리하는지 큼지막하게 알고있었다고 생각했다. 근데..그걸 막상 클래스로 구현하라고 하니까 엉??????????띠용??스러웠다.

본론으로 돌아가서 내가 해맸던 부분을 짚어보자면,

```jsx
then(cb){
	return this;
}
```

이부분이 나에게 헬이였다.

아니근데..지금 생각해보면 Promise객체는 resolve를 통해 값을 then에다가 전달해주잖아...그럼 그냥 그렇게 이해하면 되는거 아닌가? 뭐가 어려운거지? 이런 생각이 드는데 오후에 구현할 땐 막...그게 와닿지 않았다 ㅋㅋ..아니근데 또 학습정리를 하면서 지금도 살짝 헷갈려온다..정리를 마치고 또 좀 더 공부해야겠다 ㅠㅠㅠ

```jsx
class MyPromise {
  constructor(str) {
    this.cbList = [];
    setTimeout(() => {
      console.log(
        this.cbList.reduce((acc, cur) => {
          acc = cur(acc);
          return acc;
        }, str)
      );
    }, 1000);
  }
  then(cb) {
    this.cbList.push(cb);
    return this;
  }
  world(v) {
    return v + " world";
  }
  andJenny(v) {
    return v + " and Jenny";
  }
}
console.log("start");
const p = new MyPromise("hello");
p.then(p.world).then(p.andJenny);
console.log("end");
```

전반적으로 살펴보면... 나는 MyPromise객체를 p에 할당한 후 then에 p.world와 p.andJenny를 순차적으로 넘겨주었다.

일단, 자세히 코드를 설명해보자면

1. p에 new MyPromise("hello") 가 할당되면서 constructor함수를 통해 `setTimeout()` 작업이 실행되며, 그 안의 콜백함수가 1초후 태스크 큐에 전달될것이다. 그리고 `setTimeout()`은 콜스택에서 제거된다.
2. then()메소드가 실행되면서  p.world콜백함수를 파라미터로 받고 그 함수를 cbList에 push해준다
3. 그 후 then에서는 this를 통해 MyPromise객체를 리턴해준다
4. MyPromise객체를 리턴했으니 다시 then을 실행시켜서 이번에는 p.andJenny를 push해주는 작업을 마친후 또 다시 this를 리턴해준다. 
5. `p.then(p.world).then(p.andJenny);` 가 콜스택에서 제거된 후 task queue에서 대기중이던 setTimeout 안에 있던 콜백함수가 실행된다.
6. 아까 then을 통해 cbList 배열 안에 순차적으로 함수가 담겨있으니, reduce를 써서 순서대로 문자열을 누적하여 반환한다.

```jsx
 this.cbList.reduce((acc, cur) => {
          acc = cur(acc);
          return acc;
        }, str)
```

일단 cbList에는 world(v) 와 andJenny(v)가 순차적으로 들어있다.

1. 초기값으로 str을 받아서 인덱스 0부터 시작하도록 설정한다.
2. 그럼 `acc = cur(acc);` 에서 `world("hello")`가 `acc`안에 저장될 것이다. 즉, `"hello world"`가 저장되어있다.
3. 그 값을 누적시키기 위해 `acc`를 리턴해준다.
4. 다음 인덱스 1에 있는 함수인 `andJenny("hello world");`가 실행된다
5. `acc`안에는 `"hello world and Jenny"` 가 담긴다. `cbLisit`에는 그 다음 값이 들어있지 않기에 마지막 `acc`를 리턴하고 끝난다.


---
참고:
https://www.youtube.com/watch?v=CA5EDD4Hjz4&t=7s
https://www.youtube.com/watch?v=iNH4UQxZexs&list=PLuBMRNcyzsWxcnDdAmJWyWYXuExyP9aS1&index=5