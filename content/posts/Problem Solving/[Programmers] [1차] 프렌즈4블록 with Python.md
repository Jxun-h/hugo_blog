---
author: ["Jxun-h"]
title: "[Programmers] [1차] 프렌즈4블록 with Python"
date: "2026-12-18 15:30:25+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "시뮬레이션", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/17679" target="_blank">Programmers 17679 [1차] 프렌즈4블록</a>

<br>

### 💡 조건

1. 높이 `m`, 폭 `n`(2 이상 30 이하)의 게임판 `board`에 대문자 `A`~`Z` 블록이 배치되어 있다.
2. 같은 모양의 블록이 `2×2` 형태로 모이면 한꺼번에 지워지며, 하나의 블록이 여러 `2×2` 영역에 동시에 포함될 수 있다.
3. 블록이 지워진 뒤에는 위에 있는 블록들이 아래로 떨어져 빈 공간을 채우고, 더 이상 지울 블록이 없을 때까지 반복한다.
4. 최종적으로 지워지는 블록의 총 개수를 반환해야 한다.
5. **구현 / 시뮬레이션 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| m | n | board | answer |
| --- | --- | --- | --- |
| 4 | 5 | ["CCBDE", "AAADE", "AAABF", "CCBBF"] | 14 |
| 6 | 6 | ["TTTANT", "RRFACC", "RRRFCC", "TRRRAA", "TTMMMF", "TMMTTJ"] | 15 |

<br>

### ⌨️ 문제 풀이

1. 문자열 배열 `board`의 각 행을 문자 리스트로 변환하여 수정 가능하게 만든다.
2. `find_2x2(x, y, board)`는 `(x, y)`가 빈 칸(`0`)이 아닐 때 `2×2` 영역의 4칸이 모두 같은 문자이면 해당 좌표 집합 `res`를 반환하고, 아니면 `None`을 반환한다.
3. `solution`의 `while 1` 루프에서 `(0, 0)`부터 `(m-2, n-2)`까지 `find_2x2`를 호출해 지워질 좌표를 집합 `visited`에 합집합(`|=`)으로 모은다.
4. 지워질 블록이 있으면(`ag`가 참) `down_block(visited, board)`을 호출해 `visited` 좌표를 `0`으로 바꾼 뒤, 맨 아래 행(`m-1`)부터 위로 올라가며 `0`인 칸을 그 위쪽에서 가장 가까운 `0`이 아닌 블록과 교환해 아래로 내린다.
5. `answer`에 `len(visited)`를 더하고 `visited`를 비운 뒤 반복하며, 더 이상 지워질 블록이 없으면 `answer`를 반환한다.

<br>

### 🖥 소스 코드

```py
# 블럭 내리기
def down_block(visited, board):
    for crashed in visited:
        a, b = crashed
        board[a][b] = 0

    m, n = len(board), len(board[0])

    for i in range(m - 1, -1, -1):
        for j in range(n):
            if board[i][j] == 0:
                chaneged = False
                for k in range(i - 1, -1, -1):
                    if board[k][j] != 0:
                        board[i][j], board[k][j] = board[k][j], board[i][j]
                        chaneged = True

                    if chaneged:
                        break


# 주변 블럭 탐색
def find_2x2(x, y, board):
    if board[x][y] == 0:
        return

    crash_blocks = [[False] * 2 for _ in range(2)]

    for i in range(2):
        for j in [0, 1]:
            if board[x][y] == board[i + x][y + j]:
                crash_blocks[i][j] = (i + x, y + j)

    for i in crash_blocks:
        if False in i:
            return

    res = set()
    for i in crash_blocks:
        res |= set(i)

    return res


def solution(m, n, board):
    for i in range(m):
        board[i] = list(board[i])

    visited = set()

    answer = 0

    ag = False

    while 1:
        # 1 for문으로 블럭 하나씩 다 돌기
        for a in range(m - 1):
            for b in range(n - 1):
                f = find_2x2(a, b, board)
                if f is not None:
                    visited |= f
                    ag = True

        if ag:
            # 2 블럭 내리기
            down_block(visited, board)
            ag = False
            answer += len(visited)
            visited = set()

        else:
            return answer
```

<br>

### 💾 느낀점

여러 개의 `2×2` 블록이 겹쳐 있을 때 중복으로 세지 않기 위해 지울 좌표를 `set`에 한꺼번에 모은 뒤 처리하도록 설계했다.
블록을 아래로 떨어뜨리는 부분과 탐색 부분을 `down_block`, `find_2x2` 함수로 분리하니 시뮬레이션 흐름이 한눈에 정리됐다.
2차원 보드 상태를 바꾸는 구현 문제에서는 단계를 함수 단위로 나누는 습관이 디버깅에 큰 도움이 된다는 것을 느꼈다.
