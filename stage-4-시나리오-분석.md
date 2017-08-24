# Issue 12473

**이슈 내용**

tf.gradients() 를 사용했을 때 None을 반환할 수 있음

이를 고쳐서 만약 이럴때 예외를 던지면 어떨까

# Issue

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

tf.cast() 대신 tf.saturate_cast()[16/02/11 추가됨]를 사용하면 overflow가 일어나는 값에 대해 최대값, underflow가 일어나는 값에 대해 최솟값으로 safe하게 casting할 수 있다.

cast()를 사용했을 때

![pre11](https://user-images.githubusercontent.com/28051014/29647132-8d50db08-88c2-11e7-9fa3-cad8688dd43f.png)

![pre12](https://user-images.githubusercontent.com/28051014/29647137-92a6ae98-88c2-11e7-99aa-cb67c513695d.png)

saturate_cast()를 사용했을 때

![pre13](https://user-images.githubusercontent.com/28051014/29647143-a2f90d54-88c2-11e7-9124-5b192a097df4.png)

![pre14](https://user-images.githubusercontent.com/28051014/29647151-ab3ff7c0-88c2-11e7-9611-f4f9683b62e4.png)