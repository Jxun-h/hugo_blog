---
author: ["Jxun-h"]
title: "[Programmers] 숫자의 표현 with Python"
date: "2026-12-18 15:30:00+09:00"
description: ""
summary: ""
tags: ["PS", "완전탐색", "수학", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12924" target="_blank">Programmers 12924 숫자의 표현</a>

<br>

### 💡 조건

1. 자연수 `n`(10,000 이하)이 주어진다.
2. 연속된 자연수들의 합으로 `n`을 표현하는 방법의 수를 구해야 한다.
3. 자기 자신 하나만 사용하는 경우(`n = n`)도 1가지 방법으로 포함한다.
4. **완전탐색 / 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| n | result |
| --- | --- |
| 15 | 4 |

<br>

### ⌨️ 문제 풀이

1. 시작 자연수 `x`를 `1`부터 `n`까지 순회하고, 내부 반복문에서 `y`를 `x`부터 `n`까지 늘려가며 연속합 `a`에 `y`를 누적한다.
2. 누적합 `a`가 `n`과 같아지면 방법의 수 `cnt`를 1 증가시킨다.
3. `a >= n`이 되면 더 이상 더해도 `n`이 될 수 없으므로 `a = 0`으로 초기화하고 내부 반복문을 `break`로 종료한다.
4. 모든 시작점에 대한 탐색을 마친 뒤 `cnt`를 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(n):
    cnt = 0
    a=0
    for x in range(1, n+1):
        for y in range(x, n+1):
            a += y
            if a == n:
                cnt += 1
            if a >= n:
                a=0
                break
    return cnt
```

<br>

### 💾 느낀점

`n`의 최대 크기가 10,000 이하라 이중 반복문으로 연속합을 직접 누적하면서 `a >= n`일 때 끊어 주는 방식만으로도 충분히 해결할 수 있었다.
시작점마다 합이 `n`을 넘으면 바로 빠져나오도록 구성해서 불필요한 연산을 줄였다.
연속된 자연수의 합을 구하는 수학적 성질이나 투 포인터로도 확장해 볼 수 있는 기본적인 문제였다.
