## Q1. 

다음 설명이 옳으면 **O**, 틀리면 **X**를 고르시오.

1. `new Promise(...)`로 생성된 Promise의 초기 상태는 `pending`이다.
2. 한 Promise에서 `resolve`와 `reject`가 둘 다 호출되면, 나중에 호출된 쪽이 실제 최종 상태를 결정한다.
3. `promise.then(...)`을 호출하면 **항상** 새로운 Promise 객체가 반환된다.
4. `then`의 콜백에서 값을 그냥 반환하면, 그 값은 다음 `then`으로 전달되지 않는다. (즉, 단순 반환은 무시된다.)

## Q2. 

다음 코드의 실행 결과(콘솔 출력 순서)를 쓰시오.

```js
console.log('A');

setTimeout(() => {
  console.log('B');
}, 0);

Promise.resolve()
  .then(() => {
    console.log('C');
  });

console.log('D');
```

## Q3.
```js
async function getData() {
  const response = await fetch('/api/data');
  const data = await response.json();
  return data;
}

async function main() {
  try {
    const result = await getData();
    console.log('성공:', result);
  } catch (error) {
    console.error('에러 발생:', error);
  }
}

main();
```
아래 보기 중, catch 블록이 실행되는 상황을 모두 고르시오.

1. 서버가 200 OK로 응답했지만, JSON이 아니라 이상한 텍스트를 보내서 response.json() 하는 순간 파싱 에러가 난 경우

2. 서버가 404 Not Found로 응답한 경우

3. 사용자의 인터넷이 끊겨서 아예 요청을 보내지 못한 경우 (네트워크 에러)
