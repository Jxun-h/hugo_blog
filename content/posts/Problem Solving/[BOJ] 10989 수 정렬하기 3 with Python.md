---
author: ["Jxun-h"]
title: "[BOJ] 10989 수 정렬하기 3 with Python"
date: "2026-12-09 08:56:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10989" target="_blank">BOJ 10989 수 정렬하기 3</a>

<br>

### 💡 조건

1.  N개의 수를 **오름차순으로 정렬**해 한 줄에 하나씩 출력한다.

2.  N은 **10,000,000 이하**이고 각 수는 **10,000 이하의 자연수**다.

3.  **정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10
5
2
3
1
4
2
3
5
1
7
```

#### 실행결과 1

```py
1
1
2
2
3
3
4
5
5
7
```

<br>

### ⌨️ 문제 풀이

1.  N이 1,000만이라 수를 전부 리스트에 담으면 메모리부터 넘어간다.
    대신 **값의 범위가 10,000뿐**이라는 점을 쓴다. **계수 정렬**이다.

2.  10,001칸짜리 배열에 **각 값이 몇 번 나왔는지만** 센다.
    입력 자체를 저장하지 않으므로 메모리는 N과 무관하다.

    ```py
    arr = [0 for _ in range(10001)]
    for i in range(int(stdin.readline())):
        n = int(stdin.readline())
        arr[n] += 1
    ```

3.  출력은 1부터 10,000까지 돌면서 센 횟수만큼 그 값을 찍는다.

4.  이제 병목은 **출력**이다. 1,000만 줄을 `print` 로 하나씩 찍어 보니 8.5초가 걸렸다.
    `sys.stdout.write` 로 모아서 내보내면 눈에 띄게 줄어든다.

5.  수의 범위가 좁을 때 계수 정렬이 왜 유리한지 체감할 수 있는 문제다.
    비교 기반 정렬의 하한인 N log N을 피해 간다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = [0 for _ in range(10001)]
for i in range(int(stdin.readline())):
    n = int(stdin.readline())
    arr[n] += 1

for i in range(1, 10001):
    for _ in range(arr[i]):
        print(i)
```

<br>

### 💾 느낀점

"정렬하지 말고 세어라"가 답인 문제였다.
알고리즘을 바꿔 메모리를 해결하고 나니 이번엔 출력이 발목을 잡는 것이 재미있었다.
