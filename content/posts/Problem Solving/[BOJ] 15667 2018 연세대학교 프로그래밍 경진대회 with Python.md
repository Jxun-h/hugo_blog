---
author: ["Jxun-h"]
title: "[BOJ] 15667 2018 연세대학교 프로그래밍 경진대회 with Python"
date: "2026-12-15 19:36:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15667" target="_blank">BOJ 15667 2018 연세대학교 프로그래밍 경진대회</a>

<br>

### 💡 조건

1.  폭죽 하나가 **K개의 중형 불꽃**으로 갈라지고, 각각이 다시 **K개의 소형 불꽃**으로 갈라진다.

2.  전체 불꽃의 개수 N이 주어질 때 **K**를 구한다.

3.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
21
```

#### 실행결과 1

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  불꽃은 대형 1개, 중형 K개, 소형 K²개이므로 **1 + K + K² = N** 이다.

2.  K를 1부터 올려 가며 식이 맞는 값을 찾았다.

    ```py
    if a + a * k + a * k * k == n:
        print(k)
    ```

3.  좌변이 K에 대해 단조 증가하므로 처음 맞는 값이 유일한 답이다.

4.  이차방정식을 풀어 `K = (-1 + √(4N-3)) / 2` 로 바로 구할 수도 있다.

5.  답이 반드시 존재하는 입력만 주어지므로 반복이 끝나지 않을 걱정은 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())

a = 1
k = 1

while 1:
    if a + a * k + a * k * k == n:
        print(k)
        break
    else:
        k += 1
```

<br>

### 💾 느낀점

식을 세우면 이차방정식이지만, 범위가 작아 하나씩 올려 보는 쪽이 코드가 짧았다.
단조 증가라는 점을 확인해 두면 "처음 맞는 값이 답"이라고 말할 수 있다.
