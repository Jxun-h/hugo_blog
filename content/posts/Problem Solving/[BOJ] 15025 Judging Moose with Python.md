---
author: ["Jxun-h"]
title: "[BOJ] 15025 Judging Moose with Python"
date: "2026-12-10 09:18:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15025" target="_blank">BOJ 15025 Judging Moose</a>

<br>

### 💡 조건

1.  무스 뿔의 **왼쪽 가지 수 ℓ** 과 **오른쪽 가지 수 r** 이 주어진다. (0 ≤ ℓ, r ≤ 20)

2.  양쪽 수가 **같으면** `Even x` 를 출력한다. x는 두 수의 합이다.

3.  **다르면** `Odd x` 를 출력한다. x는 **많은 쪽의 두 배**다.

4.  가지가 하나도 없으면 `Not a moose` 를 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 3
```

#### 실행결과 1

```py
Odd 6
```

#### 예제 2

```py
3 3
```

#### 실행결과 2

```py
Even 6
```

#### 예제 3

```py
0 0
```

#### 실행결과 3

```py
Not a moose
```

<br>

### ⌨️ 문제 풀이

1.  조건이 세 갈래인데, **둘 다 0인 경우를 가장 먼저** 걸러야 한다.
    그러지 않으면 `Even 0` 이 출력된다.

    ```py
    if x == y == 0:
        print('Not a moose')
    ```

2.  두 수가 다르면 많은 쪽을 골라 두 배 한다.

    ```py
    k = max(x, y)
    print('Odd %d' % (k * 2))
    ```

3.  같으면 두 수를 더한다. 어느 한쪽의 두 배와 같은 값이다.

4.  판정 순서만 지키면 나머지는 식 그대로다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

x, y = map(int, stdin.readline().split())

if x == y == 0:
    print('Not a moose')
elif x != y:
    k = max(x, y)
    print('Odd %d' % (k * 2))
else:
    print('Even %d' % (x + y))
```

<br>

### 💾 느낀점

조건 자체는 간단한데 양쪽이 모두 0인 경우가 `Even` 조건에도 들어맞아, 순서를 틀리면 조용히 틀리는 문제였다.
특수한 경우를 앞에 두는 습관이 이런 데서 바로 도움이 된다.
