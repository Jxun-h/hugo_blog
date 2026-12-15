---
author: ["Jxun-h"]
title: "[BOJ] 16394 홍익대학교 with Python"
date: "2026-12-15 19:47:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16394" target="_blank">BOJ 16394 홍익대학교</a>

<br>

### 💡 조건

1.  홍익대학교는 **1946년**에 개교했다.

2.  특정 연도가 주어지면 **개교 몇 주년**인지 출력한다.

3.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2018
```

#### 실행결과 1

```py
72
```

<br>

### ⌨️ 문제 풀이

1.  주어진 연도에서 개교 연도를 빼면 된다.

    ```py
    print(int(stdin.readline().rstrip()) - 1946)
    ```

2.  1946년이 0주년이 되는 기준이다. 1을 더하거나 빼지 않는다.

3.  뺄셈 한 줄이 전부다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
print(int(stdin.readline().rstrip()) - 1946)
```

<br>

### 💾 느낀점

상수 하나를 빼는 문제라 설명할 것이 거의 없었다.
기준 연도를 0주년으로 볼지 1주년으로 볼지만 예제로 확인하면 끝났다.
