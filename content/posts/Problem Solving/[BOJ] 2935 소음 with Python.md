---
author: ["Jxun-h"]
title: "[BOJ] 2935 소음 with Python"
date: "2026-12-09 10:07:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2935" target="_blank">BOJ 2935 소음</a>

<br>

### 💡 조건

1.  첫째 줄에 양의 정수 A, 둘째 줄에 연산자 `+` 또는 `*`, 셋째 줄에 양의 정수 B가 주어진다.

2.  A와 B는 모두 **10의 제곱 형태**이고 길이는 최대 100자리다.

3.  주어진 연산자에 따라 `A+B` 또는 `A*B` 를 출력한다.

4.  **문자열, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1000
*
100
```

#### 실행결과 1

```py
100000
```

#### 예제 2

```py
10000
+
10
```

#### 실행결과 2

```py
10010
```

#### 예제 3

```py
10
+
1000
```

#### 실행결과 3

```py
1010
```

#### 예제 4

```py
1
*
1000
```

#### 실행결과 4

```py
1000
```

<br>

### ⌨️ 문제 풀이

1.  자릿수가 100까지라 자릿수를 직접 더하는 큰 수 연산을 떠올리기 쉽다.
    하지만 파이썬 정수는 **자릿수 제한이 없어서** 그냥 계산해도 된다.

2.  입력이 피연산자·연산자·피연산자 순서로 한 줄씩 오므로,
    **세 줄을 그대로 이어 붙이면 수식 문자열**이 된다.

3.  그 문자열을 `eval` 에 넘기면 파이썬이 계산해 준다.

    ```py
    print(eval(stdin.readline().rstrip() + stdin.readline().rstrip() + stdin.readline().rstrip()))
    ```

4.  줄마다 `rstrip()` 으로 개행을 떼야 수식이 한 줄로 이어진다.

5.  `+` 와 `*` 모두 파이썬 연산자와 기호가 같아서 변환할 것도 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

print(eval(stdin.readline().rstrip() + stdin.readline().rstrip() + stdin.readline().rstrip()))
```

<br>

### 💾 느낀점

10의 제곱이라는 조건을 보고 지수만 더하는 방법도 생각했지만, 파이썬에서는 그런 최적화가 필요 없었다.
입력 형식이 그대로 수식이 된다는 점을 알아챈 뒤로는 한 줄로 끝났다.
