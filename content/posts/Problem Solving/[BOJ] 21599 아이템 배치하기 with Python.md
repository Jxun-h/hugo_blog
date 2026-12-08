---
author: ["Jxun-h"]
title: "[BOJ] 21599 아이템 배치하기 with Python"
date: "2026-12-08 19:55:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/21599" target="_blank">BOJ 21599 아이템 배치하기</a>

<br>

### 💡 조건

1.  N개의 아이템을 **원형으로** 배치한다.

2.  i번 아이템은 **자기 자신부터 시계 방향으로 Ai개**를 강화한다. Ai가 0이면 아무것도 하지 않는다.

3.  여러 번 강화되는 아이템도 **한 번만** 센다.

4.  배치를 바꿔 가며 강화되는 아이템 수를 **최소로** 만들었을 때의 개수를 출력한다.
    N은 5 × 10^5 이하, 0 ≤ Ai ≤ N 이다.

5.  **그리디 알고리즘, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
2 0 1
```

#### 실행결과 1

```py
2
```

#### 예제 2

```py
5
2 1 2 1 2
```

#### 실행결과 2

```py
5
```

<br>

### ⌨️ 문제 풀이

1.  강화 범위가 **최대한 겹치게** 놓아야 강화되는 아이템 수가 줄어든다.
    강화력이 큰 것부터 같은 자리에 포개 놓는 그림이다.

2.  내림차순으로 정렬한 뒤 i번째 아이템을 i번 자리에 놓으면,
    그 아이템이 덮는 범위의 끝은 `i + A[i]` 가 된다.

    ```py
    items.sort(reverse=True)

    for i in range(n):
        res = i + items[i] if i + items[i] < n else n
    ```

3.  덮이는 칸 수는 그 **끝들 중 가장 먼 것**이다. 한 바퀴를 넘으면 전부 강화되므로 N이다.

4.  강화력이 0인 아이템은 아무것도 덮지 않으므로 후보에서 제외한다.

    ```py
    if res > ans and items[i] != 0:
        ans = res
    ```

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
items = list(map(int, stdin.readline().split()))
items.sort(reverse=True)
ans = 0

for i in range(n):
    res = i + items[i] if i + items[i] < n else n
    if res > ans and items[i] != 0:
        ans = res

print(ans)
```

<br>

### 💾 느낀점

"최대한 겹치게"라는 방향만 잡으면 정렬 한 번으로 끝나는 문제였다.
원형이라 한 바퀴를 넘는 경우를 N으로 자르는 부분만 조심하면 됐다.
