---
author: ["Jxun-h"]
title: "[BOJ] 10950 A+B - 3 with Python"
date: "2026-12-09 11:17:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10950" target="_blank">BOJ 10950 A+B - 3</a>

<br>

### 💡 조건

1.  테스트 케이스의 개수 T가 주어진다.

2.  각 줄에 주어지는 두 정수 A와 B에 대해 **A+B** 를 출력한다.

3.  0 < A, B < 10 이다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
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

1.  A+B 를 **T번 반복**하는 형태다.

2.  첫 줄에서 T를 읽어 반복 횟수로 쓴다.

    ```py
    for _ in range(int(stdin.readline())):
        print(sum(map(int, stdin.readline().split())))
    ```

3.  반복 변수를 쓰지 않으므로 `_` 로 두었다.

4.  줄마다 읽고 바로 출력하므로 결과를 모아 둘 필요가 없다.

5.  줄 수가 많아지는 문제라면 결과를 모았다가 한 번에 출력하는 쪽이 빠르지만, 여기서는 차이가 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for _ in range(int(stdin.readline())):
    print(sum(map(int, stdin.readline().split())))
```

<br>

### 💾 느낀점

A+B 에 반복이 하나 붙은 형태라, 테스트 케이스가 여러 개인 입력을 다루는 연습이 되는 문제였다.
첫 줄을 반복 횟수로 쓰는 패턴은 이후 거의 모든 문제에서 다시 나온다.
