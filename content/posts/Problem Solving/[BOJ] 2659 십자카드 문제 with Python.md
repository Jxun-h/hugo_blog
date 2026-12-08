---
author: ["Jxun-h"]
title: "[BOJ] 2659 십자카드 문제 with Python"
date: "2026-12-09 08:44:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2659" target="_blank">BOJ 2659 십자카드 문제</a>

<br>

### 💡 조건

1.  십자 카드의 네 모서리에 1 이상 9 이하의 숫자가 하나씩 적혀 있다.

2.  카드의 **시계수**는 숫자들을 시계 방향으로 읽어 만든 네 자리 수 **네 개 중 가장 작은 수**다.

3.  입력으로 주어진 카드의 시계수가 **모든 시계수 중 몇 번째로 작은지**를 출력한다.

4.  입력은 시계 방향으로 네 숫자가 빈칸으로 구분되어 주어진다.

5.  **정렬, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 1 1 2
```

#### 실행결과 1

```py
10
```

<br>

### ⌨️ 문제 풀이

1.  시계수는 네 가지 회전 중 가장 작은 값이다. 그대로 함수로 만든다.

    ```py
    def clock_num(num):
        min_val = int(''.join(map(str, num)))
        for i in range(1, 4):
            temp = int(''.join(map(str, num[i:] + num[:i])))
            if min_val > temp:
                min_val = temp
        return min_val
    ```

2.  어떤 네 자리 수가 **시계수인지**는 `clock_num(그 수) == 그 수` 로 판별할 수 있다.
    회전시켜 더 작은 것이 나오면 그 수는 누군가의 시계수가 아니다.

3.  그러니 1111부터 내 시계수 직전까지 훑으며 **0이 없고 자기 자신이 시계수인 수**를 세면
    그 개수 + 1이 등수다.

    ```py
    for i in range(1111, cn):
        if '0' not in list(str(i)) and i == clock_num(list(map(int, str(i)))):
            ans += 1
    ```

4.  0이 들어간 수는 카드에 쓸 수 없으므로 반드시 걸러야 한다.
    최대 9999까지여도 만 번이 안 되는 반복이라 넉넉하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

nums = list(map(int, stdin.readline().split()))


def clock_num(num):
    min_val = int(''.join(map(str, num)))
    for i in range(1, 4):
        temp = int(''.join(map(str, num[i:] + num[:i])))
        if min_val > temp:
            min_val = temp
    return min_val


cn = clock_num(nums)
ans = 1
for i in range(1111, cn):
    if '0' not in list(str(i)) and i == clock_num(list(map(int, str(i)))):
        ans += 1

print(ans)
```

<br>

### 💾 느낀점

"시계수인지 판별한다"는 조건을 만들고 나면 나머지는 세기만 하면 되는 문제였다.
0을 거르는 단서를 놓치면 답이 계속 커져서 한참 헤맬 자리였다.
