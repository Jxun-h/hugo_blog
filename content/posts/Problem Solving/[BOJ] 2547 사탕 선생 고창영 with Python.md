---
author: ["Jxun-h"]
title: "[BOJ] 2547 사탕 선생 고창영 with Python"
date: "2026-12-15 20:21:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2547" target="_blank">BOJ 2547 사탕 선생 고창영</a>

<br>

### 💡 조건

1.  학생 N명이 가져온 사탕의 개수가 주어진다.

2.  모두가 **같은 개수**를 갖도록 나눌 수 있는지 판정한다.

3.  가능하면 `YES`, 아니면 `NO` 를 출력한다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2

5
5
2
7
3
8

6
7
11
2
7
3
4
```

#### 실행결과 1

```py
YES
NO
```

<br>

### ⌨️ 문제 풀이

1.  똑같이 나누려면 **전체 합이 학생 수로 나누어떨어져야** 한다.

    ```py
    if sn % n == 0:
        print('YES')
    ```

2.  사탕을 쪼갤 수 없으므로 나머지가 생기면 불가능하다.

3.  누가 많이 가져왔는지는 상관없다. **합과 인원수만** 보면 된다.

4.  테스트 케이스마다 앞에 쓰이지 않는 줄이 하나 있어, 읽고 버린다.

    ```py
    stdin.readline().rstrip()
    ```

5.  입력에 쓰지 않는 값이 있어도 **읽어서 넘겨야** 다음 줄이 어긋나지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for test in range(int(stdin.readline().rstrip())):

    stdin.readline().rstrip()

    sn = 0
    n = int(stdin.readline().rstrip())
    for step in range(n):
        sn += int(stdin.readline().rstrip())

    if sn % n == 0:
        print('YES')
    else:
        print('NO')
```

<br>

### 💾 느낀점

합이 인원수로 나누어떨어지는지만 보면 되는 문제라 계산은 한 줄이었다.
쓰지 않는 입력 줄을 건너뛰는 처리를 빠뜨리면 전혀 다른 값을 읽게 되니 입력 형식을 먼저 확인했다.
