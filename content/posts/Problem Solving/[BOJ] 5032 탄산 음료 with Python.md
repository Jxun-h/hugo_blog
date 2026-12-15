---
author: ["Jxun-h"]
title: "[BOJ] 5032 탄산 음료 with Python"
date: "2026-12-15 18:22:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5032" target="_blank">BOJ 5032 탄산 음료</a>

<br>

### 💡 조건

1.  가지고 있던 빈 병 **e개**, 주운 빈 병 **f개** 가 있다.

2.  빈 병 **c개**를 모으면 새 병 하나로 바꿔 준다. 마신 뒤에는 다시 빈 병이 된다.

3.  탄산 음료를 **몇 개 마실 수 있는지** 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
9 0 3
```

#### 실행결과 1

```py
4
```

#### 예제 2

```py
5 5 2
```

#### 실행결과 2

```py
9
```

<br>

### ⌨️ 문제 풀이

1.  빈 병을 c개씩 바꿔 마시고, **마신 만큼 빈 병이 다시 생긴다.**
    더 바꿀 수 없을 때까지 반복한다.

2.  한 번에 바꿀 수 있는 개수는 `빈 병 // c` 다. 그만큼 마시고, 쓴 병을 빼고, 새로 생긴 빈 병을 더한다.

    ```py
    ans += empty // c
    temp = empty // c
    empty %= c
    empty += temp
    ```

3.  나머지(`empty %= c`)는 아직 못 바꾼 병이고, 거기에 방금 마신 개수를 더하면 다음 회차의 빈 병 수가 된다.

4.  `empty // c` 가 0이 되면 더 바꿀 수 없으므로 멈춘다.

5.  e와 f를 따로 쓸 일이 없어 처음에 더해 하나로 합쳤다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

e, f, c = map(int, stdin.readline().split())
empty = e + f
ans = 0
while empty // c > 0:
    ans += empty // c
    temp = empty // c
    empty %= c
    empty += temp

print(ans)
```

<br>

### 💾 느낀점

마신 병이 다시 재료가 되는 구조라, 한 번에 계산하려 하면 식이 복잡해진다.
남은 병과 새로 생긴 병을 더해 가며 도는 방식이 문제 설명과 그대로 맞아 생각할 거리가 적었다.
