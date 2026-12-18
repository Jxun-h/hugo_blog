---
author: ["Jxun-h"]
title: "[Programmers] x만큼 간격이 있는 n개의 숫자 with Python"
date: "2026-12-18 15:20:15+09:00"
description: ""
summary: ""
tags: ["PS", "수학", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12954" target="_blank">Programmers 12954 x만큼 간격이 있는 n개의 숫자</a>

<br>

### 💡 조건

1. 정수 `x`(`-10,000,000` 이상 `10,000,000` 이하)와 자연수 `n`(`1,000` 이하)이 주어진다.
2. `x`부터 시작해 `x`씩 증가하는 숫자를 `n`개 담은 리스트를 반환한다.
3. **수학, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| x | n | answer |
| --- | --- | --- |
| 2 | 5 | [2,4,6,8,10] |
| 4 | 3 | [4,8,12] |
| -4 | 2 | [-4, -8] |

<br>

### ⌨️ 문제 풀이

1. `range`의 step이 `0`이거나 부호에 따라 종료 경계가 달라지는 점을 고려해 `x < 0`, `x > 0`, `x == 0` 세 경우로 분기한다.
2. `x < 0`이면 `range(x, n*x - 1, x)`로, `x > 0`이면 `range(x, n*x + 1, x)`로 `n*x`까지 포함되도록 리스트 컴프리헨션을 생성해 반환한다.
3. `x == 0`이면 `range`의 step으로 `0`을 쓸 수 없으므로 `[0] * n`을 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(x, n):
    if x<0:
        return [x for x in range(x, n*x-1, x)]
    elif x>0:
        return [x for x in range(x, n*x+1, x)]
    elif x==0:
        return [0]*n
```

<br>

### 💾 느낀점

`range`의 종료값이 포함되지 않는 특성과 `step == 0` 예외를 조건 분기로 직접 처리했다.
`[x * i for i in range(1, n + 1)]`처럼 곱셈 기반 수식을 쓰면 `x`의 부호나 `0` 여부와 무관하게 한 줄로 통일할 수 있을 것 같다.
