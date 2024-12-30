저희팀은 멤버 소개 페이지에 각 멤버를 나타내는 만화 캐릭터 위를 hover하면 작은 말풍선 이미지가 뜨는 기능을 추가하기로 하였습니다.

<br>

## 문제점

제가 시도했던 방법은 각 멤버 버튼마다 하나씩 말풍선 이미지를 추가하고 `hover`시에만 화면에 보이도록 하는 거였습니다. 하지만 이유가 무엇인지 화면에서는 무슨 캐릭터 버튼 위에 커서를 hover하든지 말풍선은 하나밖에 보이지 않아서 고민을 했습니다.

아래는 그 때 작성했던 코드입니다.

```css
.hoverImg {
  display: none; /* 기본적으로 안 보이게 함 */
  position: absolute;
  bottom: 70%; /* 말풍선 이미지가 캐릭터 버튼 '위쪽'에 있어야 하기 때문에 높게 잡았다! */
  left: 50%;
  transform: translateX(-50%);
  scale: 25%;
  pointer-events: none;
  opacity: 50%;
}

.characterContainer {
  position: absolute;
  width: max-content;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
}

.character:hover + .hoverImg {
  display: block;
}

```

chatGPT와 여러 검색 끝에 알아낸 건 바로!  위 코드에서 `bottom`, `left`, `transform` 는 부모 요소에 상대적으로 위치를 결정한다는 것! 저는 당시 버튼과 말풍선 이미지를 형제 관계로 작성한 상태였고, 그래서 말풍선 이미지는 각 버튼이 아닌 모든 버튼을 담고 있는  `.characterContainer`에 상대적으로 적용이 되어 있었습니다.

<br>

## 해결 방법

저는 이 문제점을 알고 난 뒤, 각 버튼 위에 말풍선을 위치시키기 위해 버튼을 말풍선 이미지의 부모요소로 넣기로 결정하였습니다.

```html
<div class="characterContainer">
	<button type="button" class="character" id="Puppy">
		<img class="hoverImg" id="puppyHover" src="../public/hover-image.png"/> /*말풍선 이미지*/
    <img src="../public/puppy.webp" alt="흰둥이" />
  </button>

  <button type="button" class="character" id="Zzangoo">
    <img class="hoverImg" src="../public/hover-image.png" />/*말풍선 이미지*/
    <img src="../public/zzangoo.webp" alt="짱구" />
  </button>

  <button type="button" class="character" id="Chulsoo">
    <img class="hoverImg" src="../public/hover-image.png" />/*말풍선 이미지*/
    <img src="../public/chulsoo.webp" alt="철수" />
  </button>

  <button type="button" class="character" id="Maengoo">
    <img class="hoverImg" src="../public/hover-image.png" />/*말풍선 이미지*/
    <img src="../public/maengoo.webp" alt="맹구" />
	</button>        
</div>
```

이렇게 각 버튼 태그 안에 말풍선 이미지를 넣은 뒤,

```css
.hoverImg {
  display: none; /* 기본적으로 안 보이게 함 */
  position: absolute;
  bottom: 62%;
  left: 30%;
  transform: translateX(-30%);
  scale: 25%;
  pointer-events: none;
  opacity: 50%;
}

#puppyHover {
  bottom: 50%;
}

.characterContainer{
  position: absolute;
  width: max-content;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
}

.character {
  position: relative;
  background: none;
  border: none;
  margin: auto;
  cursor: pointer;
}

.character:hover .hoverImg {
  display: block;
}

```

말풍선 이미지를 버튼 태그 안에 넣으니 버튼에 맞춰 이미지 위치를 손 쉽게 바꿀 수 있어 해결됬다!
![Animation](https://github.com/user-attachments/assets/57a4460e-8c5a-472f-982e-55a5a1940ca7)
