모든 CSS를 적용하는 데에 성공하고, 예쁘고 아름다운 UI를 얻었다. 아주 뿌듯하고 기쁜 순간이다.
우리의 코드는 다음과 같다.

```html
<div class="card" style="position:absolute; display:inline-block; margin-bottom:15px;
        width:350px; margin-top:390px;">
    <!-- something -->
</div>
```

UI는 예쁜데 코드가 아름답지 못하다. 기존에 있던 CSS 파일을 이용해 리팩토링 해보자.

### class로 뺄 수 있는 건 다 빼본다

absolute, inline-block 같은 건 이미 다 클래스로 존재한다.
그리고 padding과 margin은 5단위로 나누어진 클래스들이 존재하므로, 5의 배수로 스타일이 적용되고 있다면 해당 클래스가 있는지 꼭 찾아보고 적용하자.

```html
<div class="card absolute inline-block mrg-btm-15" style="width:350px; 
        margin-top:390px;">
    <!-- something -->
</div>
```

### class로 안빠지는 건 custom 클래스나 id로 빼서 적용시키자.

id값을 주고 custom CSS 파일인 zzazan.css 파일에 나머지 style 값들을 위치시켰다.

```html
<div id="signup-to-login-card" class="card absolute inline-block mrg-btm-15">
    <!-- something -->    
</div>
```

```css
/* zzazan.css */
# signup-to-login-card {
    width: 350px;
    margin-top: 390px;
}
```