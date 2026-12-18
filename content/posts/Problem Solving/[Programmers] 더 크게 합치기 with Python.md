---
author: ["Jxun-h"]
title: "[Programmers] 더 크게 합치기 with Python"
date: "2026-12-18 15:00:35+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "문자열", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/181939" target="_blank">Programmers 181939 더 크게 합치기</a>

<br>

### 💡 조건

1.  두 정수를 이어 붙여 쓰는 연산 `⊕` 가 정의되어 있다. (예: `12 ⊕ 3 = 123`, `3 ⊕ 12 = 312`)

2.  양의 정수 `a`, `b` 가 주어질 때 `a ⊕ b` 와 `b ⊕ a` 중 **더 큰 값**을 반환한다.

3.  두 값이 같다면 `a ⊕ b` 를 반환한다.

4.  제한사항은 `1 ≤ a, b < 10,000` 이다.

5.  **구현, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| a | b | result |
| --- | --- | --- |
| 9 | 91 | 991 |
| 89 | 8 | 898 |

<br>

### ⌨️ 문제 풀이

1.  `a` 와 `b` 를 문자열로 변환해 `a + b` 순서로 붙인 정수를 `n` 에, `b + a` 순서로 붙인 정수를 `m` 에 저장한다.

    ```py
    n = int(str(a) + str(b))
    m = int(str(b) + str(a))
    ```

2.  `n >= m` 이면 `n`, 아니면 `m` 을 `answer` 에 담아 두 값이 같을 때도 `a ⊕ b` 가 선택되도록 한다.

3.  `answer` 를 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(a, b):
    n = int(str(a) + str(b))
    m = int(str(b) + str(a))
    answer = n if n >= m else m
    return answer
```

<br>

### 💾 느낀점

문자열 결합과 형변환만 활용하면 두 조합을 손쉽게 만들어 비교할 수 있었다. `max(n, m)` 을 써도 같은 값이 나오지만 두 값이 같을 때 `n` 을 고른다는 조건을 코드에 그대로 드러낸 점이 보기 좋은 것 같다.
