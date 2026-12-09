---
author: ["Jxun-h"]
title: "[BOJ] 10599 페르시아의 왕들 with Python"
date: "2026-12-09 11:02:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10599" target="_blank">BOJ 10599 페르시아의 왕들</a>

<br>

### 💡 조건

1.  왕의 **출생 연도 범위 [a, b]** 와 **사망 연도 범위 [c, d]** 가 주어진다.

2.  x년에 태어나 y년에 죽었다면 `y - x` 살을 산 것이다.

3.  가능한 나이의 **최솟값과 최댓값**을 공백으로 구분해 출력한다.

4.  a, b, c, d가 모두 0이면 종료한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
100 110 180 185
-600 -575 -530 -530
-25 10 72 86
0 0 0 0
```

#### 실행결과 1

```py
70 85
45 70
62 111
```

<br>

### ⌨️ 문제 풀이

1.  나이를 가장 **작게** 만들려면 **늦게 태어나고 일찍 죽어야** 한다.
    즉 출생 범위의 최댓값과 사망 범위의 최솟값을 쓴다.

2.  반대로 가장 **크게** 만들려면 일찍 태어나고 늦게 죽어야 한다.

    ```py
    print(abs(max(h) - min(j)), end=' ')
    print(abs(min(h) - max(j)))
    ```

3.  입력 순서가 뒤바뀌어 들어와도 되도록 두 범위를 각각 정렬해 두었다.

    ```py
    h, j = sorted([a, b]), sorted([c, d])
    ```

4.  종료 조건은 네 값이 모두 0일 때다.
    줄 수가 정해져 있지 않으므로 `while` 로 계속 읽는다.

5.  연도에 음수(기원전)가 섞여 있어도 뺄셈은 그대로 성립한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

while 1:
    a, b, c, d = map(int, stdin.readline().rstrip().split())
    a, b, c, d = int(a), int(b), int(c), int(d)

    h, j = sorted([a, b]), sorted([c, d])

    if a == b == c == d == 0:
        break
    else:
        print(abs(max(h) - min(j)), end=' ')
        print(abs(min(h) - max(j)))
```

<br>

### 💾 느낀점

"최소와 최대"를 묻는 문제지만 탐색은 전혀 필요 없고, **어느 끝값을 고를지**만 정하면 끝났다.
기원전이 음수로 들어온다는 점 때문에 처음엔 복잡해 보였는데, 수직선 위에서 생각하니 그냥 뺄셈이었다.
