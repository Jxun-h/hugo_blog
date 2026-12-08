---
author: ["Jxun-h"]
title: "[BOJ] 1213 팰린드롬 만들기 with Python"
date: "2026-12-08 10:10:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1213" target="_blank">BOJ 1213 팰린드롬 만들기</a>

<br>

### 💡 조건

1.  임한수의 **영어 이름의 알파벳 순서를 적절히 바꿔서 팰린드롬**을 만들려고 한다.

2.  첫째 줄에 임한수의 영어 이름이 있다. **알파벳 대문자로만 된 최대 50글자**이다.

3.  첫째 줄에 문제의 정답을 출력한다.

4.  만약 불가능할 때는 **`I'm Sorry Hansoo`** 를 출력한다.

5.  정답이 여러 개일 경우에는 **사전순으로 앞서는 것**을 출력한다.

6.  **그리디 알고리즘, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
AABB
```

#### 실행결과 1

```py
ABBA
```

#### 예제 2

```py
AAABB
```

#### 실행결과 2

```py
ABABA
```

#### 예제 3

```py
ABACABA
```

#### 실행결과 3

```py
AABCBAA
```

#### 예제 4

```py
ABCD
```

#### 실행결과 4

```py
I'm Sorry Hansoo
```

<br>

### ⌨️ 문제 풀이

1.  팰린드롬이 되려면 **개수가 홀수인 글자가 1개 이하**여야 한다.  
    2개 이상이면 가운데에 둘을 놓을 수 없으니 불가능하다.

2.  그래서 먼저 글자별 개수를 센다. 알파벳 대문자 26칸 배열이면 충분하다.

    ```py
    for i in name:
        name_count[ord(i)-65] += 1
    ```

3.  홀수인 글자를 세면서 그 글자를 `temp` 에 기억해 둔다. **가운데에 놓을 글자**다.

    ```py
    if name_count[i] % 2 == 1:
        odd += 1
        temp = chr(i+65)
    ```

4.  **사전순으로 가장 앞서게** 하려면 앞쪽 절반을 **A부터 차례로** 채우면 된다.

5.  각 글자를 **개수의 절반**만큼 순서대로 붙인다.

    ```py
    answer += chr(i+65) * (name_count[i] // 2)
    ```

6.  26칸을 A부터 Z까지 도는 것 자체가 정렬 역할을 한다.

7.  뒤쪽 절반은 앞쪽을 **뒤집은 것**이다.

    ```py
    reverse_answer = answer[::-1]
    ```

8.  홀수 글자가 2개 이상이면 불가능하므로 정해진 문장을 출력한다.

9.  홀수 글자가 없으면 `temp` 가 빈 문자열이라 그대로 이어 붙여도 된다.

<br>

### 🖥 소스 코드

```py
import sys

name = list(map(str, sys.stdin.readline().strip()))
answer = ''
temp = ''

name_count = [0 for _ in range(26)]
odd = 0
for i in name:
    name_count[ord(i)-65] += 1

for i in range(26):
    if name_count[i] % 2 == 1:
        odd += 1
        temp = chr(i+65)
    answer += chr(i+65) * (name_count[i] // 2)

reverse_answer = answer[::-1]
if odd > 1:
    print("I'm Sorry Hansoo")
else:
    print(answer + temp + reverse_answer)
```

<br>

### 💾 느낀점

1.  **홀수 개수인 글자가 1개 이하**라는 조건이 팰린드롬의 전부였다.  
    조건만 확인하면 나머지는 만들기다.

2.  "사전순으로 앞서는 것"을 따로 정렬하지 않고 **A부터 Z까지 도는 것만으로** 해결한 게 깔끔했다.

3.  가운데 글자를 `temp` 에 담아 두는 방식이 간단했다.  
    홀수가 없으면 빈 문자열이라 분기가 필요 없다.

4.  불가능할 때 출력할 문장에 작은따옴표가 들어 있어서 문자열 따옴표를 바꿔 줘야 했다.  
    사소한데 한 번 걸렸다.
