---
author: ["Jxun-h"]
title: "[BOJ] 2061 좋은 암호 with Python"
date: "2026-12-15 20:15:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "소수 판정", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2061" target="_blank">BOJ 2061 좋은 암호</a>

<br>

### 💡 조건

1.  키 값 **K**를 인수분해했을 때 모든 인수가 **L 이상**인지 확인한다.

2.  1로 나누는 경우는 고려하지 않는다.

3.  좋으면 `GOOD`, 아니면 `BAD`와 함께 **L보다 작은 인수 하나**를 출력한다.

4.  **수학, 소수 판정 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
143 11
```

#### 실행결과 1

```py
GOOD
```

#### 예제 2

```py
143 12
```

#### 실행결과 2

```py
BAD 11
```

<br>

### ⌨️ 문제 풀이

1.  2부터 **L-1까지** 나눠 보며 나누어떨어지는 수가 있는지만 확인하면 된다.

    ```py
    for step in range(2, l):
        if k % step == 0:
            return 'BAD {}'.format(step)
    ```

2.  작은 수부터 보므로 **처음 걸린 값이 가장 작은 인수**다.

3.  하나도 걸리지 않으면 모든 인수가 L 이상이라는 뜻이므로 `GOOD` 이다.

4.  1837(암호제작)과 같은 접근인데, 그쪽은 소수만 걸러 확인하고 여기서는 모든 수를 본다.
    어느 쪽이든 **가장 작은 인수는 소수**라 결과가 같다.

5.  K를 끝까지 소인수분해할 필요가 없다는 점이 핵심이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def bad_or_good(k, l):
    for step in range(2, l):
        if k % step == 0:
            return 'BAD {}'.format(step)
    return 'GOOD'


k, l = map(int, stdin.readline().rstrip().split())
print(bad_or_good(k, l))
```

<br>

### 💾 느낀점

키 전체를 인수분해하려 하면 막막한데, L 미만만 확인하면 된다는 조건이 문제를 작게 만든다.
가장 작은 인수가 반드시 소수라는 점 덕분에 소수를 따로 걸러 내지 않아도 결과가 같았다.
