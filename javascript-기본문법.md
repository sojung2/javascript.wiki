## 변수 선언

```
var variableName = value;
let variableName = value;
const variableName = value;

```

## 데이터 타입

- Number: 숫자 데이터
- String: 문자열 데이터
- Boolean: true 또는 false 값
- Object: 객체 데이터
- Array: 배열 데이터

## 연산자

- 산술 연산자: `+`, ``, ``, `/`, `%`
- 비교 연산자: `>`, `<`, `>=`, `<=`, `==`, `!=`, `===`, `!==`
- 논리 연산자: `&&`, `||`, `!`

## 조건문

```
if (조건식) {
  // 조건식이 참일 때 실행되는 코드
} else if (다른 조건식) {
  // 조건식이 거짓이고, 다른 조건식이 참일 때 실행되는 코드
} else {
  // 모든 조건식이 거짓일 때 실행되는 코드
}

```

## 반복문

```
for (초기식; 조건식; 증감식) {
  // 조건식이 참일 때 실행되는 코드
}

while (조건식) {
  // 조건식이 참일 때 실행되는 코드
}

do {
  // 일단 한 번 실행되고, 조건식이 참일 때 반복해서 실행되는 코드
} while (조건식);

```

## 함수

```
function functionName(parameter1, parameter2, ...) {
  // 함수 내용
  return returnValue;
}

```

## String 출력

```java
const age =20;
const job = '개발자';

const msg2 = `저는 ${job}이고, ${age}살 입니다.`;
console.log(msg2);
```

**`src` 속성이 있으면 태그 내부의 코드는 무시됩니다.**

`<script>` 태그는 `src` 속성과 내부 코드를 동시에 가지지 못합니다.

다음 코드는 실행되지 않습니다.

```jsx
<script *src*="file.js">
  alert(1); // src 속성이 사용되었으므로 이 코드는 무시됩니다.
</script>
```

따라서 `<script src="…">`로 외부 파일을 연결할지 아니면 `<script>` 태그 내에 코드를 작성할지를 선택해야 합니다.

위의 예시는 스크립트 두 개로 분리하면 정상적으로 실행됩니다.

```jsx
<script src="file.js"></script><script>
  alert(1);
</script>
```

- 세미콜론은 줄바꿈이 있다면 생략가능하지만 예외가 발생할 수 있으므로 쓰는 것이 좋다.

# [[use strict](https://ko.javascript.info/strict-mode#ref-490)](https://ko.javascript.info/strict-mode#ref-490)

이 지시자가 스크립트 **최상단**에 오면 스크립트 전체가 “모던한” 방식으로 동작합니다.

일단 엄격 모드가 적용되면 돌이킬 방법은 없습니다.

**코드를 클래스와 모듈을 사용해 구성한다면 `"use strict"`를 생략해도 됩니다**

예시:

`"use strict";`