---
author: ["Jxun-h"]
title: "[BOJ] 3507 Automated Telephone Exchange with Python"
date: "2026-12-15 20:30:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3507" target="_blank">BOJ 3507 Automated Telephone Exchange</a>

<br>

### 💡 조건

1.  전화번호는 **XXX-XX-XX** 형식이고, 앞 세 자리 **n**이 주어진다.

2.  `XXX - XX - XX` 를 계산한 값이 **0이 되는** 번호가 몇 개인지 센다.

3.  n은 100 이상 999 이하다.

4.  **수학, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
196
```

#### 실행결과 1

```py
3
```

#### 예제 2

```py
239
```

#### 실행결과 2

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  뒤의 두 묶음을 각각 i, j라 하면 **n - i - j = 0**, 즉 `i + j = n` 인 경우를 세면 된다.

2.  i와 j가 두 자리씩이므로 각각 99 이하다. 모두 대입해 보면 된다.

    ```py
    for i in range(1, 100):
        for j in range(1, 100):
            if n - i - j == 0:
                ans += 1
            if n - i - j < 0:
                break
    ```

3.  합이 n을 넘어가면 더 볼 필요가 없으므로 안쪽 반복을 끊는다.

4.  경우가 1만 가지도 안 되므로 전부 확인해도 금방 끝난다.

5.  i가 정해지면 j는 `n - i` 로 정해지므로, **j가 0부터 99 사이인지만** 확인해도 된다.
    그러면 반복이 한 겹으로 줄어든다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
ans = 0
for i in range(1, 100):
    for j in range(1, 100):
        if n - i - j == 0:
            ans += 1
        if n - i - j < 0:
            break
print(ans)
```

<br>

### 💾 느낀점

두 자리 수의 범위가 좁아 전부 대입해도 되는 문제였다.
한쪽을 정하면 다른 쪽이 따라 정해지는 구조라, 반복을 한 겹으로 줄일 수 있다는 점도 보였다.
