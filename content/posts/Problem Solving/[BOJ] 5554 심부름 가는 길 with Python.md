---
author: ["Jxun-h"]
title: "[BOJ] 5554 심부름 가는 길 with Python"
date: "2026-12-15 18:33:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5554" target="_blank">BOJ 5554 심부름 가는 길</a>

<br>

### 💡 조건

1.  네 구간의 이동 시간이 **초 단위**로 한 줄에 하나씩 주어진다.

2.  총 이동 시간을 **몇 분 몇 초**인지 두 줄로 나눠 출력한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
31
34
7
151
```

#### 실행결과 1

```py
3
43
```

#### 예제 2

```py
316
430
643
1253
```

#### 실행결과 2

```py
44
2
```

#### 예제 3

```py
5
10
15
30
```

#### 실행결과 3

```py
1
0
```

<br>

### ⌨️ 문제 풀이

1.  네 값을 모두 더해 총 초를 구한다.

2.  분은 60으로 나눈 몫, 초는 나머지다.

    ```py
    print(time // 60)
    print(time % 60)
    ```

3.  분과 초를 각각 다른 줄에 출력해야 한다. 한 줄에 같이 찍으면 틀린다.

4.  총합이 60보다 작으면 분이 0으로 나온다. 따로 처리할 필요가 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

time = 0

for x in range(4):
    time += int(stdin.readline().rstrip())

print(time // 60)
print(time % 60)
```

<br>

### 💾 느낀점

몫과 나머지로 단위를 바꾸는 가장 기본적인 문제라 계산은 바로 나왔다.
출력이 두 줄이라는 형식 조건만 확인하면 되는 문제였다.
