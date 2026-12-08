---
author: ["Jxun-h"]
title: "[BOJ] 16206 롤케이크 with Python"
date: "2026-12-08 19:40:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16206" target="_blank">BOJ 16206 롤케이크</a>

<br>

### 💡 조건

1.  길이가 A1 … AN인 롤케이크가 N개 있고, **최대 M번** 자를 수 있다.

2.  한 번 자르면 길이 x인 케이크가 y와 x-y 두 개로 나뉜다.

3.  **길이가 정확히 10인** 조각을 최대한 많이 만들었을 때의 개수를 출력한다.

4.  N, M, Ai는 모두 1,000 이하이다.

5.  **그리디 알고리즘, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 1
10 10 10
```

#### 실행결과 1

```py
3
```

#### 예제 2

```py
3 1
10 10 20
```

#### 실행결과 2

```py
4
```

#### 예제 3

```py
3 3
20 20 20
```

#### 실행결과 3

```py
6
```

#### 예제 4

```py
5 7
10 20 30 40 50
```

#### 실행결과 4

```py
11
```

<br>

### ⌨️ 문제 풀이

1.  길이가 **10의 배수인 케이크는 한 번을 아낀다.**
    길이 30이면 두 번만 잘라도 10짜리 세 개가 나온다. 마지막 조각은 공짜다.

2.  10으로 나누어떨어지지 않는 케이크는 자투리가 남으므로 10짜리 하나당 한 번씩 들어간다.

3.  그러니 **나머지가 0인 케이크부터** 자르는 것이 이득이다.
    값으로 정렬한 뒤 나머지로 한 번 더 정렬해서 그 순서를 만들었다.

    ```py
    arr.sort()
    arr.sort(key=lambda x: x % 10)
    ```

4.  10의 배수인 케이크는 `cake // 10 - 1` 번이 필요하고, 그렇지 않으면 `cake // 10` 번이 필요하다.
    남은 횟수가 모자라면 **남은 횟수만큼만** 조각을 만들고 멈춘다.

    ```py
    if m >= temp:
        answer += temp + 1
        m -= temp
    else:
        answer += m
        break
    ```

5.  길이가 10보다 작은 케이크는 아무리 잘라도 10을 못 만드니 건너뛴다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())
arr = list(map(int, stdin.readline().split()))
arr.sort()
arr.sort(key=lambda x: x % 10)
answer = 0

for cake in arr:
    if m > 0:
        if cake < 10:
            continue

        elif cake % 10 == 0:
            temp = cake // 10 - 1

            if temp == 0:
                answer += 1
            else:
                if m >= temp:
                    answer += temp + 1
                    m -= temp
                else:
                    answer += m
                    break
        else:
            temp = cake // 10
            if m >= temp:
                answer += temp
                m -= temp
            else:
                answer += m
                break

    else:
        break

print(answer)
```

<br>

### 💾 느낀점

"10의 배수는 한 번 덜 자른다"는 차이 하나로 정렬 기준이 정해지는 문제였다.
횟수가 모자랄 때 몇 조각이 나오는지를 따로 세어 두는 부분이 제일 헷갈렸다.
