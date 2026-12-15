---
author: ["Jxun-h"]
title: "[BOJ] 9020 골드바흐의 추측 with Python"
date: "2026-12-15 21:05:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "소수 판정", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9020" target="_blank">BOJ 9020 골드바흐의 추측</a>

<br>

### 💡 조건

1.  2보다 큰 짝수 n을 **두 소수의 합**으로 나타낸다(골드바흐 파티션).

2.  방법이 여럿이면 **두 소수의 차가 가장 작은** 것을 출력한다.

3.  작은 수를 먼저 출력한다. n은 10,000 이하다.

4.  **수학, 소수 판정 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
8
10
16
```

#### 실행결과 1

```py
3 5
5 5
5 11
```

<br>

### ⌨️ 문제 풀이

1.  차가 가장 작으려면 두 수가 **n/2에 가까워야** 한다.
    그래서 n/2 근처에서부터 찾는 것이 빠르다.

2.  먼저 **n/2 자체가 소수인지** 본다. 그렇다면 차가 0으로 가장 작다.

    ```py
    if check_prime_num(is_prime_n):
        print(is_prime_n, is_prime_n)
    ```

3.  아니면 소수 목록을 만들어 **가운데부터 바깥으로** 옮겨 가며,
    `n - 소수` 도 소수인 쌍을 찾는다.

4.  차가 더 작아지지 않는 순간이 오면 멈춘다. 가운데에서 멀어질수록 차가 커지기 때문이다.

5.  작은 수부터 출력해야 하므로 마지막에 두 값을 비교해 순서를 맞췄다.

6.  가운데부터 **아래로 내려가며** 확인하면 조건을 처음 만족하는 쌍이 바로 답이라 더 간단하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

# 에라토스테네스의 체
def get_prime_arr(num):
    arr = [True] * num
    mm = int(num ** 0.5)

    for x in range(2, mm + 1):
        if arr[x]:
            for y in range(x + x, num, x):
                arr[y] = False

    return [i for i in range(2, num) if arr[i] == True]

# 소수 조합 판별기
def get_gold(n, arr):
    # 각 조합의 차를 넣을 변수
    sub = 9999999
    # 배열에 사용될 인덱스 값
    idx = len(arr) // 2

    # 배열 오른쪽으로 이동하며 조합찾기
    for right in range(idx, len(arr)):
        # 기준이 되는 배열의 값
        std = arr[right]

        # n에서 std 빼고
        sub_std_val = n - std

        # 빼고 남은 값이 소수 맞나요?
        if check_prime_num(sub_std_val) is False:
            # 우측으로 가
            continue

        # 찾았네
        # 큰 값에서 작은 값을 빼
        if sub_std_val > std:
            tmp_sub = sub_std_val - std
        else:
            tmp_sub = std - sub_std_val

        # sub 값 비교
        if sub > tmp_sub:
            # 더 작네?
            sub = tmp_sub

            # 리턴값을 정해준다
            r1, r2 = std, sub_std_val
        else:
            # 뱉어
            return r1, r2

def check_prime_num(num):
    n = int(num ** 0.5)
    for x in range(2, n+1):
        if num % x == 0:
            return False
    return True


# 입력 준비 됐나요~
ipt = stdin.readline
step = int(ipt().rstrip())

# 입력한 만큼 뺑이 칠거에요~
for i in range(step):
    # 숫자 입력2
    num = int(ipt().rstrip())

    # 소수 반으로 나눠서~
    is_prime_n = num // 2
    
    # 소수로 판별이 되면~
    if check_prime_num(is_prime_n):
        # 출력하세용~
        print(is_prime_n, is_prime_n)
    else:
        # 소수 리스트 가져와.
        arr = get_prime_arr(num)
        # 없으면 조합 찾으러 가자
        r1, r2 = get_gold(num, arr)
        
        # 작은거 먼저 출력해주자
        if r1 <= r2:
            print(r1, r2)
        else:
            print(r2, r1)
```

<br>

### 💾 느낀점

차가 가장 작은 쌍을 찾는 것이므로 n/2에서 시작한다는 방향만 잡으면 나머지는 소수 판정이었다.
바깥으로 벌어질수록 차가 커진다는 성질 덕분에 처음 찾은 쌍에서 멈출 수 있다.
