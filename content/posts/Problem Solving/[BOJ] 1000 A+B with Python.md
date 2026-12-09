---
author: ["Jxun-h"]
title: "[BOJ] 1000 A+B with Python"
date: "2026-12-09 10:51:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1000" target="_blank">BOJ 1000 A+B</a>

<br>

### 💡 조건

1.  두 정수 A와 B를 입력받아 **A+B** 를 출력한다.

2.  A와 B는 0보다 크고 10보다 작다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 2
```

#### 실행결과 1

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  한 줄에 두 수가 공백으로 구분돼 오므로 `split()` 으로 나눈다.

2.  나눈 조각을 `map(int, ...)` 로 한꺼번에 정수로 바꾼다.

3.  두 수를 따로 변수에 받는 대신 **`sum` 에 그대로 넘겼다.**
    수의 개수가 늘어나도 그대로 동작한다.

    ```py
    print(sum(map(int, input().split())))
    ```

4.  입력이 한 줄뿐이라 `input()` 으로 충분하다.

5.  `split()` 은 개행과 앞뒤 공백을 알아서 걸러 주므로 따로 다듬지 않아도 된다.

<br>

### 🖥 소스 코드

```py
print(sum(map(int, input().split())))
```

<br>

### 💾 느낀점

가장 먼저 푸는 문제지만, 입력을 나누고 형을 바꾸고 계산하는 세 단계가 전부 들어 있다.
이 한 줄이 이후 거의 모든 문제의 첫 줄이 된다는 점에서 기본이 되는 문제였다.
