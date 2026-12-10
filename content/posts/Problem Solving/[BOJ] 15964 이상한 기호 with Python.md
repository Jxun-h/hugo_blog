---
author: ["Jxun-h"]
title: "[BOJ] 15964 이상한 기호 with Python"
date: "2026-12-10 09:35:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15964" target="_blank">BOJ 15964 이상한 기호</a>

<br>

### 💡 조건

1.  새로 만든 연산자는 **A＠B = (A+B) × (A-B)** 로 정의된다.

2.  정수 A, B가 주어진다. (1 ≤ A, B ≤ 100,000)

3.  A＠B의 결과를 출력한다.

4.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 3
```

#### 실행결과 1

```py
7
```

#### 예제 2

```py
3 4
```

#### 실행결과 2

```py
-7
```

<br>

### ⌨️ 문제 풀이

1.  정의된 식을 그대로 옮기면 된다.

    ```py
    print((n + m) * (n - m))
    ```

2.  괄호를 빼면 곱셈이 먼저 계산되므로 괄호를 꼭 적어야 한다.

3.  이 식은 곱셈 공식 `A² - B²` 과 같다. 어느 쪽으로 적어도 결과는 같다.

4.  B가 A보다 크면 결과가 음수가 되는데, 문제에서 막지 않았으므로 그대로 출력하면 된다.

<br>

### 🖥 소스 코드

```py
import sys

n, m = map(int, sys.stdin.readline().split())
print((n + m) * (n - m))
```

<br>

### 💾 느낀점

식을 그대로 옮기는 문제지만, 괄호를 빼먹으면 조용히 다른 값이 나오는 자리라 한 번 더 확인했다.
곱셈 공식으로 바꿔 적어도 같은 결과라는 점은 검산에 쓸 수 있었다.
