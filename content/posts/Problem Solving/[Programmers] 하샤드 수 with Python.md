---
author: ["Jxun-h"]
title: "[Programmers] 하샤드 수 with Python"
date: "2026-12-18 15:20:00+09:00"
description: ""
summary: ""
tags: ["PS", "수학", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12947" target="_blank">Programmers 12947 하샤드 수</a>

<br>

### 💡 조건

1. 양의 정수 `x`가 주어질 때, `x`가 자릿수의 합으로 나누어 떨어지면 하샤드 수이다.
2. `x`는 `1` 이상 `10,000` 이하의 정수이다.
3. `x`가 하샤드 수이면 `True`, 아니면 `False`를 반환한다.
4. **수학, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| x | return |
| --- | --- |
| 10 | true |
| 12 | true |
| 11 | false |
| 13 | false |

<br>

### ⌨️ 문제 풀이

1. `x`를 문자열로 바꾼 뒤 `list(str(x))`로 각 자릿수 문자를 리스트 `a`에 담는다.
2. `a`를 순회하며 `r += int(y)`로 모든 자릿수의 합 `r`을 구한다.
3. `int(x) % r == 0`이면 `answer`를 `True`, 그렇지 않으면 `False`로 설정해 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(x):

    a = list(str(x))
    r = 0
    for y in a:
        r += int(y)

    if int(x) % r == 0:
        answer = True
    else:
        answer = False

    return answer
```

<br>

### 💾 느낀점

자릿수를 문자열 리스트로 분해해 합을 구하고 나머지 연산으로 판별하는 직관적인 방식으로 풀이했다.
`sum(int(y) for y in str(x))`처럼 제너레이터 표현식을 쓰면 더 간결하게 줄일 수 있을 것 같다.
