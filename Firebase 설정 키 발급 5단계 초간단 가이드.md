# Firebase 설정 키(`firebaseConfig`) 발급 5단계 가이드

구글 계정만 있으면 **완전 무료**로 3분 안에 발급받으실 수 있습니다.

---

### 1단계: Firebase 콘솔 접속 및 프로젝트 만들기
1. 인터넷 브라우저에서 **[https://console.firebase.google.com/](https://console.firebase.google.com/)** 에 접속해 구글 계정으로 로그인합니다.
2. **`프로젝트 만들기`** (또는 `Create a project`) 버튼을 누릅니다.
3. 프로젝트 이름에 **`family-schedule`** 이라고 입력하고 **`계속`**을 누릅니다.
4. 다음 화면에서 `Google 애널리틱스` 스위치를 **끄고(비활성화)** **`프로젝트 만들기`** 버튼을 누른 뒤 완료되면 **`계속`**을 누릅니다.

---

### 2단계: 실시간 데이터베이스(Firestore) 생성하기
1. 왼쪽 메뉴에서 **`빌드(Build)`** → **`Firestore Database`** 를 클릭합니다.
2. **`데이터베이스 만들기`** 버튼을 누릅니다.
3. 위치 선택 화면이 나오면 **`asia-northeast3 (Seoul)`** 을 선택하고 **`다음`**을 누릅니다.
4. 보안 규칙 선택 화면에서 **`테스트 모드에서 시작`** 을 선택하고 **`만들기`** 를 누릅니다.

---

### 3단계: 익명 로그인 허용하기 (가족 간편 접속용)
1. 왼쪽 메뉴에서 **`빌드(Build)`** → **`Authentication`** 을 클릭하고 **`시작하기`**를 누릅니다.
2. **`Sign-in method`** 탭에서 **`익명(Anonymous)`** 을 클릭합니다.
3. 오른쪽 위 **`사용 설정`** 스위치를 켜고 **`저장`**을 누릅니다.

---

### 4단계: 웹 앱 등록 후 설정 키 복사하기 (가장 중요!)
1. 왼쪽 위 **`프로젝트 개요` 옆 톱니바퀴(⚙️) 아이콘** → **`프로젝트 설정`** 을 누릅니다.
2. 화면을 아래로 쭉 내리면 **`내 앱`** 섹션이 나옵니다. 여기서 **`</>` (웹 아이콘)** 을 클릭합니다.
3. 앱 닉네임에 **`family-web`** 이라고 적고 **`앱 등록`** 버튼을 누릅니다. *(호스팅 체크박스는 체크하지 마세요)*
4. 화면에 아래와 같은 코드가 나타납니다!

```javascript
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "family-schedule-xxxx.firebaseapp.com",
  projectId: "family-schedule-xxxx",
  storageBucket: "family-schedule-xxxx.firebasestorage.app",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abcdef"
};
```

---

### 5단계: 복사해서 채팅창에 붙여넣기
* 위 **`const firebaseConfig = { ... };`** 부분만 복사해서 이 채팅창에 그대로 붙여넣어 주세요!
* 제가 바로 그 설정을 넣은 완성본 `index.html`을 만들어 드릴 테니, GitHub에 올리신 `index.html`에 덮어쓰기만 하시면 끝납니다!