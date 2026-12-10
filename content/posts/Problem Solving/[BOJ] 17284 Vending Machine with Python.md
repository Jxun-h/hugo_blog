---
author: ["Jxun-h"]
title: "[BOJ] 17284 Vending Machine with Python"
date: "2026-12-10 09:52:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17284" target="_blank">BOJ 17284 Vending Machine</a>

<br>

### 💡 조건

1.  5000원을 가지고 자판기에서 음료를 산다.

2.  버튼 1은 **500원**, 버튼 2는 **800원**, 버튼 3은 **1000원**이다.

3.  누른 버튼 값이 순서대로 주어질 때 **거스름돈**을 출력한다.

4.  가진 돈을 초과하도록 누르는 일은 없다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 2 3
```

#### 실행결과 1

```py
2700
```

<br>

### ⌨️ 문제 풀이

1.  버튼과 가격의 대응을 **딕셔너리**로 두면 조건문이 필요 없다.

    ```py
    price = {
        1: 500,
        2: 800,
        3: 1000,
    }
    ```

2.  5000원에서 시작해 눌린 버튼의 가격을 차례로 뺀다.

    ```py
    for step in list(map(int, stdin.readline().rstrip().split())):
        k -= price[step]
    ```

3.  남은 값이 곧 거스름돈이다.

4.  돈을 초과하는 입력이 없다고 했으므로 음수가 되는 경우를 막지 않아도 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
price = {
    1: 500,
    2: 800,
    3: 1000,
}
k = 5000
for step in list(map(int, stdin.readline().rstrip().split())):
    k -= price[step]
print(k)
```

<br>

### 💾 느낀점

값이 세 개뿐이라 조건문으로 적어도 되지만, 딕셔너리로 두니 반복문 안이 한 줄로 끝났다.
대응 관계가 고정된 값들은 표로 두는 편이 나중에 고치기도 쉬운 것 같다.
