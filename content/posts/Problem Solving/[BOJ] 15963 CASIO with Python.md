---
author: ["Jxun-h"]
title: "[BOJ] 15963 CASIO with Python"
date: "2026-12-10 09:35:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15963" target="_blank">BOJ 15963 CASIO</a>

<br>

### 💡 조건

1.  필요한 배터리 N과 선생님이 가져온 배터리 M이 주어진다.

2.  두 수는 **최대 10자리 정수**까지 들어올 수 있다.

3.  두 값이 같으면 **1**, 다르면 **0** 을 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 1
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
1 0
```

#### 실행결과 2

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  두 값을 읽어 같은지 비교하면 끝난다.

    ```py
    if a == b:
        print(1)
    else:
        print(0)
    ```

2.  10자리 정수까지 들어오지만 파이썬 정수는 자릿수 제한이 없어 그대로 비교할 수 있다.

3.  문자열로 받아 비교해도 결과는 같다. 다만 앞에 0이 붙은 입력이 있다면 달라질 수 있다.

4.  `print(int(a == b))` 처럼 비교 결과를 바로 숫자로 바꿔 출력하는 방법도 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a, b = map(int, stdin.readline().split())

if a == b:
    print(1)
else:
    print(0)
```

<br>

### 💾 느낀점

비교 한 번으로 끝나는 문제인데, 10자리라는 조건이 다른 언어에서는 자료형을 고르게 만드는 자리였다.
파이썬에서는 그 고민이 없다는 점을 다시 확인했다.
