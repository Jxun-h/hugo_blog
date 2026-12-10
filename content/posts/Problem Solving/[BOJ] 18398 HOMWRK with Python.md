---
author: ["Jxun-h"]
title: "[BOJ] 18398 HOMWRK with Python"
date: "2026-12-10 10:05:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/18398" target="_blank">BOJ 18398 HOMWRK</a>

<br>

### 💡 조건

1.  첫 줄에 테스트 케이스의 수 T가 주어진다.

2.  각 테스트 케이스는 **문제의 개수 N**으로 시작하고, 이어서 N개의 줄에 두 정수 A와 B가 주어진다.

3.  각 줄마다 **A+B 와 A×B** 를 공백으로 구분해 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
2
20 30
40 60
```

#### 실행결과 1

```py
50 600
100 2400
```

<br>

### ⌨️ 문제 풀이

1.  입력이 **두 겹**으로 들어온다. 바깥은 테스트 케이스, 안쪽은 그 안의 문제 수다.

2.  그래서 반복문도 두 겹으로 두면 된다.

    ```py
    for _ in range(int(stdin.readline())):
        for i in range(int(stdin.readline())):
            a, b = map(int, stdin.readline().split())
            print(a + b, a * b)
    ```

3.  안쪽 반복의 횟수를 매번 새로 읽는다는 점이 중요하다. 테스트 케이스마다 문제 수가 다르기 때문이다.

4.  `print` 에 값을 두 개 넘기면 공백으로 구분해 찍어 주므로 형식을 따로 맞추지 않아도 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for _ in range(int(stdin.readline())):
    for i in range(int(stdin.readline())):
        a, b = map(int, stdin.readline().split())
        print(a + b, a * b)
```

<br>

### 💾 느낀점

계산보다 입력 구조를 읽는 것이 중요한 문제였다.
테스트 케이스 안에 다시 개수가 들어 있는 형태는 반복문 두 겹으로 그대로 옮기면 된다.
