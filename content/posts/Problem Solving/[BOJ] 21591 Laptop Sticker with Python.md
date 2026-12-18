---
author: ["Jxun-h"]
title: "[BOJ] 21591 Laptop Sticker with Python"
date: "2026-12-18 09:50:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/21591" target="_blank">BOJ 21591 Laptop Sticker</a>

<br>

### 💡 조건

1.  노트북의 가로·세로 **w_c, h_c**와 스티커의 가로·세로 **w_s, h_s**가 주어진다.

2.  스티커를 회전시키지 않고 네 변 모두에 **최소 1cm 여유**를 두고 붙일 수 있으면 `1`, 없으면 `0` 을 출력한다.

3.  **수학, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
30 30 27 27
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
35 30 25 29
```

#### 실행결과 2

```py
0
```

#### 예제 3

```py
30 35 30 35
```

#### 실행결과 3

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  노트북과 스티커의 크기를 `w1, h1, w2, h2` 로 입력받는다.

2.  좌우 양쪽에 각각 1cm씩 여유가 있어야 하므로 가로 차이는 2 이상(`w1 - w2 >= 2`), 상하 양쪽도 마찬가지로 세로 차이가 2 이상(`h1 - h2 >= 2`)이어야 한다.

    ```py
    print(1 if (w1-w2) >= 2 and (h1-h2) >=2 else 0)
    ```

3.  두 조건을 모두 만족하면 `1`, 아니면 `0` 을 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

w1, h1, w2, h2 = map(int, stdin.readline().split())

print(1 if (w1-w2) >= 2 and (h1-h2) >=2 else 0)
```

<br>

### 💾 느낀점

한쪽이 아니라 사방에 1cm씩 여유가 필요해서 가로와 세로 모두 2cm 이상 차이 나야 한다는 점이 핵심이었다.
회전 불가 조건 덕분에 가로·세로를 뒤바꿔 볼 필요 없이 그대로 비교하면 끝났다.
