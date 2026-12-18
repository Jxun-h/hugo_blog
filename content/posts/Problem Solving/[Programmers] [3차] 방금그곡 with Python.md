---
author: ["Jxun-h"]
title: "[Programmers] [3차] 방금그곡 with Python"
date: "2026-12-18 15:30:35+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/17683" target="_blank">Programmers 17683 [3차] 방금그곡</a>

<br>

### 💡 조건

1. 기억한 멜로디 문자열 `m`과 최대 100개의 곡 정보 배열 `musicinfos`(`"시작시각,끝시각,제목,악보"`)가 주어진다.
2. 음은 `#`이 붙는 반음을 포함해 1분에 1개씩 재생되며, 재생 시간이 악보보다 길면 처음부터 반복되고 짧으면 재생 시간만큼만 재생된다.
3. 재생된 멜로디 안에 `m`이 일치하는 곡이 여러 개면 재생 시간이 가장 긴 곡을, 재생 시간도 같으면 먼저 입력된 곡의 제목을 반환한다.
4. 조건과 일치하는 곡이 없으면 `"(None)"`을 반환한다.
5. **문자열 / 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| m | musicinfos | answer |
| --- | --- | --- |
| "ABCDEFG" | ["12:00,12:14,HELLO,CDEFGAB", "13:00,13:05,WORLD,ABCDEF"] | "HELLO" |
| "CC#BCC#BCC#BCC#B" | ["03:00,03:30,FOO,CC#B", "04:00,04:08,BAR,CC#BCC#BCC#B"] | "FOO" |
| "ABC" | ["12:00,12:14,HELLO,C#DEFGAB", "13:00,13:05,WORLD,ABCDEF"] | "WORLD" |

<br>

### ⌨️ 문제 풀이

1. `get_chord(info)` 함수로 문자열을 한 글자씩 순회하며 알파벳이 나오면 새 음으로 분리하고 `#` 같은 비알파벳 문자는 직전 음에 붙여 음 단위 리스트로 파싱한다.
2. `m`을 `get_chord(m)`으로 변환하고, `musicinfos`의 각 항목을 `,`로 나눈 뒤 시작 시각과 종료 시각을 분 단위로 환산해 재생 시간 `music_playtime`을 구한다.
3. 곡의 악보를 `get_chord`로 파싱한 뒤 `music_chord * (music_playtime // len(music_chord)) + music_chord[:music_playtime % len(music_chord)]`로 실제 재생된 음 리스트 `music_playchord`를 생성한다.
4. 각 곡의 `music_playchord`에서 길이 `ml`인 슬라이딩 윈도우 `chord[j:j + ml]`이 `m`과 일치하면 `(pt, idx, name)`을 `answer`에 추가한다.
5. `answer`를 재생 시간 내림차순, 입력 순서 오름차순(`key=lambda x: (-x[0], x[1])`)으로 정렬한 뒤, 비어 있으면 `"(None)"`, 아니면 `answer[0][2]`를 반환한다.

<br>

### 🖥 소스 코드

```py
def get_chord(info):
    chord = []
    stack = ''
    for i in info:
        if chr(96) < i.lower() < chr(123) and stack == '':
            stack += i
        elif chr(96) < i.lower() < chr(123) and stack != '':
            chord.append(stack)
            stack = i
        else:
            stack += i
    chord.append(stack)

    return chord


def solution(m, musicinfos):
    answer = []
    m = get_chord(m)
    length = len(musicinfos)
    ml = len(m)

    new_music_infos = []

    for i in range(length):
        music_info = musicinfos[i].split(',')
        start = list(map(int, music_info[0].split(':')))
        end = list(map(int, music_info[1].split(':')))
        music_playtime = abs((end[0] * 60 + end[1]) - (start[0] * 60 + start[1]))

        music_name = music_info[2]
        music_chord = get_chord(music_info[3])
        music_playchord = music_chord * (music_playtime // len(music_chord)) + music_chord[:music_playtime % len(music_chord)]

        new_music_infos.append([music_playtime, i + 1, music_name, music_playchord])

    for pt, idx, name, chord in new_music_infos:
        for j in range(len(chord) - ml + 1):
            if chord[j:j + ml] == m:
                answer.append((pt, idx, name))

    answer.sort(key=lambda x: (-x[0], x[1]))

    if len(answer) == 0:
        return "(None)"

    return answer[0][2]
```

<br>

### 💾 느낀점

`C`와 `C#`처럼 `#`이 붙은 음을 단순 문자열 포함 여부로 비교하면 오탐이 발생하기 때문에, 처음부터 음 단위의 리스트로 파싱하는 함수 `get_chord`를 따로 만들었다.
문자열 치환 방식 대신 리스트 슬라이싱으로 비교하니 `E#`이나 `B#` 같은 예외적인 `#` 표기가 들어와도 안전하게 동작했다.
정렬 기준에 재생 시간 내림차순과 입력 인덱스 오름차순을 함께 튜플로 묶어 주니 조건 처리가 깔끔해졌다.
