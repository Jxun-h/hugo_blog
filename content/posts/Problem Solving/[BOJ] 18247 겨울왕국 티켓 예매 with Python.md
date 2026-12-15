---
author: ["Jxun-h"]
title: "[BOJ] 18247 겨울왕국 티켓 예매 with Python"
date: "2026-12-15 20:10:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/18247" target="_blank">BOJ 18247 겨울왕국 티켓 예매</a>

<br>

### 💡 조건

1.  좌석은 **세로 N칸, 가로 M칸**이고, A열 첫 자리부터 1번으로 시작해 **오른쪽으로** 번호가 매겨진다.

2.  한 열이 끝나면 다음 열의 첫 자리로 이어진다.

3.  **L열의 네 번째 자리(L4)** 의 번호를 출력한다.

4.  그런 자리가 없으면 **-1** 을 출력한다.

5.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
13 4
```

#### 실행결과 1

```py
48
```

#### 예제 2

```py
2
13 5
10 9
```

#### 실행결과 2

```py
59
-1
```

<br>

### ⌨️ 문제 풀이

1.  L은 알파벳 **12번째** 열이므로, 앞에 **11개 열**이 지나간다.

2.  한 열에 M개가 있으므로 L4의 번호는 **11 × M + 4** 다.

3.  그런 자리가 있으려면 **N이 12 이상, M이 4 이상**이어야 한다.

    ```py
    if n < 12 or m < 4:
        print(-1)
    ```

4.  제출한 코드는 좌석표를 **실제로 만들어** `arr[11][3]` 을 꺼낸다.
    N과 M이 크면 그만큼 메모리를 쓰므로, 식으로 바로 구하는 쪽이 낫다.

5.  열과 자리 모두 1부터 세므로 인덱스로 바꿀 때 1씩 빼야 한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for step in range(int(stdin.readline().rstrip())):
    n, m = map(int, stdin.readline().rstrip().split())
    arr = []
    if n < 12 or m < 4:
        print(-1)
    else:
        for step1 in range(n):
            arr.append([x for x in range(m * step1 + 1, m * (step1 + 1) + 1)])
        print(arr[11][3])
```

<br>

### 💾 느낀점

좌석표를 만들지 않아도 번호를 바로 계산할 수 있는데, 표를 그려 확인하다 보니 그대로 코드가 됐다.
L이 12번째 글자라는 것만 확인하면 곱셈과 덧셈 하나로 끝나는 문제다.
