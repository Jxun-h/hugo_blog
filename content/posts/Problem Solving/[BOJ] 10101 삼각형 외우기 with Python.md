---
author: ["Jxun-h"]
title: "[BOJ] 10101 삼각형 외우기 with Python"
date: "2026-12-09 10:51:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10101" target="_blank">BOJ 10101 삼각형 외우기</a>

<br>

### 💡 조건

1.  삼각형의 세 각을 입력받는다.

2.  세 각이 모두 60이면 `Equilateral` 을 출력한다.

3.  합이 180이고 **두 각이 같으면** `Isosceles`, **같은 각이 없으면** `Scalene` 을 출력한다.

4.  합이 180이 아니면 `Error` 를 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
60
70
50
```

#### 실행결과 1

```py
Scalene
```

<br>

### ⌨️ 문제 풀이

1.  먼저 **합이 180인지**부터 본다. 아니면 다른 조건을 볼 필요 없이 `Error` 다.

2.  다음으로 세 각이 모두 60인 경우를 걸러 낸다.

3.  나머지는 **같은 각이 몇 개인지**로 갈린다.
    그래서 `Counter` 로 각 값의 등장 횟수를 센다.

    ```py
    from collections import Counter as cc
    sorted(list(cc(arr).values()))
    ```

4.  등장 횟수를 정렬했을 때 **가운데 값**을 보면 바로 구분된다.
    두 각이 같으면 횟수가 `[1, 2]` 가 되어 가운데가 2이고,
    모두 다르면 `[1, 1, 1]` 이라 가운데가 1이다.

    ```py
    elif (sum(arr) == 180) and (sorted(list(cc(arr).values()))[1] == 2):
        print('Isosceles')
    ```

5.  세 각이 모두 같은 경우는 합이 180이면 60밖에 없으므로 앞에서 이미 처리된다.

6.  그래서 횟수 목록의 길이가 1이 되는 경우는 여기까지 오지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import Counter as cc

arr = []
for x in range(3):
    arr.append(int(stdin.readline().rstrip()))

if sum(arr) != 180:
    print('Error')

elif arr[0] == arr[1] == arr[2] == 60:
    print('Equilateral')

elif (sum(arr) == 180) and (sorted(list(cc(arr).values()))[1] == 2):
    print('Isosceles')

elif (sum(arr) == 180) and (sorted(list(cc(arr).values()))[1] == 1):
    print('Scalene')
```

<br>

### 💾 느낀점

"두 각이 같다"를 직접 비교로 적으면 세 쌍을 다 써야 하는데, 등장 횟수를 세면 값 하나로 판별된다.
조건의 순서를 합 → 정삼각형 → 나머지로 잡아 두니, 뒤쪽 조건에서 생각할 경우의 수가 줄어들었다.
