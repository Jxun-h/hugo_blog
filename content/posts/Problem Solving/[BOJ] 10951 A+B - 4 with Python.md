---
author: ["Jxun-h"]
title: "[BOJ] 10951 A+B - 4 with Python"
date: "2026-12-09 16:50:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10951" target="_blank">BOJ 10951 A+B - 4</a>

<br>

### 💡 조건

1.  입력이 **여러 개의 테스트 케이스**로 이루어져 있다.

2.  각 줄에 두 정수 A와 B가 주어진다. (0 < A, B < 10)

3.  **테스트 케이스의 개수가 주어지지 않는다.** 입력이 끝날 때까지 읽는다.

4.  각 테스트 케이스마다 A+B 를 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 1
2 3
3 4
9 8
5 2
```

#### 실행결과 1

```py
2
5
7
17
7
```

<br>

### ⌨️ 문제 풀이

1.  줄 수를 모르므로 **입력이 끝나는 지점을 직접 알아내야** 한다.

2.  입력이 끝나면 `stdin.readline()` 이 빈 문자열을 돌려주고, 그것을 `map(int, ...)` 로 풀면 값이 모자라 예외가 난다.
    그 예외를 종료 신호로 썼다.

    ```py
    while 1:
        try:
            n, m = map(int, stdin.readline().split())
            print(n + m)
        except:
            break
    ```

3.  `while 1` 은 `while True` 와 같고, 빠져나오는 길은 `except` 쪽 `break` 하나뿐이다.

4.  `split()` 결과가 빈 리스트이면 두 변수에 나눠 담는 단계에서 걸리므로, 읽기와 언패킹을 같은 `try` 안에 두는 것이 중요하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

while 1:
    try:
        n, m = map(int, stdin.readline().split())
        print(n + m)
    except:
        break
```

<br>

### 💾 느낀점

입력의 끝을 예외로 잡는 방식은 처음 보면 어색하지만, 테스트 케이스 수가 없는 문제에서는 가장 짧은 길이었다.
다만 `except` 가 모든 예외를 삼키기 때문에 다른 실수까지 조용히 덮어 버릴 수 있다는 점은 기억해 둬야 할 것 같다.
