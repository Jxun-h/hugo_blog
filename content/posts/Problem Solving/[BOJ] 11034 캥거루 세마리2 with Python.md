---
author: ["Jxun-h"]
title: "[BOJ] 11034 캥거루 세마리2 with Python"
date: "2026-12-08 16:32:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11034" target="_blank">BOJ 11034 캥거루 세마리2</a>

<br>

### 💡 조건

1.  수직선 위 서로 다른 좌표에 캥거루 세 마리가 있다.

2.  한 번 움직일 때 **바깥쪽 두 마리 중 한 마리**가
    나머지 두 마리 사이의 정수 좌표로 점프한다. 한 좌표에 두 마리가 있을 수는 없다.

3.  캥거루가 **최대 몇 번** 움직일 수 있는지 출력한다.

4.  입력은 여러 테스트 케이스로 이루어지고 0 < A < B < C < 100 이다.

5.  **그리디 알고리즘, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 3 5
3 5 9
```

#### 실행결과 1

```py
1
3
```

<br>

### ⌨️ 문제 풀이

1.  바깥 캥거루가 안으로 뛰어들면 **세 마리가 차지한 범위가 넓은 쪽 간격 안으로 줄어든다.**
    그 뒤의 움직임도 전부 그 안에서만 일어난다.

2.  한 번 움직일 때마다 사이의 빈 칸이 하나씩 줄어들므로,
    결국 **두 간격 중 넓은 쪽의 빈 칸 수**만큼 움직일 수 있다. 즉 `max(b-a, c-b) - 1` 이다.

    ```py
    if b-a >= c-b:
        print(b-a-1)

    elif b-a < c-b:
        print(c-b-1)
    ```

3.  테스트 케이스의 개수가 주어지지 않고 **EOF까지** 들어온다.
    그래서 `while 1` 로 계속 읽다가 입력이 끝나면 예외가 나는 것을 잡아 `break` 했다.

    ```py
    while 1:
        try:
            a, b, c = map(int, stdin.readline().rstrip().split())
            ...
        except:
            break
    ```

<br>

### 🖥 소스 코드

```py
from sys import stdin

while 1:
    try:
        a, b, c = map(int, stdin.readline().rstrip().split())

        if b-a >= c-b:
            print(b-a-1)

        elif b-a < c-b:
            print(c-b-1)

    except:
        break
```

<br>

### 💾 느낀점

식 하나로 끝나는 문제였지만, 왜 넓은 쪽 간격만 남는지 그림을 그려 보고서야 납득이 됐다.
입력 개수가 안 주어지는 형식도 간간이 나오니 익혀 둬야겠다.
