# Issue 12473

**이슈 내용**

tf.gradients() 를 사용했을 때 None을 반환할 수 있음

이를 고쳐서 만약 이럴때 예외를 던지면 어떨까??

<시나리오>

이 함수는 경사하강법을 구하는 함수 인거 같다.

일단 아래 사진을 보면 마지막에 리스트를 리턴하고 있음. 그래서 그 리스트를 리턴하기 전에 그 리스트가 생성되서 null으로 되는지 아닌지 확인해서 만약 null이라면 예외를 던져주기를 함. 
<img width="787" alt="2017-08-24 12 00 50" src="https://user-images.githubusercontent.com/26464475/29647432-2425bd4a-88c4-11e7-9c87-377715c047a4.png">

그런데 열심히 코드를 보는 중 예외를 하나 발견했음. 반환하기 전에 예외를 던지던데 여기에서 무엇을 하는 예외인지 봐야할 것 같다.
<img width="726" alt="2017-08-24 12 05 42" src="https://user-images.githubusercontent.com/26464475/29647549-a1deee28-88c4-11e7-978c-68f9b8e86bcd.png">


차근차근 경사하강법 관련 내용을 읽어보고 이해하고 코드를 쭉 읽어봐야 할 것 같다.
어떻게 될 지 아직 모르겠지만 이 것을 열심히 해봐야겠다.

# Issue 11294

**이슈내용**

<img width="799" alt="2017-08-24 12 10 14" src="https://user-images.githubusercontent.com/30612084/29647706-9080e05e-88c5-11e7-9246-72c34c8ea220.png">

질문자는 scipy.optimize.anneal 방식과 scipy.optimize.basinhopping 방식을 wrap해 tensorflowf의 함수를 최소화하고 LBFGS방식으로 통합할 수 있는지를 물어보는것같다.


scipy.optimize 란 최적화 및 루트찾기다.

여기서 중요하게 다루고 있는 minimize는 스칼라 변수 하나를 최소화하는 문제인데

그 방법 중 하나가 LBFGS 이다.

제한된 메모리 양을 사용해 BFGS 알고리즘을 근사화하는 준뉴튼 방식(함수 로컬 최대, 최소값 찾는 알고리즘)의 최적화 알고리즘이다.


이 사람이 말하는 scipy.optimize.anneal 방식은 더이상 사용되지 않고 대신 scipy.optimize.basinhopping 방식을 이용해 함수의 최소값을 찾는다.


scipy.optimize.basinhopping 방식 이란


(a) 임의의 점 집합에 대해 목적 함수를 평가하고, 

(b) 무작위 추출 평가 기준을 통과시키는 대상을 유지하고,

(c) 평가 기준을 강화하고, 

(d) 종료 될 때까지 반복한다.

시나리오 분석

<img width="580" alt="2017-08-24 12 32 02" src="https://user-images.githubusercontent.com/30612084/29648518-934f90ec-88c9-11e7-8362-d9accdcf4c0c.png">



#Issue 12537

Printing lines without logging prefix using tf.Print()
<img width="847" alt="2017-08-24 3 19 12" src="https://user-images.githubusercontent.com/30612084/29652312-db1a52ac-88df-11e7-9b75-1b431fce5568.png">


<timestamp>: I tensorflow/core/kernels/logging_ops.cc:79]와 같은 prefix가 나타나지 않도록 

parameter를 추가해주든지 flag를 만들어달라.

Print가 포함된 소스코드 분석 
<img width="639" alt="2017-08-24 3 09 42" src="https://user-images.githubusercontent.com/30612084/29652391-31f14ae0-88e0-11e7-8203-d35e224c510a.png">

False로 초기설정된 flag를 만들어 False면 Message를 출력하지않고 True면  Message를 출력하도록 소스코드 수정

<img width="589" alt="2017-08-24 3 07 45" src="https://user-images.githubusercontent.com/30612084/29652387-2b94b65a-88e0-11e7-86f3-0c8b461404f7.png">


 



# Issue 12235

**이슈 내용:**

현재의 tf.cast()는 unsafe한 typecast만을 지원하고 있음.

즉, float64 타입의 10000000000을 int32로 cast하면 overflow로 인해 -2147483648가 된다. 

safe한 typecast쪽도 지원하도록 수정할수는 없는지?

**시나리오 분석:**

![pre10](https://user-images.githubusercontent.com/28051014/29647073-195a7560-88c2-11e7-9d1c-e8b4c69bc2c0.png)

x - 바꾸려는 대상이 되는 데이터
dtype - 바꾸려는 데이터타입
name - 연산의 이름(optional)

x가 SparseTensor라면, SparseTensor가 갖고 있는 DenseTensor중 0이 아닌 원소의 값을 모아놓은 values를 가져와, cast()를 재귀 호출하고, casting된 value를 사용해 새로운 Sparse Tensor를 만들어 반환한다.

x가 일반적인 DenseTensor라면, 바꾸려는 데이터타입과 현재 데이터타입을 비교해, 같을 경우 그대로 반환하고, 다를 경우 gen_op_wrapper를 통해 만들어낸 cast()를 수행하여 타입캐스트한 DenseTensor를 반환한다.

**해결:**

tf.cast() 대신 tf.saturate_cast()를 사용하면 overflow가 일어나는 값에 대해 최대값, underflow가 일어나는 값에 대해 최솟값으로 safe하게 casting할 수 있다.

cast()를 사용했을 때

![pre11](https://user-images.githubusercontent.com/28051014/29647132-8d50db08-88c2-11e7-9fa3-cad8688dd43f.png)

![pre12](https://user-images.githubusercontent.com/28051014/29647137-92a6ae98-88c2-11e7-99aa-cb67c513695d.png)

saturate_cast()를 사용했을 때

![pre13](https://user-images.githubusercontent.com/28051014/29647143-a2f90d54-88c2-11e7-9124-5b192a097df4.png)

![pre14](https://user-images.githubusercontent.com/28051014/29647151-ab3ff7c0-88c2-11e7-9611-f4f9683b62e4.png)

이후 해당 issue에 대한 답변을 게시하였다.
![pre15](https://user-images.githubusercontent.com/28051014/29650538-98e8b508-88d6-11e7-8982-94df677c61b5.png)

또, issue를 제기한 사람의 의견에 따라 to_xxx() 함수에서 패러미터 옵션을 주어, 경우에 따라 saturate_cast()를 호출할 수 있게 수정하고자 하는 계획을 세웠다.

![pre16](https://user-images.githubusercontent.com/28051014/29651128-006c6564-88da-11e7-8a0c-75b37d1a64de.png)
saturate_cast()가 Tensor 뿐 아니라 SparseTensor에서도 작동할 수 있도록 변경했고, 이에 따라 주석 내용을 약간 수정하였다.

![pre17](https://user-images.githubusercontent.com/28051014/29651143-1e2f110a-88da-11e7-9399-f52ca2f00044.png)
모든 to_<데이터타입>() 함수들에 대해, mode 패러미터값을 추가하고 주석으로 간단한 설명을 작성하였다. 또, mode 미설정시 default value를 unsafe로 두어, 기존에 to_<데이터타입>()함수를 사용한 프로그램에서도 동일하게 작동하도록 하였다.

![pre18](https://user-images.githubusercontent.com/28051014/29651896-ef87c17c-88dd-11e7-9268-2fb28f1d5c26.PNG)
이후 수정한 내용이 정상 작동하는지 확인하기 위해 리눅스 기반으로 다시 개발 환경을 구축하고 있다.
