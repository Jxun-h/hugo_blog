---
author: ["Jxun-h"]
title: "[BOJ] 1978 소수 찾기 with Python"
date: "2026-12-15 20:10:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "소수 판정", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1978" target="_blank">BOJ 1978 소수 찾기</a>

<br>

### 💡 조건

1.  수 N개가 주어진다.

2.  그중 **소수가 몇 개**인지 출력한다.

3.  N은 100 이하, 각 수는 1,000 이하다.

4.  **수학, 소수 판정 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
1 3 5 7
```

#### 실행결과 1

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  수가 1,000 이하로 작으므로 **에라토스테네스의 체**로 미리 소수를 걸러 두었다.

    ```py
    temp = i + i
    while temp < 1001:
        prime[temp] = 0
        temp += i
    ```

2.  0과 1은 소수가 아니므로 처음에 표시를 지워 둔다.

3.  그다음 주어진 수를 하나씩 보며 소수 표를 확인해 세면 된다.

4.  수가 100개뿐이라 하나씩 판정해도 되지만, **표를 만들어 두면 확인이 상수 시간**이다.

5.  1을 소수로 세지 않도록 하는 것이 이 문제에서 가장 흔한 실수다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
prime = [1 for _ in range(1001)]
prime[0], prime[1] = 0, 0


def check():
    for i in range(2, 1001):
        if prime[i] == 1:
            temp = i + i
            while temp < 1001:
                prime[temp] = 0
                temp += i


ans = 0
check()
for i in list(map(int, stdin.readline().split())):
    if prime[i]:
        ans += 1

print(ans)
```

<br>

### 💾 느낀점

범위가 작아 어떤 방법으로도 통과하지만, 체를 한 번 만들어 두면 확인이 단순해진다.
1이 소수가 아니라는 조건을 표에서 미리 지워 두면 판정 자리에서 조건을 또 쓰지 않아도 된다.
