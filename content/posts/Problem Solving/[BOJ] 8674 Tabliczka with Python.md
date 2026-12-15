---
author: ["Jxun-h"]
title: "[BOJ] 8674 Tabliczka with Python"
date: "2026-12-15 21:00:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/8674" target="_blank">BOJ 8674 Tabliczka</a>

<br>

### 💡 조건

1.  **a × b** 칸짜리 초콜릿을 **한 번의 직선 쪼개기**로 둘로 나눈다.

2.  두 조각의 칸 수 차이가 **가장 작아지도록** 할 때, 그 차이를 출력한다.

3.  a, b는 2^32 이하다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 3
```

#### 실행결과 1

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  가로나 세로 중 한 방향으로 쪼개면, 한쪽이 **짝수 줄**이면 정확히 반으로 나뉜다.

2.  그러면 차이는 0이다. 그래서 **a나 b 중 하나라도 짝수면 답은 0**이다.

3.  둘 다 홀수면 어느 방향으로 쪼개도 한 줄만큼 차이가 난다.
    그 차이는 **다른 방향의 길이**이므로, 작은 쪽을 고르면 된다.

    ```py
    if a % 2 != 0 and b % 2 != 0:
        print(min(a, b))
    else:
        print(0)
    ```

4.  수가 2^32까지 가지만 비교와 나머지뿐이라 문제없다.

5.  쪼개는 위치를 모두 따져 볼 필요 없이 **홀짝만** 보면 되는 문제다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
a, b = map(int, stdin.readline().split())

if a % 2 != 0 and b % 2 != 0:
    print(min(a, b))
else:
    print(0)
```

<br>

### 💾 느낀점

쪼개는 위치를 모두 생각해 보려다가, 홀짝 하나로 답이 갈린다는 걸 알고 나니 두 줄이었다.
둘 다 홀수일 때 왜 작은 쪽이 답인지 그림으로 확인하고 넘어갔다.
