# HTML

## 코드 작성 규칙

### 대전제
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