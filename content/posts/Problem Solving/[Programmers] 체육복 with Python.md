---
author: ["Jxun-h"]
title: "[Programmers] 체육복 with Python"
date: "2026-12-18 15:20:55+09:00"
description: ""
summary: ""
tags: ["PS", "그리디 알고리즘", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/42862" target="_blank">Programmers 42862 체육복</a>

<br>

### 💡 조건

1. 전체 학생 수 `n`(`2` 이상 `30` 이하), 도난당한 학생 번호 배열 `lost`, 여벌 체육복이 있는 학생 번호 배열 `reserve`가 주어진다.
2. 여벌이 있는 학생은 바로 앞번호나 뒷번호 학생에게만 체육복을 빌려줄 수 있다.
3. 여벌을 가져온 학생이 도난당한 경우 본인이 하나를 입어야 하므로 다른 학생에게 빌려줄 수 없다.
4. 체육수업을 들을 수 있는 학생 수의 최댓값을 반환한다.
5. **그리디 알고리즘 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| n | lost | reserve | return |
| --- | --- | --- | --- |
| 5 | [2, 4] | [1, 3, 5] | 5 |
| 5 | [2, 4] | [3] | 4 |
| 3 | [3] | [1] | 2 |

<br>

### ⌨️ 문제 풀이

1. 여벌이 있으면서 도난당한 학생을 양쪽에서 제외하기 위해 집합 차집합으로 `lostN = list(set(lost) - set(reserve))`, `reserveN = list(set(reserve) - set(lost))`를 구한다.
2. `lostN.sort()`로 도난 학생을 번호순으로 정렬한 뒤, 각 학생 `l`에 대해 `range(l - 1, l + 2)` 순서로 앞번호(`l - 1`)를 우선 확인한다.
3. `x in reserveN`이면 `reserveN.remove(x)`로 대여 처리하고 `reserved += 1` 후 `break`한다.
4. 최종적으로 수업을 들을 수 있는 인원 `n - len(lostN) + reserved`를 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(n, lost, reserve):
    reserved = 0
    lostN = list(set(lost) - set(reserve))
    reserveN = list(set(reserve) - set(lost))
    lostN.sort()
    for l in lostN:
        for x in range(l-1, l+2):
            if x in reserveN:
                reserveN.remove(x)
                reserved += 1
                break
    return n - len(lostN) + reserved
```

<br>

### 💾 느낀점

여벌과 도난이 겹치는 학생을 집합 차집합으로 먼저 제거하고, `lostN`을 오름차순 정렬한 뒤 앞번호부터 빌리도록 해 그리디 조건을 만족시켰다.
정렬을 빠뜨리면 빌려주는 순서에 따라 오답이 날 수 있어 정렬의 중요성을 다시 확인한 문제였다.
