---
author: ["Jxun-h"]
title: "[BOJ] 6749 Next in line with Python"
date: "2026-12-15 18:40:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/6749" target="_blank">BOJ 6749 Next in line</a>

<br>

### 💡 조건

1.  세 아이의 나이가 **등차수열**을 이룬다.

2.  막내의 나이 Y와 둘째의 나이 M이 주어질 때 **맏이의 나이**를 출력한다.

3.  Y는 0 이상 50 이하, M은 Y 이상 50 이하다.

4.  **구현, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
12
15
```

#### 실행결과 1

```py
18
```

<br>

### ⌨️ 문제 풀이

1.  공차는 `M - Y` 이므로 맏이는 `M + (M - Y)` 다.

2.  식을 풀어 쓰면 `2M - Y` 가 된다.

    ```py
    print(m + m - y)
    ```

3.  입력이 두 줄로 나뉘어 들어오므로 각각 읽어 정수로 바꿨다.

4.  Y와 M이 같으면 공차가 0이라 세 아이의 나이가 모두 같다. 식이 그대로 처리한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

y = int(stdin.readline().rstrip())
m = int(stdin.readline().rstrip())

print(m + m - y)
```

<br>

### 💾 느낀점

등차수열의 다음 항을 구하는 가장 짧은 형태의 문제였다.
앞서 푼 2997(네 번째 수)과 같은 성질을 쓰는데, 빠진 항이 끝에 있다는 점만 다르다.
