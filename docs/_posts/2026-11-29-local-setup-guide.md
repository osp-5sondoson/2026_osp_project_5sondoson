---
layout: post
title: "기쁘띠콘 프로젝트 로컬 실행 가이드"
author: minjinini
type: Guide
summary: "GitHub 저장소를 clone한 뒤 필요한 패키지와 Firebase를 설정하고 기쁘띠콘을 로컬에서 실행하는 방법을 설명합니다."
---

> 한 줄 요약: GitHub에서 기쁘띠콘 프로젝트를 내려받아 가상환경과 Firebase 설정을 준비하고, 로컬 서버를 실행한 뒤 회원가입과 로그인까지 확인하는 과정을 설명합니다.

## 1. 왜 필요했나 (배경·문제)

기쁘띠콘은 Python과 Flask를 기반으로 동작하고, Firebase Realtime Database를 사용해 회원, 상품, 리뷰, 좋아요 데이터를 저장하는 웹 애플리케이션이다.

따라서 GitHub 저장소를 clone하는 것만으로는 바로 실행할 수 없고, 프로젝트에 필요한 Python 패키지를 설치하고 Firebase 연결을 위한 설정 파일을 준비해야 한다.

특히 Firebase 설정 파일인 `authentication/firebase_auth.json`은 Firebase 프로젝트의 설정값을 포함하고 있기 때문에 GitHub 저장소에 올라가지 않는다. 프로젝트를 처음 실행하는 사람은 이 파일을 별도로 전달받아 알맞은 위치에 넣어야 한다.

이 글에서는 GitHub 저장소를 처음 받은 상태에서 기쁘띠콘 프로젝트를 로컬 환경에 설정하고 실행한 뒤, 회원가입과 로그인까지 정상적으로 동작하는지 확인하는 과정을 순서대로 설명한다.

## 2. 어떻게 했나 (본문)

### 2-1. GitHub 저장소 clone

먼저 GitHub에 있는 기쁘띠콘 프로젝트 저장소를 로컬 컴퓨터로 내려받는다.

```bash
git clone https://github.com/osp-5sondoson/2026_osp_project_5sondoson.git
cd 2026_osp_project_5sondoson
```

`git clone` 명령어는 GitHub 저장소를 현재 컴퓨터로 복사한다.  
그다음 `cd` 명령어를 이용해 내려받은 프로젝트 폴더로 이동한다.

### 2-2. Python 가상환경 생성

프로젝트에서 사용하는 Python 패키지를 다른 프로젝트와 분리해서 관리하기 위해 가상환경을 만든다.

```bash
python3 -m venv venv
source venv/bin/activate
```

첫 번째 명령어는 `venv`라는 이름의 가상환경을 생성하고, 두 번째 명령어는 macOS와 Linux 환경에서 해당 가상환경을 활성화한다.

Windows에서는 다음 명령어를 사용한다.

```bash
venv\Scripts\activate
```

가상환경을 활성화한 뒤 프로젝트에 필요한 패키지를 설치한다.

```bash
pip install -r requirements.txt
```

현재 `requirements.txt`에는 다음과 같이 Flask와 Pyrebase4가 포함되어 있다.

```text
Flask>=3.0,<4
Pyrebase4>=4.8,<5
```

Flask는 웹 애플리케이션 서버를 실행하는 데 사용하고, Pyrebase4는 Python 코드에서 Firebase Realtime Database와 연결하기 위해 사용한다.

### 2-3. Firebase 설정 파일 준비

다음으로 Firebase 연결에 필요한 설정 파일을 준비한다.

기쁘띠콘 프로젝트에서는 다음 위치의 파일을 사용한다.

```text
authentication/firebase_auth.json
```

파일에는 Firebase 콘솔의 웹 앱 설정값을 입력한다.

```json
{
  "apiKey": "...",
  "authDomain": "...",
  "databaseURL": "https://<프로젝트>-default-rtdb.<지역>.firebasedatabase.app/",
  "projectId": "...",
  "storageBucket": "...",
  "messagingSenderId": "...",
  "appId": "..."
}
```

`firebase_auth.json`은 Firebase 연결에 필요한 설정 정보를 포함하고 있기 때문에 GitHub에는 올리지 않는다. 따라서 프로젝트를 실행하려면 팀원에게 파일을 별도로 전달받아 `authentication` 폴더 안에 넣어야 한다.

파일이 없거나 경로가 잘못되어 있으면 프로젝트 실행 과정에서 `FileNotFoundError`가 발생할 수 있으므로 파일 이름과 위치를 확인해야 한다.

### 2-4. Flask 애플리케이션 실행

필요한 패키지 설치와 Firebase 설정이 완료되면 프로젝트 루트에서 다음 명령어를 실행한다.

```bash
python3 app.py
```

기쁘띠콘의 `app.py` 마지막 부분에서는 다음 코드로 Flask 개발 서버를 실행한다.

```python
if __name__ == "__main__":
    app.run(debug=True, port=5001)
```

따라서 서버가 정상적으로 실행되면 브라우저에서 다음 주소로 접속할 수 있다.

```text
http://127.0.0.1:5001
```

프로젝트에는 개발용 기본 세션 서명 키가 설정되어 있기 때문에 로컬 실행 시에는 별도의 환경변수 없이도 사용할 수 있다.

필요한 경우 다음과 같이 `SECRET_KEY` 환경변수를 지정할 수도 있다.

```bash
export SECRET_KEY="임의의 긴 문자열"
```

### 2-5. 회원가입 확인

서버가 정상적으로 실행되면 회원가입 페이지에서 새로운 계정을 만들어 본다.

기쁘띠콘의 회원가입에서는 아이디, 비밀번호, 학교 이메일을 입력하며 전화번호는 선택적으로 입력할 수 있다.

아이디는 영문과 숫자로 4~20자까지 사용할 수 있고 중복된 아이디는 사용할 수 없다. 비밀번호는 영문과 숫자를 포함해 8자 이상이어야 한다. 이메일은 `@ewha.ac.kr` 또는 `@ewhain.net` 도메인만 사용할 수 있다.

회원가입이 정상적으로 완료되면 사용자 정보는 Firebase Realtime Database의 `user` 노드에 저장된다.

비밀번호는 원문 그대로 저장하지 않고 SHA-256 해시값으로 변환하여 저장한다.

### 2-6. 로그인 확인

회원가입한 계정을 이용해 로그인한다.

로그인이 성공하면 사용자 아이디가 세션에 저장되고 로그인 후 화면으로 이동한다. 이후 상품 등록이나 리뷰 작성과 같이 로그인이 필요한 기능을 사용할 수 있다.

회원가입과 로그인까지 정상적으로 동작한다면 Python 패키지 설치, Firebase 연결, Flask 서버 실행과 같은 프로젝트의 기본 환경 설정이 정상적으로 완료된 것으로 확인할 수 있다.

## 3. 결과

위의 과정을 모두 완료한 뒤 `python3 app.py`를 실행하면 Flask 개발 서버가 5001번 포트에서 시작되고, 브라우저에서 기쁘띠콘 웹 페이지에 접속할 수 있다.

![기쁘띠콘 로컬 실행 화면]({{ '/assets/images/local-run.png' | relative_url }})

또한 로그인한 뒤 상품 목록으로 이동하면 화면 상단에 로그인한 사용자 아이디와 로그아웃 버튼이 표시되는 것을 확인할 수 있었다.

![기쁘띠콘 로그인 완료 화면]({{ '/assets/images/login-result.png' | relative_url }})

이를 통해 Python 패키지 설치, Firebase 연결, Flask 서버 실행, 로그인 세션까지 기본 실행 환경이 정상적으로 설정된 것을 확인할 수 있었다.

## 4. 정리

- GitHub 저장소를 clone한 뒤 Python 가상환경을 만들고 필요한 패키지를 설치해야 한다.
- `requirements.txt`를 이용하면 프로젝트에 필요한 Flask와 Pyrebase4를 한 번에 설치할 수 있다.
- Firebase 설정 파일은 GitHub에 포함되지 않기 때문에 별도로 전달받아 `authentication/firebase_auth.json` 위치에 넣어야 한다.
- 실제 프로젝트의 실행 명령어는 `python3 app.py`이며, 서버는 `127.0.0.1:5001`에서 실행된다.
- 회원가입과 로그인까지 확인하면 Firebase 연결과 기본 사용자 기능이 정상적으로 동작하는지 함께 확인할 수 있다.

이번 과정을 통해 GitHub 저장소의 코드만 내려받는 것으로는 웹 애플리케이션의 개발 환경이 완성되지 않고, 패키지와 외부 서비스 설정까지 동일하게 준비해야 프로젝트를 정상적으로 실행할 수 있다는 점을 확인했다.

다음에는 프로젝트를 처음 실행하는 사람이 Firebase 설정 파일 누락이나 Python 패키지 설치 오류를 더 쉽게 확인할 수 있도록 실행 전 체크 방법을 추가하면 좋을 것 같다.

## 참고

- 관련 파일: `README.md`
- 관련 파일: `requirements.txt`
- 관련 파일: `app.py`
- 관련 파일: `authentication/firebase_auth.json`
- Flask Documentation: https://flask.palletsprojects.com/
- Firebase Documentation: https://firebase.google.com/docs
- Pyrebase4: https://github.com/nhorvath/Pyrebase4
