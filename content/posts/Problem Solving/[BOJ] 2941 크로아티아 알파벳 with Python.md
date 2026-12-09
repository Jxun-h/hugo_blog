---
author: ["Jxun-h"]
title: "[BOJ] 2941 크로아티아 알파벳 with Python"
date: "2026-12-09 10:08:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2941" target="_blank">BOJ 2941 크로아티아 알파벳</a>

<br>

### 💡 조건

1.  크로아티아 알파벳 중 여덟 개는 여러 글자로 바꿔 입력한다.
    `c=`, `c-`, `dz=`, `d-`, `lj`, `nj`, `s=`, `z=` 가 각각 **한 글자**다.

2.  단어가 주어지면 **크로아티아 알파벳이 몇 개**인지 출력한다.

3.  목록에 없는 알파벳은 한 글자씩 센다.

4.  단어는 최대 100글자이고 소문자와 `-`, `=` 로만 이루어진다.

5.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
ljes=njak
```

#### 실행결과 1

```py
6
```

#### 예제 2

```py
ddz=z=
```

#### 실행결과 2

```py
3
```

#### 예제 3

```py
nljj
```

#### 실행결과 3

```py
3
```

#### 예제 4

```py
c=c=
```

#### 실행결과 4

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  여러 글자가 한 글자로 세어지는 것이므로, **그 덩어리를 한 글자로 바꿔 놓고** 길이를 재면 된다.

2.  목록을 돌면서 `replace` 로 전부 `M` 한 글자로 바꾼다.

    ```py
    for step in croatia_str_list:
        croatia_string = croatia_string.replace(step, 'M')
    ```

3.  바꿀 때 **순서가 중요하다.**
    `dz=` 를 `z=` 보다 먼저 처리하지 않으면 `dz=` 안의 `z=` 가 먼저 사라져 `d` 하나가 따로 남는다.
    목록에서 `dz=` 가 `z=` 앞에 있어서 이 문제가 생기지 않는다.

4.  마찬가지로 `d-` 도 `dz=` 뒤에 둬야 안전하다.

5.  전부 바꾼 뒤에는 남은 글자 하나하나가 알파벳 하나이므로 `len` 이 곧 답이다.

6.  바꿀 글자로 `M` 을 쓴 이유는, 목록 어디에도 나오지 않아 **뒤 단계에 영향을 주지 않기 때문**이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
ipt = stdin.readline

croatia_str_list = ['c=', 'c-', 'dz=', 'd-', 'lj', 'nj', 's=', 'z=']
croatia_string = ipt().rstrip()

for step in croatia_str_list:
    croatia_string = croatia_string.replace(step, 'M')

print(len(croatia_string))
```

<br>

### 💾 느낀점

replace 를 돌리는 순서 하나에 답이 갈리는 문제였다.
긴 덩어리를 먼저 없애야 짧은 덩어리가 그 안을 갉아먹지 않는다는 규칙은 다른 치환 문제에도 그대로 쓸 수 있을 것 같다.
