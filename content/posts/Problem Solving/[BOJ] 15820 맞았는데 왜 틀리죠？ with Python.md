---
author: ["Jxun-h"]
title: "[BOJ] 15820 맞았는데 왜 틀리죠？ with Python"
date: "2026-12-10 09:30:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15820" target="_blank">BOJ 15820 맞았는데 왜 틀리죠?</a>

<br>

### 💡 조건

1.  샘플 테스트케이스의 수와 시스템 테스트케이스의 수가 주어진다.

2.  각 테스트케이스마다 **제출한 답과 실제 답**이 주어진다.

3.  샘플에서 하나라도 틀리면 `Wrong Answer` 를 출력한다.

4.  샘플은 모두 맞았지만 시스템에서 틀리면 `Why Wrong!!!` 을, 전부 맞으면 `Accepted` 를 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 0
1 1
-1 -1
```

#### 실행결과 1

```py
Accepted
```

#### 예제 2

```py
2 0
1 1
-1 0
```

#### 실행결과 2

```py
Wrong Answer
```

#### 예제 3

```py
2 3
1 1
-1 -1
10 10
2147483647 0
0 0
```

#### 실행결과 3

```py
Why Wrong!!!
```

<br>

### ⌨️ 문제 풀이

1.  결과가 세 가지인데 **판정에 순서가 있다.** 샘플에서 틀린 것이 가장 우선이다.

2.  먼저 샘플을 모두 보며 하나라도 다르면 결과를 `Wrong Answer` 로 바꾼다.

    ```py
    if a != b:
        msg = 'Wrong Answer'
    ```

3.  이어서 시스템 테스트케이스를 보는데, **아직 `Wrong Answer` 가 아닐 때만** `Why Wrong!!!` 으로 바꾼다.

    ```py
    if a != b and msg != 'Wrong Answer':
        msg = 'Why Wrong!!!'
    ```

4.  이 조건이 없으면 샘플에서 이미 틀린 경우가 나중에 덮여 버린다.

5.  둘 다 통과하면 처음에 넣어 둔 `Accepted` 가 그대로 출력된다.

6.  입력을 끝까지 읽어야 하므로 중간에 멈추지 않고 전부 확인한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

s1, s2 = map(int, stdin.readline().rstrip().split())
msg = 'Accepted'

for step in range(s1):
    a, b = map(int, stdin.readline().split())

    if a != b:
        msg = 'Wrong Answer'

for step in range(s2):
    a, b = map(int, stdin.readline().split())

    if a != b and msg != 'Wrong Answer':
        msg = 'Why Wrong!!!'

print(msg)
```

<br>

### 💾 느낀점

결과를 바꾸는 순서가 곧 우선순위가 되는 문제였다.
기본값을 `Accepted` 로 두고 조건에 맞을 때만 덮는 방식이라, 덮는 조건을 정확히 적는 것이 전부였다.
