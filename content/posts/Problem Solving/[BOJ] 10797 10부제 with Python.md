---
author: ["Jxun-h"]
title: "[BOJ] 10797 10부제 with Python"
date: "2026-12-09 11:07:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10797" target="_blank">BOJ 10797 10부제</a>

<br>

### 💡 조건

1.  자동차 번호의 **일의 자리**가 날짜의 일의 자리와 같으면 10부제 위반이다.

2.  날짜의 일의 자리와 자동차 5대의 번호가 주어진다.

3.  **위반 차량의 대수**를 출력한다.

4.  모든 수는 0에서 9 사이다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
1 2 3 4 5
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
3
1 2 3 5 3
```

#### 실행결과 2

```py
2
```

#### 예제 3

```py
5
1 3 0 7 4
```

#### 실행결과 3

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  5개 중에 날짜와 같은 수가 몇 개인지 세면 된다.

2.  `Counter` 로 숫자별 개수를 한 번에 센 뒤, 날짜에 해당하는 값을 꺼낸다.

    ```py
    from collections import Counter as cc
    print(cc(cars)[days])
    ```

3.  `Counter` 는 **없는 열쇠를 꺼내도 0을 돌려준다.**
    그래서 해당 숫자가 하나도 없을 때를 따로 처리하지 않아도 된다.

4.  일반 사전이었다면 없는 열쇠에서 오류가 났을 것이다.

5.  `list.count()` 를 쓰는 방법도 있고, 대수가 5개뿐이라 어느 쪽이든 차이는 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import Counter as cc

days = int(stdin.readline().rstrip())
cars = list(map(int, stdin.readline().rstrip().split()))

print(cc(cars)[days])
```

<br>

### 💾 느낀점

`Counter` 가 없는 값에 0을 돌려준다는 성질이 조건문 하나를 없애 줬다.
세는 문제에서 어떤 도구를 고르느냐에 따라 예외 처리가 필요하기도, 필요 없기도 하다는 걸 확인했다.
