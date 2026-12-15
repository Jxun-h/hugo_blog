---
author: ["Jxun-h"]
title: "[BOJ] 4690 완전 세제곱 with Python"
date: "2026-12-15 18:22:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4690" target="_blank">BOJ 4690 완전 세제곱</a>

<br>

### 💡 조건

1.  **a³ = b³ + c³ + d³** 을 만족하는 1보다 큰 자연수 쌍을 찾는다.

2.  a는 100 이하이고, **b < c < d** 여야 한다.

3.  a가 커지는 순서대로, 같은 a에서는 b가 작은 것부터 출력한다.

4.  **입력이 없다.**

5.  **구현, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py

```

#### 실행결과 1

```py
Cube = 6, Triple = (3,4,5)
Cube = 12, Triple = (6,8,10)
Cube = 18, Triple = (2,12,16)
Cube = 18, Triple = (9,12,15)
Cube = 19, Triple = (3,10,18)
Cube = 20, Triple = (7,14,17)
Cube = 24, Triple = (12,16,20)
Cube = 25, Triple = (4,17,22)
Cube = 27, Triple = (3,18,24)
Cube = 28, Triple = (18,19,21)
Cube = 29, Triple = (11,15,27)
Cube = 30, Triple = (15,20,25)
Cube = 36, Triple = (4,24,32)
Cube = 36, Triple = (18,24,30)
Cube = 38, Triple = (6,20,36)
Cube = 40, Triple = (14,28,34)
Cube = 41, Triple = (2,17,40)
Cube = 41, Triple = (6,32,33)
Cube = 42, Triple = (21,28,35)
Cube = 44, Triple = (16,23,41)
Cube = 45, Triple = (5,30,40)
Cube = 46, Triple = (3,36,37)
Cube = 46, Triple = (27,30,37)
Cube = 48, Triple = (24,32,40)
Cube = 50, Triple = (8,34,44)
Cube = 53, Triple = (29,34,44)
Cube = 54, Triple = (6,36,48)
Cube = 54, Triple = (12,19,53)
Cube = 54, Triple = (27,36,45)
Cube = 56, Triple = (36,38,42)
Cube = 57, Triple = (9,30,54)
Cube = 58, Triple = (15,42,49)
Cube = 58, Triple = (22,30,54)
Cube = 60, Triple = (21,42,51)
Cube = 60, Triple = (30,40,50)
Cube = 63, Triple = (7,42,56)
Cube = 66, Triple = (33,44,55)
Cube = 67, Triple = (22,51,54)
Cube = 69, Triple = (36,38,61)
Cube = 70, Triple = (7,54,57)
Cube = 71, Triple = (14,23,70)
Cube = 72, Triple = (8,48,64)
Cube = 72, Triple = (34,39,65)
Cube = 72, Triple = (36,48,60)
Cube = 75, Triple = (12,51,66)
Cube = 75, Triple = (38,43,66)
Cube = 76, Triple = (12,40,72)
Cube = 76, Triple = (31,33,72)
Cube = 78, Triple = (39,52,65)
Cube = 80, Triple = (28,56,68)
Cube = 81, Triple = (9,54,72)
Cube = 81, Triple = (25,48,74)
Cube = 82, Triple = (4,34,80)
Cube = 82, Triple = (12,64,66)
Cube = 82, Triple = (19,60,69)
Cube = 84, Triple = (28,53,75)
Cube = 84, Triple = (42,56,70)
Cube = 84, Triple = (54,57,63)
Cube = 85, Triple = (50,61,64)
Cube = 87, Triple = (20,54,79)
Cube = 87, Triple = (26,55,78)
Cube = 87, Triple = (33,45,81)
Cube = 87, Triple = (38,48,79)
Cube = 88, Triple = (21,43,84)
Cube = 88, Triple = (25,31,86)
Cube = 88, Triple = (32,46,82)
Cube = 89, Triple = (17,40,86)
Cube = 90, Triple = (10,60,80)
Cube = 90, Triple = (25,38,87)
Cube = 90, Triple = (45,60,75)
Cube = 90, Triple = (58,59,69)
Cube = 92, Triple = (6,72,74)
Cube = 92, Triple = (54,60,74)
Cube = 93, Triple = (32,54,85)
Cube = 95, Triple = (15,50,90)
Cube = 96, Triple = (19,53,90)
Cube = 96, Triple = (48,64,80)
Cube = 97, Triple = (45,69,79)
Cube = 99, Triple = (11,66,88)
Cube = 100, Triple = (16,68,88)
Cube = 100, Triple = (35,70,85)
```

<br>

### ⌨️ 문제 풀이

1.  a가 100 이하로 작으므로 **네 수를 모두 돌려 보는** 방법이 통한다.

2.  b < c < d 라는 조건을 반복 범위에 넣어 두면 같은 쌍을 중복해서 보지 않는다.

    ```py
    for b in range(2, a):
        for c in range(b, a):
            for d in range(c, a):
    ```

3.  a는 6부터 시작했다. 그보다 작으면 조건을 만족하는 쌍이 없다.

4.  출력 순서가 a, b 순서와 같아야 하는데, 반복을 그 순서로 돌리면 자연히 맞는다.

5.  출력 형식의 쉼표와 괄호 위치를 그대로 맞춰야 해서 `format` 으로 적었다.

6.  문제의 예제 출력은 일부만 실려 있다. 실행결과는 조건을 만족하는 쌍 전부다.

<br>

### 🖥 소스 코드

```py
for a in range(6, 101):
    for b in range(2, a):
        for c in range(b, a):
            for d in range(c, a):
                if (a**3 == (b**3 + c**3 + d**3)) and (b < c < d):
                    print('Cube = {}, Triple = ({},{},{})'.format(a, b, c, d))
```

<br>

### 💾 느낀점

네 겹 반복이라 느릴 것 같았지만 a가 100 이하라 그냥 돌려도 되는 크기였다.
범위에 대소 조건을 넣어 두면 따로 거르지 않아도 중복이 사라지는 것이 편했다.
