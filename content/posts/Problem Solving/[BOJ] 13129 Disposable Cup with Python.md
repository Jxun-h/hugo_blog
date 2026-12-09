---
author: ["Jxun-h"]
title: "[BOJ] 13129 Disposable Cup with Python"
date: "2026-12-09 17:17:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/13129" target="_blank">BOJ 13129 Disposable Cup</a>

<br>

### 💡 조건

1.  종이컵의 크기 A, B와 컵의 개수 N이 주어진다. (1 ≤ A, B, N ≤ 1,000, 2A ≤ B)

2.  컵을 **위아래로 퍼진 일직선 형태**로 쌓는다. 컵의 방향에 따라 높이가 달라진다.

3.  만들 수 있는 건축물의 **높이로 가능한 값을 모두** 오름차순으로 출력한다.

4.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
8 36 6
```

#### 실행결과 1

```py
84 120 156 192 228 264
```

<br>

### ⌨️ 문제 풀이

1.  컵을 같은 방향으로 이어 쌓으면 한 개가 더해질 때마다 높이가 A+B 만큼 늘고,
    방향이 뒤집혀 **겹쳐 쌓이는 자리마다 B만큼 줄어든다.**

2.  그래서 가능한 높이는 `(A+B) × N` 에서 **B를 0번부터 N-1번까지 뺀 값**들이다.

    ```py
    high = (a + b) * n
    arr = [high]
    for step in range(1, n):
        high -= b
        arr.append(high)
    ```

3.  겹치는 자리는 최대 N-1군데이므로 가능한 높이는 모두 N가지다.

4.  큰 값부터 만들어지므로 정렬한 뒤 한 줄로 이어 출력한다.

    ```py
    arr.sort()
    print(' '.join(map(str, arr)))
    ```

5.  쌓는 순서가 달라도 겹치는 자리의 **개수만 같으면 높이가 같다**는 점이 이 문제의 핵심이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a, b, n = map(int, stdin.readline().rstrip().split())
high = (a + b) * n
arr = [high]
for step in range(1, n):
    high -= b
    arr.append(high)

arr.sort()
print(' '.join(map(str, arr)))
```

<br>

### 💾 느낀점

배치를 하나씩 세어 보려다, 높이를 결정하는 것이 겹친 자리의 개수뿐이라는 걸 알고 나서 단순해졌다.
가능한 값이 등차수열이 되므로 반복 한 번으로 모두 만들어진다.
