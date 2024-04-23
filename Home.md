# HTML

## 코드 작성 규칙

### 대전제

- DTD를 제외한 모든 요소와 애트리뷰트는 소문자로 작성한다.
![image](https://github.com/KOPO-DA5/Retro-game-console/assets/167735084/dbf1df5b-abed-4934-8976-96ad9f80b49a)

- 애트리뷰트 값은 큰 따옴표로 묶는다.
![image](https://github.com/KOPO-DA5/Retro-game-console/assets/167735084/667d3b67-82dc-47f2-9ffb-f88b9756a3b7)

### 아이디, 클래스

- 아이디와 클래스의 속성 값은 숫자, 대문자, 특수문자로 시작할 수 없다.
- 애트리뷰트의 속성 값은 숫자, 특수문자로 시작할 수 없으며, 대문자로는 시작할 수 있다.
- 아이디는 소문자 카멜 표기법을 사용한다. 스타일 지정을 위해 사용하지 않으며, DOM 조작을 위해 사용해야 한다.
![image](https://github.com/KOPO-DA5/Retro-game-console/assets/167735084/644d67ca-4094-4f9f-b3e4-c8e8cde85b3c)

- 클래스는 아이디와 시각적 구분을 위해 하이픈 표기법을 사용한다.
![image](https://github.com/KOPO-DA5/Retro-game-console/assets/167735084/6dbbf66d-e28b-4ba6-9af4-a5f367bfcc9c)

### 들여쓰기(indent)

- body 태그 안의 모든 요소는 중첩의 깊이에 따라 1탭 들여쓰기를 진행한다. 1탭의 크기는 공백 2칸이다.
![image](https://github.com/KOPO-DA5/Retro-game-console/assets/167735084/322cceb1-a6b3-47f1-b61f-27d72c0d41e7)

### 빈 줄

- 그룹 되어있는 태그들을 구분하기 위하여 코드 간 1줄의 빈 줄을 사용하는 경우가 있지만, 이 경우 주석 사용을 권장하며 빈 줄을 사용하지 않는다.
![image](https://github.com/KOPO-DA5/Retro-game-console/assets/167735084/c1815eb2-645b-4fcd-9176-e83d9b4709ab)

### 주석

- 주석 기호와 내용 사이에는 반드시 공백이 한 칸 있어야 한다. 시작 주석과 끝 주석 모두 작성하는 것을 권장한다.
![image](https://github.com/KOPO-DA5/Retro-game-console/assets/167735084/d38735a3-ed11-41fe-806c-e379e192f750)

### 공백 및 종료 태그

- 태그 명과 애트리뷰트, 애트리뷰트와 애트리뷰트 사이에 한 개의 공백이 필요하며 한 개 이상의 공백은 사용하지 않는다.
- HTML5를 사용한다면 닫는 기호를 생략해서 문서를 작성하고 XHTML을 사용한 경우는 닫는 기호를 반드시 사용한다.

- HTML5가 아닌 경우, 종료 태그가 없는 태그의 닫는 규칙 앞에도 한 개의 공백이 필요하다.
![image](https://github.com/KOPO-DA5/Retro-game-console/assets/167735084/09f83f18-897f-47da-b71d-14f72ed9f594)

### DOCTYPE

- 보통 DTD라고 표현하며, HTML 문서를 작성할 때 가장 먼저 선언한다. HTML5를 기본적으로 사용한다.

### 스타일 선언

- CSS는 외부 파일에 작성해서 사용한다. 이러한 작업 방식을 External Type 방식이라 명칭한다.

### 자바스크립트 선언

- 웹 브라우저가 렌더링을 마치기 전에 자바스크립트로 어떠한 동작을 실행해야 한다면 요소 안에 스크립트를 선언한다.
- 그 외에는 태그 앞에 자바스크립트를 작성하는 것이 성능적인 측면에서 좋다.
![image](https://github.com/KOPO-DA5/Retro-game-console/assets/167735084/0f3689ed-4bbe-415e-8078-c3572e4c59a4)






- 영어, 숫자, 특수문자 중 일부만 인식이 가능하다. id는 전체에서 1개만 사용 가능하다. 
- 첫 시작에는 가능한 문자로 시작하고, 숫자, 특수문자, 대문자의 사용은 지양한다.

![image](https://github.com/KOPO-DA5/Retro-game-console/assets/167735084/0de5636e-b5a1-4102-a84e-c97ed080eb40)

- prefix, subfix, suffix의 사용을 권장한다. (접두어, 접미어 등)
- 띄어쓰기가 필요한 부분에는 다음 문자의 앞글자를 대문자로 사용하거나 언더바를 사용한다.

![image](https://github.com/KOPO-DA5/Retro-game-console/assets/167735084/e3817ba2-82f7-4061-8c28-a4ae95c38629)

- 위치, 역할, 형태를 조합하며 상태(ex.on/off)에 대한 부분도 필요 시 추가한다. 내용이 많아질 경우, 위치와 상태를 나누어 클래스를 2개로 작성한다.

![image](https://github.com/KOPO-DA5/Retro-game-console/assets/167735084/7e871095-ac86-45ae-bc0b-4fcbf1c4dd55)

## CSS 클래스명

- 클래스명 네이밍 규칙
    - 케밥 케이스
        - ex) kebab-case

## JS

- 가능한 1줄에 명령 하나만을 적는다.
- 코드 명령이 다 끝나면 세미콜론(;)을 표시한다.
- Operators(=+-*/)의 앞, 뒤와 컴마(,) 뒤로는 가능한 띄어쓰기를 1칸을 붙인다.

![image](https://github.com/KOPO-DA5/Retro-game-console/assets/167735084/13f3d19c-6a64-4beb-86c6-7a2534f42859)

- 여는 중괄호는 앞에 한 칸 띄어쓰기를 붙인다.
- 코드 내용에 따라 들여쓰기 해야 하는 부분에는 Tab키를 사용한다.
- 변수명, 함수명은 영문으로만 입력한다. 띄어쓰기가 필요한 경우 대문자로 구분한다.

- Complex/compound statement를 사용한 경우, 중괄호 안의 내용은 다음 줄부터 작성한다.
- 닫는 중괄호는 새로운 줄로 내리고 끝에 세미콜론(;)을 붙이지 않는다.
- 블록 내용이 1줄이라도 중괄호로 감싼다.

![image](https://github.com/KOPO-DA5/Retro-game-console/assets/167735084/4ab362fd-dee1-4dd4-9a89-8e1756cef15f)

- Object(객체)에서는 속성과 값을 하나의 줄에 각자 써주며 끝에 컴마(,)로 구분한다.
- 콜론(:)의 뒤에는 띄어쓰기를 1칸 붙인다.
- 마지막 속성&값 끝에는 컴마(,)를 붙이지 않는다.
- Object의 경우, 닫는 중괄호는 새로운 줄로 내리고 끝에 세미콜론(;)을 붙인다.
- 객체 속성&값이 1개인 경우에도 줄을 나누어 작성한다.

![image](https://github.com/KOPO-DA5/Retro-game-console/assets/167735084/169b4264-9fbb-431b-9edb-aad7cceeeccc)

## Prefix, Subfix, Suffix

### 공통적으로 많이 사용되는 영역 분류

![image](https://github.com/KOPO-DA5/Retro-game-console/assets/167735084/3d163ab2-9744-4e0b-a8e4-a75999e3b1cb)

### 분류별 prefix
![image](https://github.com/KOPO-DA5/Retro-game-console/assets/167735084/99a52b27-e7b8-40ae-bd97-d37b4a68e035)
![image](https://github.com/KOPO-DA5/Retro-game-console/assets/167735084/a709a75a-7948-4570-b7de-4a9614862706)

### 분류별 subfix
![image](https://github.com/KOPO-DA5/Retro-game-console/assets/167735084/b7f5f2e0-3223-483f-ab93-929cff05d7da)

### 분류별 suffix
![image](https://github.com/KOPO-DA5/Retro-game-console/assets/167735084/58ff51cd-3244-4739-8623-03f29a8a5555)


## Id

- camelCase
    - ex) errorMessage

### img

- 언더바로 단어 구분
ex) btn_기능_번호