---
author: ["Jxun-h"]
title: "[Programmers] 호텔 방 배정 with Python"
date: "2026-12-18 15:41:20+09:00"
description: ""
summary: ""
tags: ["PS", "분리 집합", "해시", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/64063" target="_blank">Programmers 64063 호텔 방 배정</a>

<br>

### 💡 조건

1. 호텔에 `1`번부터 `k`번(`1 <= k <= 10^12`)까지의 방이 있고, 고객들이 원하는 방 번호 배열 `room_number`(`1 <= len <= 200,000`)가 순서대로 주어진다.
2. 원하는 방이 비어 있으면 즉시 배정하고, 이미 배정되어 있으면 원하는 방보다 번호가 크면서 비어 있는 가장 작은 번호의 방을 배정한다.
3. 모든 고객이 방을 배정받을 수 있는 입력만 주어질 때, 각 고객에게 배정된 방 번호를 순서대로 배열에 담아 반환한다.
4. **분리 집합(Union-Find) 및 해시 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| k | room_number | result |
| --- | --- | --- |
| 10 | [1,3,4,1,3,1] | [1,3,4,2,5,6] |

<br>

### ⌨️ 문제 풀이

1. `k`가 최대 $10^{12}$이므로 배열 대신 딕셔너리 `parent = {}`를 사용해 이미 배정된 방이 다음으로 가리켜야 할 후보 방 번호만 저장하고, `sys.setrecursionlimit(10**6)`으로 재귀 깊이를 확보한다.
2. `find_parent(parent, x)`에서 `x`가 `parent`에 없으면 빈 방이므로 `parent[x] = x + 1`을 기록하고 `x`를 그대로 반환한다.
3. `x`가 이미 배정된 방이면 `parent[x] = find_parent(parent, parent[x])`로 재귀 탐색하면서 경로 압축(Path Compression)을 수행해 다음 탐색에서 중간의 이미 찬 방들을 건너뛰도록 갱신한다.
4. `room_number`를 순회하며 `find_parent(parent, room)`의 반환값을 `answer`에 추가해 반환한다.

```python
def find_parent(parent, x):
    if x not in parent.keys():
        parent[x] = x + 1
        return x

    if parent[x] != x:
        parent[x] = find_parent(parent, parent[x])
    return parent[x]
```

<br>

### 🖥 소스 코드

```py
import sys
sys.setrecursionlimit(10**6)


def find_parent(parent, x):
    if x not in parent.keys():
        parent[x] = x + 1
        return x

    if parent[x] != x:
        parent[x] = find_parent(parent, parent[x])
    return parent[x]


def solution(k, room_number):
    answer = []

    parent = {}

    for room in room_number:
        answer.append(find_parent(parent, room))

    return answer


# 1,3,4,2,5,6
print(solution(10, [1, 3, 4, 1, 3, 1]))
print(solution(10, [1, 3, 1, 1]))
```

<br>

### 💾 느낀점

방 번호 범위가 $10^{12}$까지라 배열로 방문 여부를 관리할 수 없어 딕셔너리 기반의 분리 집합(경로 압축)으로 접근했다. 이미 배정된 방을 따라가며 다음 빈 방을 찾고 경로 상의 포인터를 함께 갱신해 두니, 연속으로 중복 요청이 들어오는 효율성 테스트에서도 빠르게 동작했다.
