---
author: ["Jxun-h"]
title: "[BOJ] 16504 종이접기 with Python"
date: "2026-12-10 09:40:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16504" target="_blank">BOJ 16504 종이접기</a>

<br>

### 💡 조건

1.  N×N 색종이의 각 칸에 수가 적혀 있다.

2.  색종이를 반으로 접을 때마다 **겹치는 칸의 수를 서로 더해** 다시 적는다.

3.  더 접을 수 없을 때까지 반복했을 때 **마지막에 남는 수**를 출력한다.

4.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
2 6 5 4
1 5 7 6
9 8 8 7
1 4 7 8
```

#### 실행결과 1

```py
88
```

<br>

### ⌨️ 문제 풀이

1.  접는 과정을 따라가 보면, 모든 칸의 수가 **한 번도 빠짐없이** 마지막 한 칸에 더해진다.

2.  겹치는 두 칸을 더해 다시 적는 것뿐이라 **값이 사라지거나 중복되지 않기** 때문이다.

3.  그래서 접는 과정을 흉내 낼 필요 없이 **전체 합**을 구하면 된다.

    ```py
    for step in range(n):
        arr.append(sum(list(map(int, stdin.readline().split()))))

    print(sum(arr))
    ```

4.  줄마다 합을 구해 모아 두었다가 마지막에 한 번 더 더했다.

5.  접는 방향이나 횟수는 답에 영향을 주지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())
arr = []

for step in range(n):
    arr.append(sum(list(map(int, stdin.readline().split()))))

print(sum(arr))
```

<br>

### 💾 느낀점

그림과 설명이 길어서 접는 순서를 따라가 보려다, 결국 전체 합이라는 걸 알고 허탈했던 문제였다.
과정을 그대로 옮기기 전에 결과가 무엇에 의해 정해지는지 먼저 보는 편이 빠르다는 걸 다시 느꼈다.
