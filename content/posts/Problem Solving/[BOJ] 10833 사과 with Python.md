---
author: ["Jxun-h"]
title: "[BOJ] 10833 사과 with Python"
date: "2026-12-15 19:05:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10833" target="_blank">BOJ 10833 사과</a>

<br>

### 💡 조건

1.  학교마다 **학생 수와 사과 수**가 주어진다.

2.  사과를 학생들에게 똑같이 나눠 줄 때 **남는 사과의 합**을 출력한다.

3.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
24 52
13 22
5 53
23 10
7 70
```

#### 실행결과 1

```py
26
```

#### 예제 2

```py
3
10 20
5 5
1 13
```

#### 실행결과 2

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  학교마다 남는 사과는 **사과 수를 학생 수로 나눈 나머지**다.

    ```py
    result += (b % a)
    ```

2.  학교마다 구한 나머지를 모두 더해 한 번만 출력한다.

3.  사과가 학생 수보다 적으면 나머지가 사과 수 그대로가 되는데, 그것도 남는 사과가 맞다.

4.  학생 수는 1 이상이라 0으로 나눌 일이 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

result = 0
for step in range(int(stdin.readline().rstrip())):
    a, b = map(int, stdin.readline().rstrip().split())

    result += (b % a)

print(result)
```

<br>

### 💾 느낀점

나머지 연산 하나를 반복해서 더하는 문제라 풀이랄 것이 없었다.
입력 순서가 학생 수, 사과 수 순서라는 것만 확인하면 되는 문제였다.
