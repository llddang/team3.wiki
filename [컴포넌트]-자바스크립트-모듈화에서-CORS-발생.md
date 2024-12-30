
![Network 탭의 CORS 에러 문구](https://github.com/user-attachments/assets/e7b043cb-edb3-4ca7-9974-6cbf40bce532)

![consol 창에서 CORS 에러 문구](https://github.com/user-attachments/assets/4d5fa7de-3a5e-4b97-86e1-c61b4b860b7f)

<br />

## CORS (Cross-Origin Resource Sharing) 란?

브라우저 보안 기능 중 하나로, 한 출처(Origin)의 웹 페이지가 **다른 출처의 리소스에 접근하는 것**을 제한하거나 허용하는 매커니즘이다.

<br />

그럼 같은 출처인지 어떻게 판단할까?

<br />

출처는 **프로토콜**_(http, https)_, **호스트**_(naver.com, google.com)_, **포트**로 구성된다.

그래서 프로토콜, 호스트, 포트가 동일하다면 같은 출처라고 판단한다.

<br />

## 에러 발생 이유

발생 당시에는 파일을 이용하여서 브라우저를 띄웠다.

즉 페이지의 출처는 아래와 같다.

<table>
<thead>
    <th width="150px" align="center">Protocol</th>
    <th width="150px" align="center">Host</th>
    <th width="150px" align="center">Port</th>
    <th width="150px" align="center">Resource</th>
</thead>
<tbody><tr><td align="center">file</td><td align="center">null</td><td align="center">null</td><td align="center">path-to-file</td></tr></tbody>
</table>

그리고 스크립트 내부에서 import 구문을 사용하기 위해 **type="module"**속성을 스크립트에 붙여주었다.

type="module" 속성이 있는 경우 **ES6 문법**이 적용되어, CORS 정책이 적용된다.

<br />

로컬 파일은 출처가 없거나 빈 상태로 간주된다.

출처가 없기 때문에 로컬 파일을 불러올 때, 같은 출처인지 확인할 수가 없어서 `CORS 에러`가 발생하게 된다.


<br />

## 해결 방법
현재 우리가 파일을 이용하여 브라우저를 띄웠기 때문에 Protocol은 file, 나머지는 비어있다.

그럼 파일을 이용해서가 아닌 서버를 띄워주어 출처를 비교할 수 있도록 하면 해결된다!

<br/>

**간단한 방법 1.** VScode를 사용한다면 확장 프로그램에서 `Live Server` 설치 후, Open in Liver Server로 프로젝트를 열어주면 된다.
![image (3)](https://github.com/user-attachments/assets/8d7349f5-f253-491c-ab7c-3fd46fba3b21)

<br/>

**방법 2.** http-server, live-server 등 로컬 서버 사용

```bash
# 서버 설치
npm install -g http-server #(-g : 전역에서 사용하겠다.)
npm install -g live-server

# 서버 실행
http-server
live-server
```
