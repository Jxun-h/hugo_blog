---
author: ["Jxun-h"]
title: "[BOJ] 1100 하얀 칸 with Python"
date: "2026-12-09 09:06:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1100" target="_blank">BOJ 1100 하얀 칸</a>

<br>

### 💡 조건

1.  체스판은 8×8이고 검정 칸과 하얀 칸이 번갈아 칠해져 있다. **가장 왼쪽 위 (0,0)은 하얀색**이다.

2.  `.` 은 빈 칸, `F` 는 말이 있는 칸이다.

3.  **하얀 칸 위에 있는 말의 개수**를 출력한다.

4.  **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
.F.F...F
F...F.F.
...F.F.F
F.F...F.
.F...F..
F...F.F.
.F.F.F.F
..FF..F.
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
........
........
........
........
........
........
........
........
```

#### 실행결과 2

```py
0
```

#### 예제 3

```py
FFFFFFFF
FFFFFFFF
FFFFFFFF
FFFFFFFF
FFFFFFFF
FFFFFFFF
FFFFFFFF
FFFFFFFF
```

#### 실행결과 3

```py
32
```

#### 예제 4

```py
........
..F.....
.....F..
.....F..
........
........
.......F
.F......
```

#### 실행결과 4

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  (0,0)이 하얀색이고 번갈아 칠해지므로, **행 + 열이 짝수인 칸이 하얀 칸**이다.

2.  코드는 그 규칙을 행별로 나눠 적었다.
    짝수 행에서는 0, 2, 4, 6열을, 홀수 행에서는 1, 3, 5, 7열을 본다.

    ```py
    if i % 2 == 0:
        for j in range(0, 8, 2):
            if data[j] == 'F':
                cnt += 1
    else:
        for j in range(1, 8, 2):
            ...
    ```

3.  `(i + j) % 2 == 0` 하나로 묶어도 같다. 어느 쪽이든 하얀 칸의 정의를 그대로 옮긴 것이다.

4.  크기가 8×8로 고정이라 성능은 생각할 필요가 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = []
cnt = 0
for i in range(8):
    data = list(stdin.readline().rstrip())
    if i % 2 == 0:
        for j in range(0, 8, 2):
            if data[j] == 'F':
                cnt += 1
    else:
        for j in range(1, 8, 2):
            if data[j] == 'F':
                cnt+=1
print(cnt)
```

<br>

### 💾 느낀점

"(0,0)이 하얀색"이라는 한 줄이 좌표의 짝홀 규칙을 정해 주는 문제였다.
체스판 문제에서 반복해 쓰이는 성질이라 외워 둘 만하다.
