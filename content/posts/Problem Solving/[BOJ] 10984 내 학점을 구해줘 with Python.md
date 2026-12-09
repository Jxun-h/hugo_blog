---
author: ["Jxun-h"]
title: "[BOJ] 10984 내 학점을 구해줘 with Python"
date: "2026-12-09 16:50:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10984" target="_blank">BOJ 10984 내 학점을 구해줘</a>

<br>

### 💡 조건

1.  첫 줄에 학기의 수 T가 주어진다.

2.  각 학기마다 과목 수 N과, N개 줄에 걸쳐 **학점 C와 성적 G** 가 주어진다. (1 ≤ N ≤ 10, 1 ≤ C ≤ 6)

3.  각 학기의 **총 학점**과 **평점(GPA)** 을 출력한다.

4.  평점은 `(C × G)의 합 ÷ C의 합` 이고, 절대 오차 10<sup>-1</sup> 까지 허용된다.

5.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
4
3 4.3
2 2.0
4 0.0
2 4.0
3
4 0.0
4 0.0
3 0.0
```

#### 실행결과 1

```py
11 2.3
11 0.0
```

#### 예제 2

```py
2
4
3 4.3
2 2
4 0.0
2 4.0
3
4 0.0
4 0
3 0
```

#### 실행결과 2

```py
11 2.3
11 0.0
```

<br>

### ⌨️ 문제 풀이

1.  학기마다 **학점의 합**과 **학점으로 가중한 성적의 합** 두 개만 들고 가면 된다.

    ```py
    cnt, grade = 0, 0
    for step2 in range(n):
        c, g = map(float, stdin.readline().rstrip().split())
        cnt += c
        grade += g * c
    ```

2.  성적 G에 소수점이 있으므로 두 값을 모두 `float` 로 읽었다.
    학점 C는 정수지만 같이 읽어도 계산에는 지장이 없다.

3.  출력에서 총 학점은 `%d` 로 정수 형태로, 평점은 `%.1f` 로 소수 첫째 자리까지 찍었다.

    ```py
    print('%d %.1f' % (cnt, (grade / cnt)))
    ```

4.  학기마다 두 값을 **0으로 되돌리고** 시작하는 것이 핵심이다. 그러지 않으면 앞 학기 값이 그대로 따라온다.

5.  N이 1 이상이므로 `cnt` 가 0이 되어 나눗셈에서 터지는 경우는 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for step in range(int(stdin.readline().rstrip())):
    n = int(stdin.readline().rstrip())
    cnt, grade = 0, 0
    for step2 in range(n):
        c, g = map(float, stdin.readline().rstrip().split())
        cnt += c
        grade += g * c

    print('%d %.1f' % (cnt, (grade / cnt)))
```

<br>

### 💾 느낀점

평점 계산은 공식 그대로라 어렵지 않았고, 오히려 출력 형식을 맞추는 쪽이 신경 쓰였다.
누적 변수를 학기마다 초기화하는 자리를 틀리면 조용히 다른 답이 나오는 유형이라 그 부분을 먼저 확인했다.
