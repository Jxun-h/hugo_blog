---
author: ["Jxun-h"]
title: "[BOJ] 17479 정식당 with Python"
date: "2026-12-10 09:55:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17479" target="_blank">BOJ 17479 정식당</a>

<br>

### 💡 조건

1.  일반메뉴 A개, 특별메뉴 B개, 서비스메뉴 C개의 이름과 가격이 주어진다.

2.  **특별메뉴**는 일반메뉴에서 **총 20,000원 이상** 주문해야 시킬 수 있다.

3.  **서비스메뉴**는 일반·특별메뉴 합이 **50,000원 이상**이어야 하고, **단 하나만** 주문할 수 있다.

4.  주문 목록이 주어질 때 **올바른 주문이면 `Okay`**, 아니면 `No` 를 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 2 3
noodle 10000
tteokbokki 5000
sundae 7000
cutlet 12000
friedrice 8000
dumpling
potatochips
fishcake
6
noodle
noodle
cutlet
friedrice
cutlet
potatochips
```

#### 실행결과 1

```py
Okay
```

<br>

### ⌨️ 문제 풀이

1.  주문은 **순서대로 들어오지만 조건은 나중에 충족될 수도** 있다.
    그래서 아직 조건을 못 채운 주문은 따로 쌓아 두었다가 마지막에 다시 본다.

    ```py
    if price[0] >= 20000:
        price[1] += menu_data[order_name][0]
    else:
        menu_stack.append(order_name)
    ```

2.  메뉴 이름과 가격, 그리고 종류(`n`·`sp`·`se`)를 딕셔너리 하나에 담아 두면 주문을 볼 때 종류를 바로 알 수 있다.

3.  일반메뉴는 조건이 없으므로 바로 더한다.

4.  서비스메뉴는 **총액이 다 정해진 뒤에야** 판단할 수 있으므로 무조건 미뤄 둔다.

5.  주문을 다 읽은 뒤 쌓아 둔 것을 꺼내며 조건을 확인한다. 하나라도 못 채우면 `No` 다.

6.  서비스메뉴는 하나만 가능하므로 이미 받았는지를 표시해 두고 두 번째부터는 거절한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a, b, c = map(int, stdin.readline().split())
menu_stack = []
menu_data = {}

for _ in range(a):
    menu_name = stdin.readline().rstrip().split()
    if menu_name[0] not in menu_data:
        menu_data[menu_name[0]] = (int(menu_name[1]), 'n')

for _ in range(b):
    menu_name = stdin.readline().rstrip().split()
    if menu_name[0] not in menu_data:
        menu_data[menu_name[0]] = (int(menu_name[1]), 'sp')

for _ in range(c):
    menu_name = stdin.readline().rstrip()
    if menu_name not in menu_data:
        menu_data[menu_name] = (0, 'se')

n = int(stdin.readline())
price = [0, 0]

for _ in range(n):
    order_name = stdin.readline().rstrip()
    if menu_data[order_name][1] == 'n':
        price[0] += menu_data[order_name][0]

    elif menu_data[order_name][1] == 'sp':
        if price[0] >= 20000:
            price[1] += menu_data[order_name][0]
        else:
            menu_stack.append(order_name)

    elif menu_data[order_name][1] == 'se':
        menu_stack.append(order_name)

tf, service = True, False
while menu_stack:
    order_name = menu_stack.pop()

    if menu_data[order_name][1] == 'sp':
        if price[0] >= 20000:
            price[1] += menu_data[order_name][0]
        else:
            tf = False
            break

    elif menu_data[order_name][1] == 'se':
        if sum(price) >= 50000 and service is False:
            service = True
            continue
        else:
            tf = False
            break

print('Okay' if tf else 'No')
```

<br>

### 💾 느낀점

주문 순서가 조건을 가르는 문제라, 지금 판단할 수 없는 것을 미뤄 두는 구조가 필요했다.
미뤄 둔 것을 마지막에 한 번만 다시 보면 된다는 점이 이 풀이를 단순하게 만들어 줬다.
