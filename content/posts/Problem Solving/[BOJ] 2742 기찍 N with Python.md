---
author: ["Jxun-h"]
title: "[BOJ] 2742 기찍 N with Python"
date: "2026-12-15 17:58:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2742" target="_blank">BOJ 2742 기찍 N</a>

<br>

### 💡 조건

1.  자연수 N이 주어진다.

2.  **N부터 1까지** 한 줄에 하나씩 출력한다.

3.  N은 100,000 이하이다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
```

#### 실행결과 1

```py
5
4
3
2
1
```

<br>

### ⌨️ 문제 풀이

1.  2741을 **거꾸로** 돌리면 된다.

2.  `range` 의 세 번째 인자에 -1을 주어 N부터 1까지 내려오게 했다.

    ```py
    for i in range(n, 0, -1):
        print(i)
    ```

3.  끝을 0으로 두어야 1이 포함된다. 1로 두면 1이 빠진다.

4.  `reversed(range(1, n+1))` 로 써도 같은 결과가 나온다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
for i in range(n, 0, -1):
    print(i)
```

<br>

### 💾 느낀점

역순 `range` 에서 끝 값을 0으로 둬야 1까지 나온다는 걸 자주 헷갈린다.
범위의 끝은 포함되지 않는다는 규칙만 기억하면 되는데도 매번 한 번 더 확인하게 된다.
