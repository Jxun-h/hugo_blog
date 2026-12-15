---
author: ["Jxun-h"]
title: "[BOJ] 2231 분해합 with Python"
date: "2026-12-15 21:45:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2231" target="_blank">BOJ 2231 분해합</a>

<br>

### 💡 조건

1.  자연수 M의 **분해합**은 M에 M의 각 자릿수를 더한 값이다.

2.  N의 **가장 작은 생성자**(분해합이 N이 되는 수)를 출력한다.

3.  없으면 0을 출력한다. N은 1,000,000 이하다.

4.  **브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
216
```

#### 실행결과 1

```py
198
```

<br>

### ⌨️ 문제 풀이

1.  생성자는 N보다 클 수 없으므로 **1부터 N까지** 확인하면 된다.

2.  각 수의 분해합을 구해 N과 같은지 본다.

    ```py
    temp = sum(map(int, list(str(i)))) + i
    if n == temp:
        print(i)
        exit()
    ```

3.  작은 수부터 보므로 **처음 찾은 것이 가장 작은 생성자**다.

4.  끝까지 못 찾으면 0을 출력한다.

5.  N이 100만이라 한 번 훑어도 충분하다.
    범위를 더 줄이려면 자릿수 합이 최대 54 정도이므로 `N - 54` 부터 봐도 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())

for i in range(1, n + 1):
    temp = sum(map(int, list(str(i)))) + i
    if n == temp:
        print(i)
        exit()
print(0)
```

<br>

### 💾 느낀점

범위가 100만이라 그대로 훑어도 되는 문제였고, 작은 수부터 보면 최솟값 조건도 저절로 지켜진다.
시작점을 줄이는 최적화는 필요 없었지만, 자릿수 합의 상한을 계산해 두면 범위를 크게 줄일 수 있다.
