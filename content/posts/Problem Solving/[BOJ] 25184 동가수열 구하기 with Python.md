---
author: ["Jxun-h"]
title: "[BOJ] 25184 동가수열 구하기 with Python"
date: "2026-12-18 10:48:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "해 구성하기", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/25184" target="_blank">BOJ 25184 동가수열 구하기</a>

<br>

### 💡 조건

1.  길이 **N** (1 ≤ N ≤ 5,000)의 수열은 1부터 N까지 정수가 하나씩 들어가야 한다.

2.  서로 이웃한 모든 두 원소의 차가 **⌊N / 2⌋ 이상**이 되는 **동가수열**을 아무거나 하나 출력한다.

3.  **해 구성하기, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
```

#### 실행결과 1

```py
2 1 3
```

#### 예제 2

```py
4
```

#### 실행결과 2

```py
3 1 4 2
```

<br>

### ⌨️ 문제 풀이

1.  인접 원소 간 최소 간격 `sub_ = int(n / 2)` 를 구한다.

2.  `i = 1` 부터 시작해 `i + sub_ <= n` 인 동안 `(i + sub_)` 와 `i` 를 번갈아 `arr` 에 넣는다.  
    `n` 이 홀수일 때 마지막 단계에서 `i` 가 이미 `arr` 에 들어가 있을 수 있으므로 `if i not in arr:` 로 중복 삽입을 막는다.

    ```py
    while i + sub_ <= n:
        arr.append(i + sub_)
        if i not in arr:
            arr.append(i)
        i += 1
    ```

3.  예를 들어 `n = 4` 면 `3 1 4 2`, `n = 5` 면 `3 1 4 2 5` 가 만들어져 모든 인접 차가 `sub_` 이상이 된다.  
    완성된 수열을 `print(*arr)` 로 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
sub_ = int(n / 2)
arr = []
i = 1

while i + sub_ <= n:
    arr.append(i + sub_)
    if i not in arr:
        arr.append(i)
    i += 1

print(*arr)
```

<br>

### 💾 느낀점

수열을 절반으로 나눠 앞 절반과 뒤 절반을 번갈아 배치하면 인접 차를 항상 ⌊N/2⌋ 이상으로 유지할 수 있다는 구성 아이디어가 핵심이었다.
홀수일 때 남는 원소 하나가 중복되지 않게 `not in arr` 로 걸러 주면서 N=1까지 자연스럽게 처리됐다.
