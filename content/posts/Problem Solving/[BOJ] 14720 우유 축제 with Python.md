---
author: ["Jxun-h"]
title: "[BOJ] 14720 우유 축제 with Python"
date: "2026-12-08 19:32:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14720" target="_blank">BOJ 14720 우유 축제</a>

<br>

### 💡 조건

1.  딸기우유(0) → 초코우유(1) → 바나나우유(2) → 다시 딸기우유 순서로만 마실 수 있다.

2.  가게는 일렬로 늘어서 있고 **한 번 지나치면 돌아갈 수 없다.**
    각 가게 앞에서 사 마시거나 그냥 지나친다.

3.  마실 수 있는 우유의 **최대 개수**를 출력한다.

4.  N은 1,000 이하이고 가게 정보는 0, 1, 2 중 하나다.

5.  **그리디 알고리즘 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7
0 1 2 0 1 2 0
```

#### 실행결과 1

```py
7
```

<br>

### ⌨️ 문제 풀이

1.  지금 마셔야 하는 종류를 `stat` 에 들고 간다. 처음에는 딸기우유이므로 0이다.

2.  그 종류를 파는 가게를 만나면 **무조건 산다.**
    미뤄서 이득이 되는 경우가 없기 때문이다. 지나치면 기회만 날린다.

    ```py
    if arr[i] == stat:
        ans += 1

        if stat < 2:
            stat += 1
        else:
            stat = 0
    ```

3.  사고 나면 `stat` 을 0 → 1 → 2 → 0 으로 돌린다.

4.  가게를 앞에서부터 한 번만 훑으면 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
arr= list(map(int, stdin.readline().split()))
stat, ans= 0, 0

for i in range(n):
    if arr[i] == stat:
        ans += 1

        if stat < 2:
            stat += 1
        else:
            stat = 0

print(ans)
```

<br>

### 💾 느낀점

"지금 살 수 있으면 산다"가 그대로 답이 되는 문제였다.
왜 미루면 손해인지 한 번 따져 보고 넘어가니 마음이 편했다.
