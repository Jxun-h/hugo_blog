---
author: ["Jxun-h"]
title: "[BOJ] 5648 역원소 정렬 with Python"
date: "2026-12-09 08:56:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5648" target="_blank">BOJ 5648 역원소 정렬</a>

<br>

### 💡 조건

1.  모든 원소가 양의 정수인 집합이 주어진다. 각 원소를 **거꾸로 뒤집은 뒤 오름차순으로** 정렬한다.

2.  뒤집었을 때 **앞에 오는 0은 생략**한다.

3.  첫 번째로 n이 주어지고 그 뒤로 원소가 이어진다.
    **한 줄에 여러 원소가 올 수도 있고** 여러 줄에 나뉘어 올 수도 있다.

4.  n은 10^6 이하, 각 정수는 10^12 이하이다.

5.  **정렬, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10 5 2233
1601 90100 13009 802
50000000
301 7654321
210
```

#### 실행결과 1

```py
5
5
12
103
109
208
1061
3322
90031
1234567
```

<br>

### ⌨️ 문제 풀이

1.  뒤집는 것은 문자열로 바꿔 `[::-1]` 하면 되고,
    다시 `int` 로 바꾸면 **앞의 0이 저절로 사라진다.** `int('0031')` 이 31이 되는 것과 같다.

2.  까다로운 쪽은 오히려 **입력 형식**이다.
    줄바꿈이 자유로워서 "n개를 다 읽을 때까지" 세어 가며 읽어야 한다.

3.  코드는 첫 줄을 읽어 n과 **같은 줄에 따라온 값들**을 먼저 처리하고,
    남은 개수만큼 줄을 더 읽어 채운다.

    ```py
    while n != 0:
        data = list(map(int, stdin.readline().split()))
        for i in range(len(data)):
            answer.append(int(str(data[i])[::-1]))

        n -= len(data)
    ```

4.  읽는 방식이 **입력 형태에 기대고 있다.**
    첫 줄에 n만 오는 형태라면 값을 읽는 부분이 아예 실행되지 않는다.
    채점 데이터는 예제처럼 n과 값이 같은 줄에서 시작한다.

5.  마지막으로 정렬해 한 줄에 하나씩 출력한다. 100만 개 입력도 1.2초쯤에 끝났다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

data = list(map(int, stdin.readline().split()))
answer = []

if len(data) == 1:
    n = data[0]

else:
    n = data[0]
    n -= (len(data) - 1)

    for i in range(1, len(data)):
        answer.append(int(str(data[i])[::-1]))

    while n != 0:
        data = list(map(int, stdin.readline().split()))
        for i in range(len(data)):
            answer.append(int(str(data[i])[::-1]))

        n -= len(data)

for i in sorted(answer):
    print(i)
```

<br>

### 💾 느낀점

정렬 자체보다 **입력을 어떻게 읽을지**가 본체인 문제였다.
줄 단위가 아니라 개수 단위로 읽어야 하는 형식은 처음이라 한 번 정리해 둘 만했다.
