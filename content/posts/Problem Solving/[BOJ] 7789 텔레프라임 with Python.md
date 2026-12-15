---
author: ["Jxun-h"]
title: "[BOJ] 7789 텔레프라임 with Python"
date: "2026-12-15 20:54:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "소수 판정", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/7789" target="_blank">BOJ 7789 텔레프라임</a>

<br>

### 💡 조건

1.  원래 전화번호와, 그 **앞에 붙일 한 자리 수**가 주어진다.

2.  **원래 번호와 새 번호가 모두 소수**이면 `Yes`, 아니면 `No` 를 출력한다.

3.  **수학, 소수 판정 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
946859 2
```

#### 실행결과 1

```py
Yes
```

<br>

### ⌨️ 문제 풀이

1.  번호 앞에 한 자리를 붙이는 것은 **문자열을 이어 붙이는** 것과 같다.

    ```py
    check_prime_num(int(str(p) + str(num)))
    ```

2.  수로 계산하려면 자릿수를 알아야 하는데, 문자열로 다루면 그 과정이 필요 없다.

3.  소수 판정은 **제곱근까지** 나눠 보는 방식으로 했다.

    ```py
    n = int(num ** 0.5)
    for x in range(2, n+1):
        if num % x == 0:
            return False
    ```

4.  두 수 모두 소수여야 하므로 `and` 로 묶는다.

5.  판정할 수가 두 개뿐이라 체를 만들 필요가 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def check_prime_num(num):
    n = int(num ** 0.5)
    for x in range(2, n+1):
        if num % x == 0:
            return False
    return True


num, p = map(int, stdin.readline().rstrip().split())

if check_prime_num(num) and check_prime_num(int(str(p) + str(num))):
    print('Yes')
else:
    print('No')
```

<br>

### 💾 느낀점

자릿수를 계산해 곱하는 대신 문자열로 이어 붙이는 쪽이 훨씬 간단했다.
소수 판정을 제곱근까지만 하는 기본 틀을 한 번 더 쓰는 문제였다.
