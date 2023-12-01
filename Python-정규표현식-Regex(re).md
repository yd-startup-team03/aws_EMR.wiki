> 메타문자 종류 : `. ^ $ * + ? { } [ ] \ | ( )`

## 문자일치
` [ ] `-> 문자 집합<br>
` - ` -> 범위 지정<br>
> 예시:<br>
> ` [akm$] ` -> 'a' or 'k' or 'm' or '$'<br>
> ` [a-zA-Z] ` -> a, b, c, ..., z, A, B, C, ..., Z = 모든 알파벳<br><br>

` ^ ` -> 여집합(제외)<br>
> 예시:<br>
> ` [^5] ` -> 5를 제외<br>
> 주의:<br>
> ` [5^] ` -> '5' 또는 '^'<br><br>

` \ ` -> escape(\w, \d, \s => 'w', 'd', 's'가 아닌 word, digit. whitespace를 뜻하는 명령어로 쓰임)<br>
> 종류:<br>
> ` \d ` = ` [0-9] `<br>
> ` \D ` = ` [^0-9] `<br>
> ` \s ` = ` [ \t\n\r\f\v] `<br>
> ` \S ` = ` [^ \t\n\r\f\v] `<br>
> ` \w ` = ` [a-zA-Z0-9_] `<br>
> ` \W ` = ` [^a-zA-Z0-9_] `<br>
> 예시:<br>
> ` [\s,.] ` -> 모든 공백 문자(` \s `), ',', '.' 와 일치하는 문자<br>
> 주의:<br>
> '\section'과 일치하는 RE를 작성하려면 ` \\\\section `을 작성해야 한다는데 뭔소린지 모르겠음...<br>
> [백 슬래시 전염병: 참고링크](https://docs.python.org/ko/3/howto/regex.html#the-backslash-plague)<br><br>

` . ` -> 모든 문자 1개(`re.DOTALL`)<br>

---

## 반복하기
` * ` -> 앞 문자 0개 이상<br>
> 예시:<br>
> ` ca*t ` -> 'ct', 'cat', 'caat', 'caaat', ...<br>
> ` a[bcd]*b ` -> 'ab', 'abb', 'acb', 'abdb', 'abcccdddb'...<br><br>

` + ` -> 앞 문자 1개 이상<br>
> 예시:<br>
> ` ca+t ` -> 'cat', 'caat', 'caat', 'caaat', ...<br><br>

` ? ` -> 앞 문자 0개 또는 1개<br>
> 예시:<br>
> ` home-?brew ` -> 'homebrew', 'home-brew'<br><br>

` {m} ` -> 최소 m번 반복<br>
` {m,n} ` -> 최소 m번, 최대 n번 반복<br>
` {,n} ` -> 최대 n번 반복 = ` {0,n} `<br>
> 예시:<br>
> ` a/{1,3}b ` -> 'a/b', 'a//b', 'a///b'<br>
> ` a/{3}b ` -> 'a///b', 'a////b', 'a/////b', ...<br>
> ` a/{0,}b ` -> 'a/b', 'a//b', 'a///b', 'a////b', 'a/////b', ...<br>
> 일치하는 표현식:<br>
> ` {0,} ` => ` * `<br>
> ` {1,} ` => ` + `<br>
> ` {0,1} ` => ` ? `<br><br>



> 참고 링크 : https://docs.python.org/ko/3/howto/regex.html