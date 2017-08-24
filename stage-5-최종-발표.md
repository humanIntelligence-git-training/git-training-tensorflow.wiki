# 프로젝트 소개

**프로젝트명:** 텐서플로우

**분야 및 한줄 정의:** AI 분야. 머신러닝을 쉽게 할 수 있도록 해주는 오픈소스 라이브러리

**사용 언어:** C++(코어 파트) / Python(프론트 엔드)

# 개발 환경 구성
입문자라면 Mac OSX나 Linux를 꼭 구비해서 진행할 것을 권합니다.(Window에선 Build에 사용하는 Bazel이 굉장히 불안정함.)

Mac OSX/Linux를 위한 개발 환경 구축 링크 = https://www.tensorflow.org/install/install_sources

# #Issue 12473

**이슈내용**

y = tf.scatter_nd_add(x, indice, pred)

grad = tf.gradients(y, [W,b])

이런식으로 scatter에 대해서 tf.gradients() 함수를 사용했을 때 None을 반환할 수 있음

이를 고쳐서 만약 이럴때 예외를 던지면 어떨까??

<최종 결과>
열심히 내용도 보고 열심히 찾아보고 한 결과,

아래 코드에서 생겨나는 try except 코드는 

ys(텐서 or 텐서 리스트)에서 한개씩 뽑아낸 데이터연산에 맞는 그래프를 찾지 못했을때 되는 함수이며,

결국 그래프를 찾지 못했을 때 LookupError 예외를 발생 시킨다.

<img width="581" alt="2017-08-24 4 51 46" src="https://user-images.githubusercontent.com/26464475/29655734-f17815cc-88ec-11e7-8359-6ab126c285ab.png">

따라서 tf.gradients()를 사용했을 때 None을 반환시키는 경우에 나타나는 예외가 아니었다.

따라서 코드를 수정해보았다.

<img width="405" alt="2017-08-24 4 51 13" src="https://user-images.githubusercontent.com/26464475/29655963-bab51b42-88ed-11e7-97a6-46a6bcc0828d.png">

위에 코드를 아래와 같이 고쳤다.

<img width="406" alt="2017-08-24 4 51 18" src="https://user-images.githubusercontent.com/26464475/29655984-cce060a6-88ed-11e7-91b4-a9e8e6421904.png">

그리고 pull-request 했다. 실패했다... 수정해서 다시 올려야겠다. 만약 통과하면 이슈올린 사람한테 코멘트를 달려고 한다. 

<img width="1063" alt="2017-08-24 5 27 26" src="https://user-images.githubusercontent.com/26464475/29657156-bf33f9d2-88f1-11e7-8205-dba3f291db80.png">



# #Issue 12537
<timestamp>: I tensorflow/core/kernels/logging_ops.cc:79]와 같은 prefix가 나타나지 않도록 

parameter를 추가해주든지 flag를 만들어달라고 요구하십니다.

tensorflow documentation에 tf.Print를 검색해보고 Print가 포함된 소스코드 분석 

False로 초기설정된 flag를 만들어 False면 Message를 출력하지않고 True면  Message를 출력하도록 소스코드 수정

<img width="589" alt="2017-08-24 3 07 45" src="https://user-images.githubusercontent.com/30612084/29652387-2b94b65a-88e0-11e7-86f3-0c8b461404f7.png">

빌드해봅니다.
<img width="1440" alt="2017-08-24 3 42 42" src="https://user-images.githubusercontent.com/30612084/29652975-ee313c54-88e2-11e7-92bb-75834fb4b799.png">

**결과**

<img width="768" alt="2017-08-24 5 30 37" src="https://user-images.githubusercontent.com/30612084/29657326-2e1710c8-88f2-11e7-8801-2f539bcdeab2.png">
pull request 올림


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

![pre23](https://user-images.githubusercontent.com/28051014/29655833-40988d8a-88ed-11e7-9bb3-453c189a07e8.png)
commit & push한 branch를 원본 tensorflow에 pull request하고 결과를 기다리고 있다.

# 최종 소감

이번 특강을 통해 스스로 많이 부족함을 깨달은 것 같다. 또, 오픈소스가 생각보다 그리 거창한 게 아니라는 것도 알게 되었던 것 같다. 하지만 역시 주어진 시간이 짧아서 좀 힘들었던 것 같다. 하지만 이번 기회를 통해 마음 속에 존재하던 심리적인 진입장벽이 깨진 느낌도 들어서, 앞으로 깃허브를 바라보는 시각이 조금 달라질 것 같다는 생각이 든다. 이런 기회가 많이 제공되어서, 더 많은 사람들이 오픈소스 기여자가 되었으면 좋겠다.