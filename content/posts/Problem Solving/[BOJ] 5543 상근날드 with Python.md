---
author: ["Jxun-h"]
title: "[BOJ] 5543 상근날드 with Python"
date: "2026-12-15 20:48:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5543" target="_blank">BOJ 5543 상근날드</a>

<br>

### 💡 조건

1.  햄버거 **3종류**와 음료 **2종류**의 가격이 주어진다.

2.  세트 가격은 햄버거와 음료 가격의 합에서 **50원**을 뺀 값이다.

3.  **가장 싼 세트**의 가격을 출력한다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
800
700
900
198
330
```

#### 실행결과 1

```py
848
```

#### 예제 2

```py
1999
1999
100
189
100
```

#### 실행결과 2

```py
150
```

<br>

### ⌨️ 문제 풀이

1.  가장 싼 세트는 **가장 싼 햄버거와 가장 싼 음료**를 고른 것이다.

2.  두 최솟값을 더하고 50을 빼면 된다.

    ```py
    print(min(berger)+min(drink)-50)
    ```

3.  모든 조합(3 × 2 = 6가지)을 계산해 최솟값을 골라도 되지만,
    두 선택이 **서로 영향을 주지 않으므로** 각각 최소를 고르면 된다.

4.  리스트 컴프리헨션으로 세 줄과 두 줄을 각각 읽어 담았다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

berger = [int(stdin.readline().rstrip()) for b in range(3)]
drink = [int(stdin.readline().rstrip()) for d in range(2)]

print(min(berger)+min(drink)-50)
```

<br>

### 💾 느낀점

두 선택이 독립적이면 각각 최선을 고르면 된다는 점이 이 문제의 요점이었다.
조합을 모두 따져 보는 대신 `min` 두 번으로 끝나는 구조라 코드가 한 줄이 됐다.
