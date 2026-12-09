---
author: ["Jxun-h"]
title: "[BOJ] 9047 6174 with Python"
date: "2026-12-09 08:48:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9047" target="_blank">BOJ 9047 6174</a>

<br>

### 💡 조건

1.  네 자리 수의 각 자리 숫자를 재배열해 만들 수 있는 **가장 큰 수와 가장 작은 수의 차**를 구하고,
    그 결과로 같은 과정을 반복하는 것이 **카프리카 연산**이다.

2.  모든 자리가 같지 않은 네 자리 수는 이 연산을 반복하면 **반드시 6174**에 도달한다.

3.  입력으로 주어진 수가 **몇 단계 만에** 6174가 되는지 출력한다.

4.  테스트 케이스는 20개 이하이고 입력은 1000~9999이며 1111 같은 수는 주어지지 않는다.

5.  **정렬, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
6174
1789
2005
```

#### 실행결과 1

```py
0
3
7
```

<br>

### ⌨️ 문제 풀이

1.  자리 숫자를 **정렬하면** 가장 큰 수와 가장 작은 수가 바로 나온다.
    내림차순으로 이으면 최대, 오름차순으로 이으면 최소다.

    ```py
    num1 = sorted(temp_num, reverse=True)
    num2 = sorted(temp_num)
    ```

2.  두 수의 차를 구한 뒤 **네 자리로 맞춰 주는 것**이 이 문제의 함정이다.
    차가 세 자리면 앞에 0을 채워야 다음 단계의 "가장 작은 수"가 제대로 나온다.

    ```py
    if len(temp_num) < 4:
        temp = ['0'] * (4 - len(temp_num))
        temp_num = temp + temp_num
    ```

3.  6174가 되면 그때까지 센 횟수를 출력한다. 입력이 이미 6174면 0이다.

4.  1000부터 9999까지 전부 돌려 보면 **최대 7단계**면 끝난다. 반복이 길어질 걱정은 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for _ in range(int(stdin.readline())):
    cnt = 0

    temp_num = list(stdin.readline().rstrip())

    while 1:
        if ['6', '1', '7', '4'] == temp_num:
            print(cnt)
            break
        else:
            num1 = sorted(temp_num, reverse=True)
            num2 = sorted(temp_num)

            n1 = int(''.join(num1))
            n2 = int(''.join(num2))

            temp_num = list(str(abs(n1 - n2)))

            if len(temp_num) < 4:
                temp = ['0'] * (4 - len(temp_num))
                temp_num = temp + temp_num

            cnt += 1
```

<br>

### 💾 느낀점

지문에 나온 과정을 그대로 옮기면 되는 문제인데, **0 채우기** 하나에서 갈린다.
문자열로 다루면 자리수를 맞추는 처리가 눈에 보여서 편했다.
