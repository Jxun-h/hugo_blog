---
author: ["Jxun-h"]
title: "[BOJ] 2290 LCD Test with Python"
date: "2026-12-09 09:46:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2290" target="_blank">BOJ 2290 LCD Test</a>

<br>

### 💡 조건

1.  크기 `s` 와 수 `n` 이 주어지면 `n` 을 **LCD 모양**으로 출력한다.

2.  각 숫자는 가로 `s+2`, 세로 `2s+3` 칸을 차지하고 가로획은 `-`, 세로획은 `|` 이며 길이는 `s` 다.

3.  나머지는 공백으로 채우고, **숫자 사이에는 공백이 한 칸** 들어간다.

4.  1 ≤ s ≤ 10, 0 ≤ n ≤ 9,999,999,999 이다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 1234567890
```

#### 실행결과 1

```py
--   --        --   --   --   --   --   --  
   |    |    | |  | |    |       | |  | |  | |  | 
   |    |    | |  | |    |       | |  | |  | |  | 
      --   --   --   --   --        --   --       
   | |       |    |    | |  |    | |  |    | |  | 
   | |       |    |    | |  |    | |  |    | |  | 
      --   --        --   --        --   --   --
```

<br>

### ⌨️ 문제 풀이

1.  숫자 하나는 **일곱 개의 획**(위·좌상·우상·가운데·좌하·우하·아래)으로 이루어진다.
    그래서 획마다 함수를 하나씩 만들고, 숫자별로 어떤 획을 켤지만 정하면 된다.

2.  `init()` 이 `(2s+3) × (s+2)` 짜리 공백 격자를 만든다.
    좌우 한 칸씩이 세로획 자리이므로 가로가 `s+2` 다.

    ```py
    num = [[' '] * (s + 2) for _ in range(2 * s + 3)]
    ```

3.  `top`·`lt`·`rt`·`md`·`bl`·`br`·`bt` 가 각각 자기 자리에 `-` 나 `|` 를 채운다.
    가운데 가로획은 `s+1` 행이고, 아래쪽 세로획은 `s+2` 행부터 시작한다.

4.  `draw()` 는 숫자마다 켜야 할 획을 그대로 적어 둔 분기다.
    예를 들어 위쪽 가로획은 1과 4를 뺀 나머지에서 켜진다.

    ```py
    if c in [0, 2, 3, 5, 6, 7, 8, 9]:
        top(num)
    ```

5.  각 자리 숫자의 격자를 만들어 `arr` 에 모은 뒤, **같은 행끼리 이어 붙인다.**
    이어 붙일 때마다 공백 한 칸을 넣어 숫자 사이를 띄운다.

    ```py
    for idx in range(len(arr)):
        ans[i] += arr[idx][i]
        ans[i].append(' ')
    ```

6.  마지막으로 행마다 `join` 해서 한 줄씩 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

s, n = map(int, stdin.readline().split())

m = '-'
l = '|'


def init():
    num = [[' '] * (s + 2) for _ in range(2 * s + 3)]
    return num


def top(num):
    for i in range(1, s + 1):
        num[0][i] = m


def lt(num):
    for i in range(1, s + 1):
        num[i][0] = l


def rt(num):
    for i in range(1, s + 1):
        num[i][-1] = l


def md(num):
    for i in range(1, s + 1):
        num[s + 1][i] = m


def bl(num):
    for i in range(s + 2, 2 * s + 2):
        num[i][0] = l


def br(num):
    for i in range(s + 2, 2 * s + 2):
        num[i][-1] = l


def bt(num):
    for i in range(1, s + 1):
        num[2 * s + 2][i] = m


def draw(c, num):
    if c in [0, 2, 3, 5, 6, 7, 8, 9]:
        top(num)
    if c in [0, 4, 5, 6, 8, 9]:
        lt(num)
    if c in [0, 1, 2, 3, 4, 7, 8, 9]:
        rt(num)
    if c in [2, 3, 4, 5, 6, 8, 9]:
        md(num)
    if c in [0, 2, 6, 8]:
        bl(num)
    if c in [0, 1, 3, 4, 5, 6, 7, 8, 9]:
        br(num)
    if c in [0, 2, 3, 5, 6, 8, 9]:
        bt(num)


n = str(n)
arr = []

for c in n:
    num = init()
    draw(int(c), num)
    arr.append(num)

ans = [[] for _ in range(2 * s + 3)]

for i in range(0, 2 * s + 3):
    for idx in range(len(arr)):
        ans[i] += arr[idx][i]
        ans[i].append(' ')

for c_arr in ans:
    print(''.join(c_arr))
```

<br>

### 💾 느낀점

획을 함수로 쪼개 놓으니 숫자별 분기가 "어떤 획을 켜는가"만 적는 표처럼 돼서 보기 편했다.
좌표를 `s` 로 일반화하는 부분이 제일 헷갈렸는데, 가운데 줄이 `s+1` 이라는 것만 잡으니 나머지는 따라왔다.
