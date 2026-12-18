---
author: ["Jxun-h"]
title: "[Programmers] 크레인 인형뽑기 게임 with Python"
date: "2026-12-18 15:21:55+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "스택", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/64061" target="_blank">Programmers 64061 크레인 인형뽑기 게임</a>

<br>

### 💡 조건

1. `5 x 5` 이상 `30 x 30` 이하의 2차원 격자 `board`와 크레인 작동 위치 배열 `moves`(길이 `1` 이상 `1,000` 이하, 1-based 열 번호)가 주어진다.
2. `board`에서 `0`은 빈칸, `1`~`100`은 인형 종류를 뜻하며, 크레인은 지정된 열에서 가장 위에 있는 인형 하나를 집어 바구니에 쌓는다.
3. 바구니에 같은 모양의 인형 두 개가 연속해 쌓이면 두 인형이 터져 사라지며, 빈 열에서 작동하면 아무 일도 일어나지 않는다.
4. 모든 `moves`를 수행한 뒤 터져 사라진 인형의 총 개수를 반환한다.
5. **구현, 스택 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| board | moves | result |
| --- | --- | --- |
| [[0,0,0,0,0],[0,0,1,0,3],[0,2,5,0,1],[4,2,4,4,2],[3,5,1,3,1]] | [1,5,3,5,1,2,1,4] | 4 |

<br>

### ⌨️ 문제 풀이

1. `solution`에서 `moves`의 각 열 번호 `mv`에 대해 `board[i][mv - 1]`을 위(`i = 0`)부터 아래로 탐색해 처음 만나는 `0`이 아닌 인형을 찾는다.
2. 해당 인형이 이미 `stack`에 있으면 `chk = True`로 표시한 뒤 `stack.append(...)`로 바구니에 넣고 보드 칸을 `0`으로 비운다.
3. `chk`가 참이면 `boom(stack)`을 호출해 반환된 터진 인형 개수를 `answer`에 누적하고 `break`로 다음 이동으로 넘어간다.
4. `boom(stack)`은 `while 1` 루프 안에서 `stack` 뒤쪽부터 연속된 동일 인형 인덱스 목록 `rm_set`을 찾아 `stack.pop(r)`로 제거하고 `res.extend(rm_set)`에 기록하며, 더 이상 터질 인형이 없을 때 `len(res)`를 반환한다.

<br>

### 🖥 소스 코드

```py
def boom(stack):
    res = []
    while 1:
        chk = False
        for i in range(len(stack) - 1, 0, -1):
            rm_set = [i]
            for j in range(i - 1, -1 , -1):
                if stack[i] != stack[j]:
                    break
                else:
                    rm_set.append(j)
                    chk = True

            if chk:
                for r in rm_set:
                    stack.pop(r)
                res.extend(rm_set)

                break

        if not chk:
            return len(res)


def solution(board, moves):
    answer = 0
    n = len(board)
    stack= []

    for mv in moves:
        chk = False
        for i in range(n):
            if board[i][mv - 1] != 0:
                if board[i][mv - 1] in stack:
                    chk = True

                stack.append(board[i][mv - 1])
                board[i][mv - 1] = 0
                if chk:
                    answer += boom(stack)

                break

    return answer


# 4
print(solution([[0, 0, 0, 0, 0], [0, 0, 1, 0, 3], [0, 2, 5, 0, 1], [4, 2, 4, 4, 2], [3, 5, 1, 3, 1]],
               [1, 5, 3, 5, 1, 2, 1, 4]))
```

<br>

### 💾 느낀점

바구니에 인형이 쌓일 때 연쇄적으로 터질 상황까지 고려해 `boom` 함수로 반복 제거하도록 구현했다.
사실 인형을 하나 넣을 때 스택 최상단 `stack[-1]`과만 비교해 바로 `pop()`하면 별도의 전체 스캔 없이 $O(1)$로 처리할 수 있어 다음에는 더 단순하게 작성해 보고 싶다.
