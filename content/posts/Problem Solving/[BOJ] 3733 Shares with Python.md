---
author: ["Jxun-h"]
title: "[BOJ] 3733 Shares with Python"
date: "2026-12-15 20:36:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3733" target="_blank">BOJ 3733 Shares</a>

<br>

### 💡 조건

1.  **N명**과 **심사위원장 1명**이 주식 **S주**를 똑같이 나눠 갖는다.

2.  한 사람이 가질 수 있는 **최대 주식 수**를 출력한다. 남는 주식이 있어도 된다.

3.  입력은 파일 끝까지 여러 줄로 주어진다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 100
2 7
10 9
10 10
```

#### 실행결과 1

```py
50
2
0
0
```

<br>

### ⌨️ 문제 풀이

1.  나눠 갖는 사람은 N명이 아니라 **N + 1명**이다. 심사위원장이 포함된다.

2.  그래서 답은 `S // (N + 1)` 이다. 남는 것은 버린다.

    ```py
    print(m // (n + 1))
    ```

3.  입력 끝을 알려 주는 표시가 없으므로 **파일 끝까지 읽는다.**
    읽을 것이 없으면 예외가 나므로 그것으로 멈췄다.

    ```py
    try:
        n, m = map(int, stdin.readline().split())
    except:
        break
    ```

4.  `for line in sys.stdin:` 으로 돌면 예외 없이 같은 처리를 할 수 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

while 1:
    try:
        n, m = map(int, stdin.readline().split())
        print(m // (n + 1))
    except:
        break
```

<br>

### 💾 느낀점

"N명과 심사위원장"이라는 문장에서 1을 더해야 한다는 점만 놓치지 않으면 끝나는 문제였다.
입력 끝을 예외로 잡는 방식은 간단하지만, 다른 오류까지 삼킨다는 점은 늘 마음에 걸린다.
