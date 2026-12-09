---
author: ["Jxun-h"]
title: "[BOJ] 18110 solved.ac with Python"
date: "2026-12-09 09:04:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/18110" target="_blank">BOJ 18110 solved.ac</a>

<br>

### 💡 조건

1.  난이도 의견이 **하나도 없으면 0**을 출력한다.

2.  의견이 있으면 **30% 절사평균**으로 난이도를 정한다.
    위아래에서 각각 15%씩 제외하고 평균을 낸다.

3.  **제외할 인원 수도 반올림**하고, 계산된 평균도 **정수로 반올림**한다.

4.  n은 0 이상 300,000 이하이고 모든 의견은 1 이상 30 이하이다.

5.  **정렬, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
1
5
5
7
8
```

#### 실행결과 1

```py
6
```

#### 예제 2

```py
10
1
13
12
15
3
16
13
12
14
15
```

#### 실행결과 2

```py
13
```

<br>

### ⌨️ 문제 풀이

1.  이 문제의 함정은 **반올림**이다.
    파이썬의 `round` 는 **0.5를 짝수 쪽으로** 보내기 때문에 `round(2.5)` 가 2가 된다.
    문제는 0.5를 올리라고 하므로 직접 만들어야 한다.

    ```py
    def my_round(num):
        if num - int(num) >= 0.5:
            return int(num) + 1
        else:
            return int(num)
    ```

2.  제외 인원은 `n * 0.15` 를 반올림한 값이다. 정렬한 뒤 앞뒤에서 그만큼 잘라낸다.

    ```py
    exception = my_round(n * 0.15)

    if exception != 0:
        difficulty = difficulty[exception: -exception]
    ```

3.  `exception` 이 0일 때 `difficulty[0:0]` 이 되어 **빈 리스트가 되는 것**을 막으려고
    0인 경우를 따로 분기했다.

4.  남은 개수로 평균을 내고 다시 반올림해 출력한다.

5.  의견이 하나도 없는 경우를 먼저 걸러야 한다. 그러지 않으면 0으로 나누게 된다.

<br>

### 🖥 소스 코드

```py
import sys


def my_round(num):
    if num - int(num) >= 0.5:
        return int(num) + 1
    else:
        return int(num)

if __name__ == '__main__':
    n = int(sys.stdin.readline())
    if not n:
        print(0)
    else:
        difficulty = [int(sys.stdin.readline()) for _ in range(n)]
        difficulty.sort()
        exception = my_round(n * 0.15)

        if exception != 0:
            difficulty = difficulty[exception: -exception]
        cnt = n - 2 * exception
        result = sum(difficulty)
        print(my_round(result / cnt))
```

<br>

### 💾 느낀점

절사평균 자체는 정렬하고 자르면 끝인데, **반올림 규칙** 때문에 한참 들여다본 문제였다.
언어가 제공하는 함수가 내가 생각한 규칙과 다를 수 있다는 걸 확실히 배웠다.
