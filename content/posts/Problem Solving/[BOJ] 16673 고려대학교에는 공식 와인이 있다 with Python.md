---
author: ["Jxun-h"]
title: "[BOJ] 16673 고려대학교에는 공식 와인이 있다 with Python"
date: "2026-12-15 19:53:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16673" target="_blank">BOJ 16673 고려대학교에는 공식 와인이 있다</a>

<br>

### 💡 조건

1.  n년째에 모은 와인은 **K × n + P × n²** 병이다.

2.  **1년부터 C년까지** 모은 와인의 총 개수를 출력한다.

3.  C는 100 이하, K는 1,000 이하, P는 100 이하다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 1 1
```

#### 실행결과 1

```py
20
```

#### 예제 2

```py
5 28 27
```

#### 실행결과 2

```py
1905
```

<br>

### ⌨️ 문제 풀이

1.  해마다의 개수를 식으로 구해 **모두 더하면** 된다.

    ```py
    for n in range(1, c+1):
        result += k * n + p * (n ** 2)
    ```

2.  C가 100 이하라 반복으로 더해도 금방 끝난다.

3.  공식으로 쓰면 1부터 C까지의 합과 제곱의 합을 쓰면 된다.
    각각 `C(C+1)/2` 와 `C(C+1)(2C+1)/6` 이다.

4.  C가 0이면 반복이 돌지 않아 0이 출력된다. 따로 처리할 필요가 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

c, k, p = map(int, stdin.readline().rstrip().split())
result = 0

for n in range(1, c+1):
    result += k * n + p * (n ** 2)

print(result)
```

<br>

### 💾 느낀점

식이 주어져 있고 범위가 작아 그대로 더하면 되는 문제였다.
제곱의 합 공식을 쓰면 반복 없이도 되지만, 이런 크기에서는 읽기 쉬운 쪽을 고르는 편이 낫다고 생각한다.
