---
author: ["Jxun-h"]
title: "[BOJ] 17350 2루수 이름이 뭐야 with Python"
date: "2026-12-09 10:38:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17350" target="_blank">BOJ 17350 2루수 이름이 뭐야</a>

<br>

### 💡 조건

1.  선수 N명의 이름이 한 줄에 하나씩 주어진다.

2.  이름 중에 **`anj`** 가 있으면 `뭐야;`, 없으면 `뭐야?` 를 출력한다.

3.  N은 1 이상 1,000 이하이고 이름은 1글자 이상 99글자 이하다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
snrn
anj
ahffk
```

#### 실행결과 1

```py
뭐야;
```

#### 예제 2

```py
4
aptl
molamolamolamola
dlqmfkglahqlcl
QWERTOP
```

#### 실행결과 2

```py
뭐야?
```

<br>

### ⌨️ 문제 풀이

1.  찾는 이름이 하나뿐이고 **정확히 일치**해야 하므로 비교는 등호 하나면 된다.

2.  찾았는지 여부를 `flag` 에 기록하고, 찾는 즉시 반복을 멈춘다.

    ```py
    if n == 'anj':
        flag = 1
        break
    ```

3.  `break` 로 빠져나가면 남은 줄을 읽지 않게 되는데, 출력만 하면 끝이라 문제가 없다.

4.  반복이 끝난 뒤 `flag` 를 보고 두 문구 중 하나를 출력한다.

5.  `rstrip()` 으로 개행을 떼지 않으면 비교가 절대 맞지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

flag=0
k = int(stdin.readline())
for _ in range(k):
    n = stdin.readline().rstrip()
    if n == 'anj':
        flag = 1
        break

if flag:
    print('뭐야;')
else:
    print('뭐야?')
```

<br>

### 💾 느낀점

찾는 값이 있는지만 보면 되는 문제라, 발견하는 즉시 멈추는 형태가 가장 자연스러웠다.
출력 문구가 한글이라 오타가 나면 바로 틀리는데, 그 점이 오히려 제일 조심스러웠다.
