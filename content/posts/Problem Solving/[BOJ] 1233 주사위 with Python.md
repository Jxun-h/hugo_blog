---
author: ["Jxun-h"]
title: "[BOJ] 1233 주사위 with Python"
date: "2026-12-09 17:20:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1233" target="_blank">BOJ 1233 주사위</a>

<br>

### 💡 조건

1.  면의 수가 각각 S1, S2, S3인 주사위 세 개가 주어진다. (2 ≤ S1, S2 ≤ 20, 2 ≤ S3 ≤ 40)

2.  세 주사위를 동시에 던졌을 때 **가장 높은 빈도로 나오는 눈의 합**을 구한다.

3.  답이 여러 개라면 **가장 작은 합**을 출력한다.

4.  **구현, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 2 3
```

#### 실행결과 1

```py
5
```

<br>

### ⌨️ 문제 풀이

1.  경우의 수가 최대 20 × 20 × 40 = 16,000 뿐이라 **모든 조합을 직접 세어도** 된다.

2.  삼중 반복으로 세 눈을 모두 돌면서 합이 나온 횟수를 딕셔너리에 쌓는다.

    ```py
    for i in range(1, a + 1):
        for j in range(1, b + 1):
            for k in range(1, c + 1):
                temp = i + j + k
    ```

3.  합을 처음 만나면 1로 시작하고, 이미 있으면 1을 더한다.

4.  다 센 뒤에는 **가장 큰 횟수**를 가진 합을 찾는다.

    ```py
    for key, item in d.items():
        if ans[1] < item:
            ans = [key, item]
    ```

5.  비교를 `<` 로 둔 덕분에 **횟수가 같으면 먼저 들어온 쪽이 남는다.**
    합은 작은 것부터 딕셔너리에 들어가므로 이것이 곧 "가장 작은 합" 조건을 만족한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a, b, c = map(int, stdin.readline().split())
d = {}

for i in range(1, a + 1):
    for j in range(1, b + 1):
        for k in range(1, c + 1):
            temp = i + j + k
            if temp not in d:
                d[temp] = 1
            else:
                d[temp] += 1


ans = [-1, -1]
for key, item in d.items():
    if ans[1] < item:
        ans = [key, item]

print(ans[0])
```

<br>

### 💾 느낀점

범위가 작아 전부 세는 방법이 그대로 통하는 문제였다.
동점일 때 작은 쪽을 고르는 조건을 따로 처리하지 않고, 비교 부호와 삽입 순서만으로 해결된 점이 마음에 들었다.
