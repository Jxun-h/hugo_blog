---
author: ["Jxun-h"]
title: "[BOJ] 3052 나머지 with Python"
date: "2026-12-15 20:30:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3052" target="_blank">BOJ 3052 나머지</a>

<br>

### 💡 조건

1.  수 **10개**를 입력받는다.

2.  각각을 **42로 나눈 나머지**를 구한다.

3.  **서로 다른 나머지가 몇 개**인지 출력한다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
2
3
4
5
6
7
8
9
10
```

#### 실행결과 1

```py
10
```

#### 예제 2

```py
42
84
252
420
840
126
42
84
420
126
```

#### 실행결과 2

```py
1
```

#### 예제 3

```py
39
40
41
42
43
44
82
83
84
85
```

#### 실행결과 3

```py
6
```

<br>

### ⌨️ 문제 풀이

1.  나머지를 구해 **집합**에 넣으면 중복이 자동으로 사라진다.

    ```py
    ans = set()
    for i in range(10):
        ans.add(int(stdin.readline()) % 42)
    print(len(ans))
    ```

2.  집합의 크기가 곧 서로 다른 값의 개수다.

3.  리스트에 담고 중복을 직접 확인할 수도 있지만, 집합을 쓰면 그 과정이 필요 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

ans = set()
for i in range(10):
    ans.add(int(stdin.readline()) % 42)

print(len(ans))
```

<br>

### 💾 느낀점

중복을 없애는 일은 집합 한 줄이면 된다는 걸 보여 주는 기본 문제였다.
자료구조를 고르는 것만으로 코드가 줄어드는 경우라 기억해 둘 만하다.
