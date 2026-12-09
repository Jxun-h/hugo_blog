---
author: ["Jxun-h"]
title: "[BOJ] 10865 친구 친구 with Python"
date: "2026-12-09 11:12:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10865" target="_blank">BOJ 10865 친구 친구</a>

<br>

### 💡 조건

1.  N명의 **친구 관계** M개가 주어진다.

2.  A와 B가 친구면 B와 A도 친구다. 자기 자신과 친구인 경우는 없다.

3.  각 사람의 **친구 수**를 1번부터 차례로 출력한다.

4.  1 ≤ N ≤ 100,000, 0 ≤ M ≤ 1,000,000 이고 같은 관계가 두 번 주어지지 않는다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 5
1 2
3 4
2 5
5 1
4 2
```

#### 실행결과 1

```py
2
3
1
2
2
```

<br>

### ⌨️ 문제 풀이

1.  친구 관계는 **양방향**이므로 한 줄을 읽을 때마다 **양쪽에** 기록한다.

    ```py
    if a not in arr:
        arr[a] = [b]
    else:
        arr[a].append(b)
    ```

2.  사람 번호를 열쇠로 하는 사전에 상대 번호를 모아 둔다.

3.  관계가 중복되지 않는다고 보장돼 있어 **중복 제거가 필요 없다.**

4.  마지막에 1번부터 N번까지 돌면서 목록의 길이를 출력한다.
    사전에 없는 사람은 친구가 없는 것이므로 0이다.

    ```py
    if i in arr:
        print(len(arr[i]))
    else:
        print(0)
    ```

5.  친구 수만 필요하므로 목록 대신 개수만 세어도 되지만, 사전 하나로 둘 다 처리된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())
arr = {}

for _ in range(m):
    a, b = map(int, stdin.readline().split())
    if a not in arr:
        arr[a] = [b]
    else:
        arr[a].append(b)

    if b not in arr:
        arr[b] = [a]
    else:
        arr[b].append(a)

for i in range(1, n + 1):
    if i in arr:
        print(len(arr[i]))
    else:
        print(0)
```

<br>

### 💾 느낀점

양방향 관계를 양쪽에 모두 기록한다는 한 가지만 지키면 끝나는 문제였다.
중복이 없다는 조건 덕분에 집합을 쓰지 않아도 돼서, 조건을 확인하는 것이 코드를 줄여 주는 경우를 또 보게 됐다.
