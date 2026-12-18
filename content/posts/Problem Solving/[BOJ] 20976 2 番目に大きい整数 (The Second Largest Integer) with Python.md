---
author: ["Jxun-h"]
title: "[BOJ] 20976 2 番目に大きい整数 (The Second Largest Integer) with Python"
date: "2026-12-18 09:50:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20976" target="_blank">BOJ 20976 2 番目に大きい整数 (The Second Largest Integer)</a>

<br>

### 💡 조건

1.  세 정수 **A, B, C**가 공백으로 구분되어 주어진다.

2.  세 수 중 **두 번째로 큰 수**를 출력한다.

3.  **정렬, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7 5 3
```

#### 실행결과 1

```py
5
```

#### 예제 2

```py
1 3 3
```

#### 실행결과 2

```py
3
```

#### 예제 3

```py
100 100 100
```

#### 실행결과 3

```py
100
```

#### 예제 4

```py
29 83 1
```

#### 실행결과 4

```py
29
```

<br>

### ⌨️ 문제 풀이

1.  세 정수를 리스트 `n` 으로 입력받는다.

2.  `n.sort()` 로 오름차순 정렬한다.

    ```py
    n = list(map(int, stdin.readline().split()))
    n.sort()
    print(n[1])
    ```

3.  정렬된 세 원소 중 가운데 값인 `n[1]` 이 두 번째로 큰 수가 된다.

4.  같은 값이 섞여 있어도(예: `1 3 3` → `3`) 정렬 후 가운데 인덱스를 고르면 그대로 조건을 만족한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
n = list(map(int, stdin.readline().split()))
n.sort()
print(n[1])
```

<br>

### 💾 느낀점

세 수의 대소를 조건문으로 나누는 대신 리스트에 넣어 정렬하면 코드가 훨씬 단순해진다.
중복된 수가 들어와도 가운데 값이 그대로 답이 되어 예외를 따로 나눌 필요가 없었다.
