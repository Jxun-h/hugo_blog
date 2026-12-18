---
author: ["Jxun-h"]
title: "[Programmers] 의상 with Python"
date: "2026-12-18 15:31:00+09:00"
description: ""
summary: ""
tags: ["PS", "해시", "수학", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/42578" target="_blank">Programmers 42578 의상</a>

<br>

### 💡 조건

1. `[의상 이름, 의상 종류]`로 이루어진 2차원 배열 `clothes`(길이 1 이상 30 이하)가 주어진다.
2. 각 의상 종류별로 최대 1가지 의상만 착용할 수 있으며, 같은 이름의 의상은 존재하지 않는다.
3. 하루에 최소 한 개 이상의 의상을 입을 때, 서로 다른 옷 조합의 수를 반환해야 한다.
4. **해시 / 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| clothes | return |
| --- | --- |
| [["yellow_hat", "headgear"], ["blue_sunglasses", "eyewear"], ["green_turban", "headgear"]] | 5 |
| [["crow_mask", "face"], ["blue_sunglasses", "face"], ["smoky_makeup", "face"]] | 3 |

<br>

### ⌨️ 문제 풀이

1. `clothes`에서 의상 종류만 뽑아 리스트 `t_cl`을 만들고, `collections.Counter(t_cl).values()`로 종류별 의상 개수 목록 `numofcl`을 구한다.
2. 아무것도 입지 않는 경우의 수 1을 `no_cl = len(list(itt.combinations(t_cl, 0)))`으로 구한다.
3. 의상 종류가 1개뿐이면 `numofcl[0]`을 바로 반환하고, 여러 종류이면 각 종류마다 `(해당 종류 개수 + 1)`(안 입는 경우 포함)을 `result`에 곱한다.
4. 모두 안 입는 경우 1가지를 뺀 `result - no_cl`을 반환한다.

<br>

### 🖥 소스 코드

```py
import itertools as itt
import collections

def solution(clothes):
    t_cl = [clothes[x][1] for x in range(len(clothes))]
    numofcl = list(collections.Counter(t_cl).values())
    no_cl = len(list(itt.combinations(t_cl, 0)))

    if len(numofcl) == 1:
        return numofcl[0]
    else:
        result = 1
        for step in numofcl:
            result *= step + 1

        return result - no_cl
```

<br>

### 💾 느낀점

종류별로 직접 조합을 생성하면 경우의 수가 폭발하기 때문에, 각 종류마다 입지 않는 선택지 1가지를 더해 곱한 뒤 전부 안 입는 1가지를 빼는 수학적 계산으로 접근했다.
`Counter`로 종류별 개수를 집계하니 딕셔너리를 직접 채우는 과정이 줄어 코드가 깔끔해졌다.
종류가 1개인 경우를 따로 분기하지 않아도 같은 수식이 성립하고 `no_cl`도 상수 `1`로 둘 수 있었을 것 같다.
