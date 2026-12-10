---
author: ["Jxun-h"]
title: "[BOJ] 17388 와글와글 숭고한 with Python"
date: "2026-12-10 09:55:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17388" target="_blank">BOJ 17388 와글와글 숭고한</a>

<br>

### 💡 조건

1.  숭실대·고려대·한양대의 참여도 S, K, H가 주어진다. (0 ≤ S, K, H ≤ 100, 세 값은 모두 다르다)

2.  세 값의 **합이 100 이상**이면 `OK` 를 출력한다.

3.  100 미만이면 **참여도가 가장 낮은 대학**의 이름(`Soongsil`·`Korea`·`Hanyang`)을 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
31 41 59
```

#### 실행결과 1

```py
OK
```

#### 예제 2

```py
1 2 3
```

#### 실행결과 2

```py
Soongsil
```

#### 예제 3

```py
19 8 9
```

#### 실행결과 3

```py
Korea
```

#### 예제 4

```py
45 33 21
```

#### 실행결과 4

```py
Hanyang
```

<br>

### ⌨️ 문제 풀이

1.  세 값을 리스트로 받아 **최솟값의 위치**를 찾으면 어느 대학인지 바로 알 수 있다.

    ```py
    msg = 'Soongsil Korea Hanyang'.split(' ')[arr.index(min(arr))]
    ```

2.  입력 순서가 곧 대학 순서이므로 이름을 같은 순서로 늘어놓고 인덱스로 꺼냈다.

3.  세 값이 모두 다르다고 했으므로 최솟값이 둘 이상인 경우를 걱정하지 않아도 된다.

4.  합이 100 이상인지 먼저 보고, 아니면 미리 구해 둔 이름을 출력한다.

5.  이름을 공백으로 구분한 문자열에서 잘라 쓰면 리스트를 따로 만들지 않아도 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = list(map(int, stdin.readline().split()))
msg = 'Soongsil Korea Hanyang'.split(' ')[arr.index(min(arr))]

if sum(arr) >= 100:
    print('OK')
else:
    print(msg)
```

<br>

### 💾 느낀점

조건문 하나로 끝나는 문제인데, 최솟값의 위치로 이름을 고르는 부분을 한 줄로 적을 수 있어 깔끔했다.
입력 순서와 이름 순서가 같다는 점을 이용한 풀이라, 순서가 어긋나면 바로 틀리는 구조이기도 하다.
