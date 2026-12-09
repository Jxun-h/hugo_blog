---
author: ["Jxun-h"]
title: "[BOJ] 10814 나이순 정렬 with Python"
date: "2026-12-09 08:50:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10814" target="_blank">BOJ 10814 나이순 정렬</a>

<br>

### 💡 조건

1.  회원의 나이와 이름이 **가입한 순서대로** 주어진다.

2.  **나이가 증가하는 순**으로, 나이가 같으면 **먼저 가입한 사람이 앞**에 오도록 정렬한다.

3.  N은 100,000 이하, 나이는 1~200, 이름은 길이 100 이하의 알파벳 문자열이다.

4.  **정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
21 Junkyu
21 Dohyun
20 Sunyoung
```

#### 실행결과 1

```py
20 Sunyoung
21 Junkyu
21 Dohyun
```

<br>

### ⌨️ 문제 풀이

1.  두 번째 기준이 "입력 순서"라서 **입력 인덱스를 함께 저장**해 두었다.

    ```py
    arr.append((a, b, i))
    ...
    arr.sort(key=lambda x: (x[0], x[2]))
    ```

2.  사실 파이썬의 `sort` 는 **안정 정렬**이라 나이만 기준으로 정렬해도
    같은 나이끼리는 원래 순서가 그대로 유지된다. `key=lambda x: x[0]` 만으로도 통과한다.

3.  인덱스를 명시한 쪽은 그 성질에 기대지 않는다는 점에서 더 안전하다.
    안정 정렬이 아닌 언어로 옮길 때도 그대로 동작한다.

4.  10만 줄 입력도 0.2초 안쪽이었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = []
for i in range(int(stdin.readline())):
    a, b = stdin.readline().rstrip().split()
    a = int(a)

    arr.append((a, b, i))

arr.sort(key=lambda x: (x[0], x[2]))
for i in arr:
    print(i[0], i[1])
```

<br>

### 💾 느낀점

"안정 정렬이라 그냥 되는 것"과 "명시해서 되는 것"의 차이를 생각해 보게 한 문제였다.
언어의 성질에 기대는 코드는 옮길 때 깨지기 쉽다는 걸 염두에 두게 됐다.
