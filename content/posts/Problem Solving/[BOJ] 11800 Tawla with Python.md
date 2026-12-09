---
author: ["Jxun-h"]
title: "[BOJ] 11800 Tawla with Python"
date: "2026-12-09 17:15:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11800" target="_blank">BOJ 11800 Tawla</a>

<br>

### 💡 조건

1.  주사위 두 개를 던져 나온 수에 따라 외칠 문장을 출력한다.

2.  각 눈에는 별칭이 있다. 1 `Yakk` · 2 `Doh` · 3 `Seh` · 4 `Ghar` · 5 `Bang` · 6 `Sheesh`

3.  두 수가 다르면 **큰 수의 별칭부터** 이어서 부른다.

4.  **같은 수가 나오면** 전용 이름을, 두 수의 **합이 11이면** `Sheesh Beesh` 를 부른다.

5.  각 테스트마다 `Case n:` 을 앞에 붙여 출력한다.

6.  **구현, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
1 2
2 3
3 4
```

#### 실행결과 1

```py
Case 1: Doh Yakk
Case 2: Seh Doh
Case 3: Ghar Seh
```

<br>

### ⌨️ 문제 풀이

1.  눈과 이름의 대응이 전부라 **딕셔너리 두 개**로 표를 만들었다.
    하나는 보통 별칭, 다른 하나는 두 눈이 같을 때 쓰는 이름이다.

2.  출력 앞머리는 줄바꿈 없이 먼저 찍어 둔다.

    ```py
    print('Case {}:'.format(step + 1), end=' ')
    ```

3.  판정 순서가 중요하다. **같은 수인지 먼저** 보고, 아니면 합이 11인지, 그다음이 일반적인 경우다.

4.  일반적인 경우는 `max` 와 `min` 으로 큰 수와 작은 수를 가려 별칭을 이어 붙인다.

    ```py
    print(name_1[max([a, b])] + ' ' + name_1[min([a, b])])
    ```

5.  합이 11이 되는 조합은 5와 6뿐이라 같은 수인 경우와 겹치지 않는다.

6.  조건이 겹치지 않더라도 특수한 경우를 앞에 두면 읽기가 쉬워진다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

name_1 = {
    1: "Yakk",
    2: "Doh",
    3: "Seh",
    4: "Ghar",
    5: "Bang",
    6: "Sheesh"
}

name_2 = {
    1: "Habb Yakk",
    2: "Dobara",
    3: "Dousa",
    4: "Dorgy",
    5: "Dabash",
    6: "Dosh"
}

for step in range(int(stdin.readline().rstrip())):
    a, b = map(int, stdin.readline().rstrip().split())

    print('Case {}:'.format(step + 1), end=' ')

    if a == b:
        print(name_2[a])
    else:
        if a + b == 11:
            print('Sheesh Beesh')
        else:
            print(name_1[max([a, b])] + ' ' + name_1[min([a, b])])
```

<br>

### 💾 느낀점

규칙을 표로 옮기는 문제라, 딕셔너리를 두 개로 나눠 두니 조건문이 세 갈래로 정리됐다.
출력 형식에 `Case n:` 이 붙는 유형은 앞머리를 먼저 찍고 본문을 이어 붙이는 방식이 편했다.
