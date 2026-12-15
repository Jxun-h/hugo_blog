---
author: ["Jxun-h"]
title: "[BOJ] 2920 음계 with Python"
date: "2026-12-15 18:05:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2920" target="_blank">BOJ 2920 음계</a>

<br>

### 💡 조건

1.  다장조의 8개 음을 1부터 8까지의 숫자로 바꿔 **연주 순서**가 주어진다.

2.  1부터 8까지 차례대로면 **ascending**, 8부터 1까지면 **descending**,
    둘 다 아니면 **mixed** 를 출력한다.

3.  1부터 8까지의 숫자가 한 번씩 등장한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 2 3 4 5 6 7 8
```

#### 실행결과 1

```py
ascending
```

#### 예제 2

```py
8 7 6 5 4 3 2 1
```

#### 실행결과 2

```py
descending
```

#### 예제 3

```py
8 1 7 2 6 3 5 4
```

#### 실행결과 3

```py
mixed
```

<br>

### ⌨️ 문제 풀이

1.  숫자가 한 번씩만 나오므로, 비교 대상은 **오름차순 하나와 내림차순 하나**뿐이다.

2.  기준이 되는 리스트를 만들어 두고 **리스트끼리 통째로 비교**했다.

    ```py
    s = list(range(1, 9))
    if arr == s:
        print('ascending')
    elif arr == s[::-1]:
        print('descending')
    ```

3.  파이썬은 리스트를 `==` 로 비교하면 원소를 순서대로 모두 비교해 준다.
    반복문을 돌며 하나씩 볼 필요가 없다.

4.  내림차순은 기준 리스트를 뒤집은 `s[::-1]` 로 만들었다.

5.  둘 다 아니면 `mixed` 다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

s = list(range(1, 9))
arr = list(map(int, stdin.readline().split()))
if arr == s:
    print('ascending')
elif arr == s[::-1]:
    print('descending')
else:
    print('mixed')
```

<br>

### 💾 느낀점

정렬 여부를 확인할 때 원소를 하나씩 비교하는 코드를 쓰기 쉬운데, 리스트 비교로 한 줄이면 된다.
뒤집은 리스트를 만드는 것도 슬라이싱 한 번이라 조건이 두 줄로 끝났다.
