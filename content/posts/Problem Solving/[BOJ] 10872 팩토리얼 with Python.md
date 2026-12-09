---
author: ["Jxun-h"]
title: "[BOJ] 10872 팩토리얼 with Python"
date: "2026-12-09 11:17:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10872" target="_blank">BOJ 10872 팩토리얼</a>

<br>

### 💡 조건

1.  0보다 크거나 같은 정수 N이 주어진다.

2.  **N!** (N 팩토리얼)을 출력한다.

3.  0 ≤ N ≤ 12 다.

4.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10
```

#### 실행결과 1

```py
3628800
```

#### 예제 2

```py
0
```

#### 실행결과 2

```py
1
```

<br>

### ⌨️ 문제 풀이

1.  팩토리얼의 정의가 **자기 자신보다 하나 작은 팩토리얼에 자기를 곱한 것**이라,
    재귀로 적으면 정의와 코드가 같아진다.

    ```py
    def xy_factorial(n):
        if n > 1:
            return n * xy_factorial(n - 1)
        else:
            return 1
    ```

2.  멈추는 조건은 n이 1 이하일 때다.
    **0! 은 1** 이므로 0도 같은 가지로 처리된다.

3.  이 종료 조건을 `n == 1` 로만 적으면 N이 0일 때 끝나지 않는다.

4.  N이 12 이하라 재귀가 깊어질 걱정도, 값이 넘칠 걱정도 없다.

5.  반복문으로 1부터 N까지 곱해도 되지만, 정의를 그대로 보여 주는 쪽을 택했다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
def xy_factorial(n):
    if n > 1:
        return n * xy_factorial(n - 1)
    else:
        return 1
print(xy_factorial(int(stdin.readline().rstrip())))
```

<br>

### 💾 느낀점

재귀의 기본형이라 할 만한 문제인데, 실제로 조심할 곳은 **0을 어떻게 처리하느냐**였다.
종료 조건을 `n > 1` 로 잡은 덕분에 0과 1을 한꺼번에 처리할 수 있었다.
