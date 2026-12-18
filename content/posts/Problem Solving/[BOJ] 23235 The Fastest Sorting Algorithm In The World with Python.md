---
author: ["Jxun-h"]
title: "[BOJ] 23235 The Fastest Sorting Algorithm In The World with Python"
date: "2026-12-18 09:58:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/23235" target="_blank">BOJ 23235 The Fastest Sorting Algorithm In The World</a>

<br>

### 💡 조건

1.  이미 **비내림차순으로 정렬된 배열**들이 여러 테스트 케이스로 주어지며, 마지막 줄에는 `0` 이 주어진다.

2.  각 테스트 케이스마다 `Case X: Sorting... done!` 을 순서대로 출력한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 21 44 48 48 64
6 8 19 22 49 53 62
8 5 9 14 17 24 25 27 61
4 13 21 28 35
5 31 38 44 49 60
0
```

#### 실행결과 1

```py
Case 1: Sorting... done!
Case 2: Sorting... done!
Case 3: Sorting... done!
Case 4: Sorting... done!
Case 5: Sorting... done!
```

<br>

### ⌨️ 문제 풀이

1.  테스트 케이스 번호 `idx = 1` 부터 시작해 무한 반복문으로 한 줄씩 읽는다.

2.  입력을 정수 리스트 `temp` 로 받았을 때 첫 원소 `temp[0]` 이 `0` 이면 종료 조건이므로 `break` 한다.

    ```py
    while 1:
        temp = list(map(int, input().split()))
        if temp[0] == 0:
            break
        print("Case {}: Sorting... done!".format(idx))
        idx += 1
    ```

3.  이미 정렬된 입력이 들어온다는 전제이므로 실제 정렬 없이 형식에 맞춰 출력하고 `idx` 를 1 늘린다.

<br>

### 🖥 소스 코드

```py
idx = 1;
while 1:
    temp = list(map(int, input().split()))
    if temp[0] == 0:
        break
    print("Case {}: Sorting... done!".format(idx))
    idx += 1
```

<br>

### 💾 느낀점

지문은 O(1) 정렬 알고리즘을 구현하라고 하지만 사실 입력이 이미 정렬돼 있어서 케이스 번호만 세어 출력하면 되는 유머성 문제였다.
`0` 이 들어올 때 반복을 멈추고 케이스 번호를 1부터 출력하는 형식만 지키면 된다.
