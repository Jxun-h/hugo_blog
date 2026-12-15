---
author: ["Jxun-h"]
title: "[BOJ] 10178 할로윈의 사탕 with Python"
date: "2026-12-15 19:00:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10178" target="_blank">BOJ 10178 할로윈의 사탕</a>

<br>

### 💡 조건

1.  사탕의 개수 c와 형제의 수 v가 주어진다.

2.  형제들이 **똑같이 나눠 가질 수 있는 개수**와 **아버지에게 남는 개수**를 출력한다.

3.  출력 형식은 `You get _ piece(s) and your dad gets _ piece(s).` 다.

4.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
22 3
15 5
99 8
7 4
101 5
```

#### 실행결과 1

```py
You get 7 piece(s) and your dad gets 1 piece(s).
You get 3 piece(s) and your dad gets 0 piece(s).
You get 12 piece(s) and your dad gets 3 piece(s).
You get 1 piece(s) and your dad gets 3 piece(s).
You get 20 piece(s) and your dad gets 1 piece(s).
```

<br>

### ⌨️ 문제 풀이

1.  한 사람이 받는 개수는 **몫**, 남는 개수는 **나머지**다.

    ```py
    print("You get {} piece(s) and your dad gets {} piece(s).".format(a // b, a % b))
    ```

2.  `divmod(a, b)` 로 몫과 나머지를 한 번에 구할 수도 있다.

3.  c와 v가 모두 양수라 0으로 나눌 걱정은 없다.

4.  문장의 마침표와 `piece(s)` 표기까지 그대로 맞춰야 한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for step in range(int(stdin.readline().rstrip())):
    a, b = map(int, stdin.readline().rstrip().split())

    print("You get {} piece(s) and your dad gets {} piece(s).".format(int(a // b), int(a % b)))
```

<br>

### 💾 느낀점

몫과 나머지를 한 번에 묻는 가장 전형적인 문제였다.
출력 문장이 길어 형식을 옮기는 데 더 신경이 쓰였다.
