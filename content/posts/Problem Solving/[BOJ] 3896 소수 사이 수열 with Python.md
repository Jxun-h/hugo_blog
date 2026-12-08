---
author: ["Jxun-h"]
title: "[BOJ] 3896 소수 사이 수열 with Python"
date: "2026-12-08 09:42:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "이분 탐색", "수학", "소수 판정", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3896" target="_blank">BOJ 3896 소수 사이 수열</a>

<br>

### 💡 조건

1.  **소수 사이 수열**이란 연속된 합성수의 수열 중에서 그 수열의 **바로 앞과 뒤가 소수**인 것을 말한다.

2.  수열의 **길이**는 앞의 소수와 뒤의 소수의 차이다.

3.  정수 k가 주어졌을 때, **k가 합성수라면 k를 포함하는 소수 사이 수열의 길이**를 출력한다.  
    k가 소수라면 **0** 을 출력한다.

4.  첫째 줄에 테스트 케이스의 개수 T가 주어진다.

5.  각 정수는 1보다 크고 **100000번째 소수(1299709)보다 작거나 같다.**

6.  **이분 탐색, 수학, 소수 판정 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
10
11
27
2
492170
```

#### 실행결과 1

```py
4
0
6
0
114
```

<br>

### ⌨️ 문제 풀이

1.  k가 최대 130만 정도이므로 **에라토스테네스의 체로 소수를 미리 다 구해** 두면 된다.

2.  `get_prime()` 이 체를 돌린다. `prime_tf[i]` 가 0이면 아직 안 걸러진 수, 1이면 소수, -1이면 합성수다.

    ```py
    if prime_tf[i] == 0:
        prime_tf[i] = 1
        res.append(i)
        while 1:
            temp += i
            if temp < arr_length + 1:
                prime_tf[temp] = -1
            else:
                break
    ```

3.  소수를 찾으면 그 배수를 전부 -1 로 지운다. 지워지지 않은 수가 다음 소수가 된다.

4.  동시에 소수 목록 `prime` 을 **오름차순으로** 모아 둔다. 체가 작은 수부터 돌기 때문이다.

5.  질의가 들어오면 먼저 **소수인지** 확인한다. 소수면 0이다.

    ```py
    if prime_tf[nums[i]] == 1:
        print(0)
    ```

6.  합성수면 **그 수를 감싸는 두 소수**를 찾아야 한다. 정렬된 목록이라 `bisect_left` 로 위치를 찾는다.

    ```py
    idx = bisect_left(prime, nums[i]) - 1
    print(prime[idx + 1] - prime[idx])
    ```

7.  `bisect_left` 가 돌려주는 위치가 **k보다 큰 첫 소수**이고, 그 하나 앞이 **k보다 작은 마지막 소수**다.

8.  둘의 차이가 소수 사이 수열의 길이다.

9.  체를 140만까지 한 번만 돌리고 질의마다 log 시간이라 전체가 가볍다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from bisect import bisect_left


def get_prime():
    res = []

    for i in range(2, arr_length):
        temp = i
        if prime_tf[i] == 0:
            prime_tf[i] = 1
            res.append(i)

            while 1:
                temp += i
                if temp < arr_length + 1:
                    prime_tf[temp] = -1
                else:
                    break

    return res


nums = []
k = int(stdin.readline())
for _ in range(k):
    nums.append(int(stdin.readline()))

arr_length = 1400000
prime_tf = [0 for _ in range(arr_length + 1)]
prime = get_prime()

for i in range(k):
    if prime_tf[nums[i]] == 1:
        print(0)
    else:
        idx = bisect_left(prime, nums[i]) - 1
        print(prime[idx + 1] - prime[idx])
```

<br>

### 💾 느낀점

1.  **체를 한 번 돌려 두고 질의마다 이분 탐색**하는 구조가 이 문제의 전부였다.  
    질의가 많을 때의 전형적인 패턴이다.

2.  소수 목록이 **정렬된 채로 만들어진다**는 성질을 그냥 활용할 수 있어서 따로 정렬하지 않아도 됐다.

3.  `bisect_left(prime, k) - 1` 이 앞 소수의 위치라는 걸 손으로 한 번 확인하고 넘어갔다.  
    경계에서 한 칸씩 어긋나기 쉬운 부분이다.

4.  배수를 지우는 반복을 `while` 로 짰는데, `range(i*i, N, i)` 슬라이스가 훨씬 빠르다.  
    그래도 140만 정도는 이대로도 돌아갔다.
