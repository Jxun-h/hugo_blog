---
author: ["Jxun-h"]
title: "[BOJ] 2752 세수정렬 with Python"
date: "2026-12-09 08:50:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2752" target="_blank">BOJ 2752 세수정렬</a>

<br>

### 💡 조건

1.  정수 세 개가 주어지면 **가장 작은 수, 그 다음 수, 가장 큰 수**를 차례대로 출력한다.

2.  각 수는 1 이상 1,000,000 이하이고 **모두 다르다.**

3.  **정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 1 2
```

#### 실행결과 1

```py
1 2 3
```

<br>

### ⌨️ 문제 풀이

1.  한 줄로 들어오므로 `split()` 으로 받아 정렬하면 끝이다.

    ```py
    arr = sorted(list(map(int, stdin.readline().split())))

    print(arr[0], arr[1], arr[2])
    ```

2.  수가 셋뿐이라 조건문으로 직접 비교해도 되지만, 정렬이 훨씬 짧고 틀릴 여지가 없다.

3.  출력은 공백으로 구분해 한 줄에 찍는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = sorted(list(map(int, stdin.readline().split())))

print(arr[0], arr[1], arr[2])
```

<br>

### 💾 느낀점

세 수를 조건문으로 비교하는 코드를 짜다 보면 경우를 빠뜨리기 쉬운데,
정렬을 쓰면 그런 실수가 아예 생기지 않는다.
