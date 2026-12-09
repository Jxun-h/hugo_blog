---
author: ["Jxun-h"]
title: "[BOJ] 1159 농구 경기 with Python"
date: "2026-12-09 09:12:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1159" target="_blank">BOJ 1159 농구 경기</a>

<br>

### 💡 조건

1.  선수 N명의 성이 주어진다. **성의 첫 글자가 같은 선수 5명**을 뽑으려고 한다.

2.  뽑을 수 있는 **첫 글자를 모두 사전 순으로 공백 없이** 출력한다.

3.  5명을 뽑을 수 없으면 `PREDAJA` 를 출력한다.

4.  N은 150 이하이고 성은 소문자 30자 이하이다.

5.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
18
babic
keksic
boric
bukic
sarmic
balic
kruzic
hrenovkic
beslic
boksic
krafnic
pecivic
klavirkovic
kukumaric
sunkic
kolacic
kovacic
prijestolonasljednikovi
```

#### 실행결과 1

```py
bk
```

#### 예제 2

```py
6
michael
jordan
lebron
james
kobe
bryant
```

#### 실행결과 2

```py
PREDAJA
```

<br>

### ⌨️ 문제 풀이

1.  첫 글자별로 몇 명인지만 세면 된다. 사전에 담아 하나씩 올린다.

    ```py
    if player[0] not in players:
        players[player[0]] = 1
    else:
        players[player[0]] += 1
    ```

2.  센 결과에서 **5명 이상인 글자만** 모은다.

3.  사전 순으로 출력해야 하므로 정렬한 뒤 `''.join()` 으로 공백 없이 이어 붙인다.

4.  모은 것이 하나도 없으면 `PREDAJA` 를 출력한다.
    빈 리스트가 거짓으로 평가되는 성질을 그대로 썼다.

    ```py
    if res:
        res.sort()
        print(''.join(res))
    else:
        print("PREDAJA")
    ```

<br>

### 🖥 소스 코드

```py
from sys import stdin

players = {}
res = []
for _ in range(int(stdin.readline())):
    player = stdin.readline().rstrip()
    if player[0] not in players:
        players[player[0]] = 1
    else:
        players[player[0]] += 1

for player, count in players.items():
    if count >= 5:
        res.append(player)

if res:
    res.sort()
    print(''.join(res))
else:
    print("PREDAJA")
```

<br>

### 💾 느낀점

세고, 거르고, 정렬해서 붙이는 아주 기본적인 흐름이라 손이 가는 대로 풀렸다.
출력 형식(공백 없이 이어 붙이기, 못 뽑으면 특정 문구)만 놓치지 않으면 되는 문제였다.
