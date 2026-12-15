---
author: ["Jxun-h"]
title: "[BOJ] 3009 네 번째 점 with Python"
date: "2026-12-15 18:12:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "기하학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3009" target="_blank">BOJ 3009 네 번째 점</a>

<br>

### 💡 조건

1.  축에 평행한 직사각형의 **세 꼭짓점**이 주어진다.

2.  **네 번째 점**의 좌표를 출력한다.

3.  좌표는 1 이상 1,000 이하의 정수다.

4.  **구현, 기하 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 5
5 7
7 5
```

#### 실행결과 1

```py
7 7
```

#### 예제 2

```py
30 20
10 10
10 20
```

#### 실행결과 2

```py
30 10
```

<br>

### ⌨️ 문제 풀이

1.  축에 평행한 직사각형이므로, **같은 x좌표가 두 개씩, 같은 y좌표가 두 개씩** 나온다.

2.  세 점만 보면 x좌표 중 하나는 두 번, 하나는 한 번 나온다.
    **한 번만 나온 쪽**이 네 번째 점의 x좌표다. y좌표도 마찬가지다.

3.  개수는 `Counter` 로 세고, 값이 1인 키를 골랐다.

    ```py
    [k for k, v in x_dict.items() if v == 1][0]
    ```

4.  좌표를 계산으로 구하려 하면 어느 점이 어느 모서리인지 따져야 하는데,
    **개수를 세는 방식**은 그 구분이 필요 없다.

5.  XOR로 구하는 풀이도 있지만, 개수를 세는 쪽이 왜 그런지 바로 보인다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import Counter
ipt = stdin.readline

xy1 =  list(map(int, ipt().split()))
xy2 =  list(map(int, ipt().split()))
xy3 =  list(map(int, ipt().split()))

x_dict = dict(Counter([xy1[0], xy2[0], xy3[0]]))
y_dict = dict(Counter([xy1[1], xy2[1], xy3[1]]))

print([k for k, v in x_dict.items() if v == 1][0], [k for k, v in y_dict.items() if v == 1][0])
```

<br>

### 💾 느낀점

직사각형의 좌표를 계산하려다가, 같은 값이 짝으로 나온다는 성질을 쓰면 더 간단하다는 걸 알았다.
"한 번만 나온 값"이라는 조건 하나로 네 번째 점이 정해지는 것이 깔끔했다.
