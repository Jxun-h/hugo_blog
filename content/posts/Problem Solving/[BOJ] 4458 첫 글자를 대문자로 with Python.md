---
author: ["Jxun-h"]
title: "[BOJ] 4458 첫 글자를 대문자로 with Python"
date: "2026-12-09 10:16:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4458" target="_blank">BOJ 4458 첫 글자를 대문자로</a>

<br>

### 💡 조건

1.  N개의 문장이 주어지면 **각 줄의 첫 글자를 대문자**로 바꿔 출력한다.

2.  각 문장의 글자 수는 30을 넘지 않는다.

3.  모든 줄의 첫 번째 글자는 알파벳이다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
powdered Toast Man
skeletor
Electra Woman and Dyna Girl
she-Ra Princess of Power
darth Vader
```

#### 실행결과 1

```py
Powdered Toast Man
Skeletor
Electra Woman and Dyna Girl
She-Ra Princess of Power
Darth Vader
```

<br>

### ⌨️ 문제 풀이

1.  바꿀 곳이 첫 글자 한 자리뿐이다.

2.  파이썬 문자열은 **값을 바꿀 수 없으므로** 리스트로 만들어 첫 칸만 고친다.

    ```py
    data = list(stdin.readline().rstrip())
    data[0] = data[0].upper()
    ```

3.  고친 뒤 `join` 으로 다시 이어 붙여 출력한다.

4.  첫 글자가 알파벳임이 보장돼 있어 따로 검사할 필요가 없다.
    이미 대문자여도 `upper()` 는 그대로 두므로 문제가 없다.

5.  `rstrip()` 으로 개행을 떼지 않으면 줄 끝에 빈 줄이 하나씩 더 붙는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for i in range(int(stdin.readline())):
    data = list(stdin.readline().rstrip())
    data[0] = data[0].upper()

    print(''.join(data))
```

<br>

### 💾 느낀점

`capitalize()` 를 쓰면 나머지 글자가 전부 소문자로 바뀌어 버리기 때문에, 첫 칸만 건드리는 이 방식이 조건에 맞았다.
비슷해 보이는 함수라도 나머지 글자를 어떻게 다루는지 확인하고 써야 한다는 걸 느꼈다.
