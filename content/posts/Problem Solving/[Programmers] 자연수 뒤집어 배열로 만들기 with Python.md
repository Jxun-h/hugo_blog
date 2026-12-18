---
author: ["Jxun-h"]
title: "[Programmers] 자연수 뒤집어 배열로 만들기 with Python"
date: "2026-12-18 15:11:25+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "문자열", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12932" target="_blank">Programmers 12932 자연수 뒤집어 배열로 만들기</a>

<br>

### 💡 조건

1.  10,000,000,000 이하의 자연수 `n`을 뒤집어 **각 자리 숫자를 원소로 가지는 배열** 형태로 반환하는 문제다.

2.  예를 들어 `n = 12345`이면 `[5, 4, 3, 2, 1]`을 반환한다.

3.  **구현, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| n | return |
| --- | --- |
| 12345 | [5,4,3,2,1] |

<br>

### ⌨️ 문제 풀이

1.  결과 배열 `answer = list()`와 자릿수 문자 리스트 `a = list(str(n))`을 만든다.

2.  `range(len(a)-1, -1, -1)`로 뒤쪽 인덱스부터 0번 인덱스까지 거꾸로 순회하며 `int(a[x])`를 `answer`에 추가한다.

    ```py
    for x in range(len(a)-1, -1, -1):
        answer.append(int(a[x]))
    ```

3.  뒤집힌 숫자 리스트 `answer`를 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(n):
    answer = list()
    a = list(str(n))
    for x in range(len(a)-1, -1, -1):
        answer.append(int(a[x]))

    return answer
```

<br>

### 💾 느낀점

문자열로 바꾼 뒤 역방향 인덱스로 순회하니 쉽게 뒤집힌 배열을 만들 수 있었다. 슬라이싱 `str(n)[::-1]`과 `map(int, ...)`을 조합하면 더 짧게 표현할 수도 있을 것이다.
