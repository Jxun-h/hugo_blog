---
author: ["Jxun-h"]
title: "[BOJ] 15780 멀티탭 충분하니？ with Python"
date: "2026-12-15 19:42:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15780" target="_blank">BOJ 15780 멀티탭 충분하니?</a>

<br>

### 💡 조건

1.  사람 **N명**이 각자 노트북 하나씩을 꽂아야 한다.

2.  멀티탭 **K개**의 구멍 수가 주어지는데, **연속한 두 구멍에 동시에 꽂을 수 없다.**

3.  모두 꽂을 수 있으면 `YES`, 아니면 `NO` 를 출력한다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 5
3 4 5 6 7
```

#### 실행결과 1

```py
YES
```

#### 예제 2

```py
6 2
3 4
```

#### 실행결과 2

```py
NO
```

<br>

### ⌨️ 문제 풀이

1.  구멍이 s개인 멀티탭에는 **한 칸씩 띄워** 꽂아야 하므로 최대 **올림(s / 2)** 개를 꽂을 수 있다.
    첫 칸부터 번갈아 쓰면 그만큼 들어간다.

    ```py
    cnt += math.ceil(step / 2)
    ```

2.  모든 멀티탭의 최대 개수를 더해 N과 비교한다.

3.  멀티탭끼리 연결하는 경우가 없다는 조건이 있어 **각 멀티탭을 독립적으로** 계산하면 된다.

4.  합이 N보다 작으면 모자라는 것이므로 `NO` 다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import math

n, k = map(int, stdin.readline().rstrip().split())
arr = list(map(int, stdin.readline().rstrip().split()))
cnt = 0

for step in arr:
    cnt += math.ceil(step / 2)

if n > cnt:
    print('NO')
else:
    print('YES')
```

<br>

### 💾 느낀점

"연속해서 꽂을 수 없다"는 조건이 곧 구멍 수의 절반 올림이라는 것을 그림으로 확인했다.
멀티탭을 서로 연결하지 않는다는 한 줄 덕분에 각각 따로 계산해 더하면 끝났다.
