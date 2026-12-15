---
author: ["Jxun-h"]
title: "[BOJ] 2010 플러그 with Python"
date: "2026-12-15 20:15:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2010" target="_blank">BOJ 2010 플러그</a>

<br>

### 💡 조건

1.  콘센트가 **하나** 있고, 멀티탭이 **N개** 있다.

2.  각 멀티탭의 구멍 수가 주어질 때 연결할 수 있는 **컴퓨터의 최대 수**를 출력한다.

3.  N은 500,000 이하다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
1
1
1
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
2
5
8
```

#### 실행결과 2

```py
12
```

<br>

### ⌨️ 문제 풀이

1.  멀티탭을 하나 꽂으면 **그 멀티탭이 콘센트 하나를 차지**한다.
    그래서 멀티탭마다 **구멍 수 - 1** 만큼만 자리가 늘어난다.

2.  처음 콘센트 하나에서 시작해 그 값을 더해 간다.

    ```py
    result = 1
    for step in range(int(...)):
        result += int(...) - 1
    ```

3.  멀티탭을 쓰지 않으면 컴퓨터 한 대를 꽂을 수 있으므로 시작값이 1이다.

4.  구멍이 1개인 멀티탭은 더해지는 값이 0이라 아무 도움이 되지 않는다. 식이 그대로 처리한다.

5.  줄이 50만 개라 `sys.stdin` 으로 읽었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

result = 1
for step in range(int(stdin.readline().rstrip())):
    result += int(stdin.readline().rstrip()) - 1

print(result)
```

<br>

### 💾 느낀점

멀티탭 자신이 구멍 하나를 쓴다는 점을 빠뜨리면 전부 더한 값이 나와 틀린다.
시작값을 1로 두는 것도 같은 이유라, 식을 세우기 전에 그림을 한 번 그려 보는 게 좋았다.
