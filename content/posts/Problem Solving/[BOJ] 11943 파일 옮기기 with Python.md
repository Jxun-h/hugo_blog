---
author: ["Jxun-h"]
title: "[BOJ] 11943 파일 옮기기 with Python"
date: "2026-12-09 17:20:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11943" target="_blank">BOJ 11943 파일 옮기기</a>

<br>

### 💡 조건

1.  첫 번째 바구니에 사과 A개와 오렌지 B개, 두 번째 바구니에 사과 C개와 오렌지 D개가 있다. (0 ≤ A, B, C, D ≤ 1,000)

2.  과일 하나를 다른 바구니로 옮기는 일을 반복해, **한 바구니에는 사과만, 다른 바구니에는 오렌지만** 있게 만든다.

3.  옮기는 **최소 횟수**를 출력한다.

4.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 2
3 4
```

#### 실행결과 1

```py
5
```

<br>

### ⌨️ 문제 풀이

1.  최종 모양은 두 가지뿐이다. **첫 바구니를 사과로 모으거나, 오렌지로 모으거나.**

2.  첫 바구니를 사과 쪽으로 정하면, 첫 바구니의 오렌지 B개와 둘째 바구니의 사과 C개를 옮겨야 한다.
    반대로 정하면 A개와 D개를 옮긴다.

3.  두 경우의 합을 구해 **작은 쪽**을 고르면 된다.

    ```py
    print(min([(arr1[0] + arr2[1]), arr1[1] + arr2[0]]))
    ```

4.  옮기는 순서는 결과에 영향을 주지 않으므로 개수만 더하면 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr1 = list(map(int, stdin.readline().split()))
arr2 = list(map(int, stdin.readline().split()))

print(min([(arr1[0] + arr2[1]), arr1[1] + arr2[0]]))
```

<br>

### 💾 느낀점

경우가 둘뿐이라 비교 한 번으로 끝나는 문제였다.
어떤 과일을 어느 쪽에 모을지만 정하면 나머지는 덧셈이라는 점을 확인하는 데 시간이 더 걸렸다.
