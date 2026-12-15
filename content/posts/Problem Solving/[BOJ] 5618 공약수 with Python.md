---
author: ["Jxun-h"]
title: "[BOJ] 5618 공약수 with Python"
date: "2026-12-15 20:48:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "정수론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5618" target="_blank">BOJ 5618 공약수</a>

<br>

### 💡 조건

1.  자연수 **n개**(n은 2 또는 3)가 주어진다.

2.  이 수들의 **공약수를 모두** 증가하는 순서로 출력한다.

3.  모든 수는 10^8 이하다.

4.  **수학, 정수론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
75 125
```

#### 실행결과 1

```py
1
5
25
```

#### 예제 2

```py
3
110 22 88
```

#### 실행결과 2

```py
1
2
11
22
```

#### 예제 3

```py
3
66 11 3
```

#### 실행결과 3

```py
1
```

<br>

### ⌨️ 문제 풀이

1.  여러 수의 **공약수는 최대공약수의 약수**와 같다.
    그래서 먼저 최대공약수를 구한다.

2.  최대공약수는 **유클리드 호제법**으로 구했다.
    두 개씩 차례로 적용하면 세 수의 최대공약수도 구할 수 있다.

    ```py
    def gcd(m, n):
        while n != 0:
            t = m % n
            (m, n) = (n, t)
        return abs(m)
    ```

3.  그다음 최대공약수의 **약수를 모두** 찾아 정렬해 출력한다.

4.  약수는 짝을 이루므로 제곱근까지만 보면 되는데,
    제출한 코드는 1부터 올라가며 중복을 걸러 내는 방식으로 썼다.

5.  최대공약수를 거치지 않고 작은 수의 약수를 모두 확인해도 되지만,
    수가 10^8이라 그 방법은 느리다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


# 유클리드 호제법
def gcd(m, n):
    while n != 0:
        t = m % n
        (m, n) = (n, t)
    return abs(m)


# 두 개 이상의 수의 공약수는 두 수의 최대공약수의 약수들
k = int(stdin.readline().rstrip())
arr = sorted(list(map(int, stdin.readline().rstrip().split())))

# 최대공약수 구하기
g = gcd(arr[0], arr[1])

if arr[-1] % g != 0:
    g = gcd(arr[-1], g)

result = []
step = 1

# 최대공약수의 약수를 출력
for step in range(1, g+1):
    if g % step == 0:
        if step not in result:
            result.append(step)

        if (g // step) not in result:
            result.append((g // step))

        else:
            break


for step in sorted(result):
    print(step)
```

<br>

### 💾 느낀점

"여러 수의 공약수 = 최대공약수의 약수"라는 성질 하나로 문제가 절반으로 줄었다.
호제법을 직접 적어 두니 왜 나머지로 바꿔 가는지 다시 생각해 보게 됐다.
