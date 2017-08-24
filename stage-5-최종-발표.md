# 프로젝트 소개

**프로젝트명:** 텐서플로우

**분야 및 한줄 정의:** AI 분야. 머신러닝을 쉽게 할 수 있도록 해주는 오픈소스 라이브러리

**사용 언어:** C++(코어 파트) / Python(프론트 엔드)

# 개발 환경 구성
입문자라면 Mac OSX나 Linux를 꼭 구비해서 진행할 것을 권합니다.(Window에선 Build에 사용하는 Bazel이 굉장히 불안정함.)

Mac OSX/Linux를 위한 개발 환경 구축 링크 = https://www.tensorflow.org/install/install_sources

# #Issue 12473


# #Issue 12537


# #Issue 12235

**이슈내용**

현재의 tf.cast()는 unsafe한 typecast만을 지원하고 있음.

즉, float64 타입의 10000000000을 int32로 cast하면 overflow로 인해 -2147483648가 된다.

safe한 typecast쪽도 지원하도록 수정할수는 없는지?

**결과**

![pre20](https://user-images.githubusercontent.com/28051014/29655023-7f44fd50-88ea-11e7-8bf3-88b5830fa62d.png)

Issue를 해결하여 closed시켰음.

![pre16](https://user-images.githubusercontent.com/28051014/29655174-07de9cb6-88eb-11e7-9c44-d99228a66963.png)

![pre19](https://user-images.githubusercontent.com/28051014/29655186-14f4a404-88eb-11e7-8f0b-c7a97aa1b4b2.png)
Issue를 제기한 사람의 수정 제안에 따라 코드를 수정 후 commit하였음.

![pre21](https://user-images.githubusercontent.com/28051014/29655127-d94c500a-88ea-11e7-9bae-5e67513a56a7.PNG)
수정한 코드의 테스트를 위해 ubuntu를 가상 머신 위에 올린 뒤 빌드를 진행하고 있다. 정상 작동이 확인되면 pull request를 보낼 예정.
