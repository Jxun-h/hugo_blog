---
author: ["Jxun-h"]
title: "[BOJ] 1408 24 with Python"
date: "2026-12-10 09:00:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1408" target="_blank">BOJ 1408 24</a>

<br>

### 💡 조건

1.  첫째 줄에 **현재 시간**, 둘째 줄에 **임무를 시작한 시간**이 `XX:XX:XX` 형식으로 주어진다.

2.  임무를 시작한 지 **정확히 24시간**이 되는 순간까지 남은 시간을 구한다.

3.  시간은 `00:00:00` ~ `23:59:59` 범위이고, 두 시간이 같은 경우는 주어지지 않는다.

4.  출력도 두 자리씩 맞춘 `XX:XX:XX` 형식이다.

5.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
13:52:30
14:00:00
```

#### 실행결과 1

```py
00:07:30
```

<br>

### ⌨️ 문제 풀이

1.  두 시각을 **초 단위로 바꿔** 빼면 남은 시간이 나온다.

    ```py
    s1 = 3600 * int(a[0]) + 60 * int(a[1]) + int(a[2])
    s2 = 3600 * int(b[0]) + 60 * int(b[1]) + int(b[2])
    data = s2 - s1
    ```

2.  시작 시간이 현재보다 앞서면 차이가 음수가 되는데, 이는 **하루를 넘겨 내일 같은 시각**이라는 뜻이다.

3.  그래서 시를 구한 뒤 음수이면 24를 더해 되돌린다.

    ```py
    hour = data // 3600
    if hour < 0:
        hour = 24 + hour
    ```

4.  파이썬의 `//` 와 `%` 는 음수에서도 나머지가 양수로 나오기 때문에, 분과 초는 그대로 계산해도 값이 맞는다.

5.  출력은 두 자리로 맞춰야 하므로 `%.2d` 형식을 썼다.

6.  두 시각이 같은 경우는 주어지지 않으므로 24시간이 통째로 남는 경우를 따로 볼 필요가 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a = stdin.readline().rstrip().split(':')
b = stdin.readline().rstrip().split(':')

s1 = 3600 * int(a[0]) + 60 * int(a[1]) + int(a[2])
s2 = 3600 * int(b[0]) + 60 * int(b[1]) + int(b[2])

data = s2 - s1

hour = data // 3600
if hour < 0:
    hour = 24 + hour

data %= 3600
minute = data // 60

data %= 60

print('%.2d:%.2d:%.2d' % (hour, minute, data))
```

<br>

### 💾 느낀점

초 단위로 바꿔 빼는 것까지는 같은데, 음수가 나왔을 때의 처리가 파이썬의 나눗셈 규칙과 맞물려 있는 점이 흥미로웠다.
다른 언어였다면 몫과 나머지의 부호가 달라져 그대로 옮기면 틀렸을 것이다.
