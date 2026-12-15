---
author: ["Jxun-h"]
title: "[BOJ] 4948 베르트랑 공준 with Python"
date: "2026-12-15 20:43:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "소수 판정", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4948" target="_blank">BOJ 4948 베르트랑 공준</a>

<br>

### 💡 조건

1.  자연수 n이 주어질 때 **n보다 크고 2n보다 작거나 같은 소수의 개수**를 출력한다.

2.  베르트랑 공준에 따라 그런 소수가 **적어도 하나**는 있다.

3.  0이 주어지면 입력이 끝난다.

4.  **수학, 소수 판정 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
10
13
100
1000
10000
100000
0
```

#### 실행결과 1

```py
1
4
3
21
135
1033
8392
```

<br>

### ⌨️ 문제 풀이

1.  **에라토스테네스의 체**로 2n까지의 소수를 구한 뒤, n보다 큰 것만 센다.

    ```py
    li = prime_list(2 * n + 1)
    print(len([i for i in li if i > n]))
    ```

2.  체에서는 **제곱근까지만** 배수를 지우면 된다.
    그보다 큰 수의 배수는 이미 지워져 있기 때문이다.

3.  테스트 케이스마다 체를 새로 만드는데,
    **최댓값까지 한 번만 만들어 두고** 재사용하면 훨씬 빠르다.

4.  입력의 최댓값이 정해져 있으므로 미리 그만큼 만들어 두는 것이 보통의 풀이다.

5.  구간이 n+1부터 2n까지로 **양 끝 포함 여부**가 다르다는 점을 조건에서 맞춰야 한다.

<br>

### 🖥 소스 코드

```py
def prime_list(n):
    sieve = [True] * n
    m = int(n ** 0.5)
    for i in range(2, m + 1):
        if sieve[i]:
            for j in range(i + i, n, i):
                sieve[j] = False

    return [i for i in range(2, n) if sieve[i] == True]


while 1:
    n = int(input())
    if n == 0: break
    li = prime_list(2 * n + 1)
    print(len([i for i in li if i > n]))
```

<br>

### 💾 느낀점

체를 매번 새로 만드는 구조라 테스트 케이스가 많으면 불리한데, 범위가 작아 통과했다.
베르트랑 공준은 답이 0이 아님을 보장해 줄 뿐, 개수를 세는 일은 그대로 해야 한다는 점이 재미있었다.
