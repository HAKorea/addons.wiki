애드온은 깃 submodule로 관리중

### 신규 애드온 추가
`cd addons`<br>
`git submodule add https://github.com/{user}/{repo} {localRepoDirName}`<br>
\# {localRepoDirName}은 {repo} 네임과 동일 이름 부여

### 애드온 업데이트
서브모듈은 특정 커밋(버전)을 가리키고 있음.<br>
애드온 원본 저장소에 업데이트가 생기면 서브모듈을 업데이트 해준다.

