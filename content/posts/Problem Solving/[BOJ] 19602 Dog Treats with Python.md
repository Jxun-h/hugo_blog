---
author: ["Jxun-h"]
title: "[BOJ] 19602 Dog Treats with Python"
date: "2026-12-15 23:38:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "사칙연산", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/19602" target="_blank">BOJ 19602 Dog Treats</a>

<br>

### 💡 조건

1.  간식의 크기별 개수 **S, M, L**이 주어진다.

2.  행복 점수는 **1×S + 2×M + 3×L** 이다.

3.  10 이상이면 `happy`, 아니면 `sad` 를 출력한다.

4.  **사칙연산, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
1
0
```

#### 실행결과 1

```py
sad
```

#### 예제 2

```py
3
2
1
```

#### 실행결과 2

```py
happy
```

<br>

### ⌨️ 문제 풀이

1.  식이 그대로 주어져 있으므로 계산해 비교하면 된다.

    ```py
    print('happy' if 1*int(input())+2*int(input())+3*int(input()) >= 10 else 'sad')
    ```

2.  입력이 세 줄이라 `input()` 을 세 번 부른다.
    파이썬은 식의 왼쪽부터 평가하므로 읽는 순서가 유지된다.

3.  "10 이상"이므로 10일 때도 happy다. 부등호를 `>` 로 쓰면 틀린다.

4.  한 줄로 줄이면 짧지만, 읽는 순서에 의존하게 되어 나눠 쓰는 쪽이 안전하다.

<br>

### 🖥 소스 코드

```py
print('happy' if 1*int(input())+2*int(input())+3*int(input()) >= 10 else 'sad')
```

<br>

### 💾 느낀점

식과 조건이 모두 문제에 적혀 있어 옮겨 적는 것이 전부였다.
"이상"과 "초과"를 구분하는 자리는 이런 짧은 문제에서도 빠지지 않는다.
