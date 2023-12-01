> 메타문자 종류 : `. ^ $ * + ? { } [ ] \ | ( )`

## 문자 일치
` [ ] `-> 문자 집합

` - ` -> 범위 지정

예시:

` [akm$] ` -> 'a' or 'k' or 'm' or '$'

` [a-zA-Z] ` -> a, b, c, ..., z, A, B, C, ..., Z = 모든 알파벳


` ^ ` -> 여집합(제외)

예시:

` [^5] ` -> 5를 제외

주의:

` [5^] ` -> '5' 또는 '^'


` \ ` -> escape(\w, \d, \s => 'w', 'd', 's'가 아닌 word, digit. whitespace를 뜻하는 명령어로 쓰임)

종류:

` \d ` = ` [0-9] `

` \D ` = ` [^0-9] `

` \s ` = ` [ \t\n\r\f\v] `

` \S ` = ` [^ \t\n\r\f\v] `

` \w ` = ` [a-zA-Z0-9_] `

` \W ` = ` [^a-zA-Z0-9_] `

예시:

` [\s,.] ` -> 모든 공백 문자(` \s `), ',', '.' 와 일치하는 문자

주의:

'\section'과 일치하는 RE를 작성하려면 ` \\\\section `을 작성해야 한다는데 뭔소린지 모르겠음...

[백 슬래시 전염병: 참고링크](https://docs.python.org/ko/3/howto/regex.html#the-backslash-plague)





` . ` -> 모든 문자 1개(`re.DOTALL`)



---

## 반복하기

` * ` -> 앞 문자 0개 이상

예시:

` ca*t ` -> 'ct', 'cat', 'caat', 'caaat', ...

` a[bcd]*b ` -> 'ab', 'abb', 'acb', 'abdb', 'abcccdddb'...





` + ` -> 앞 문자 1개 이상

예시:

` ca+t ` -> 'cat', 'caat', 'caat', 'caaat', ...





` ? ` -> 앞 문자 0개 또는 1개

예시:

` home-?brew ` -> 'homebrew', 'home-brew'





` {m} ` -> 최소 m번 반복

` {m,n} ` -> 최소 m번, 최대 n번 반복

` {,n} ` -> 최대 n번 반복 = ` {0,n} `

예시:

` a/{1,3}b ` -> 'a/b', 'a//b', 'a///b'

` a/{3}b ` -> 'a///b', 'a////b', 'a/////b', ...

` a/{0,}b ` -> 'a/b', 'a//b', 'a///b', 'a////b', 'a/////b', ...

일치하는 표현식:

` {0,} ` => ` * `

` {1,} ` => ` + `

` {0,1} ` => ` ? `



> 참고 링크 : https://docs.python.org/ko/3/howto/regex.html