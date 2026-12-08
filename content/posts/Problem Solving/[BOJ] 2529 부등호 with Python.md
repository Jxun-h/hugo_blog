---
author: ["Jxun-h"]
title: "[BOJ] 2529 부등호 with Python"
date: "2026-12-08 09:09:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "백트래킹", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2529" target="_blank">BOJ 2529 부등호</a>

<br>

### 💡 조건

1.  두 종류의 부등호 기호 `<` 와 `>` 가 **k개 나열된 순서열 A** 가 있다.

2.  이 부등호 기호 앞뒤에 **서로 다른 한 자릿수 숫자**를 넣어서 모든 부등호 관계를 만족시키려고 한다.

3.  넣을 수 있는 숫자는 **0부터 9까지의 정수**이며 선택된 숫자는 **모두 달라야** 한다.

4.  부등호 기호를 제거하고 숫자를 모두 붙이면 **(k+1)자리의 정수**가 된다.

5.  첫 줄에 부등호 문자의 개수 k가 주어진다. (2 ≤ k ≤ 9)  
    그 다음 줄에 k개의 부등호 기호가 공백을 두고 주어진다.

6.  부등호 관계를 만족하는 **최대, 최소 정수**를 첫째 줄과 둘째 줄에 각각 출력한다.  
    **첫 자리가 0인 경우도 정수에 포함**된다.

7.  **백트래킹, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
< >
```

#### 실행결과 1

```py
897
021
```

#### 예제 2

```py
9
> < < < > > > < <
```

#### 실행결과 2

```py
9567843012
1023765489
```

<br>

### ⌨️ 문제 풀이

1.  숫자를 **서로 다르게** 골라 (k+1)개를 나열하는 문제다. k가 최대 9라 자리는 10개까지다.

2.  0~9 중 (k+1)개를 순서대로 고르는 경우의 수가 많아야 10! = 3,628,800 이다.  
    **전부 만들어 보고 조건에 맞는 것만 추리는** 방식이 가능하다.

3.  `nums` 는 숫자별로 아직 안 썼는지를 1/0 으로 담는 사전이다.

    ```py
    nums = {x: 1 for x in range(10)}
    ```

4.  `solve(cnt, s)` 는 지금까지 만든 문자열 `s` 에 한 자리씩 붙인다.  
    쓴 숫자는 0으로 바꿔 두고, 돌아오면 다시 1로 되돌린다.

    ```py
    nums[i] -= 1
    solve(cnt + 1, s + str(i))
    nums[i] += 1
    ```

5.  길이가 `len(arr) + 1` 이 되면 완성이므로 `check(s)` 로 부등호를 전부 확인한다.

6.  `check` 는 앞에서부터 두 자리씩 비교하면서 `<` 면 커지는지, `>` 면 작아지는지 본다.  
    하나라도 어긋나면 바로 `False` 다.

    ```py
    if arr[idx] == '<':
        if pre < s[i]:
            ...
        else:
            return False
    ```

7.  통과한 수는 `value` 에 담아 최대·최소를 갱신한다. 초기값은 아주 작은 수와 아주 큰 수로 잡았다.

8.  문자열끼리 비교하지 않고 **`int` 로 바꿔서** 비교한다.  
    `021` 처럼 앞자리가 0이어도 문자열은 그대로 유지해 출력한다.

9.  완성된 뒤에 검사하는 방식이라 가지치기가 없다. 중간에 어긋나면 바로 끊는 쪽이 훨씬 빠르지만, k가 9뿐이라 이대로도 돌아간다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
nums = {x: 1 for x in range(10)}
arr = list(stdin.readline().split())
value = [-int(1e10), int(1e10)]


def check(s):
    idx = 0
    pre = s[0]
    for i in range(1, n + 1):
        if arr[idx] == '<':
            if pre < s[i]:
                idx += 1
                pre = s[i]
            else:
                return False

        elif arr[idx] == '>':
            if pre > s[i]:
                idx += 1
                pre = s[i]
            else:
                return False

    return True


def solve(cnt, s):
    if cnt > len(arr) + 1:
        return

    if cnt == len(arr) + 1:
        if check(s):
            if int(value[1]) > int(s):
                value[1] = s

            if int(value[0]) < int(s):
                value[0] = s
        return

    for i in nums:
        if nums[i] == 1:
            nums[i] -= 1
            solve(cnt + 1, s + str(i))
            nums[i] += 1


solve(0, '')
print(*value, sep='\n')
```

<br>

### 💾 느낀점

1.  **앞자리가 0이어도 된다**는 조건 덕분에 자릿수 처리를 신경 쓰지 않아도 됐다.  
    문자열로 들고 다니다가 비교할 때만 정수로 바꾸는 식으로 해결했다.

2.  중간에 부등호를 어기면 바로 끊는 가지치기를 넣었으면 훨씬 빨랐을 것이다.  
    완성한 뒤에 검사하는 방식이라 10! 을 거의 다 돈다.

3.  최대와 최소를 한 번의 탐색으로 같이 구할 수 있어서 두 번 돌릴 필요가 없었다.

4.  `nums` 를 사전으로 쓴 건 리스트와 다를 게 없었다.  
    키가 0~9 연속이라 리스트가 더 자연스러웠을 것 같다.
