---
author: ["Jxun-h"]
title: "[BOJ] 16675 두 개의 손 with Python"
date: "2026-12-10 09:45:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16675" target="_blank">BOJ 16675 두 개의 손</a>

<br>

### 💡 조건

1.  민성이의 왼손·오른손, 태경이의 왼손·오른손 상태가 `S`(가위), `R`(바위), `P`(보) 로 주어진다.

2.  둘은 왼손과 오른손 중 하나를 골라 낸다.

3.  **어느 손을 내도 무조건 이기는** 쪽이 있으면 그 사람을 출력한다.

4.  민성이면 `MS`, 태경이면 `TK`, 확답할 수 없으면 `?` 를 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
R S P R
```

#### 실행결과 1

```py
?
```

#### 예제 2

```py
R R S S
```

#### 실행결과 2

```py
MS
```

#### 예제 3

```py
P P S R
```

#### 실행결과 3

```py
TK
```

<br>

### ⌨️ 문제 풀이

1.  "무조건 이긴다" 는 것은 **내가 낼 손 하나가 상대의 두 손을 모두 이긴다**는 뜻이다.

2.  그래서 민성이의 두 손 각각에 대해, 태경이의 **두 손을 모두 이기는지** 확인했다.

    ```py
    if (ml == 'R' and tl == 'S' and tr == 'S') or ... :
        msg = 'MS'
    ```

3.  상대의 두 손이 서로 다르면 둘을 동시에 이길 수 없으므로, 조건에 **두 손이 같은 모양**이라는 내용이 들어간다.

4.  같은 검사를 태경이 쪽으로도 한 번 더 한다.

5.  둘 다 해당하지 않으면 처음에 넣어 둔 `?` 가 그대로 출력된다.

6.  경우가 많지 않아 조건을 그대로 늘어놓는 쪽을 택했다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

ml, mr, tl, tr = stdin.readline().rstrip().split()
msg = '?'

if (ml == 'R' and tl == 'S' and tr == 'S') or (ml == 'S' and tl == 'P' and tr == 'P') or (ml == 'P' and tl == 'R' and tr == 'R'):
    msg = 'MS'
if (mr == 'R' and tl == 'S' and tr == 'S') or (mr == 'S' and tl == 'P' and tr == 'P') or (mr == 'P' and tl == 'R' and tr == 'R'):
    msg = 'MS'

if (tl == 'R' and ml == 'S' and mr == 'S') or (tl == 'S' and ml == 'P' and mr == 'P') or (tl == 'P' and ml == 'R' and mr == 'R'):
    msg = 'TK'
if (tr == 'R' and ml == 'S' and mr == 'S') or (tr == 'S' and ml == 'P' and mr == 'P') or (tr == 'P' and ml == 'R' and mr == 'R'):
    msg = 'TK'

print(msg)
```

<br>

### 💾 느낀점

"무조건 이긴다" 를 식으로 옮기는 과정이 이 문제의 전부였고, 상대의 두 손이 같아야 한다는 점을 알아채는 것이 열쇠였다.
조건이 길어졌지만 승패 규칙을 그대로 적어 두어 눈으로 확인하기는 쉬웠다.
