---
author: ["Jxun-h"]
title: "[BOJ] 17530 Buffoon with Python"
date: "2026-12-10 09:55:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17530" target="_blank">BOJ 17530 Buffoon</a>

<br>

### 💡 조건

1.  후보 수 N과, 등록 순서대로 각 후보가 받은 **표 수**가 주어진다. (2 ≤ N ≤ 10<sup>4</sup>)

2.  **가장 많은 표**를 받은 후보가 당선되고, 동점이면 **먼저 등록한 후보**가 당선된다.

3.  첫 번째로 등록한 Carlos가 당선되면 `S`, 아니면 `N` 을 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
1000
1000
1000
```

#### 실행결과 1

```py
S
```

#### 예제 2

```py
5
1
2
3
4
5
```

#### 실행결과 2

```py
N
```

<br>

### ⌨️ 문제 풀이

1.  Carlos는 **가장 먼저 등록한 후보**이므로, 동점이어도 이긴다.

2.  따라서 **자기보다 표가 많은 후보가 하나라도 있으면** 지고, 없으면 이긴다.

    ```py
    if ans < k:
        print('N')
        exit()
    ```

3.  첫 줄의 표 수를 기준으로 잡아 두고, 나머지를 읽으며 비교만 하면 된다.

4.  더 많은 후보를 만나는 즉시 답이 정해지므로 바로 출력하고 끝낸다.

5.  끝까지 그런 후보가 없으면 `S` 를 출력한다.

6.  최댓값을 따로 구할 필요 없이 첫 값과의 비교만으로 끝나는 구조다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

ans = 0
for i in range(int(stdin.readline())):
    k = int(stdin.readline())
    if i == 0:
        ans = k
        continue
    if ans < k:
        print('N')
        exit()

print('S')
```

<br>

### 💾 느낀점

"동점이면 먼저 등록한 사람" 이라는 조건 덕분에 비교가 한 방향으로 단순해졌다.
전체 최댓값을 구해 비교할 수도 있지만, 지는 순간 끝내는 쪽이 더 짧았다.
