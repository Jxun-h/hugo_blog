---
author: ["Jxun-h"]
title: "[BOJ] 18408 3 つの整数 (Three Integers) with Python"
date: "2026-12-10 10:05:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/18408" target="_blank">BOJ 18408 3 つの整数 (Three Integers)</a>

<br>

### 💡 조건

1.  세 정수 A, B, C가 주어지고 각각 **1 또는 2** 다.

2.  1과 2 중 **개수가 많은 쪽**을 출력한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 2 1
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
2 2 2
```

#### 실행결과 2

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  값이 셋뿐이고 종류가 둘이므로, 한쪽의 개수만 세면 나머지는 저절로 정해진다.

2.  `count` 로 1과 2의 개수를 각각 세어 비교했다.

    ```py
    print(1 if data.count(1) > data.count(2) else 2)
    ```

3.  세 개 중 같은 값이 두 개 이상 있으므로 **동점은 생기지 않는다.**

4.  합을 보고 판단해도 된다. 합이 4 이하면 1이 많고, 5 이상이면 2가 많다.

<br>

### 🖥 소스 코드

```py
data = list(map(int, input().split()))
print(1 if data.count(1) > data.count(2) else 2)
```

<br>

### 💾 느낀점

값이 세 개뿐이라 어떤 방법으로 세도 되는 문제였다.
동점이 생길 수 없다는 점을 먼저 확인해 두면 조건을 하나 줄일 수 있다.
