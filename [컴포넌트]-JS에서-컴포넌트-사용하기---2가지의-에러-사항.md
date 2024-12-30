우리 프로젝트에서는 공통으로 사용될 **Header** & **Footer**는 컴포넌트로 만들어서 사용하기 편리하도록 하였다.
또한 공용으로 사용되진 않지만, 코드 구조 상에 다른 페이지로 만들면 좋을 만한 요소인 **방명록 글**도 컴포넌트로 만들었다.

기본적인 골조는 아래와 같다.
```jsx
class 컴포넌트명 extends HTMLElement {
    constructor() {
        super();
    }
    connectedCallback() {
        this.render();
        this.afterLogic();
    }
    render() {
    this.innerHTML = `
        <html 내용 />
    `;
    }
    afterLogic() {
        // 컴포넌트 내에서 사용되는 로직
    }
}
customElements.define("tml-컴포넌트명", 컴포넌트명);
````

**HTMLElement**을 상속받아 새로운 HTML 요소를 생성할 수 있도록 하였다.

<br/>

**constructor()** 는 클래스가 생성될 때 호출 되는 매서드로 모든 클래스에서 거의 필수요소라고 볼 수 있다.

우리는 `HTMLElement`  클래스를 상속받았으므로, **super()**를 호출하여 상위 클래스의 기능을 초기화하였다.

<br/>

**connectedCallback**은 DOM에 해당 컴포넌트가 추가될 때 자동으로 실행되는 매서드이다.

따라서 해당 부분에 그려질 `UI`가 **render** 되는 부분을 추가하였고,

또한 UI 가 그려진 후 `UX 조작`을 위해 **afterLogic** 이라는 함수를 추가하였다.


<br/>

<br/>


### 컴포넌트로 사용하던 중 처음 마주한 에러
<img src="https://github.com/user-attachments/assets/f5b02e96-7e09-4b64-8ddc-9e255b0877c3" alt="module 에러">

**해결 방법**은 커스텀 컴포넌트를 불러오는 스크립트에서 `type=”module”`을 설정해주면 된다.

에러가 난 이유는 컴포넌트 내부에서 **import 구문**을 사용하고 있다.

import 구문은 **ES6**에 새롭게 도입된 문법으로 기존의 javascript에서는 지원을 하지 않아서 발생한 문제였다.

그러면 <code>type=”module”</code>을 붙였을 때와 붙이지 않았을 때, 차이를 간략하게 작성해보았다.

<table>
<thead><th width="150px">특징</th><th width="300px">기본 <script></th><th width="300px"><script type="module"></th></thead>
<tbody>
<tr><td>스코프</td><td>글로벌 스코프</td><td>모듈 스코프</td></tr>
<tr><td>ES 문법</td><td>지원 안 함</td><td>지원 함</td></tr>
<tr><td>strict mode</td><td>명시적으로 사용해야 함</td><td>기본적으로 strict mode</td></tr>
<tr><td>지연 실행</td><td>기본적으로 즉시 실행</td><td>DOM이 로드된 후 실행</td></tr>
</tbody>
</table>

<br />

<br />


### 두 번째로 마주한 에러
![이벤트 중첩 에러](https://github.com/user-attachments/assets/9286ab99-22ed-495b-b4bf-95cc06f0e902)

방명록 글을 삭제하기 전 정말로 삭제할 것인지 확인하고 있다.

삭제 버튼의 `click 이벤트`에서 **confirm 매서드**가 동작하고, 이에 확인이 눌려야지만 삭제 API가 실행된다.

<br />

디버깅해보니 confirm 창이 닫힐 때마다, 삭제버튼의 `click 이벤트`가 다시 실행되는 것이 확인되었다.

이벤트 중첩의 이유는 **connectedCallback**이 사용자 정의 요소가 문서에 연결된 요소에 추가될 때마다 호출된다.

connectedCallback 함수 안에는 삭제 버튼 클릭 이벤트를 등록하는 코드가 있다.

즉 방명록 글이 3개라면, 3번 connectedCallback가 호출 되고, 3개의 이벤트가 중첩되는 것이었다!

<br />

connectedCallback함수에서 이벤트가 등록하기 전에, 이벤트들을 삭제하는 방식으로 해결하였다.

```jsx
    this.removeDeleteEvent();
    this.removeEditEvent();
```
