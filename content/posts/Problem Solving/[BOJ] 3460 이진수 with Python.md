---
author: ["Jxun-h"]
title: "[BOJ] 3460 이진수 with Python"
date: "2026-12-15 18:18:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "비트마스킹", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3460" target="_blank">BOJ 3460 이진수</a>

<br>

### 💡 조건

1.  양의 정수 n을 **이진수로 나타냈을 때 1이 있는 위치**를 모두 출력한다.

2.  최하위 비트의 위치가 **0** 이고, 위치가 낮은 것부터 출력한다.

3.  테스트 케이스는 10개 이하, n은 100만 이하다.

4.  **구현, 비트마스킹 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
13
```

#### 실행결과 1

```py
0 2 3 
```

<br>

### ⌨️ 문제 풀이

1.  `bin()` 으로 이진수 문자열을 얻는다. 앞의 `0b` 두 글자는 잘라 낸다.

2.  문자열은 **높은 자리부터** 적혀 있으므로 뒤집으면 인덱스가 곧 비트 위치가 된다.

    ```py
    n = list(reversed(bin(int(...))[2:]))
    ```

3.  뒤집은 리스트에서 `'1'` 인 자리를 앞에서부터 찾아 위치를 출력했다.
    같은 자리를 다시 찾지 않도록 출력한 자리는 `False` 로 바꿔 두었다.

    ```py
    chk = n.index(x)
    print(chk, end=' ')
    n[chk] = False
    ```

4.  `enumerate` 로 돌면서 값이 `'1'` 인 인덱스를 찍으면 같은 일을 더 곧장 할 수 있다.

5.  비트 연산(`n & 1` 과 `n >>= 1`)으로도 풀 수 있지만, 문자열로 바꾸면 자리 번호가 바로 보인다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

t = int(stdin.readline().rstrip())

for step in range(t):
    n = list(reversed(bin(int(stdin.readline().rstrip()))[2:]))

    for x in n:
        if x == '1':
            chk = n.index(x)
            print(chk, end=' ')
            n[chk] = False
```

<br>

### 💾 느낀점

이진수를 문자열로 바꾸면 비트 위치가 인덱스가 된다는 점이 편했다.
출력한 자리를 바꿔 두는 방식은 동작하지만, 인덱스를 직접 세는 쪽이 의도가 더 분명해 보인다.
