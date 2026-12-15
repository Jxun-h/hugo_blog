---
author: ["Jxun-h"]
title: "[BOJ] 5217 쌍의 합 with Python"
date: "2026-12-15 18:28:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5217" target="_blank">BOJ 5217 쌍의 합</a>

<br>

### 💡 조건

1.  자연수 n이 주어지면 **합이 n이 되는 두 자연수의 쌍**을 모두 찾는다.

2.  두 수는 서로 달라야 하고, **앞의 수가 뒤의 수보다 작아야** 한다.

3.  쌍은 사전순(작은 수 기준)으로, `Pairs for n: ` 형식 뒤에 쉼표로 이어 출력한다.

4.  n은 1 이상 12 이하다.

5.  **구현, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
2
3
4
5
```

#### 실행결과 1

```py
Pairs for 2: 
Pairs for 3: 1 2
Pairs for 4: 1 3
Pairs for 5: 1 4, 2 3
```

<br>

### ⌨️ 문제 풀이

1.  n이 12 이하로 작아 **가능한 두 수를 모두 확인**해도 된다.

2.  앞의 수가 더 작아야 하므로 안쪽 반복을 바깥 값부터 시작하고, 같은 값은 건너뛴다.

    ```py
    for x in range(1, t):
        for y in range(x, t):
            if x + y == t and x != y:
    ```

3.  반복 순서가 곧 사전순이라 따로 정렬할 필요가 없다.

4.  쌍 사이에만 `, ` 를 넣어야 해서 **첫 쌍인지**를 확인해 문자열을 이어 붙였다.

5.  쌍이 하나도 없으면(n이 1이나 2일 때) 뒤에 아무것도 붙지 않은 제목만 출력된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())

for step in range(n):
    t = int(stdin.readline().rstrip())

    string = ''

    for x in range(1, t):
        for y in range(x, t):
            if x + y == t and x != y:
                if string == '':
                    string += '%d %d' % (x, y)

                elif string != '' and string[-1] != ',':
                    string += ', %d %d' % (x, y)

    print('Pairs for {}: '.format(t) + string)
```

<br>

### 💾 느낀점

출력 형식에서 구분자를 어디에 넣을지가 이런 문제의 실제 난이도다.
쌍을 리스트에 모아 두고 `', '.join()` 으로 이어 붙였다면 조건문 없이 끝났을 것 같다.
