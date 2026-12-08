---
author: ["Jxun-h"]
title: "[BOJ] 1339 단어 수학 with Python"
date: "2026-12-08 10:14:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1339" target="_blank">BOJ 1339 단어 수학</a>

<br>

### 💡 조건

1.  N개의 단어로 이루어진 **단어 수학 문제**다. 각 단어는 알파벳 대문자로만 이루어져 있다.

2.  각 알파벳 대문자를 **0부터 9까지의 숫자 중 하나로 바꿔서** N개의 수를 합한다.

3.  **같은 알파벳은 같은 숫자**로 바꿔야 하며, **두 개 이상의 알파벳이 같은 숫자로 바뀌면 안 된다.**

4.  첫째 줄에 단어의 개수 N(1 ≤ N ≤ 10)이 주어지고, 둘째 줄부터 단어가 한 줄에 하나씩 주어진다.

5.  모든 단어에 포함되어 있는 **알파벳은 최대 10개**이고 **수의 최대 길이는 8**이다.

6.  첫째 줄에 주어진 단어의 **합의 최댓값**을 출력한다.

7.  **그리디 알고리즘 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
AAA
AAA
```

#### 실행결과 1

```py
1998
```

#### 예제 2

```py
2
GCF
ACDEB
```

#### 실행결과 2

```py
99437
```

#### 예제 3

```py
10
A
B
C
D
E
F
G
H
I
J
```

#### 실행결과 3

```py
45
```

#### 예제 4

```py
2
AB
BA
```

#### 실행결과 4

```py
187
```

<br>

### ⌨️ 문제 풀이

1.  알파벳이 10개까지라 모든 배정을 다 해 보면 10! = 362만 가지다. 할 수는 있지만 더 좋은 방법이 있다.

2.  **각 알파벳이 최종 합에 기여하는 가중치**를 먼저 구하면 된다.  
    `GCF` 에서 `G` 는 백의 자리이므로 100을 기여한다.

3.  그래서 단어를 돌면서 **자릿수에 해당하는 10의 거듭제곱을 알파벳마다 누적**한다.

    ```py
    if i not in alpha_digit_dic:
        alpha_digit_dic[i] = 10 ** (len(each_lst) - cnt - 1)
    elif i in alpha_digit_dic:
        alpha_digit_dic[i] += 10 ** (len(each_lst) - cnt - 1)
    ```

4.  `AAA` 가 두 개면 `A` 의 가중치가 `111 + 111 = 222` 가 된다.  
    여기에 9를 곱하면 1998 이다.

5.  가중치를 구하고 나면 **큰 가중치에 큰 숫자**를 주는 것이 최적이다. 전형적인 교환 논증이다.

6.  그래서 가중치를 **내림차순으로 정렬**하고 9부터 차례로 곱해 더한다.

    ```py
    digit_lst = sorted(list(alpha_digit_dic.values()), reverse=True)
    for i in range(len(digit_lst)):
        sum += digit_lst[i] * (9 - i)
    ```

7.  알파벳이 10개면 9부터 0까지 정확히 다 쓰이고, 그보다 적으면 큰 숫자부터 쓰고 남은 건 안 쓴다.

8.  0을 곱하는 알파벳이 생겨도 상관없다. 문제에 **선행 0 금지 조건이 없기** 때문이다.

9.  단어가 10개, 길이가 8이라 가중치 계산은 80번이면 끝난다.

<br>

### 🖥 소스 코드

```py
# 단어 갯수 지정
word_n = int(input())

# 단어들 리스트 만들기
word_lst = []
for _ in range(word_n) :
    word_lst.append(input())

# 문자들 마다에 곱해야할 수 딕셔너리화 시키기 {'G': 100, 'C': 1010, 'F': 1, 'A': 10000, 'D': 100, 'E': 10, 'B': 1}
alpha_digit_dic = {}

for each_lst in word_lst :
    cnt = 0
    for i in each_lst :

        if i not in alpha_digit_dic :
            alpha_digit_dic[i] = 10 ** (len(each_lst) - cnt - 1)
        elif i in alpha_digit_dic :
            alpha_digit_dic[i] += 10 ** (len(each_lst) - cnt - 1)
        cnt += 1

# 딕셔너리 Key값을 내림차순으로 솔팅하고 9부터 차례대로 곱해주기
digit_lst = sorted(list(alpha_digit_dic.values()), reverse=True)

sum = 0
for i in range(len(digit_lst)) :
    sum += digit_lst[i] * (9 - i)
ans = sum
print(ans)
```

<br>

### 💾 느낀점

1.  **"무엇에 숫자를 배정할까"를 "가중치를 먼저 구하자"로 바꾸는** 발상이 핵심이었다.  
    가중치만 나오면 그다음은 정렬 한 번이다.

2.  완전탐색으로도 풀리는 크기지만, 가중치 방식이 훨씬 빠르고 코드도 짧다.  
    두 방법의 답이 같은지 작은 입력으로 대조해 보고 확신이 생겼다.

3.  `AB` 와 `BA` 같은 입력에서 가중치가 둘 다 11이 되는 게 재미있었다.  
    이때는 9와 8을 아무렇게나 줘도 합이 같다.

4.  선행 0을 막는 조건이 없어서 예외 처리가 필요 없었다.  
    비슷한 문제에서 그 조건이 붙으면 훨씬 까다로워진다.
