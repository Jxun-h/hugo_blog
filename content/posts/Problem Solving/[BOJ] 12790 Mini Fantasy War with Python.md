---
author: ["Jxun-h"]
title: "[BOJ] 12790 Mini Fantasy War with Python"
date: "2026-12-09 17:20:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/12790" target="_blank">BOJ 12790 Mini Fantasy War</a>

<br>

### 💡 조건

1.  테스트 케이스마다 **기본 능력치 4종**(HP, MP, 공격력, 방어력)과 **장비로 인한 증감량 4종**이 주어진다.

2.  최종 능력치는 기본값과 증감량의 합이다.

3.  **HP와 MP는 1보다 작으면 1**, **공격력은 0보다 작으면 0** 으로 본다. 방어력은 음수여도 그대로 둔다.

4.  전투력은 `1 × HP + 5 × MP + 2 × 공격력 + 2 × 방어력` 이다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
100 100 100 100 0 0 0 0
10 20 30 40 40 30 20 10
100 100 100 100 -200 0 400 400
```

#### 실행결과 1

```py
1000
500
2501
```

<br>

### ⌨️ 문제 풀이

1.  식 자체는 단순하고, **하한을 어디에 두느냐**만 틀리지 않으면 되는 문제다.

2.  한 줄에 여덟 개가 들어오므로 한 번에 받아 기본값과 증감량으로 나눴다.

3.  HP와 MP는 합이 1 미만이면 1로, 공격력은 0 미만이면 0으로 맞춘다.

    ```py
    hp = hp + _hp if hp + _hp > 0 else 1
    mp = mp + _mp if mp + _mp > 0 else 1
    s = s + _s if s + _s > -1 else 0
    ```

4.  방어력만 하한이 없으므로 그대로 더한다.

5.  마지막으로 가중치를 곱해 더하면 전투력이 나온다.

    ```py
    print(1 * hp + 5 * mp + 2 * s + 2 * d)
    ```

6.  조건부 표현식으로 한 줄에 담았는데, 값의 범위가 좁은 만큼 이 정도가 읽기에도 무리가 없었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for _ in range(int(stdin.readline())):
    hp, mp, s, d, _hp, _mp, _s, _d = map(int, stdin.readline().split())
    hp = hp + _hp if hp + _hp > 0 else 1
    mp = mp + _mp if mp + _mp > 0 else 1
    s = s + _s if s + _s > -1 else 0
    d = d + _d
    
    print(1 * hp + 5 * mp + 2 * s + 2 * d)
    
```

<br>

### 💾 느낀점

문제 설명이 긴 것에 비해 할 일은 하한 처리와 가중합뿐이었다.
능력치마다 하한이 다른 점이 함정이라, 조건을 옮겨 적을 때 한 번 더 확인했다.
