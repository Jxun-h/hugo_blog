---
author: ["Jxun-h"]
title: "[BOJ] 7567 그릇 with Python"
date: "2026-12-09 10:20:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/7567" target="_blank">BOJ 7567 그릇</a>

<br>

### 💡 조건

1.  그릇 하나를 바닥에 놓으면 높이는 **10cm** 다.

2.  **같은 방향**으로 포개면 높이가 **5cm** 만 늘고, **반대 방향**이면 **10cm** 늘어난다.

3.  `(` 는 바로 놓인 그릇, `)` 는 거꾸로 놓인 그릇이고 방향은 바꿀 수 없다.

4.  문자열의 길이는 3 이상 50 이하다.

5.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
((((
```

#### 실행결과 1

```py
25
```

#### 예제 2

```py
()()()))(
```

#### 실행결과 2

```py
80
```

<br>

### ⌨️ 문제 풀이

1.  높이는 **바로 앞 그릇과 방향이 같은지**에만 달려 있다.
    그래서 앞 그릇의 방향을 `state` 에 기억해 두고 하나씩 비교한다.

2.  첫 그릇은 비교 대상이 없으므로 `state` 가 비어 있을 때로 구분해 10을 더한다.

    ```py
    if state == '':
        res += 10
        state = i
    ```

3.  앞 그릇과 방향이 같으면 5를 더한다. 이때 `state` 는 그대로 두면 된다.

    ```py
    elif state == i:
        res += 5
    ```

4.  방향이 다르면 10을 더하고 `state` 를 새 방향으로 바꾼다.

5.  문자열을 한 번만 훑으면 끝나고, 높이를 누적한 `res` 가 답이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

state = ''
data = stdin.readline().rstrip()
res = 0

for i in data:
    if state == '':
        res += 10
        state = i
        
    elif state == i:
        res += 5
        
    else:
        res += 10
        state = i
        
print(res)  
```

<br>

### 💾 느낀점

괄호가 나오면 스택부터 떠올리게 되는데, 이 문제는 짝을 맞추는 것이 아니라 **바로 앞 글자만** 보면 되는 문제였다.
기호가 같아도 무엇을 묻는지에 따라 풀이가 완전히 달라진다는 걸 보여 준 문제였다.
