---
author: ["Jxun-h"]
title: "[BOJ] 6840 Who is in the middle？ with Python"
date: "2026-12-15 18:46:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/6840" target="_blank">BOJ 6840 Who is in the middle?</a>

<br>

### 💡 조건

1.  그릇 세 개의 무게가 한 줄에 하나씩 주어진다.

2.  무게가 **중간인 그릇**의 무게를 출력한다.

3.  무게는 100 미만의 양의 정수다.

4.  **구현, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10
5
8
```

#### 실행결과 1

```py
8
```

<br>

### ⌨️ 문제 풀이

1.  세 수를 정렬하면 가운데 값이 곧 답이다.

    ```py
    a.sort()
    print(a[1])
    ```

2.  조건문으로 가운데 값을 찾으려면 경우가 여섯 가지라 길어진다.
    정렬 한 번이 훨씬 짧다.

3.  `sorted(a)[1]` 로 써도 같다. 원본을 남겨 둬야 할 때는 이쪽이 낫다.

4.  세 수의 합에서 최댓값과 최솟값을 빼는 방법(`sum(a) - max(a) - min(a)`)도 있다.

<br>

### 🖥 소스 코드

```py
a = []
for _ in range(3):
    a.append(int(input()))

a.sort()
print(a[1])
```

<br>

### 💾 느낀점

가운데 값을 찾는 문제는 정렬해 버리면 끝난다는 것을 보여 주는 가장 작은 예였다.
개수가 적을수록 오히려 조건문으로 풀고 싶어지는데, 정렬이 더 짧고 실수도 적다.
