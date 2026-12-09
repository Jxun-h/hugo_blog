---
author: ["Jxun-h"]
title: "[BOJ] 2857 FBI with Python"
date: "2026-12-09 10:06:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2857" target="_blank">BOJ 2857 FBI</a>

<br>

### 💡 조건

1.  요원 5명의 첩보원명이 한 줄에 하나씩 주어진다.

2.  첩보원명에 **`FBI` 가 들어 있으면** FBI 요원이다.

3.  해당하는 요원이 **몇 번째 입력인지** 공백으로 구분해 오름차순으로 출력한다.

4.  아무도 없으면 `HE GOT AWAY!` 를 출력한다.

5.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
N-FBI1
9A-USKOK
I-NTERPOL
G-MI6
RF-KGB1
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
N321-CIA
F3-B12I
F-BI-12
OVO-JE-CIA
KRIJUMCAR1
```

#### 실행결과 2

```py
HE GOT AWAY!
```

#### 예제 3

```py
47-FBI
BOND-007
RF-FBI18
MARICA-13
13A-FBILL
```

#### 실행결과 3

```py
1 3 5
```

<br>

### ⌨️ 문제 풀이

1.  5줄을 먼저 `data` 에 모은다.

2.  부분 문자열이 들어 있는지는 `in` 한 번으로 끝난다.

    ```py
    if 'FBI' in data[i]:
        print(i+1, end=' ')
    ```

3.  입력 순서대로 돌기 때문에 **따로 정렬하지 않아도 오름차순**이 된다.
    번호는 0부터 세므로 1을 더해 출력한다.

4.  한 명도 없을 때를 구분하려고 `flag` 를 둔다.
    한 번이라도 찾으면 1로 바꾸고, 끝까지 0이면 `HE GOT AWAY!` 를 출력한다.

5.  `end=' '` 로 출력하면 번호들이 한 줄에 공백으로 이어진다.

<br>

### 🖥 소스 코드

```py
data = []

for _ in range(5) :
    data.append(input())

flag = 0
for i in range(len(data)) :
    if 'FBI' in data[i] :
        print(i+1, end=' ')
        flag = 1

if flag == 0 :
    print('HE GOT AWAY!')
```

<br>

### 💾 느낀점

찾는 조건 자체는 `in` 하나로 끝나서, 실제로 신경 쓸 부분은 "없을 때"를 어떻게 구분하느냐였다.
출력하면서 동시에 찾았는지 여부를 기록해 두는 방식이 가장 군더더기가 없었다.
