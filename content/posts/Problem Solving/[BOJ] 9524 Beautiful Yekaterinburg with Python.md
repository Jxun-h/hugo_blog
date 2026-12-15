---
author: ["Jxun-h"]
title: "[BOJ] 9524 Beautiful Yekaterinburg with Python"
date: "2026-12-15 18:55:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9524" target="_blank">BOJ 9524 Beautiful Yekaterinburg</a>

<br>

### 💡 조건

1.  예카테린부르크가 세워진 해는 **1723년**이다.

2.  자리 번호 D(1~4)가 주어지면 그 해의 **D번째 자리 숫자**를 출력한다.

3.  자리는 앞에서부터 1, 2, 3, 4다.

4.  **구현, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
2
```

#### 실행결과 2

```py
7
```

<br>

### ⌨️ 문제 풀이

1.  답이 되는 연도가 고정이므로 **문자열로 적어 두고 자리만 꺼내면** 된다.

    ```py
    arr = list('1723')
    print(arr[idx-1])
    ```

2.  자리 번호는 1부터 시작하고 인덱스는 0부터이므로 1을 뺀다.

3.  문제에 연도가 적혀 있지 않아 **도시의 설립 연도를 찾아봐야** 풀 수 있는 문제다.
    계산이 아니라 자료 조사가 먼저인 셈이다.

4.  `'1723'[idx-1]` 처럼 문자열에 바로 인덱스를 써도 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

idx = int(stdin.readline().rstrip())

arr = list('1723')

print(arr[idx-1])
```

<br>

### 💾 느낀점

문제에 답이 적혀 있지 않은 경우는 처음이라, 찾아보는 것부터가 풀이의 일부였다.
막상 알고 나면 인덱스 하나 꺼내는 것이 전부인, 농담 같은 문제였다.
