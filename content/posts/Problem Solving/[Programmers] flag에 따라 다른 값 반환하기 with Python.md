---
author: ["Jxun-h"]
title: "[Programmers] flag에 따라 다른 값 반환하기 with Python"
date: "2026-12-18 15:00:05+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "조건문", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/181933" target="_blank">Programmers 181933 flag에 따라 다른 값 반환하기</a>

<br>

### 💡 조건

1.  두 정수 `a`, `b` 와 불리언 변수 `flag` 가 매개변수로 주어진다.

2.  `flag` 가 `true` 이면 `a + b` 를, `false` 이면 `a - b` 를 반환한다.

3.  제한사항은 `-1,000 ≤ a, b ≤ 1,000` 이다.

4.  **구현, 조건문 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| a | b | flag | result |
| --- | --- | --- | --- |
| -4 | 7 | true | 3 |
| -4 | 7 | false | -11 |

<br>

### ⌨️ 문제 풀이

1.  파이썬의 조건부 표현식을 사용해 `flag` 의 참/거짓 여부에 따라 계산 결과를 분기한다.

    ```py
    answer = a + b if flag else a - b
    ```

2.  `flag` 가 `True` 이면 `a + b` 가, `False` 이면 `a - b` 가 `answer` 에 저장된다.

3.  계산된 `answer` 를 그대로 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(a, b, flag):
    answer = a + b if flag else a - b
    return answer
```

<br>

### 💾 느낀점

불리언 값 하나에 따라 덧셈과 뺄셈만 가르는 기초 조건문 문제였다. 별도 `if-else` 블록을 길게 쓰기보다 삼항 연산자 형태로 한 줄에 담아내는 편이 깔끔한 것 같다.
