---
author: ["Jxun-h"]
title: "[BOJ] 11022 A+B - 8 with Python"
date: "2026-12-09 17:00:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11022" target="_blank">BOJ 11022 A+B - 8</a>

<br>

### 💡 조건

1.  첫째 줄에 테스트 케이스의 개수 T가 주어진다.

2.  각 줄에 두 정수 A와 B가 주어진다. (0 < A, B < 10)

3.  각 테스트 케이스마다 **`Case #x: A + B = C`** 형식으로 출력한다.

4.  x는 1부터 시작하는 테스트 케이스 번호이고, C는 A+B 다.

5.  **구현, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
1 1
2 3
3 4
9 8
5 2
```

#### 실행결과 1

```py
Case #1: 1 + 1 = 2
Case #2: 2 + 3 = 5
Case #3: 3 + 4 = 7
Case #4: 9 + 8 = 17
Case #5: 5 + 2 = 7
```

<br>

### ⌨️ 문제 풀이

1.  앞 문제와 같은 형태이고 **출력에 A와 B까지 들어간다**는 점만 다르다.

2.  `format` 에 네 값을 순서대로 넘기면 된다.

    ```py
    print('Case #{}: {} + {} = {}'.format(x+1, a, b, a+b))
    ```

3.  A와 B를 출력하기 전에 `int` 로 바꿔 두었기 때문에, 더한 값과 원래 값이 같은 모양으로 찍힌다.

4.  `+` 와 `=` 양옆의 공백도 형식의 일부다.

5.  계산은 한 번뿐이고 나머지는 전부 출력이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
ipt = stdin.readline

num = int(ipt().rstrip())

for x in range(num):
    a, b = ipt().rstrip().split()
    a, b = int(a), int(b)
    print('Case #{}: {} + {} = {}'.format(x+1, a, b, a+b))
```

<br>

### 💾 느낀점

출력 형식이 조금 길어졌을 뿐 앞 문제와 다를 게 없었다.
이런 문제는 형식을 눈으로 한 글자씩 대조하는 게 가장 빠른 것 같다.
