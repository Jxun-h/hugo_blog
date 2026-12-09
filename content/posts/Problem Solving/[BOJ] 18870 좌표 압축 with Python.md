---
author: ["Jxun-h"]
title: "[BOJ] 18870 좌표 압축 with Python"
date: "2026-12-09 09:06:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/18870" target="_blank">BOJ 18870 좌표 압축</a>

<br>

### 💡 조건

1.  수직선 위의 좌표 N개가 주어진다.

2.  각 좌표를 **자기보다 작은 서로 다른 좌표의 개수**로 바꿔 출력한다. 이것이 **좌표 압축**이다.

3.  N은 1,000,000 이하이고 좌표의 절댓값은 10^9 이하이다.

4.  **정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
2 4 -10 4 -9
```

#### 실행결과 1

```py
2 3 0 3 1
```

#### 예제 2

```py
6
1000 999 1000 999 1000 999
```

#### 실행결과 2

```py
1 0 1 0 1 0
```

<br>

### ⌨️ 문제 풀이

1.  "자기보다 작은 **서로 다른** 좌표의 개수"는 곧 **중복을 없애고 정렬했을 때의 순위**다.

2.  그래서 `set` 으로 중복을 없애고 정렬한 뒤, 값에서 순위로 가는 사전을 만든다.

    ```py
    temp = list(set(arr))
    temp.sort()

    d = {temp[x]:x for x in range(len(temp))}
    ```

3.  출력은 **원래 순서대로** 사전을 찾아 찍는다.
    여기서 `temp.index(값)` 을 쓰면 매번 처음부터 찾아 N²이 되어 시간이 터진다. 사전이 핵심이다.

4.  100만 개 입력에서 1.3초쯤 걸렸는데, 대부분이 **출력 비용**이다.
    `' '.join(...)` 으로 한 번에 내보내면 눈에 띄게 줄어든다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
arr = list(map(int, stdin.readline().split()))

temp = list(set(arr))
temp.sort()

d = {temp[x]:x for x in range(len(temp))}


for i in arr:
    print(d[i], end=' ')
```

<br>

### 💾 느낀점

정렬과 사전만으로 끝나지만 **`index()` 를 쓰면 바로 시간 초과**가 되는, 함정이 분명한 문제였다.
"찾기를 반복하면 사전을 떠올린다"를 몸에 붙이기 좋았다.
