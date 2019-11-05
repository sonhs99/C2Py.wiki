# 어휘
본 문서에서는 어휘분석에서 사용할 단어들을 정의한다.
## KEYWORD
Keyword | Comment
--------|--------
mainprog|
function|
begin   |
end     |
if      |
elif    |
else    |
nop	|
for	|
while	|
return  |
in	|
int	|
float 	|

## OPERATOR
Operator|Priority|Comment
--------|--------|-------
\+      |
\-      |
\*      |
/       |
=       |
!       |
==      |
!=      |
<       |
<=      |
\>      |
\>=     |
,       |
:       |
;       |
(       |
)       |
[       |
]       |

## IDENTIFIER
식별자는 대,소문자 알파벳으로 시작하여 대,소문자 및 숫자를 포함하는 문자열이다.

* 정규식 : [A-Za-z][A-Za-z0-9]*	

## NUMBER(include integer and floating point)
수는 실수와 정수를 포함하며, 정수 0을 제외한 나머지 정수는 양수 숫자로 시작한다.

* 정규식 : (0|[1-9][0-9]*)("."[0-9]+[1-9])?	

## COMMENT
주석은 "//"부분부터 줄 끝까지이다.

* 정규식 : "//".*(\n|^) 

## WHITESPACE
공백은 탭'\t'과 공백'\b'으로 이루어진 문자열이다.

* 정규식 : [ \t]+	
