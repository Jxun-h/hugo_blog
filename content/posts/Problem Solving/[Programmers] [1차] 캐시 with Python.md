---
author: ["Jxun-h"]
title: "[Programmers] [1차] 캐시 with Python"
date: "2026-12-18 15:30:30+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "시뮬레이션", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/17680" target="_blank">Programmers 17680 [1차] 캐시</a>

<br>

### 💡 조건

1. 캐시 크기 `cacheSize`(0 이상 30 이하)와 최대 100,000개의 영문 도시 이름 배열 `cities`가 주어진다.
2. 도시 이름은 대소문자를 구분하지 않는다.
3. 캐시 교체 알고리즘은 LRU(Least Recently Used)를 사용하며, cache hit 시 실행시간은 `1`, cache miss 시 실행시간은 `5`이다.
4. 모든 도시 이름을 순서대로 처리했을 때의 총 실행시간을 반환해야 한다.
5. **구현 / 시뮬레이션 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| 캐시크기(cacheSize) | 도시이름(cities) | 실행시간 |
| --- | --- | --- |
| 3 | ["Jeju", "Pangyo", "Seoul", "NewYork", "LA", "Jeju", "Pangyo", "Seoul", "NewYork", "LA"] | 50 |
| 3 | ["Jeju", "Pangyo", "Seoul", "Jeju", "Pangyo", "Seoul", "Jeju", "Pangyo", "Seoul"] | 21 |
| 2 | ["Jeju", "Pangyo", "Seoul", "NewYork", "LA", "SanFrancisco", "Seoul", "Rome", "Paris", "Jeju", "NewYork", "Rome"] | 60 |
| 5 | ["Jeju", "Pangyo", "Seoul", "NewYork", "LA", "SanFrancisco", "Seoul", "Rome", "Paris", "Jeju", "NewYork", "Rome"] | 52 |
| 2 | ["Jeju", "Pangyo", "NewYork", "newyork"] | 16 |
| 0 | ["Jeju", "Pangyo", "Seoul", "NewYork", "LA"] | 25 |

<br>

### ⌨️ 문제 풀이

1. `cacheSize == 0`이면 어떤 도시도 캐시에 저장할 수 없으므로 `len(cities) * 5`를 즉시 반환한다.
2. `collections.deque`로 캐시 버퍼 `buffer`를 생성하고, `cities`를 순회하며 각 도시 이름을 `.lower()`로 소문자 통일한다.
3. `city`가 `buffer`에 있으면 cache hit이므로 `answer += 1`을 하고 `buffer.remove(city)`로 기존 위치에서 제거한 뒤 맨 뒤에 다시 추가한다.
4. `buffer`에 없으면 cache miss이므로 `answer += 5`를 하고 `buffer.append(city)`로 추가한다.
5. 추가 후 `len(buffer) > cacheSize`가 되면 `buffer.popleft()`로 가장 오래전에 사용된 항목을 제거하고, 전체 순회 후 `answer`를 반환한다.

<br>

### 🖥 소스 코드

```py
from collections import deque


def solution(cacheSize, cities):
    answer = 0
    buffer = deque()

    if cacheSize == 0:
        return len(cities) * 5

    for city in cities:
        city = city.lower()

        if city in buffer:
            answer += 1
            buffer.remove(city)

        else:
            answer += 5

        buffer.append(city)

        if len(buffer) > cacheSize:
            buffer.popleft()

    return answer
```

<br>

### 💾 느낀점

LRU의 핵심은 hit가 발생했을 때 해당 항목을 가장 최근에 사용된 위치로 갱신해 주는 것과 `cacheSize == 0`인 경계 조건을 빼먹지 않는 것이었다.
`deque`에서 `remove` 후 `append`하고 용량 초과 시 `popleft`하는 구조로 구현하니 LRU 동작이 직관적으로 드러났다.
`cacheSize`가 최대 30이라 선형 탐색과 `remove` 비용도 부담 없이 통과할 수 있었다.
