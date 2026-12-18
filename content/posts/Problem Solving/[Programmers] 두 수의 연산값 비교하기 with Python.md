---
author: ["Jxun-h"]
title: "[Programmers] 두 수의 연산값 비교하기 with Python"
date: "2026-12-18 15:00:30+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "문자열", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/181938" target="_blank">Programmers 181938 두 수의 연산값 비교하기</a>

<br>

### 💡 조건

1.  두 정수를 이어 붙여 쓰는 연산 `⊕` 가 정의되어 있다. (예: `12 ⊕ 3 = 123`)

2.  양의 정수 `a`, `b` 가 주어질 때 `a ⊕ b` 와 `2 * a * b` 중 **더 큰 값**을 반환한다.

3.  두 값이 같다면 `a ⊕ b` 를 반환한다.

4.  제한사항은 `1 ≤ a, b < 10,000` 이다.

5.  **구현, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| a | b | result |
| --- | --- | --- |
| 2 | 91 | 364 |
| 91 | 2 | 912 |

<br>

### ⌨️ 문제 풀이

1.  `a` 와 `b` 를 문자열로 변환해 이어 붙인 뒤 다시 정수로 바꿔 `n` 에 저장한다.  
    `2 * a * b` 계산 결과는 `m` 에 저장한다.

    ```py
    n = int(str(a) + str(b))
    m = 2 * a * b
    ```

2.  `answer = n if n >= m else m` 으로 두 값을 비교해 더 큰 값을 선택한다.  
    같은 경우 `n` (`a ⊕ b`)을 반환하도록 `>=` 조건을 사용했다.

3.  최종 결과인 `answer` 를 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(a, b):
    n = int(str(a) + str(b))
    m = 2 * a * b
    answer = n if n >= m else m
    return answer
```

<br>

### 💾 느낀점

숫자를 이어 붙이는 연산을 자릿수 계산 대신 `str` 변환과 `int` 변환으로 처리하니 훨씬 간단했다. 두 값이 같을 때의 반환 조건까지 `>=` 하나로 자연스럽게 맞춰졌다.
