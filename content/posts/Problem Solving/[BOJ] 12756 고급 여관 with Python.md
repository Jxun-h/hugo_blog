---
author: ["Jxun-h"]
title: "[BOJ] 12756 고급 여관 with Python"
date: "2026-12-09 17:20:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/12756" target="_blank">BOJ 12756 고급 여관</a>

<br>

### 💡 조건

1.  두 카드의 **공격력과 생명력**이 각각 주어진다.

2.  한 턴마다 **서로 상대의 생명력을 자신의 공격력만큼 동시에** 깎는다.

3.  생명력이 0 이하가 되면 그 카드는 죽는다.

4.  살아남은 카드의 주인을 `PLAYER A` 또는 `PLAYER B` 로, 둘 다 죽으면 `DRAW` 를 출력한다.

5.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 12
5 5
```

#### 실행결과 1

```py
PLAYER A
```

<br>

### ⌨️ 문제 풀이

1.  턴을 하나씩 흉내 낼 필요 없이, **상대를 죽이는 데 몇 턴이 걸리는지**만 계산하면 된다.

2.  A의 공격력으로 B의 생명력을 깎는 데 걸리는 턴은 `B의 생명력 ÷ A의 공격력` 이다.
    나누어떨어지지 않으면 한 턴이 더 필요하다.

    ```py
    a_dead = b_life // a_at
    b_dead = a_life // b_at

    if b_life % a_at != 0:
        a_dead += 1
    ```

3.  두 턴 수를 비교해 **더 적은 쪽이 이긴다.** 같으면 동시에 죽으므로 무승부다.

4.  공격이 동시에 이루어지기 때문에 "같은 턴에 죽으면 무승부"가 성립한다.

5.  생명력과 공격력이 모두 자연수라 0으로 나누는 경우는 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a_at, a_life = map(int, stdin.readline().rstrip().split())
b_at, b_life = map(int, stdin.readline().rstrip().split())

a_dead = b_life // a_at
b_dead = a_life // b_at

if b_life % a_at != 0:
    a_dead += 1
if a_life % b_at != 0:
    b_dead += 1

if a_dead < b_dead:
    print('PLAYER A')
elif a_dead > b_dead:
    print('PLAYER B')
else:
    print('DRAW')
```

<br>

### 💾 느낀점

한 턴씩 돌려도 풀리는 문제지만, 몇 턴이 필요한지를 나눗셈 한 번으로 구할 수 있어 그쪽을 택했다.
나누어떨어지지 않을 때 한 턴을 더해 주는 부분이 이 풀이의 전부라고 봐도 될 것 같다.
