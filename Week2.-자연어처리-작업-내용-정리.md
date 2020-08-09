## 담당 팀원
- J070 문창주
- J144 이성호

## 구현 내용  
- [KoNLPy](https://konlpy.org/en/latest/) 라이브러리를 이용하여 대화 내용 중 키워드가 될 수 있는 후보군 추출
- 추출된 후보군 중 취미, 직업, 성격 등의 정보를 담고 있는 키워드 들을 추출
- 키워드를 추출하기 위해서 Tensorflow 라이브러리의 Sequential 모델을 학습시킨 뒤 저장하였다.
- 채팅내용에서 키워드를 추출할 때는 저장된 모델을 불러와 작업을 진행한다.

## data 내용
- 학습에 사용된 data
- 데이터 전처리 과정 data
- `learend model` 학습된 모델

## 사용된 기술  
- KoNLPy: 한국어 자연어 처리 오픈소스 라이브러리
- Tensorflow: 파이썬 인공지능 라이브러리 

## 실행 예시
![](https://files.slack.com/files-pri/T017VULDE49-F018HUTDJE7/image.png)

