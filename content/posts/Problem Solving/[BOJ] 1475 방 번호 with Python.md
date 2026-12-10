---
author: ["Jxun-h"]
title: "[BOJ] 1475 방 번호 with Python"
date: "2026-12-10 09:18:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "그리디", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1475" target="_blank">BOJ 1475 방 번호</a>

<br>

### 💡 조건

1.  방 번호 N이 주어진다. (N ≤ 1,000,000)

2.  플라스틱 숫자는 **0번부터 9번까지 하나씩** 들어 있는 세트로 판다.

3.  **6은 9를 뒤집어 쓸 수 있고, 9도 6을 뒤집어 쓸 수 있다.**

4.  필요한 세트 개수의 **최솟값**을 출력한다.

5.  **구현, 그리디 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
9999
```

#### 실행결과 1

```py
2
```

#### 예제 2

```py
122
```

#### 실행결과 2

```py
2
```

#### 예제 3

```py
12635
```

#### 실행결과 3

```py
1
```

#### 예제 4

```py
888888
```

#### 실행결과 4

```py
6
```

<br>

### ⌨️ 문제 풀이

1.  세트를 한 개 가진 상태에서 시작해, **필요한 숫자가 없을 때만 세트를 하나 더 사는** 방식으로 풀었다.

2.  가진 숫자의 개수는 딕셔너리로 관리한다. 세트를 살 때마다 0부터 9까지 모두 하나씩 늘린다.

    ```py
    card_set = {x:1 for x in range(10)}
    ```

3.  6이나 9가 필요하면 **6을 먼저 쓰고, 없으면 9를 쓴다.** 둘은 서로 대신할 수 있으므로 한 묶음처럼 다룬다.

    ```py
    if card_set[6]:
        card_set[6] -= 1
    elif card_set[9]:
        card_set[9] -= 1
    ```

4.  그 외의 숫자는 남아 있으면 쓰고, 없으면 세트를 하나 더 사서 쓴다.

5.  방 번호를 문자열로 받아 한 글자씩 보면 자릿수를 따로 셀 필요가 없다.

6.  6과 9의 개수를 합쳐 둘로 나누어 올림하는 방법과 결과는 같지만, 이쪽은 숫자를 하나씩 꺼내 쓰는 과정을 그대로 옮긴 형태다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = stdin.readline().rstrip()
card_cnt = 1
card_set = {x:1 for x in range(10)}

for i in n:
    if int(i) == 6 or int(i) == 9:
        if card_set[6]:
            card_set[6] -= 1
        elif card_set[9]:
            card_set[9] -= 1
        else:
            card_cnt += 1
            for j in range(10):
                card_set[j] += 1

            card_set[int(i)] -= 1

    elif card_set[int(i)]:
        card_set[int(i)] -= 1

    else:
        card_cnt += 1
        for j in range(10):
            card_set[j] += 1
        card_set[int(i)] -= 1

print(card_cnt)
```

<br>

### 💾 느낀점

6과 9를 한 묶음으로 보는 것이 이 문제의 전부인데, 세트를 사는 과정을 그대로 흉내 내는 쪽을 택했다.
식으로 접으면 훨씬 짧아지지만, 조건을 잘못 접을 위험이 없다는 점에서는 이 방식도 나쁘지 않았다고 생각한다.
