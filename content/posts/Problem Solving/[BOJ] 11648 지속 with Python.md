---
author: ["Jxun-h"]
title: "[BOJ] 11648 지속 with Python"
date: "2026-12-09 17:05:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11648" target="_blank">BOJ 11648 지속</a>

<br>

### 💡 조건

1.  선행하는 0이 없는 **9자리 이하의 수**가 하나 주어진다.

2.  각 자리의 숫자를 모두 곱해 새로운 수를 만드는 과정을 반복한다.

3.  수가 **한 자리가 될 때까지** 걸린 단계의 수를 출력한다.

4.  처음부터 한 자리 수라면 0이 답이다.

5.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
```

#### 실행결과 1

```py
0
```

#### 예제 2

```py
10
```

#### 실행결과 2

```py
1
```

#### 예제 3

```py
679
```

#### 실행결과 3

```py
5
```

<br>

### ⌨️ 문제 풀이

1.  자리 숫자를 하나씩 꺼내야 하므로 **수를 문자열로 읽어** 그대로 다뤘다.

2.  처음부터 길이가 1이면 더 할 일이 없으므로 0을 출력하고 끝낸다.

3.  길이가 1이 될 때까지, 각 글자를 정수로 바꿔 곱해 나간다.

    ```py
    while len(data) != 1:
        for i in data:
            res *= int(i)

        answer += 1
        data = str(res)
        res = 1
    ```

4.  한 단계가 끝나면 곱한 결과를 **다시 문자열로 바꿔** 다음 단계의 입력으로 쓴다.

5.  곱을 담는 `res` 를 매번 1로 되돌리는 것을 빠뜨리면 앞 단계의 값이 계속 따라붙는다.

6.  자리에 0이 하나라도 있으면 곱이 0이 되어 바로 한 자리로 끝나므로 반복은 금방 멈춘다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
data = stdin.readline().rstrip()
answer = 0
if len(data) == 1:
    print(answer)
else:
    res = 1
    while len(data) != 1:
        for i in data:
            res *= int(i)
            
        answer += 1
        data = str(res)
        res = 1
    print(answer)
```

<br>

### 💾 느낀점

숫자와 문자열을 오가며 푸는 전형적인 형태였다. 수로만 풀려면 10으로 나눠 가며 자리를 떼야 하는데, 문자열이 훨씬 짧았다.
누적 변수를 단계마다 되돌리는 자리가 이 코드에서 제일 실수하기 쉬운 곳이라고 생각한다.
