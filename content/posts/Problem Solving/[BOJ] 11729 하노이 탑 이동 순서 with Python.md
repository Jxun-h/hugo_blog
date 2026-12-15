---
author: ["Jxun-h"]
title: "[BOJ] 11729 하노이 탑 이동 순서 with Python"
date: "2026-12-15 22:22:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "재귀", "분할 정복", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11729" target="_blank">BOJ 11729 하노이 탑 이동 순서</a>

<br>

### 💡 조건

1.  **하노이 탑**의 이동 횟수와 **이동 순서**를 출력한다.

2.  원판은 n개이고 1번 장대에서 3번 장대로 옮긴다.

3.  **재귀, 분할 정복 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
```

#### 실행결과 1

```py
7
1 3
1 2
3 2
1 3
2 1
2 3
1 3
```

<br>

### ⌨️ 문제 풀이

1.  n개를 옮기는 것은 **n-1개를 보조로 옮기고, 가장 큰 것을 옮기고, 다시 n-1개를 옮기는** 일이다.

    ```py
    hanoi(disk - 1, start, end, mid)
    print(start, end)
    hanoi(disk - 1, mid, start, end)
    ```

2.  이동 횟수는 **2^n - 1** 이다.

3.  1914(하노이 탑)와 같은 문제인데, 이쪽은 n이 작아 **항상 이동 순서를 출력**한다.

4.  출력이 많으므로 결과를 모아 한 번에 출력하면 더 빠르다.

5.  재귀의 세 줄이 문제 설명과 그대로 대응되는 것이 이 문제의 매력이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

ipt = stdin.readline()


def hanoi(disk, start, mid, end):
    if disk == 1:
        print(start, end)
    else:
        hanoi(disk - 1, start, end, mid)
        print(start, end)
        hanoi(disk - 1, mid, start, end)


total_disk = int(ipt.rstrip())
total_mvmt = 0

for disk in range(total_disk):
    total_mvmt = total_mvmt * 2
    total_mvmt += 1

print(total_mvmt)
hanoi(total_disk, 1, 2, 3)
```

<br>

### 💾 느낀점

하노이 탑을 두 번째로 풀면서, 같은 재귀가 출력 조건만 바뀌어 나오는 것을 확인했다.
세 줄짜리 재귀가 왜 최소 횟수인지까지 생각해 보면 분할 정복의 좋은 예가 된다.
