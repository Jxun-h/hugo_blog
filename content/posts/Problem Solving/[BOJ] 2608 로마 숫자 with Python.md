---
author: ["Jxun-h"]
title: "[BOJ] 2608 로마 숫자 with Python"
date: "2026-12-09 09:54:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2608" target="_blank">BOJ 2608 로마 숫자</a>

<br>

### 💡 조건

1.  로마 숫자 기호는 `I`=1, `V`=5, `X`=10, `L`=50, `C`=100, `D`=500, `M`=1000 이다.

2.  보통은 큰 수를 왼쪽에 적고 전부 더하지만,
    `IV`=4, `IX`=9, `XL`=40, `XC`=90, `CD`=400, `CM`=900 처럼 **작은 수가 왼쪽에 오는 여섯 가지**가 있다.

3.  모든 수는 **가장 적은 개수의 기호**로 표현해야 한다.

4.  로마 숫자 두 개를 받아 더한 값을 **아라비아 숫자와 로마 숫자로** 각각 출력한다.

5.  각 수는 2000 이하이고 합은 4000보다 작다.

6.  **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
DLIII
MCMXL
```

#### 실행결과 1

```py
2493
MMCDXCIII
```

<br>

### ⌨️ 문제 풀이

1.  기본 기호는 `nums`, 빼서 읽는 두 글자 짝은 `extra` 로 사전 두 개를 둔다.

2.  `to_num()` 은 앞에서부터 읽으면서 **다음 글자까지 봐야 하는 경우**만 따로 처리한다.
    `I` 다음에 `V` 나 `X`, `X` 다음에 `L` 이나 `C`, `C` 다음에 `D` 나 `M` 이면 두 글자를 한꺼번에 읽는다.

    ```py
    if r[idx] == 'I':
        if r[idx+1] == 'V' or r[idx+1] == 'X':
            res += extra[r[idx:idx+2]]
            flag = False
    ```

3.  두 글자를 읽었으면 `idx` 를 2 늘리고, 아니면 1만 늘린다.
    마지막 글자는 다음 글자가 없으므로 그냥 더하고 끝낸다.

4.  합은 아라비아 숫자로 먼저 출력하고, 다시 로마 숫자로 되돌린다.

5.  되돌릴 때는 **자릿수별로** 본다.
    `n` 이 남은 자릿수이므로 4면 천의 자리, 3이면 백의 자리 식이다.

    ```py
    num = int(total[t-n])
    ```

6.  각 자리는 9와 4를 먼저 걸러 내고, 5 이상이면 가운데 기호를 하나 붙인 뒤 **나머지를 5로 나눈 나머지만큼** 작은 기호를 반복한다.

    ```py
    if num >= 5:
        ans += 'D'
    ans += 'C'*(num%5)
    ```

7.  천의 자리는 합이 4000 미만이라 `M` 을 그 수만큼 붙이면 끝난다.

<br>

### 🖥 소스 코드

```py
nums = {'I':1, 'V':5, 'X':10, 'L':50, 'C':100, 'D':500, 'M':1000}
extra = {'IV':4, 'IX':9, 'XL':40, 'XC':90, 'CD':400, 'CM':900}

def to_num(r):
    res = 0
    n = len(r)
    idx = 0
    while idx < n:
        if idx == n-1:
            res += nums[r[idx]]
            break
        
        flag = True
        if r[idx] == 'I':
            if r[idx+1] == 'V' or r[idx+1] == 'X':
                res += extra[r[idx:idx+2]]
                flag = False
        elif r[idx] == 'X':
            if r[idx+1] == 'L' or r[idx+1] == 'C':
                res += extra[r[idx:idx+2]]
                flag = False
        elif r[idx] == 'C':
            if r[idx+1] == 'D' or r[idx+1] == 'M':
                res += extra[r[idx:idx+2]]
                flag = False
                
        if not flag:
            idx += 2
        else:
            res += nums[r[idx]]
            idx += 1
            
    return res
            
a, b = input(), input()
a = to_num(a)
b = to_num(b)
total = a+b
print(total)

ans = ''
total = str(total)
t = len(total)
n = len(total)
while n:
    num = int(total[t-n])
    if n == 4:
        ans += 'M'*num
    elif n == 3:
        if num == 9:
            ans += 'CM'
        elif num == 4:
            ans += 'CD'
        else:
            if num >= 5:
                ans += 'D'
            ans += 'C'*(num%5)
    elif n == 2:
        if num == 9:
            ans += 'XC'
        elif num == 4:
            ans += 'XL'
        else:
            if num >= 5:
                ans += 'L'
            ans += 'X'*(num%5)
    elif n == 1:
        if num == 9:
            ans += 'IX'
        elif num == 4:
            ans += 'IV'
        else:
            if num >= 5:
                ans += 'V'
            ans += 'I'*(num%5)
    n -= 1
    
print(ans)
```

<br>

### 💾 느낀점

읽는 쪽과 쓰는 쪽을 모두 만들어야 해서 분량이 제법 됐다.
9와 4를 먼저 빼고 나머지를 5로 나눠 처리하는 패턴이 세 자리에서 똑같이 반복되는 게 눈에 보여서, 규칙 자체는 생각보다 단순하다고 느꼈다.
