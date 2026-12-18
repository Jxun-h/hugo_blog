---
author: ["Jxun-h"]
title: "[BOJ] 24083 短針 (Hour Hand) with Python"
date: "2026-12-18 10:28:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/24083" target="_blank">BOJ 24083 短針 (Hour Hand)</a>

<br>

### 💡 조건

1.  1부터 12까지 눈금이 있는 아날로그 시계의 짧은 바늘이 현재 **A**를 가리키고 있다. (1 ≤ A ≤ 12)

2.  정확히 **B시간** (1 ≤ B ≤ 100)이 지났을 때 짧은 바늘이 가리키는 눈금을 출력한다.

3.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
9
5
```

#### 실행결과 1

```py
2
```

#### 예제 2

```py
4
20
```

#### 실행결과 2

```py
12
```

<br>

### ⌨️ 문제 풀이

1.  두 줄로 들어오는 `A` 와 `B` 를 더해 `12` 로 나눈 나머지 `time` 을 구한다.

    ```py
    time = (int(input()) + int(input())) % 12
    ```

2.  나머지가 `1~11` 이면 그대로 시각이 되지만, 12의 배수일 때는 나머지가 `0` 이므로 `12` 로 바꿔 출력한다.

    ```py
    if time:
        print(time)
    else:
        print(12)
    ```

<br>

### 🖥 소스 코드

```py
time = (int(input()) + int(input())) % 12
if time:
    print(time)
else:
    print(12)
```

<br>

### 💾 느낀점

시계 눈금은 0이 아니라 12부터 시작해서 나머지가 0인 경우만 12로 처리하는 점이 핵심이었다.
조건문으로 `time` 이 0일 때를 분기해 바로 해결했다.
