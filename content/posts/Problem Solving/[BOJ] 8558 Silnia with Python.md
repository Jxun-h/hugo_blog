---
author: ["Jxun-h"]
title: "[BOJ] 8558 Silnia with Python"
date: "2026-12-15 21:00:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/8558" target="_blank">BOJ 8558 Silnia</a>

<br>

### 💡 조건

1.  음이 아닌 정수 n이 주어진다.

2.  **n!의 일의 자리 숫자**를 출력한다.

3.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
```

#### 실행결과 1

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  **n이 5 이상이면 n!에 2와 5가 모두 들어가** 10의 배수가 된다.
    그래서 일의 자리는 항상 **0**이다.

2.  5보다 작은 경우만 값이 다르다. 0! = 1, 1! = 1, 2! = 2, 3! = 6, 4! = 24다.

3.  그래서 배열을 **0으로 채워 두고** 앞의 다섯 자리만 채워 넣으면 끝난다.

    ```py
    arr = [0 for _ in range(30001)]
    arr[0], arr[1], arr[2], arr[3], arr[4] = 1, 1, 2, 6, 4
    print(arr[int(stdin.readline())])
    ```

4.  배열 대신 `if n < 5` 로 갈라도 되지만, 미리 채운 표를 쓰면 조건문이 사라진다.

5.  n이 커도 팩토리얼을 계산할 필요가 전혀 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = [0 for _ in range(30001)]
arr[0], arr[1], arr[2], arr[3], arr[4] = 1, 1, 2, 6, 4
print(arr[int(stdin.readline())])
```

<br>

### 💾 느낀점

팩토리얼을 구하려다 보면 큰 수 문제가 되는데, 일의 자리만 묻는다는 점에서 답이 거의 정해져 있었다.
5 이상이면 0이라는 것만 알면 표 하나로 끝나는, 관찰이 전부인 문제였다.
