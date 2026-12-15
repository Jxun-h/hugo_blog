---
author: ["Jxun-h"]
title: "[BOJ] 5522 카드 게임 with Python"
date: "2026-12-15 20:48:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5522" target="_blank">BOJ 5522 카드 게임</a>

<br>

### 💡 조건

1.  다섯 번의 게임 점수가 한 줄에 하나씩 주어진다.

2.  **총점**을 출력한다.

3.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
2
3
4
5
```

#### 실행결과 1

```py
15
```

#### 예제 2

```py
0
100
0
10
100
```

#### 실행결과 2

```py
210
```

<br>

### ⌨️ 문제 풀이

1.  다섯 줄을 읽어 더하면 된다.

    ```py
    for x in range(5):
        result += int(stdin.readline().rstrip())
    ```

2.  줄 수가 고정이라 `range(5)` 로 돌렸다.

3.  `sum(int(input()) for _ in range(5))` 로 한 줄에 쓸 수도 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
result = 0
for x in range(5):
    result += int(stdin.readline().rstrip())

print(result)
```

<br>

### 💾 느낀점

더하기만 하면 되는 문제라 입력을 읽는 방법만 정하면 끝났다.
줄 수가 고정된 입력은 반복 횟수를 상수로 두는 것이 가장 분명하다.
