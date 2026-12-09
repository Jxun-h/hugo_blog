---
author: ["Jxun-h"]
title: "[BOJ] 10953 A+B - 6 with Python"
date: "2026-12-09 10:30:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10953" target="_blank">BOJ 10953 A+B - 6</a>

<br>

### 💡 조건

1.  두 정수 A와 B를 입력받아 **A+B** 를 출력한다.

2.  A와 B는 **콤마(`,`)로 구분**되어 한 줄에 주어진다.

3.  테스트 케이스의 개수 T가 첫 줄에 주어지고, 0 < A, B < 10 이다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
1,1
2,3
3,4
9,8
5,2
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

1.  보통의 A+B 문제와 다른 점은 **구분자가 공백이 아니라 콤마**라는 것뿐이다.

2.  `split()` 에 구분자를 넘기면 그대로 해결된다.
    인자가 없을 때만 공백 기준이고, 넘기면 그 문자로 자른다.

    ```py
    data = list(map(int, stdin.readline().split(',')))
    ```

3.  자른 조각을 `map` 으로 한꺼번에 정수로 바꾼다.

4.  두 수를 각각 변수에 받지 않고 **리스트째 `sum`** 에 넘겼다.
    개수가 늘어나도 그대로 동작한다.

    ```py
    print(sum(data))
    ```

5.  `split(',')` 이 개행까지 포함한 조각을 돌려주지만, `int()` 가 양 끝 공백과 개행을 무시해서 `rstrip()` 없이도 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for _ in range(int(stdin.readline())):
    data = list(map(int, stdin.readline().split(',')))
    print(sum(data))
```

<br>

### 💾 느낀점

구분자 하나만 바뀐 문제라 `split` 의 인자를 기억하고 있는지를 묻는 셈이었다.
두 수를 따로 받는 대신 `sum` 으로 넘긴 덕분에 코드가 두 줄로 끝났다.
