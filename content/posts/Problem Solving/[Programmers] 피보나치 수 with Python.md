---
author: ["Jxun-h"]
title: "[Programmers] 피보나치 수 with Python"
date: "2026-12-18 15:30:15+09:00"
description: ""
summary: ""
tags: ["PS", "다이나믹 프로그래밍", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12945" target="_blank">Programmers 12945 피보나치 수</a>

<br>

### 💡 조건

1. `F(0) = 0`, `F(1) = 1`, `F(n) = F(n-1) + F(n-2)`로 정의되는 피보나치 수열에서 `n`번째 값을 구해야 한다.
2. `n`은 2 이상 100,000 이하의 자연수이다.
3. `F(n)`을 `1234567`로 나눈 나머지를 반환해야 한다.
4. **다이나믹 프로그래밍 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| n | return |
| --- | --- |
| 3 | 2 |
| 5 | 5 |

<br>

### ⌨️ 문제 풀이

1. 초기값 `p = [0, 1]`을 리스트로 준비한다.
2. `x`를 `2`부터 `n`까지 반복하며 `p[x-1] + p[x-2]`를 계산해 `p`에 추가한다.
3. 반복이 끝난 뒤 `p[n] % 1234567`을 `answer`에 담아 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(n):
    p = [0,1]
    for x in range(2, n+1):
        p.append(p[x-1]+p[x-2])

    answer = p[n] % 1234567
    return answer
```

<br>

### 💾 느낀점

재귀로 작성하면 중복 호출과 재귀 깊이 제한에 걸리기 때문에 바텀업 방식으로 리스트에 값을 쌓아 올렸다.
파이썬은 큰 정수를 자동으로 처리해 마지막에 한 번만 나머지 연산을 해도 통과했지만, 매 단계마다 `% 1234567`을 적용하면 메모리와 연산량 면에서 더 효율적일 것 같다.
가장 기본적인 DP 점화식을 점검하기에 좋은 문제였다.
