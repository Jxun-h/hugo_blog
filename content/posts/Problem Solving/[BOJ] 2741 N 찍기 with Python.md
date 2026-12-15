---
author: ["Jxun-h"]
title: "[BOJ] 2741 N 찍기 with Python"
date: "2026-12-15 17:58:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2741" target="_blank">BOJ 2741 N 찍기</a>

<br>

### 💡 조건

1.  자연수 N이 주어진다.

2.  **1부터 N까지** 한 줄에 하나씩 출력한다.

3.  N은 100,000 이하이다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
```

#### 실행결과 1

```py
1
2
3
4
5
```

<br>

### ⌨️ 문제 풀이

1.  1부터 N까지 도는 반복문 하나면 끝난다.

    ```py
    for i in range(1,  n + 1):
        print(i)
    ```

2.  N이 포함되도록 `range` 의 끝을 `n + 1` 로 둔다.

3.  출력이 최대 100,000줄이라 `input()` 보다 `stdin.readline()` 이 안전하다.

4.  줄 수가 더 많아지면 결과를 모아 한 번에 출력하는 방법도 쓰인다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
n = int(stdin.readline())
for i in range(1,  n + 1):
    print(i)
```

<br>

### 💾 느낀점

반복문과 출력만 있는 문제지만 N이 10만까지 간다는 점에서 입력 방식을 한 번 생각하게 된다.
`sys.stdin` 을 쓰는 습관을 이런 문제에서 들여 두면 나중에 입력이 큰 문제에서 덜 막힌다.
