---
author: ["Jxun-h"]
title: "[BOJ] 11948 과목선택 with Python"
date: "2026-12-09 17:20:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11948" target="_blank">BOJ 11948 과목선택</a>

<br>

### 💡 조건

1.  물리, 화학, 생물, 지구과학, 역사, 지리 여섯 과목의 점수가 한 줄에 하나씩 주어진다. (각 과목 만점 100점)

2.  앞의 **네 과목 중 세 과목**을 고른다.

3.  뒤의 **두 과목 중 한 과목**을 고른다.

4.  선택한 과목 점수의 합이 **가장 높을 때의 합**을 출력한다.

5.  **구현, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
100
34
76
42
10
0
```

#### 실행결과 1

```py
228
```

#### 예제 2

```py
15
21
15
42
15
62
```

#### 실행결과 2

```py
140
```

<br>

### ⌨️ 문제 풀이

1.  두 묶음이 서로 영향을 주지 않으므로 **각각 높은 점수부터 고르면** 그대로 최댓값이 된다.

2.  입력을 받으면서 앞 네 과목과 뒤 두 과목을 다른 리스트에 나눠 담았다.
    앞 리스트가 네 개를 채우면 그다음부터는 뒤 리스트로 보낸다.

    ```py
    if len(mhsj) == 4:
        yz.append(int(stdin.readline().rstrip()))
    else:
        mhsj.append(int(stdin.readline().rstrip()))
    ```

3.  두 리스트를 각각 **내림차순으로 정렬**한다.

4.  앞에서 세 개, 뒤에서 한 개를 더하면 답이다.

    ```py
    print(sum(mhsj[:3]) + yz[0])
    ```

5.  네 과목 중 세 개를 고르는 것은 **가장 낮은 하나를 버리는 것**과 같다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

mhsj = []
yz = []

for x in range(6):
    if len(mhsj) == 4:
        yz.append(int(stdin.readline().rstrip()))
    else:
        mhsj.append(int(stdin.readline().rstrip()))

mhsj = sorted(mhsj, reverse=True)
yz = sorted(yz, reverse=True)

print(sum(mhsj[:3]) + yz[0])
```

<br>

### 💾 느낀점

고르는 문제처럼 보이지만 두 묶음이 독립이라 각각 정렬하면 끝났다.
입력을 받는 반복문 안에서 묶음을 나눈 부분은, 그냥 네 번과 두 번으로 나눠 받는 편이 더 읽기 쉬웠을 것 같기도 하다.
