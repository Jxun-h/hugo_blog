---
author: ["Jxun-h"]
title: "[BOJ] 17903 Counting Clauses with Python"
date: "2026-12-10 10:00:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17903" target="_blank">BOJ 17903 Counting Clauses</a>

<br>

### 💡 조건

1.  3-SAT 인스턴스가 주어진다. 절의 수 m과 변수의 수 n, 그리고 m개의 절이 주어진다. (1 ≤ m ≤ 20, 3 ≤ n ≤ 20)

2.  절이 **8개 미만**이면 항상 만족 가능하므로 `unsatisfactory` 다.

3.  그 외에는 `satisfactory` 를 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 3
-1 2 3
-1 -2 3
1 -2 3
1 -2 -3
1 2 -3
```

#### 실행결과 1

```py
unsatisfactory
```

#### 예제 2

```py
8 3
1 2 3
1 2 -3
1 -2 3
1 -2 -3
-1 2 3
-1 2 -3
-1 -2 3
-1 -2 -3
```

#### 실행결과 2

```py
satisfactory
```

<br>

### ⌨️ 문제 풀이

1.  3-SAT 자체를 풀 필요는 없다. 판정 기준이 **절의 개수**뿐이기 때문이다.

2.  절이 8개 미만이면 변수 배정을 어떻게 하든 만족시킬 수 있어 문제로서 가치가 없다는 것이 지문의 설명이다.

3.  그래서 결과를 가르는 것은 `m >= 8` 한 조건이다.

    ```py
    print("satisfactory" if check else "unsatisfactory")
    ```

4.  제출한 코드에는 절의 내용을 가지고 만든 긴 논리식이 함께 들어 있는데,
    `b` 와 `c` 가 모두 `a` 를 기준으로 계산되어 세 값이 항상 같아진다.

5.  그 결과 논리식 부분은 `a` 가 0이든 1이든 항상 참이 되고, **실제로는 `m >= 8` 만 판정에 쓰인다.**

6.  입력은 끝까지 읽어야 하므로 절을 모두 읽는 반복은 남아 있다.

<br>

### 🖥 소스 코드

```py
m, n = map(int, input().split())
check = 0
for _ in range(m):
    a, b, c = map(int, input().split())
    a = 1 if a > 0 else 0
    b = 1 if a > 0 else 0
    c = 1 if a > 0 else 0    
    if (not a or b or c) and (not a or not b or c) and (a or not b or c) \
        and (a or not b or not c) and (a or b or c) and m >= 8:
        check = 1
print("satisfactory" if check else "unsatisfactory")
```

<br>

### 💾 느낀점

NP-완전 문제가 제목에 붙어 있어 긴장했는데, 읽어 보니 절의 개수만 보면 되는 문제였다.
제출한 코드에는 쓰이지 않는 논리식이 남아 있어서, 지금 보면 조건 하나로 줄일 수 있는 자리였다.
