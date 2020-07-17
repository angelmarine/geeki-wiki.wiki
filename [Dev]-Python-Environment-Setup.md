# 개발 환경
### Requirements
- Python 3.6.x 기반 (가상환경 이용)
- Python Flask (서버)
- Firebase Database (데이터베이스)


## 가상환경 설치 및 실행

### Fabric을 이용한 설치
* 설치 대상 서버를 (원격), Fabric으로 설치를 할 PC를 (로컬)로 구분합니다.
* 현재는 Ubuntu 최신 빌드 환경에서만 설치 지원. (추후 LTS 기타 환경도 필요 시 지원)
* 설치 순서
> 1. (원격) OS 설치
> 2. (원격) 원격 접속에 사용할 계정 생성 (root 권한이 있어야 합니다.)
> 3. (원격) sshd 설치 (ssh 접속을 위해)
> 4. (로컬) python 3.x 설치 및 fabric 설치
> 5. (로컬) repo에서 fabfile.py 다운로드
> 6. (로컬) fabfile.py를 열어 아래의 정보 수정
>    * REPO_URL : repo 주소
>    * BRANCH_NAME : repo branch 설정 (기본은 master)
>    * PROJECT_NAME : 서비스 이름 설정 (기본은 bagel-cloud-api)
>    * REMOTE_HOST : 원격 서버 주소
>    * REMOTE_HOST_SSH : SSH로 접속할 원격 서버 주소
>    * LISTEN_PORT : 서비스 설치 시 사용할 포트 번호
>    * REMOTE_USER : 원격 접속 시 사용할 계정 정보
>    * (로컬) commandline 상에서 'fab new_server' 입력
> 7. 로그인을 위한 계정 암호 입력 및 설치 도중 git repo access 계정 정보 입력해야 합니다.

### 수동 설치
* Path 환경변수에 python 설치경로 **포함**시
$ python -m venv myvenv

* Path 환경변수에 python 설치경로 **미포함**시
$ ..(설치경로)..\python -m venv myvenv
 
### 실행
* Mac OS
$ source myvenv/bin/activate

* Windows
$ ..(가상환경 설치경로)..\myvenv\Scripts\activate


## Firebase admin sdk 설치
- 참고: [공식문서](https://firebase.google.com/docs/admin/setup#add_firebase_to_your_app)
```
$ pip install firebase-admin
```

## Flask 설치
```
$ pip install flask_restful
```