---
author: ["Jxun-h"]
title: "[BOJ] 22864 피로도 with Python"
date: "2026-12-08 19:57:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/22864" target="_blank">BOJ 22864 피로도</a>

<br>

### 💡 조건

1.  한 시간 일하면 피로도가 **A만큼 쌓이고** 일을 **B만큼** 처리한다.

2.  한 시간 쉬면 피로도가 **C만큼 줄어든다.** 음수가 되면 0으로 바뀌고, 처리한 일은 없다.

3.  피로도가 **M을 넘으면 안 된다.** 하루는 24시간이고 처음 피로도는 0이다.

4.  하루에 처리할 수 있는 일의 최댓값을 출력한다.

5.  **그리디 알고리즘, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 3 2 10
```

#### 실행결과 1

```py
24
```

#### 예제 2

```py
10 5 1 10
```

#### 실행결과 2

```py
15
```

#### 예제 3

```py
11 5 1 10
```

#### 실행결과 3

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  매 시간 **일할 수 있으면 일한다.** 지금 쉬고 나중에 일해도 처리량이 늘지 않기 때문이다.
    쉬는 것은 일할 수 없을 때의 선택지일 뿐이다.

2.  일한 뒤 피로도가 M을 넘게 되면(`stamina + a > m`) 그 시간은 쉰다.

    ```py
    if stamina + a > m:
        stamina = 0 if stamina - c < 0 else stamina - c
        continue
    else:
        stamina += a
        ans += b
    ```

3.  쉴 때 피로도가 음수로 내려가지 않도록 0으로 막는다.

4.  24번만 돌면 끝난다. A가 M보다 크면 한 번도 일하지 못해 0이 출력된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a, b, c, m = map(int, stdin.readline().split())
stamina = 0
ans = 0

for i in range(24):
    if stamina + a > m:
        stamina = 0 if stamina - c < 0 else stamina - c
        continue
    else:
        stamina += a
        ans += b

print(ans)
```

<br>

### 💾 느낀점

선택이 두 가지뿐이고 한쪽이 항상 유리하니 반복문 하나로 끝나는 문제였다.
피로도를 0에서 막는 조건을 빠뜨리면 쉬는 동안 음수가 쌓여 엉뚱한 답이 나온다.
