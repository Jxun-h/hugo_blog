---
author: ["Jxun-h"]
title: "[BOJ] 20839 Betygsättning with Python"
date: "2026-12-16 09:02:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20839" target="_blank">BOJ 20839 Betygsättning</a>

<br>

### 💡 조건

1.  **A 기준 x개, C 기준 y개, E 기준 z개**가 있고, 학생이 만족한 개수가 주어진다.

2.  **E를 모두 만족하면 E**, **C와 E를 모두면 C**, **셋 다 모두면 A** 다.

3.  **E 전부와 C의 절반 이상**이면 D, **E·C 전부와 A의 절반 이상**이면 B다.

4.  받을 **등급**을 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10 10 10
9 10 10
```

#### 실행결과 1

```py
B
```

#### 예제 2

```py
10 10 10
0 4 10
```

#### 실행결과 2

```py
E
```

<br>

### ⌨️ 문제 풀이

1.  조건이 겹치므로 **높은 등급부터** 확인해야 한다.

2.  A는 세 종류를 모두 만족한 경우다.

    ```py
    if x1 <= x2 and y1 <= y2 and z1 <= z2:
        print('A')
    ```

3.  B는 **A의 절반 이상** + C·E 전부이므로 `x1/2 <= x2` 를 쓴다.

4.  이어서 C(= C·E 전부), D(= C의 절반 이상 + E 전부), 나머지는 E다.

5.  순서를 지키면 각 가지에서 **앞 조건이 이미 걸러져** 있어 조건이 짧아진다.

6.  학생이 최소 E는 받는다고 보장돼 있어 마지막 `else` 가 E가 된다.

<br>

### 🖥 소스 코드

```py
x1, y1, z1 = map(int, input().split())
x2, y2, z2 = map(int, input().split())

if x1 <= x2 and y1 <= y2 and z1 <= z2:
    print('A')
elif x1/2 <= x2 and y1 <= y2 and z1 <= z2: 
    print('B')
elif y1 <= y2 and z1 <= z2: 
    print('C')
elif y1/2 <= y2 and z1 <= z2:
    print('D')
else: 
    print('E')
```

<br>

### 💾 느낀점

등급 조건이 포함 관계라 높은 쪽부터 확인하는 순서가 곧 정답이었다.
"절반 이상"이 들어가는 B와 D만 따로 챙기면 나머지는 자연스럽게 걸러진다.
