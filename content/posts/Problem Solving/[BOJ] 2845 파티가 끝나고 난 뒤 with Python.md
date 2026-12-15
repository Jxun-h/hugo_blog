---
author: ["Jxun-h"]
title: "[BOJ] 2845 파티가 끝나고 난 뒤 with Python"
date: "2026-12-15 17:58:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2845" target="_blank">BOJ 2845 파티가 끝나고 난 뒤</a>

<br>

### 💡 조건

1.  1m²당 사람 수 **L** 과 장소의 넓이 **P** 가 주어진다.

2.  신문 기사 5개에 적힌 참가자 수가 주어진다.

3.  각 기사의 수가 실제(L × P)보다 **몇 명 더 많거나 적은지**를 한 줄에 출력한다.

4.  L은 10 이하, P는 1,000 이하다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 10
10 10 10 10 10
```

#### 실행결과 1

```py
0 0 0 0 0 
```

#### 예제 2

```py
5 20
99 101 1000 0 97
```

#### 실행결과 2

```py
-1 1 900 -100 -3 
```

<br>

### ⌨️ 문제 풀이

1.  실제 참가자 수는 **L × P** 다. 먼저 구해 둔다.

    ```py
    num_of_human = int(l) * int(p)
    ```

2.  기사마다 적힌 수에서 실제 수를 빼면 차이가 된다.
    기사가 더 많이 적었으면 양수, 적게 적었으면 음수가 나온다.

3.  출력은 한 줄에 다섯 개이므로 `print` 에 `end=' '` 를 줘서 이어 찍었다.

    ```py
    print(human - num_of_human, end=' ')
    ```

4.  이 방식은 줄 끝에 공백이 하나 남지만 채점에는 영향이 없었다.
    `print(*결과)` 로 한 번에 찍으면 공백이 남지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

ipt = stdin.readline

l, p = ipt().rstrip().split()
num_of_human = int(l) * int(p)

article_human = list(map(int, ipt().rstrip().split()))

for human in article_human:
    print(human - num_of_human, end=' ')
```

<br>

### 💾 느낀점

빼기만 하면 되는 문제라 계산보다 출력 방식을 어떻게 할지가 전부였다.
`end` 로 이어 찍는 버릇이 있었는데, 리스트로 모아 한 번에 출력하는 쪽이 더 깔끔하다는 생각이 든다.
