---
author: ["Jxun-h"]
title: "[BOJ] 15235 Olympiad Pizza with Python"
date: "2026-12-10 09:25:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "큐", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15235" target="_blank">BOJ 15235 Olympiad Pizza</a>

<br>

### 💡 조건

1.  참가자 수 N과, 각 참가자가 **배부르기까지 필요한 피자 조각 수**가 주어진다. (N ≤ 1000, 조각 수는 1 이상 1000 이하)

2.  참가자들은 줄을 서서 **1초에 한 조각씩** 받는다.

3.  한 조각을 받으면 줄 맨 뒤로 다시 가고, **배가 차면 돌아오지 않는다.**

4.  각 참가자가 **다 먹는 데 걸린 시각**을 차례로 출력한다.

5.  **구현, 큐 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
1 3 1 4
```

#### 실행결과 1

```py
1 7 3 9 
```

<br>

### ⌨️ 문제 풀이

1.  줄을 실제 큐로 만들지 않고, **배열을 돌면서 한 조각씩 나눠 주는** 방식으로 흉내 냈다.

2.  `idx` 를 0부터 N-1까지 돌리다가 끝에 닿으면 다시 0으로 되돌린다. 이것이 원형 줄에 해당한다.

    ```py
    if idx == n - 1:
        idx = 0
    else:
        idx += 1
    ```

3.  남은 조각이 있는 사람만 한 조각을 받고, 그때마다 전체 시각 `cnt` 가 1씩 는다.

4.  남은 조각이 0이 되는 순간의 시각을 그 사람의 답으로 기록한다.

    ```py
    arr[idx] -= 1
    if arr[idx] == 0:
        time[idx] = cnt
    ```

5.  이미 다 먹은 사람은 건너뛰므로 **시간이 흐르지 않는다.** 조각을 받을 때만 시각이 올라가는 것이 핵심이다.

6.  남은 조각의 합이 0이 되면 반복을 멈춘다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())
arr = list(map(int, stdin.readline().split()))
time = [0 for _ in range(n)]
cnt = 0
idx = 0

while sum(arr) != 0:
    if arr[idx] != 0:
        cnt += 1
        arr[idx] -= 1
        if arr[idx] == 0:
            time[idx] = cnt

    if idx == n - 1:
        idx = 0
    else:
        idx += 1


for x in time:
    print(x, end=' ')
print()
```

<br>

### 💾 느낀점

줄을 큐로 만들면 사람을 뺐다 넣었다 해야 하는데, 배열을 원형으로 도는 쪽이 기록을 남기기에 더 편했다.
다 먹은 사람을 건너뛸 때 시각을 올리지 않는다는 점만 맞추면 되는 문제였다.
