---
author: ["Jxun-h"]
title: "[BOJ] 2577 숫자의 개수 with Python"
date: "2026-12-15 17:52:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2577" target="_blank">BOJ 2577 숫자의 개수</a>

<br>

### 💡 조건

1.  세 자연수 A, B, C가 한 줄에 하나씩 주어진다.

2.  **A × B × C** 의 결과에 0부터 9까지 각 숫자가 몇 번 쓰였는지 구한다.

3.  0의 개수부터 9의 개수까지 **한 줄에 하나씩** 출력한다.

4.  A, B, C는 100 이상 1,000 미만이다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
150
266
427
```

#### 실행결과 1

```py
3
1
0
2
0
0
0
2
0
0
```

<br>

### ⌨️ 문제 풀이

1.  곱한 결과를 **문자열로 바꾸면** 자릿수를 한 글자씩 꺼낼 수 있다.

2.  개수를 담을 리스트를 0으로 채워 두고, 글자를 숫자로 바꿔 그 자리의 값을 1씩 올린다.

    ```py
    ans = [0 for i in range(10)]
    for i in str(res):
        ans[int(i)] += 1
    ```

3.  인덱스가 곧 숫자라서 따로 대응표를 만들 필요가 없다.

4.  출력은 한 줄에 하나씩이므로 `sep` 에 줄바꿈을 줘서 한 번에 찍었다.

    ```py
    print(*ans, sep='\n')
    ```

5.  `Counter` 를 써도 되지만, 한 번도 안 나온 숫자를 0으로 출력해야 해서
    0으로 채운 리스트가 더 편했다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

res = 1
for i in range(3):
    res *= int(stdin.readline())

ans = [0 for i in range(10)]
for i in str(res):
    ans[int(i)] += 1

print(*ans, sep='\n')
```

<br>

### 💾 느낀점

문자열로 바꿔 자릿수를 세는 방법은 수를 10으로 나누며 세는 것보다 손이 덜 간다.
한 번도 안 나온 숫자까지 출력해야 하는 조건 때문에 리스트를 미리 채워 두는 쪽을 골랐다.
