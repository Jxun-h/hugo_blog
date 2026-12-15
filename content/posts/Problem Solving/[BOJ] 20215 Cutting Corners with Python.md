---
author: ["Jxun-h"]
title: "[BOJ] 20215 Cutting Corners with Python"
date: "2026-12-16 08:55:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "기하학", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20215" target="_blank">BOJ 20215 Cutting Corners</a>

<br>

### 💡 조건

1.  **w × h** 크기의 모서리를 잘라 낸다.

2.  **직사각형으로 자를 때**와 **대각선으로 자를 때**의 길이 차이를 구한다.

3.  오차는 10^-6까지 허용된다.

4.  **기하, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 4
```

#### 실행결과 1

```py
2.000000
```

#### 예제 2

```py
12 7
```

#### 실행결과 2

```py
5.107556
```

#### 예제 3

```py
1 1
```

#### 실행결과 3

```py
0.585786
```

<br>

### ⌨️ 문제 풀이

1.  직사각형으로 자르면 **두 변의 길이 합**인 `w + h` 만큼 자른다.

2.  대각선으로 자르면 **빗변 하나**이므로 `√(w² + h²)` 다.

3.  차이는 두 값을 빼면 된다.

    ```py
    print('%.6lf' % (float((a + b) - sqrt(a * a + b * b))))
    ```

4.  삼각부등식에 따라 이 값은 항상 0보다 크다. 직사각형으로 자르는 쪽이 늘 길다.

5.  오차가 10^-6까지 허용되므로 소수점 여섯 자리로 출력했다.
    실행결과의 자릿수가 예제와 달라 보이는 것은 그 때문이다.

<br>

### 🖥 소스 코드

```py
from math import sqrt
from sys import stdin

a, b = map(int, stdin.readline().split())

print('%.6lf' % (float((a + b) - sqrt(a * a + b * b))))
```

<br>

### 💾 느낀점

두 자르는 방법의 길이를 각각 적어 보면 빼기 한 번으로 끝나는 문제였다.
대각선이 항상 짧다는 것이 삼각부등식 그 자체라, 결과의 부호를 걱정할 필요가 없었다.
