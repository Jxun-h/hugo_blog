---
author: ["Jxun-h"]
title: "[BOJ] 24568 Cupcake Party with Python"
date: "2026-12-18 10:38:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/24568" target="_blank">BOJ 24568 Cupcake Party</a>

<br>

### 💡 조건

1.  큰 상자에는 컵케이크가 **8개**, 작은 상자에는 **3개** 들어 있으며 학생은 총 **28명**이다.

2.  큰 상자 개수 **R**과 작은 상자 개수 **S**가 두 줄에 주어질 때, 학생들에게 하나씩 나눠 주고 **남는 컵케이크 개수**를 출력한다.

3.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
5
```

#### 실행결과 1

```py
3
```

#### 예제 2

```py
2
4
```

#### 실행결과 2

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  전체 컵케이크 수에서 학생 수 28을 뺀 값 `ans = int(input()) * 8 + int(input()) * 3 - 28` 을 계산한다.

2.  혹시 음수가 되는 경우를 대비해 `ans < 0` 이면 `0`, 아니면 `ans` 를 출력한다.

    ```py
    ans = int(input()) * 8 + int(input()) * 3 - 28
    if ans < 0:
        print(0)
    else:
        print(ans)
    ```

<br>

### 🖥 소스 코드

```py
ans = int(input()) * 8 + int(input()) * 3 - 28
if ans < 0:
    print(0)
else:
    print(ans)
```

<br>

### 💾 느낀점

상자별 개수에 8과 3을 곱해 더한 뒤 학생 수 28을 빼면 끝나는 단순 사칙연산 문제였다.
남는 개수가 음수가 되지 않도록 0 처리 분기를 덧붙여 안전하게 출력했다.
