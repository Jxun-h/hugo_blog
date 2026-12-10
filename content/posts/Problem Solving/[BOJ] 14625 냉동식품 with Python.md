---
author: ["Jxun-h"]
title: "[BOJ] 14625 냉동식품 with Python"
date: "2026-12-10 09:10:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14625" target="_blank">BOJ 14625 냉동식품</a>

<br>

### 💡 조건

1.  시작 시간과 종료 시간이 **시 H와 분 M** 으로 주어진다. (0 ≤ H ≤ 23, 0 ≤ M ≤ 59)

2.  찾을 숫자 N이 주어진다. (0 ≤ N ≤ 9)

3.  시작 시간부터 종료 시간까지 `HH:MM` 에 **숫자 N이 보이는 시간이 몇 분인지** 센다.

4.  날짜가 바뀌는 입력은 주어지지 않는다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
15 20
16 0
2
```

#### 실행결과 1

```py
13
```

<br>

### ⌨️ 문제 풀이

1.  하루는 1,440분뿐이라 **1분씩 넘기며 직접 세는** 방식으로 풀었다.

2.  각 시각에서 **시의 십의 자리·일의 자리**, **분의 십의 자리·일의 자리** 네 곳을 확인한다.

    ```py
    if start[0] % 10 == num or start[1] % 10 == num or start[0] // 10 == num or start[1] // 10 == num:
        result += 1
    ```

3.  시가 한 자리여도 `HH` 로 표시되므로 십의 자리는 0이 되고, `// 10` 이 그대로 0을 돌려준다.

4.  종료 시각까지 포함해야 하므로, **세는 것을 먼저 하고 종료 판정을 그다음에** 둔다.

5.  분을 하나 올리다 60이 되면 0으로 되돌리고 시를 하나 올린다.

6.  날짜가 바뀌는 입력이 없으므로 시가 24가 되는 경우를 처리하지 않아도 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

start = list(map(int, stdin.readline().rstrip().split()))
end = list(map(int, stdin.readline().rstrip().split()))
num = int(stdin.readline().rstrip())
result = 0

while 1:
    if start[0] % 10 == num or start[1] % 10 == num or start[0] // 10 == num or start[1] // 10 == num:
        result += 1

    if start == end:
        break

    start[1] += 1

    if start[1] == 60:
        start[1] = 0
        start[0] += 1
    
print(result)
```

<br>

### 💾 느낀점

자릿수를 문자열로 바꿔 확인해도 되지만, 네 자리뿐이라 나눗셈과 나머지로 바로 보는 쪽을 택했다.
종료 시각을 포함해야 한다는 점 때문에 세는 순서와 종료 판정의 순서가 중요한 문제였다.
