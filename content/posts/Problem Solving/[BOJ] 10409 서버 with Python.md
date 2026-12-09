---
author: ["Jxun-h"]
title: "[BOJ] 10409 서버 with Python"
date: "2026-12-09 11:02:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10409" target="_blank">BOJ 10409 서버</a>

<br>

### 💡 조건

1.  요청된 일을 **들어온 순서대로** 처리한다.

2.  총 **T분** 안에 완료할 수 있는 일의 개수를 구한다.

3.  **앞의 일을 건너뛸 수 없다.** 어떤 일을 못 하면 그 뒤도 할 수 없다.

4.  1 ≤ n ≤ 50, 1 ≤ T ≤ 500 이고 각 일은 100 이하다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6 180
45 30 55 20 80 20
```

#### 실행결과 1

```py
4
```

#### 예제 2

```py
10 60
20 7 10 8 10 27 2 3 10 5
```

#### 실행결과 2

```py
5
```

<br>

### ⌨️ 문제 풀이

1.  순서를 바꿀 수 없으므로 **앞에서부터 더해 나가다가 넘치면 멈추면** 된다.

2.  누적 시간에 다음 일을 더했을 때 T를 넘으면 그 자리에서 반복을 끝낸다.

    ```py
    if over + step > t:
        break
    ```

3.  넘지 않으면 누적 시간에 더하고 개수를 하나 늘린다.

4.  **뒤에 짧은 일이 남아 있어도 세면 안 된다.**
    앞의 일을 건너뛸 수 없다는 조건이 `break` 로 그대로 표현된다.

5.  정렬하거나 고르는 문제가 아니므로 그리디처럼 보이는 함정에 빠지지 않도록 조건을 다시 읽는 편이 좋다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, t = map(int, stdin.readline().rstrip().split())
over, cnt = 0, 0
come = list(map(int, stdin.readline().rstrip().split()))

for step in come:
    if over + step > t:
        break

    else:
        over += step
        cnt += 1

print(cnt)
```

<br>

### 💾 느낀점

남은 시간에 들어가는 일을 더 고르고 싶어지는 문제인데, "건너뛸 수 없다"는 조건이 그것을 막는다.
조건을 정확히 읽었는지가 `break` 냐 `continue` 냐로 바로 갈리는 문제였다.
