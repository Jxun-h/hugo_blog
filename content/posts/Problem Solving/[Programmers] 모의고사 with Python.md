---
author: ["Jxun-h"]
title: "[Programmers] 모의고사 with Python"
date: "2026-12-18 15:20:50+09:00"
description: ""
summary: ""
tags: ["PS", "완전탐색", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/42840" target="_blank">Programmers 42840 모의고사</a>

<br>

### 💡 조건

1. 최대 `10,000` 문제의 정답이 담긴 배열 `answers`(각 원소는 `1`~`5`)가 주어진다.
2. 1번 수포자(`[1,2,3,4,5]`), 2번 수포자(`[2,1,2,3,2,4,2,5]`), 3번 수포자(`[3,3,1,1,2,2,4,4,5,5]`)가 각 패턴을 반복하며 답을 찍는다.
3. 가장 많은 문제를 맞힌 수포자 번호를 오름차순 배열로 반환한다.
4. **완전탐색 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| answers | return |
| --- | --- |
| [1,2,3,4,5] | [1] |
| [1,3,2,4,2] | [1,2,3] |

<br>

### ⌨️ 문제 풀이

1. 세 수포자의 찍기 패턴 리스트 `a`, `b`, `c`와 맞힌 개수 `ac`, `bc`, `cc`를 초기화한다.
2. `itertools.cycle`로 각 패턴을 무한 반복하게 만들고 `zip(cycle(a), cycle(b), cycle(c), ans)`로 정답 배열 `ans`와 동시에 순회한다.
3. 각 문제에서 정답 `ansr`과 일치하는 수포자의 카운트(`ac`, `bc`, `cc`)를 1씩 증가시킨다.
4. `ac`, `bc`, `cc`를 서로 비교해 최댓값 이상인 수포자 번호 `1`, `2`, `3`을 순서대로 `answer`에 담아 반환한다.

<br>

### 🖥 소스 코드

```py
from itertools import cycle

def solution(ans):
    a = [1,2,3,4,5]
    b = [2,1,2,3,2,4,2,5]
    c = [3,3,1,1,2,2,4,4,5,5]

    answer = []

    ac = 0
    bc = 0
    cc = 0

    for ansa, ansb, ansc, ansr in zip(cycle(a), cycle(b), cycle(c), ans):
        if ansa == ansr : ac+=1
        if ansb == ansr : bc+=1
        if ansc == ansr : cc+=1

    if ac >= bc:
        if ac >= cc:
            answer.append(1)
    if bc >= ac:
        if bc >= cc:
            answer.append(2)
    if cc >= ac:
        if cc >= bc:
            answer.append(3)

    return answer


print(solution([1, 2, 3, 4, 5]))
print(solution([1, 3, 2, 4, 2]))
```

<br>

### 💾 느낀점

나머지 연산으로 인덱스를 직접 계산하는 대신 `itertools.cycle`과 `zip`을 조합해 패턴 반복을 깔끔하게 처리했다.
최댓값 비교 부분은 `max(ac, bc, cc)`를 구해 `enumerate`로 순회하면 조건문 중복을 줄일 수 있을 것 같다.
