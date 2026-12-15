---
author: ["Jxun-h"]
title: "[BOJ] 8760 Schronisko with Python"
date: "2026-12-15 21:00:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/8760" target="_blank">BOJ 8760 Schronisko</a>

<br>

### 💡 조건

1.  **W × K** 칸인 방에 관광객을 재운다.

2.  한 사람은 **이웃한 두 칸**을 차지한다.

3.  최대 몇 명을 재울 수 있는지 출력한다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
1 1
2 2
2 3
```

#### 실행결과 1

```py
0
2
3
```

<br>

### ⌨️ 문제 풀이

1.  한 사람이 두 칸을 쓰므로 최대 인원은 **전체 칸의 절반**이다.

    ```py
    print(n*m//2)
    ```

2.  칸 수가 홀수면 한 칸이 남는데, 그 칸은 쓸 수 없으므로 **버림**이 맞다.

3.  15700(타일 채우기)과 같은 문제다. 2×1 타일을 까는 것과 같은 구조다.

4.  실제로 그만큼 깔 수 있다는 것은 줄을 따라 차례로 눕혀 보면 확인할 수 있다.

5.  테스트 케이스마다 한 줄씩 출력한다.

<br>

### 🖥 소스 코드

```py
k = int(input())
for _ in range(k):
    n, m = map(int, input().split())
    print(n*m//2)
```

<br>

### 💾 느낀점

도미노를 까는 문제와 같은 내용이 배경만 바꿔 나온 경우였다.
한 사람이 두 칸을 쓴다는 조건이 곧 절반이라는 점만 확인하면 끝난다.
