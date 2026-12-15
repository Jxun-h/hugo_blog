---
author: ["Jxun-h"]
title: "[BOJ] 9366 삼각형 분류 with Python"
date: "2026-12-15 18:50:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9366" target="_blank">BOJ 9366 삼각형 분류</a>

<br>

### 💡 조건

1.  테스트 케이스마다 삼각형의 **세 변**이 주어진다.

2.  세 변이 모두 같으면 **equilateral**, 두 변만 같으면 **isosceles**, 모두 다르면 **scalene** 이다.

3.  삼각형이 될 수 없으면 **invalid!** 를 출력한다.

4.  출력은 `Case #N: 결과` 형식이다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
3 3 4
6 4 2
```

#### 실행결과 1

```py
Case #1: isosceles
Case #2: invalid!
```

<br>

### ⌨️ 문제 풀이

1.  5073(삼각형과 세 변)과 같은 분류인데 **출력 형식과 영어 표기**가 다르다.

2.  정렬해 두고 **가장 긴 변이 나머지 두 변의 합 이상이면** 삼각형이 아니다.
    이 확인을 가장 먼저 한다.

    ```py
    if sum(arr[:2]) <= arr[-1]:
        print('Case #{}: invalid!'.format(step + 1))
    ```

3.  나머지는 **서로 다른 변의 개수**로 갈린다.
    집합으로 바꿔 크기가 1이면 정삼각형, 2면 이등변삼각형, 3이면 부등변삼각형이다.

4.  집합의 크기로 판단하면 어떤 두 변이 같은지 찾지 않아도 된다.

5.  `Case #` 의 `#` 까지 형식에 포함된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

t = int(stdin.readline().rstrip())

for step in range(t):
    arr = sorted(list(map(int, stdin.readline().rstrip().split())))

    if sum(arr[:2]) <= arr[-1]:
        print('Case #{}: invalid!'.format(step + 1))

    else:
        n = len(set(arr))
        if n == 1:
            print('Case #{}: equilateral'.format(step + 1))

        elif n == 2:
            print('Case #{}: isosceles'.format(step + 1))

        else:
            print('Case #{}: scalene'.format(step + 1))
```

<br>

### 💾 느낀점

같은 분류 문제를 앞서 풀어 둔 덕분에 조건은 그대로 가져오고 출력만 바꾸면 됐다.
서로 다른 변의 개수를 집합 크기로 보는 방법이 조건문보다 훨씬 짧았다.
