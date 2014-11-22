Welcome to the **UNITYPI** wiki!  
해당 문서는 사용법에 대해서 기술되어 있습니다.

## Options
**기본사용예제**
```javascript
$('.foo').unitypi({
    string: [ '안녕하세요.', '반갑습니다.', '수고하세요.']
});
```
밑에 나열되는 리스트들은 unitypi 생성자 안에 들어갈수 있는 object의 property들입니다.

<dl>

<dt>string : Array (기본값 <code>['반가워요, 프로그래머!', '원하시는 문장을 쓰시면,', '이렇게 타이핑이 됩니다!']</code>)</dt>
<dd>
타이핑 효과를 줄 문장들을 array로 받습니다. 첫번째 문장이 타이핑되었다가 지워지고, 다음 문장을 같은 패턴으로 반복하게 됩니다. 마지막 문장 타이핑이 완료되면 지워지지 않고 애니메이션은 종료됩니다.
</dd>

<dt>typingSpeed : Number (default <code>200</code>)</dt>
<dd>
타자 속도를 입력합니다. <code>typingSpeed</code>의 단위는 milliseconds기준이 아닌 <strong>CPM(characters per minutes)</strong>을 기준으로 합니다.
</dd>

<dt>startDelay : Number (default <code>0</code>)</dt>
<dd>
각 문장 타이핑 시작 전 지연시간을 설정합니다. (단위: milliseconds)
</dd>

<dt>backSpeed : Number (default <code>100</code>)</dt>
<dd>
타이핑 된 문장을 지우는 속도를 조절합니다. 설정한 속도는 한 문자를 지울때 요소되는 시간입니다. (단위: milliseconds)
</dd>

<dt>backDelay : Number (default <code>1000</code>)</dt>
<dd>
각 문장을 지우기 전 지연시간을 설정합니다. (단위: milliseconds)
</dd>

<dt>cursor : String (default <code>'|'</code>)</dt>
<dd>
먼저 아래 CSS 코드를 여러분의 CSS파일에 넣어주세요.
<pre>
#blinker{
    -webkit-animation: blink 1.2s step-end infinite;
    -moz-animation: blink 1.2s step-end infinite;
    animation: blink 1.2s step-end infinite;
}
@keyframes blink {
    from, to { opacity: 0; }
    50% { opacity: 1; }
}
@-webkit-keyframes blink {
    from, to { opacity: 0; }
    50% { opacity: 1; }
}
@-moz-keyframes blink {
    from, to { opacity: 0; }
    50% { opacity: 1; }
}
</pre>
타이핑할때 깜빡이는 커서 모양을 설정합니다. 커서의 범용적인 모양인 <code>'|'</code>, <code>'_'</code>을 추천합니다.<br>
위 두가지 문자는 추천할 뿐이지, 개성있는 커서 모양을 만들고 싶은 분들은 다른 모양을 string으로 설정하시면 됩니다.
</dd>

<dt>eachTyping : function(string, posObj)</dt>
<dd>
타이핑 할 때마다의 해당 callback-function을 호출합니다.
</dd>

<dt>eachBack : function(string, sentenceIndex)</dt>
<dd>
문자를 지울때마다 해당 callback-function을 호출합니다.
</dd>
</dl>

