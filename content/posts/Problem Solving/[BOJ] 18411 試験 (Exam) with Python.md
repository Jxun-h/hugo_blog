---
author: ["Jxun-h"]
title: "[BOJ] 18411 試験 (Exam) with Python"
date: "2026-12-10 10:05:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/18411" target="_blank">BOJ 18411 試験 (Exam)</a>

<br>

### 💡 조건

1.  세 번의 시험 점수 A, B, C가 주어진다. 모두 0 이상 100 이하의 정수다.

2.  성적은 **점수가 높은 두 개의 합**으로 정해진다.

3.  그 합을 출력한다.

4.  **구현, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
70 80 90
```

#### 실행결과 1

```py
170
```

#### 예제 2

```py
70 100 70
```

#### 실행결과 2

```py
170
```

#### 예제 3

```py
70 70 70
```

#### 실행결과 3

```py
140
```

<br>

### ⌨️ 문제 풀이

1.  세 값을 **오름차순으로 정렬**하면 뒤의 두 개가 가장 큰 두 값이다.

    ```py
    arr.sort()
    print(arr[1] + arr[2])
    ```

2.  전체 합에서 최솟값을 빼도 같은 결과가 나온다.

3.  값이 셋뿐이라 정렬 비용은 생각할 필요가 없다.

4.  같은 점수가 있어도 큰 두 개를 고르는 데 문제가 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = list(map(int, stdin.readline().split()))
arr.sort()
print(arr[1] + arr[2])
```

<br>

### 💾 느낀점

가장 큰 두 값을 고르는 문제는 정렬하거나 최솟값을 빼는 두 가지 방법이 있는데, 여기서는 정렬이 더 눈에 잘 들어왔다.
