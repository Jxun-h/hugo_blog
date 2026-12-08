---
author: ["Jxun-h"]
title: "[BOJ] 16200 해커톤 with Python"
date: "2026-12-08 19:38:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16200" target="_blank">BOJ 16200 해커톤</a>

<br>

### 💡 조건

1.  N명을 팀으로 나누되 **팀의 개수를 최소**로 한다.

2.  i번 학생은 자신이 속한 팀의 인원이 **자기 자신을 포함해 Xi명 이하**일 때만 참가한다.

3.  모든 학생이 참가할 수 있어야 하고, 각 팀은 최소 한 명을 포함한다.

4.  N은 100,000 이하이고 1 ≤ Xi ≤ N 이다.

5.  **그리디 알고리즘, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
2 2
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
5
1 2 5 2 1
```

#### 실행결과 2

```py
4
```

#### 예제 3

```py
5
1 2 1 2 1
```

#### 실행결과 3

```py
4
```

#### 예제 4

```py
9
2 2 2 3 3 3 2 2 2
```

#### 실행결과 4

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  한 팀의 인원 수는 그 팀에 속한 사람들의 **X 중 가장 작은 값 이하**여야 한다.
    까다로운 한 명이 팀 크기를 결정한다.

2.  그래서 X를 오름차순으로 정렬하고 앞에서부터 끊는다.
    지금 보는 사람이 그 팀에서 가장 까다로운 사람이므로, **그 사람의 X만큼** 묶는 것이 가장 크게 묶는 방법이다.

3.  `base` 를 옮겨 가며 `arr[base]` 명씩 끊고 팀 수를 하나씩 센다.

    ```py
    while base < n:
        limit = arr[base]

        while limit > 0:
            limit -= 1
            base += 1
        ans += 1
    ```

4.  마지막 팀은 인원이 X보다 적을 수 있는데, 적은 것은 조건을 어기지 않으므로 그대로 한 팀이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
arr = list(map(int, stdin.readline().split()))
base, limit, ans = 0, 0, 0
arr.sort()

while base < n:
    limit = arr[base]

    while limit > 0:
        limit -= 1
        base += 1
    ans += 1

print(ans)
```

<br>

### 💾 느낀점

"가장 까다로운 사람이 팀 크기를 정한다"는 한 줄이 정렬 기준이 되는 문제였다.
크게 묶을수록 팀 수가 줄어든다는 방향만 잡으면 뒤는 기계적이었다.
