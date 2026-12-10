---
author: ["Jxun-h"]
title: "[BOJ] 18883 N M 찍기 with Python"
date: "2026-12-10 10:05:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/18883" target="_blank">BOJ 18883 N M 찍기</a>

<br>

### 💡 조건

1.  자연수 N, M이 주어진다. (1,000 이하)

2.  **총 N개의 줄**에 M개씩, 1부터 N×M까지의 수를 공백으로 구분해 출력한다.

3.  줄의 시작과 끝에 **공백이 있으면 안 된다.**

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 4
```

#### 실행결과 1

```py
1 2 3 4
5 6 7 8
9 10 11 12
```

<br>

### ⌨️ 문제 풀이

1.  i번째 줄에는 `M×(i-1)+1` 부터 `M×i` 까지가 들어간다. 그대로 범위를 만들면 된다.

    ```py
    arr.append([x for x in range(m * step + 1, (step + 1) * m + 1)])
    ```

2.  출력할 때는 `' '.join` 으로 이어 붙이면 **줄 끝에 공백이 남지 않는다.**

3.  `print(*행)` 으로 찍어도 같은 결과가 나온다.

4.  N과 M이 각각 1,000까지라 출력량이 100만 개가 될 수 있어, 줄 단위로 묶어 찍는 쪽이 유리하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = []
n, m = map(int, stdin.readline().rstrip().split())

for step in range(n):
    arr.append([x for x in range(m * step + 1, (step + 1) * m + 1)])

for step in arr:
    print(' '.join(map(str, step)))
```

<br>

### 💾 느낀점

줄 끝 공백을 금지한 조건 때문에 `join` 을 쓰게 되는 문제였다.
출력량이 많아질 수 있어서 한 글자씩 찍지 않는 것이 중요했다.
