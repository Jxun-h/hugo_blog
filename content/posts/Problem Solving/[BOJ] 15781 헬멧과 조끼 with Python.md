---
author: ["Jxun-h"]
title: "[BOJ] 15781 헬멧과 조끼 with Python"
date: "2026-12-10 09:30:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15781" target="_blank">BOJ 15781 헬멧과 조끼</a>

<br>

### 💡 조건

1.  헬멧의 개수 N과 조끼의 개수 M이 주어진다. (각각 1000 이하의 자연수)

2.  둘째 줄에 헬멧의 방어력, 셋째 줄에 조끼의 방어력이 주어진다. (각 10억 이하의 자연수)

3.  헬멧과 조끼를 **각각 최대 한 개씩** 입을 수 있다.

4.  얻을 수 있는 **방어력의 최댓값**을 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 7
10 60 15 20 7
1 2 3 7 5 1 3
```

#### 실행결과 1

```py
67
```

#### 예제 2

```py
2 3
1 1000000000
20 18 1000000000
```

#### 실행결과 2

```py
2000000000
```

<br>

### ⌨️ 문제 풀이

1.  헬멧과 조끼는 서로 영향을 주지 않으므로 **각각 가장 좋은 것**을 고르면 된다.

2.  두 줄에서 각각 최댓값을 구해 더하면 끝이다.

    ```py
    print((max(list(map(int, stdin.readline().split())))
           + max(list(map(int, stdin.readline().split())))))
    ```

3.  개수 N과 M은 읽어 두기만 하고 실제로는 쓰지 않는다. `split()` 이 개수를 알아서 맞춰 주기 때문이다.

4.  방어력이 10억까지지만 둘을 더해도 파이썬에서는 자료형을 신경 쓸 일이 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())

print((max(list(map(int, stdin.readline().split()))) + max(list(map(int, stdin.readline().split())))))
```

<br>

### 💾 느낀점

고르는 문제처럼 보이지만 두 선택이 독립이라 최댓값 두 개를 더하면 끝났다.
입력에 주어진 개수를 쓰지 않아도 되는 구조라, 읽는 코드가 더 짧아졌다.
