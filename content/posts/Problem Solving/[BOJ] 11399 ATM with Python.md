---
author: ["Jxun-h"]
title: "[BOJ] 11399 ATM with Python"
date: "2026-12-08 19:20:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11399" target="_blank">BOJ 11399 ATM</a>

<br>

### 💡 조건

1.  ATM 앞에 N명이 줄을 서 있고, i번 사람이 돈을 인출하는 데 Pi분이 걸린다.

2.  뒤에 선 사람은 앞사람들이 전부 인출을 마칠 때까지 기다려야 한다.

3.  줄을 서는 순서를 바꿔 **각 사람이 인출을 마치기까지 걸린 시간의 합**을 최소로 만든다.

4.  N과 Pi는 모두 1,000 이하이다.

5.  **그리디 알고리즘, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
3 1 4 3 2
```

#### 실행결과 1

```py
32
```

<br>

### ⌨️ 문제 풀이

1.  맨 앞에 선 사람의 시간은 **뒤에 선 모든 사람이 다시 기다린다.**
    그러니 오래 걸리는 사람일수록 뒤로 보내야 하고, 결국 **오름차순 정렬**이 답이다.

2.  정렬한 뒤에는 1번째까지의 합, 2번째까지의 합 … 을 전부 더하면 된다.

    ```py
    arr.sort()

    for x in range(1, count+1):
        result += sum(arr[0:x])
    ```

3.  `sum(arr[0:x])` 를 x마다 다시 부르고 있어서 계산량이 N의 제곱이지만,
    N이 1,000이라 최악 입력도 0.1초가 걸리지 않는다.

4.  누적합을 변수에 들고 가면 한 번만 훑어도 되는데, 이 범위에서는 굳이 필요가 없었다.

<br>

### 🖥 소스 코드

```py
import sys

# input() 함수보다 좀 더 빠름
ipt = sys.stdin.readline
result = 0

count = int(ipt())
arr = [int(x) for x in ipt().split()]

arr.sort()

for x in range(1, count+1):
    result += sum(arr[0:x])

print(result)
```

<br>

### 💾 느낀점

"앞사람의 시간이 뒤로 계속 복사된다"는 것만 보이면 정렬로 끝나는 문제였다.
그리디의 가장 기본형이라 정렬 기준을 세우는 연습으로 좋았던 것 같다.
