---
author: ["Jxun-h"]
title: "[BOJ] 2438 별 찍기 - 1 with Python"
date: "2026-12-15 17:20:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2438" target="_blank">BOJ 2438 별 찍기 - 1</a>

<br>

### 💡 조건

1.  N이 주어지면 첫째 줄에 별 1개, 둘째 줄에 별 2개, N번째 줄에 별 N개를 찍는다.

2.  N은 1 이상 100 이하이다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
```

#### 실행결과 1

```py
*
**
***
****
*****
```

<br>

### ⌨️ 문제 풀이

1.  i번째 줄에 별이 i개이므로 **1부터 N까지 반복**하면서 그 수만큼 찍으면 된다.

2.  파이썬은 문자열에 정수를 곱하면 그 횟수만큼 이어 붙여 준다.
    반복문을 한 겹 더 쓰지 않아도 된다.

    ```py
    print('*' * i)
    ```

3.  `range(1, n + 1)` 로 돌려 1부터 시작하게 맞췄다.

4.  N이 100이라 출력량이 적어 `print` 를 그대로 써도 문제없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
for i in range(1, int(stdin.readline()) + 1):
    print('*' * i)
```

<br>

### 💾 느낀점

별 찍기는 반복문을 처음 배울 때 하는 연습인데, 파이썬의 문자열 곱하기를 쓰면 한 줄로 줄어든다.
줄 번호와 별 개수가 같다는 규칙만 찾으면 나머지는 그대로 옮겨 적는 일이었다.
