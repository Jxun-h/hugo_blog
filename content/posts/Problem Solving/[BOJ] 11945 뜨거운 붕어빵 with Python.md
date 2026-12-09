---
author: ["Jxun-h"]
title: "[BOJ] 11945 뜨거운 붕어빵 with Python"
date: "2026-12-09 10:35:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11945" target="_blank">BOJ 11945 뜨거운 붕어빵</a>

<br>

### 💡 조건

1.  N행 M열의 붕어빵 모양이 `0` 과 `1` 로 주어진다.

2.  이 모양을 **좌우로 뒤집어** 출력한다.

3.  N과 M은 0 이상 10 이하다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 7
0010000
0111010
1111111
0111010
0010000
```

#### 실행결과 1

```py
0000100
0101110
1111111
0101110
0000100
```

<br>

### ⌨️ 문제 풀이

1.  좌우 반전은 **각 행의 글자 순서를 뒤집는 것**이다.
    행의 순서는 건드리지 않는다.

2.  행마다 슬라이싱으로 뒤집어 바로 출력한다.

    ```py
    print(stdin.readline().rstrip()[::-1])
    ```

3.  읽으면서 바로 출력하므로 모양을 따로 저장해 둘 필요가 없다.

4.  M은 각 행의 길이라 쓰지 않아도 되지만, N은 **몇 줄을 읽을지**를 정하므로 필요하다.

5.  `rstrip()` 을 먼저 걸어야 개행이 맨 앞으로 오는 일이 생기지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())

for _ in range(n):
    print(stdin.readline().rstrip()[::-1])
```

<br>

### 💾 느낀점

상하 반전이었다면 전부 읽어 두고 거꾸로 출력해야 했겠지만, 좌우 반전이라 한 줄씩 흘려보낼 수 있었다.
무엇을 뒤집느냐에 따라 입력을 모아 둘지 말지가 갈린다는 게 눈에 띄었다.
