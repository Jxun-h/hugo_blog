---
author: ["Jxun-h"]
title: "[BOJ] 9085 더하기 with Python"
date: "2026-12-15 18:50:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9085" target="_blank">BOJ 9085 더하기</a>

<br>

### 💡 조건

1.  테스트 케이스마다 자연수의 **개수 N** 과 **N개의 자연수**가 주어진다.

2.  각 테스트 케이스의 **합**을 한 줄에 하나씩 출력한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
5
1 1 1 1 1
7
1 2 3 4 5 6 7
```

#### 실행결과 1

```py
5
28
```

<br>

### ⌨️ 문제 풀이

1.  개수를 알려 주지만 실제로는 **한 줄을 통째로 읽어 더하면** 되므로 쓰지 않아도 된다.

    ```py
    num = int(stdin.readline().rstrip())
    print(sum(list(map(int, stdin.readline().rstrip().split()))))
    ```

2.  다만 개수가 적힌 줄을 **읽어서 넘겨야** 다음 줄이 어긋나지 않는다.
    값을 쓰지 않더라도 읽는 것 자체는 필요하다.

3.  테스트 케이스 수만큼 이 과정을 반복한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for step in range(int(stdin.readline().rstrip())):
    num = int(stdin.readline().rstrip())
    print(sum(list(map(int, stdin.readline().rstrip().split()))))
```

<br>

### 💾 느낀점

쓰지 않는 값이라도 입력에 있으면 읽고 지나가야 한다는, 기본적이지만 자주 틀리는 부분이 있는 문제였다.
개수를 안 쓰고 `split()` 에 맡기는 쪽이 코드도 짧고 실수도 적다.
