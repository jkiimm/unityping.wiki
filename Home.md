Welcome to the **Unityping** wiki!  
해당 문서는 사용법에 대해서 기술되어 있습니다.

## Options
**기본사용예제**
```javascript
$('.foo').unityping({
    string: [ '안녕하세요.', '반갑습니다.', '수고하세요.']
});
```
밑에 나열되는 리스트들은 unitypi 생성자 안에 들어갈수 있는 object의 property들입니다.

<dl>

<dt>string : Array</dt>
<dd>
타이핑 효과를 줄 문장들을 array로 받습니다. 첫번째 문장이 타이핑되었다가 지워지고, 다음 문장을 같은 패턴으로 반복하게 됩니다. 마지막 문장 타이핑이 완료되면 지워지지 않고 애니메이션은 종료됩니다.
</dd>

<dt>typingSpeed : Number (default <code>200</code>)</dt>
<dd>
타자 속도를 입력합니다. <code>typingSpeed</code>의 단위는 milliseconds기준이 아닌 <strong>CPM(Characters per Minute)</strong>을 기준으로 합니다.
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

<dt>eachTyping : function(string, posObj)</dt>
<dd>
타이핑 할 때마다의 해당 callback-function을 호출합니다.
</dd>

<dt>eachBack : function(string, sentenceIndex)</dt>
<dd>
문자를 지울때마다 해당 callback-function을 호출합니다.
</dd>
</dl>

