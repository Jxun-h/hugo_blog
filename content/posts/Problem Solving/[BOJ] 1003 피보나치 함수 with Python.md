---
author: ["Jxun-h"]
title: "[BOJ] 1003 피보나치 함수 with Python"
date: "2026-12-07 11:40:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DP", "다이나믹 프로그래밍", "메모이제이션", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1003" target="_blank">BOJ 1003 피보나치 함수</a>

<br>

### 💡 조건

1.  재귀로 구현된 `fibonacci(n)` 을 호출했을 때 **`0` 이 몇 번, `1` 이 몇 번 출력되는지** 구한다.
    `fibonacci(0)` 은 `0` 을 출력하고, `fibonacci(1)` 은 `1` 을 출력한다.
2.  첫째 줄에 테스트 케이스 개수 `T`, 각 줄에 `N` 이 주어진다.
    `0 <= N <= 40`
3.  **값이 아니라 호출 횟수를 세는 문제**다.

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```python
3
0
1
3
```

#### 실행결과 1

```python
1 0
0 1
1 2
```

#### 예제 2

```python
2
6
22
```

#### 실행결과 2

```python
5 8
10946 17711
```

<br>

### ⌨️ 문제 풀이

1.  재귀를 그대로 흉내 내면 `N = 40` 에서 호출이 수억 번으로 늘어난다.
    세어야 하는 것은 **출력 횟수**이고, 그 횟수 자체가 점화식을 따른다는 점을 이용한다.
2.  `zero[n]` 을 `fibonacci(n)` 이 `0` 을 출력하는 횟수, `one[n]` 을 `1` 을 출력하는 횟수로 둔다.
    `fibonacci(n)` 은 `fibonacci(n-1)` 과 `fibonacci(n-2)` 를 그대로 호출하므로, **출력 횟수도 두 호출의 합**이다.

    ```python
    zero[n] = zero[n-1] + zero[n-2]
    one[n]  = one[n-1]  + one[n-2]
    ```

3.  바닥값만 직접 정한다.
    `fibonacci(0)` 은 `0` 만 출력하므로 `zero[0] = 1`, `one[0] = 0`.
    `fibonacci(1)` 은 `1` 만 출력하므로 `zero[1] = 0`, `one[1] = 1`.
4.  테스트 케이스마다 새로 계산하면 같은 값을 반복해서 구하게 된다.
    **입력 중 가장 큰 `N` 까지 한 번만 채워 두고** 질의마다 꺼내 쓴다.
5.  입력이 여러 줄이므로 `sys.stdin.read()` 로 한 번에 읽고, 출력도 `join` 으로 한 번에 내보낸다.

> 참고로 `one[n]` 은 `n` 번째 피보나치 수와 같고, `zero[n]` 은 `n-1` 번째 피보나치 수와 같다.
> 표를 두 개 두지 않고 피보나치 배열 하나로도 풀 수 있지만, **정의를 그대로 옮긴 쪽이 읽기 쉬워서** 두 개로 두었다.

<br>

### 🖥 소스 코드

```python
import sys


def main():
    data = sys.stdin.read().split()
    t = int(data[0])
    nums = list(map(int, data[1:1 + t]))

    limit = max(nums) if nums else 0
    zero = [0] * (limit + 1)
    one = [0] * (limit + 1)

    zero[0] = 1
    if limit >= 1:
        one[1] = 1
    for i in range(2, limit + 1):
        zero[i] = zero[i - 1] + zero[i - 2]
        one[i] = one[i - 1] + one[i - 2]

    print("\n".join(f"{zero[n]} {one[n]}" for n in nums))


main()
```

<br>

## 💾 느낀점

1.  재귀 호출을 **흉내 내지 않고 호출 횟수만 점화식으로 바꾼 것**이 핵심이었다.
    구하려는 대상이 바뀌어도 점화식의 모양은 원래 함수의 구조를 그대로 따라간다.
2.  `limit + 1` 크기로 배열을 잡기 때문에 `N = 0` 만 들어오는 입력에서 `one[1]` 에 접근하면 범위를 벗어난다.
    바닥값을 넣을 때 `limit >= 1` 을 확인해야 한다 — **예제만 보고 짜면 놓치는 자리**다.
3.  테스트 케이스가 여러 개인 문제는 **케이스마다 계산하지 말고 최댓값까지 한 번만 채우는 것**이 거의 항상 이득이다.
