# 진도보고서

### 1주차
- 9/20 : flutter와 firebase 연동, google cloud platform(번역기능과, 텍스트 추출기능을 위함) 가입, 파이썬 beautifulsoap(크롤링을 위함)패키지설치
- 9/21 : flutter에서 메뉴판 촬영을 위한 카메라 기능구현

### 2주차
- 9/25 : google cloud vision API 이용 텍스트 추출 기능 구현

### 3주차
- 10/06 : python 이용 한국음식정보 크롤링 (https://github.com/hyunjun0414/Graduation_crawling)

### 4주차
- 10/12 : 알레르기 유발 음식정보 크롤링 (https://github.com/hyunjun0414/Graduation_crawling)
- 현재 카메라로 찍은 텍스트를 데이터베이스에서 가져오는 것에 문제가 있어 추후 코드 수정 예정 (10/14 해결) 
- 10/14 : 메뉴 설명 페이지(대락적 구조)추가, 음식정보와 알레르기 유발음식정보 크롤링코드 수정하여 firestore데이터베이스 구축

### 5주차
- 10/20 : 사용자 UI개선과 데이터베이스에 음식 description필드값 수동으로 추가

### 9주차
- 11/2 : 데이터베이스에 한국음식(161개) description필드값 수동으로 추가완료, 일치하는 정보가 없을경우 feedback받을 수 있는 버튼 구현 예정

### 10주차
- 11/8 : (구현예정)feedback버튼: 없는 데이터를 데이터베이스에 저장하고, 사용자에게 chrome브라우저에서 google 검색 할 수 있도록 구현 
- 11/10 : feedback버튼 구현, 사용자가 찍은 이미지에서 원하는 텍스트를 선택하여 데이터베이스에서 가져오는 기능 구현