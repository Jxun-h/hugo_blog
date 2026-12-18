---
author: ["Jxun-h"]
title: "[Programmers] 무지의 먹방 라이브 with Python"
date: "2026-12-18 15:41:00+09:00"
description: ""
summary: ""
tags: ["PS", "우선순위 큐", "그리디 알고리즘", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/42891" target="_blank">Programmers 42891 무지의 먹방 라이브</a>

<br>

### 💡 조건

1. 회전판에 `1`번부터 `N`번까지 음식이 있으며 각 음식을 다 먹는 데 필요한 시간이 `food_times` 배열로 주어진다(효율성 기준 길이 최대 `200,000`, 원소 최대 `10^8`).
2. `1`번부터 순환하며 남은 음식을 `1`초씩 섭취하다가 `k`초(최대 `2 * 10^13`) 후에 방송이 중단되었을 때, 재개 시 몇 번 음식부터 먹어야 하는지 반환한다.
3. 더 섭취할 음식이 없으면 `-1`을 반환한다.
4. **우선순위 큐 및 그리디 알고리즘 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| food_times | k | result |
| --- | --- | --- |
| [3, 1, 2] | 5 | 1 |

<br>

### ⌨️ 문제 풀이

1. 전체 음식 시간 합 `n = sum(food_times)`이 `k` 이하이면 방송 중단 시점에 이미 모든 음식을 다 먹은 것이므로 즉시 `-1`을 반환한다.
2. 모든 음식을 `(food_times[i], i + 1)` 튜플로 최소 힙 `q`에 넣고, 직전까지 각 음식에서 차감한 시간 `pre = 0`과 남은 음식 개수 `m = len(food_times)`을 관리한다.
3. 가장 시간이 적게 남은 음식 `q[0][0]`을 다 먹는 데 필요한 전체 시간 `(q[0][0] - pre) * m`이 남은 시간 `k` 이하인 동안 힙에서 꺼내 `k`를 줄이고 `m -= 1`, `pre = now`로 갱신한다.
4. 더 이상 한 바퀴 단위로 음식을 비울 수 없으면 남은 힙 `q`를 음식 번호 `x[1]` 기준으로 정렬하고, `q[k % m][1]`을 반환한다.

```python
while (q[0][0] - pre) * m <= k:
    now, fnum = heapq.heappop(q)
    k -= ((now - pre) * m)
    m -= 1
    pre = now
```

<br>

### 🖥 소스 코드

```py
import heapq


def solution(food_times, k):
    n = sum(food_times)
    m = len(food_times)
    if n <= k:
        return -1

    q = []
    for i in range(m):
        heapq.heappush(q, (food_times[i], i + 1))

    pre, now = 0, 0

    while (q[0][0] - pre) * m <= k:
        now, fnum = heapq.heappop(q)
        k -= ((now - pre) * m)
        m -= 1
        pre = now

    q.sort(key=lambda x: x[1])
    return q[k % m][1]
```

<br>

### 💾 느낀점

`k`가 최대 $2 \times 10^{13}$이라 `1`초씩 시뮬레이션할 수 없으므로, 남은 시간이 가장 적은 음식부터 한 번에 묶어 차감하는 우선순위 큐 방식으로 해결했다. `pre`를 이용해 힙 내부 값을 일일이 수정하지 않고 차이만큼만 계산하는 아이디어가 효율성 테스트의 핵심이었다.
