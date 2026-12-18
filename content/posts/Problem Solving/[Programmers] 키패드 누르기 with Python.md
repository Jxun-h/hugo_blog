---
author: ["Jxun-h"]
title: "[Programmers] 키패드 누르기 with Python"
date: "2026-12-18 15:22:00+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "시뮬레이션", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/67256" target="_blank">Programmers 67256 키패드 누르기</a>

<br>

### 💡 조건

1. 스마트폰 전화 키패드(`1`~`9`, `*`, `0`, `#`)에서 왼손은 `*`, 오른손은 `#`에서 시작해 상하좌우 한 칸씩(거리 1) 이동한다.
2. `1, 4, 7`은 왼손, `3, 6, 9`는 오른손으로 누르고, 가운데 열 `2, 5, 8, 0`은 더 가까운 엄지손가락으로 누른다.
3. 두 엄지의 거리가 같으면 `hand`가 `"right"`일 때 오른손, `"left"`일 때 왼손을 사용한다.
4. 누를 번호 배열 `numbers`(길이 `1` 이상 `1,000` 이하)와 `hand`가 주어질 때, 각 번호를 누른 손을 `'L'`/`'R'` 문자열로 이어 반환한다.
5. **구현, 시뮬레이션 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| 왼손 위치 | 오른손 위치 | 눌러야 할 숫자 | 사용한 손 | 설명 |
| --- | --- | --- | --- | --- |
| * | # | 1 | L | 1은 왼손으로 누릅니다. |
| 1 | # | 3 | R | 3은 오른손으로 누릅니다. |
| 1 | 3 | 4 | L | 4는 왼손으로 누릅니다. |
| 4 | 3 | 5 | L | 왼손 거리는 1, 오른손 거리는 2이므로 왼손으로 5를 누릅니다. |
| 5 | 3 | 8 | L | 왼손 거리는 1, 오른손 거리는 3이므로 왼손으로 8을 누릅니다. |
| 8 | 3 | 2 | R | 왼손 거리는 2, 오른손 거리는 1이므로 오른손으로 2를 누릅니다. |
| 8 | 2 | 1 | L | 1은 왼손으로 누릅니다. |
| 1 | 2 | 4 | L | 4는 왼손으로 누릅니다. |
| 4 | 2 | 5 | R | 왼손 거리와 오른손 거리가 1로 같으므로, 오른손으로 5를 누릅니다. |
| 4 | 5 | 9 | R | 9는 오른손으로 누릅니다. |
| 4 | 9 | 5 | L | 왼손 거리는 1, 오른손 거리는 2이므로 왼손으로 5를 누릅니다. |
| 5 | 9 | - | - |  |

<br>

### ⌨️ 문제 풀이

1. 키패드의 12개 칸(`0`~`9`, `*`을 `10`, `#`을 `11`)을 그래프로 모델링하고 인접 리스트 `nodes`와 `12 x 12` 거리 테이블 `keypad`를 준비한다.
2. 모든 칸 `0`~`11`에 대해 `bfs(i, nodes, keypad)`를 실행해 각 키 간 최단 거리를 `keypad`에 미리 채워 둔다.
3. 초기 손 위치를 `r, l = 10, 11`로 두고 `mustl = [1, 4, 7]`, `mustr = [3, 6, 9]`로 고정 열을 정의한 뒤 `numbers`를 순회한다.
4. 왼쪽/오른쪽 열이면 해당 손을 이동시키고 `'L'` 또는 `'R'`을 추가하며, 가운데 열이면 `keypad[r][i]`와 `keypad[l][i]`를 비교해 더 가까운 손(거리가 같으면 `hand` 기준)을 선택해 이동 및 기록한 뒤 `answer`를 반환한다.

<br>

### 🖥 소스 코드

```py
from collections import deque


def bfs(idx, nodes, keypad):
    q = deque()
    q.append((idx, 0))
    visited = [(idx, idx)]

    while q:
        n, cost = q.popleft()
        for node in nodes[n]:
            if (idx, node) not in visited:
                keypad[idx][node] = cost + 1
                keypad[node][idx] = cost + 1
                q.append((node, cost + 1))
                visited.append((idx, node))


def solution(numbers, hand):
    answer = ''
    keypad = [[-1] * 12 for _ in range(12)]

    for i in range(12):
        for j in range(12):
            if i == j:
                keypad[i][j] = 0

    nodes = [[8, 10, 11], [2, 4], [1, 3, 5], [2, 6], [1, 5, 7], [2, 4, 6, 8],
             [3, 5, 9], [10, 4, 8], [0, 5, 7, 8], [11, 6, 8], [0, 7], [0, 9]]

    for i in range(12):
        bfs(i, nodes, keypad)
    r, l = 10, 11
    mustl = [1, 4, 7]
    mustr = [3, 6, 9]

    for i in numbers:
        if i in mustr:
            r = i
            answer += 'R'
            continue

        if i in mustl:
            l = i
            answer += 'L'
            continue

        if keypad[r][i] == keypad[l][i]:
            if hand == 'right':
                r = i
                answer += 'R'
                continue

            if hand == 'left':
                l = i
                answer += 'L'
                continue

        elif keypad[r][i] > keypad[l][i]:
            l = i
            answer += 'L'

        else:
            r = i
            answer += 'R'


    return answer


"LRLLLRLLRRL"
print(solution([1, 3, 4, 5, 8, 2, 1, 4, 5, 9, 5], 'right'))
```

<br>

### 💾 느낀점

키패드 간 이동 거리를 그래프 인접 리스트와 BFS로 전처리해 구하는 방식으로 풀이했다.
돌이켜보니 인접 리스트 `nodes[8]`에 `9` 대신 `8`이 들어간 오타와 `r, l` 초기 위치 표기가 뒤바뀐 부분이 대칭성 덕분에 우연히 가려졌는데, 좌표 기반 맨해튼 거리 공식을 쓰면 훨씬 간단하고 실수도 줄일 수 있을 것 같다.
