---
author: ["Jxun-h"]
title: "[BOJ] 2562 최댓값 with Python"
date: "2026-12-15 17:50:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2562" target="_blank">BOJ 2562 최댓값</a>

<br>

### 💡 조건

1.  서로 다른 자연수 **9개**가 한 줄에 하나씩 주어진다.

2.  이들 중 **최댓값**과 그 값이 **몇 번째 수**인지를 차례로 출력한다.

3.  주어지는 자연수는 100보다 작다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
29
38
12
57
74
40
85
61
```

#### 실행결과 1

```py
85
8
```

<br>

### ⌨️ 문제 풀이

1.  값과 위치를 **같이** 들고 다녀야 하므로 변수 두 개를 둔다.

2.  읽으면서 지금까지의 최댓값보다 크면 값과 번호를 함께 갱신한다.

    ```py
    if n > h:
        idx = i + 1
        h = n
    ```

3.  번호는 1부터 세므로 `i + 1` 을 넣었다.

4.  리스트에 모두 담아 두고 `max` 와 `index` 를 써도 되지만,
    읽으면서 바로 비교하면 **입력을 한 번만 훑고** 끝난다.

5.  서로 다른 수라는 조건이 있어 최댓값이 하나뿐이고, 동점 처리를 고민할 필요가 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

idx, h = 0, 0
for i in range(9):
    n = int(stdin.readline())
    if n > h:
        idx = i + 1
        h = n
print(h)
print(idx)
```

<br>

### 💾 느낀점

최댓값만 구하는 것과 달리 위치까지 필요하면 변수를 짝으로 갱신해야 한다.
리스트에 담지 않고 읽는 자리에서 처리하는 방식이 이런 문제에서는 더 간결했다.
