---
author: ["Jxun-h"]
title: "[BOJ] 12919 A와 B 2 with Python"
date: "2026-12-09 10:35:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백트래킹", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/12919" target="_blank">BOJ 12919 A와 B 2</a>

<br>

### 💡 조건

1.  문자열 S에 두 가지 연산만 쓸 수 있다.
    **뒤에 A를 붙이기**, 또는 **뒤에 B를 붙이고 문자열을 뒤집기**.

2.  S를 T로 만들 수 있으면 1, 없으면 0을 출력한다.

3.  S의 길이는 1 이상 49 이하, T의 길이는 2 이상 50 이하이고 S가 더 짧다.

4.  **문자열, 백트래킹 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
A
BABA
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
BAAAAABAA
BAABAAAAAB
```

#### 실행결과 2

```py
1
```

#### 예제 3

```py
A
ABBA
```

#### 실행결과 3

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  S에서 출발해 늘려 가면 매 단계 갈래가 둘이라 경우가 너무 많아진다.
    그래서 **T에서 거꾸로 줄여 가며** S에 닿는지 본다.

2.  연산을 뒤집어 보면 할 수 있는 일이 정해져 있다.
    **마지막 글자가 `A` 면 그걸 떼고**, **첫 글자가 `B` 면 뒤집고 마지막을 뗀다.**

    ```py
    if string[0] == 'B':
        string = string[::-1]
        string.pop()
        dfs(string)
    ```

3.  두 경우가 동시에 가능할 수 있으므로 **둘 다 시도**한다.
    그래서 재귀로 들어갔다 나오면 **원래 모양으로 되돌려** 놓는다.

    ```py
    string.append('B')
    string = string[::-1]
    ```

4.  길이가 S와 같아지면 더 줄일 수 없으므로, 그때 S와 같은지 비교한다.
    같으면 1을 출력하고 바로 끝낸다.

    ```py
    if len(string) == len(s):
        if string == s:
            print(1)
            exit(0)
    ```

5.  길이가 한 번에 1씩 줄고 T의 길이가 50 이하라, 갈래가 둘이어도 끝까지 탐색할 수 있다.

6.  재귀가 모두 끝났는데 멈추지 않았다면 만들 수 없는 것이므로 0을 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def dfs(string):
    if len(string) == len(s):
        if string == s:
            print(1)
            exit(0)
        return

    if string[0] == 'B':
        string = string[::-1]
        string.pop()
        dfs(string)
        # 백트랙킹을 위한 초기화.
        string.append('B')
        string = string[::-1]

    if string[-1] == 'A':
        string.pop()
        dfs(string)
        # 백트랙킹을 위한 초기화.
        string.append('A')


s, t = [list(stdin.readline().strip()) for _ in range(2)]
dfs(t)
print(0)
```

<br>

### 💾 느낀점

앞에서부터 만들어 가면 가지가 폭발하는데, **끝에서 거꾸로 되짚으면** 할 수 있는 수가 두 가지로 줄어든다는 게 이 문제의 핵심이었다.
되돌리는 코드를 빠뜨리면 다른 가지가 망가진 문자열을 받게 되어서, 백트래킹에서 복구가 왜 필요한지 분명하게 느꼈다.
