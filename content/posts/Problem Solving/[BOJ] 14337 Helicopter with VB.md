---
author: ["Jxun-h"]
title: "[BOJ] 14337 Helicopter with VB"
date: "2026-12-10 09:00:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14337" target="_blank">BOJ 14337 Helicopter</a>

<br>

### 💡 조건

1.  입력이 없다.

2.  문제에 제시된 **헬리콥터 그림**을 그대로 출력한다.

3.  **줄 끝에 공백이 남으면 안 된다.**

4.  **구현, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py

```

#### 실행결과 1

```py
      ===================
          ____||___
\ /      /       []\
 X=======           \__
/ \      \____________|
            ||  ||
         \-----------/
```

<br>

### ⌨️ 문제 풀이

1.  입력도 계산도 없고, 주어진 그림을 **한 줄씩 그대로 출력**하면 되는 문제다.

2.  `Console.WriteLine` 을 일곱 번 불러 일곱 줄을 찍었다.

    ```vbnet
    Console.WriteLine("      ===================")
    Console.WriteLine("          ____||___")
    ```

3.  그림에 역슬래시가 많은데, Visual Basic의 문자열에는 **이스케이프 문자가 따로 없어** 적은 그대로 출력된다.

4.  줄 끝에 공백이 남으면 안 되므로, 각 줄의 끝을 문제의 그림과 한 글자씩 맞춰야 한다.

5.  앞쪽 공백은 그림의 일부라 그대로 남겨 두어야 한다.

6.  다른 언어로도 같은 일을 하지만, 이 문제는 **Visual Basic 으로 제출**했다.

<br>

### 🖥 소스 코드

```vbnet
Module Main
 
  Sub Main()
    Console.WriteLine("      ===================")
    Console.WriteLine("          ____||___")
    Console.WriteLine("\ /      /       []\")
    Console.WriteLine(" X=======           \__")
    Console.WriteLine("/ \      \____________|")
    Console.WriteLine("            ||  ||")
    Console.WriteLine("         \-----------/")
  End Sub

End Module
```

<br>

### 💾 느낀점

계산이 없는 대신 그림을 한 글자도 틀리지 않게 옮기는 것이 전부인 문제였다.
역슬래시를 그대로 쓸 수 있다는 점 때문에 이런 그림 출력에는 오히려 편한 언어였던 것 같다.
