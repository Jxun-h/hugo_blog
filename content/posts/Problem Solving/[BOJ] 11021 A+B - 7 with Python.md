---
author: ["Jxun-h"]
title: "[BOJ] 11021 A+B - 7 with Python"
date: "2026-12-09 17:00:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11021" target="_blank">BOJ 11021 A+B - 7</a>

<br>

### 💡 조건

1.  첫째 줄에 테스트 케이스의 개수 T가 주어진다.

2.  각 줄에 두 정수 A와 B가 주어진다. (0 < A, B < 10)

3.  각 테스트 케이스마다 **`Case #x: `** 를 출력한 다음 A+B 를 출력한다.

4.  테스트 케이스 번호 x는 **1부터** 시작한다.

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
Case #1: 2
Case #2: 5
Case #3: 7
Case #4: 17
Case #5: 7
```

<br>

### ⌨️ 문제 풀이

1.  계산은 A+B 그대로이고 **출력 형식**만 맞추면 되는 문제다.

2.  반복 변수 `x` 가 0부터 시작하므로 출력할 때 1을 더한다.

    ```py
    print('Case #{}: {}'.format(x+1, a+b))
    ```

3.  `format` 의 `{}` 자리에 번호와 합이 순서대로 들어간다.

4.  `stdin.readline` 을 `ipt` 라는 이름으로 묶어 두고 썼다. 줄 수가 많아질수록 이 방식이 편하다.

5.  콜론 뒤의 공백 한 칸까지 형식의 일부라 그대로 넣어야 한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
ipt = stdin.readline

num = int(ipt().rstrip())

for x in range(num):
    a, b = ipt().rstrip().split()
    a, b = int(a), int(b)
    print('Case #{}: {}'.format(x+1, a+b))

 
```

<br>

### 💾 느낀점

형식 문자열을 쓰는 연습용 문제였다. 번호를 1부터 세는 부분만 놓치지 않으면 될 것 같다.
