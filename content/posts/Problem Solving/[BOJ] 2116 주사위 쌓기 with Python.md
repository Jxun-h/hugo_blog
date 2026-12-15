---
author: ["Jxun-h"]
title: "[BOJ] 2116 주사위 쌓기 with Python"
date: "2026-12-10 10:10:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2116" target="_blank">BOJ 2116 주사위 쌓기</a>

<br>

### 💡 조건

1.  주사위 N개를 아래에서부터 차례로 쌓는다. (N ≤ 10,000)

2.  **아래 주사위의 윗면과 위 주사위의 아랫면 숫자가 같아야** 한다.

3.  주사위는 위아래를 고정한 채 옆으로 돌릴 수 있다.

4.  네 옆면 중 **한 면의 숫자 합의 최댓값**을 출력한다.

5.  **구현, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
2 3 1 6 5 4
3 1 2 4 6 5
5 6 4 1 3 2
1 3 6 2 4 5
4 1 6 5 2 3
```

#### 실행결과 1

```py
29
```

<br>

### ⌨️ 문제 풀이

1.  첫 주사위를 어떤 면이 바닥에 오게 놓느냐에 따라 **여섯 가지 경우**가 있고, 그 뒤는 모두 자동으로 정해진다.

2.  전개도에서 **마주 보는 면의 번호**를 미리 표로 만들어 두었다.

    ```py
    bottom_top = {0: 5, 1: 3, 2: 4, 3: 1, 4: 2, 5: 0}
    ```

3.  한 주사위에서 **바닥과 윗면을 빼면** 나머지 네 개가 옆면이고, 그중 가장 큰 값을 고르면 된다.

    ```py
    dice_number.remove(dices[0][i])
    dice_number.remove(next_number)
    side_max_value.append(max(dice_number))
    ```

4.  위 주사위의 바닥은 아래 주사위의 윗면과 같아야 하므로, 그 값을 다음 주사위로 넘긴다.

5.  각 주사위에서 옆면 최댓값을 더하면 그 경우의 합이 되고, 여섯 경우 중 가장 큰 값이 답이다.

6.  옆으로 돌리는 것은 자유이므로 **옆면 중 아무거나 고를 수 있다**는 점이 이 풀이의 바탕이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
dices = []
bottom_top = {0: 5, 1: 3, 2: 4, 3: 1, 4: 2, 5: 0}


for _ in range(n):
    data = list(map(int, stdin.readline().split()))
    dices.append(data)


ans = 0
for i in range(6):
    side_max_value = []
    dice_number = [x for x in range(1, 7)]
    dice_number.remove(dices[0][i])

    next_number = dices[0][bottom_top[i]]
    dice_number.remove(next_number)
    side_max_value.append(max(dice_number))

    for j in range(1, n):
        dice_number = [x for x in range(1, 7)]
        dice_number.remove(next_number)

        next_number = dices[j][bottom_top[dices[j].index(next_number)]]
        dice_number.remove(next_number)
        side_max_value.append(max(dice_number))

    ans = max(ans, sum(side_max_value))

print(ans)
```

<br>

### 💾 느낀점

첫 주사위의 방향만 정하면 나머지가 모두 따라 정해진다는 점이 이 문제의 열쇠였다.
주사위마다 옆면 최댓값을 독립적으로 고를 수 있어서, 경우의 수가 여섯 가지로 줄어든다.
