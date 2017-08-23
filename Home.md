**프로젝트명 :** 텐서플로우

**분야 및 한줄 정의 :** AI 분야. 머신러닝을 쉽게 할 수 있도록 해주는 오픈소스 라이브러리

**사용 언어 :** C++(코어 파트) / Python(프론트 엔드)

사용법 :
< 1. graph를 조립하는 구성단계를 갖습니다.작업(op)들을 반환될 데이터(tensor)를 고려하여 구성합니다.>
그래프를 만들기 위해서는 Constant와 같이 어떤 입력도 필요로 하지 않는 연산(소스 연산)으로 시작하십시오. 그리고 그 출력을 계산을 수행하는 다른 연산에 넘겨줍니다.
파이썬 라이브러리의 연산 생성자(ops constructor)는 생성된 연산의 출력을 나타내는 객체를 반환합니다. 우리는 이 객체를 다른 연산 생성자의 입력으로 넘겨줄 수 있습니다.
TensorFlow 파이썬 라이브러리는 기본 그래프를 가지고 있는데, 연산 생성자가 이 그래프에 노드를 추가합니다. 대부분의 경우에는 기본 그래프를 쓰는 것으로 충분합니다. 여러 개의 그래프를 관리하는 법이 궁금하다면 Graph 클래스 문서를 참고하십시오.

import tensorflow as tf

1x2 형렬을 만드는 Constant 연산을 생성합니다.
이 연산자는 기본 그래프의 노드로 추가됩니다.

생성자에 의해 반환된 값(matrix1)은 Constant 연산의 출력을 나타냅니다.
matrix1 = tf.constant([[3., 3.]])

 2x1 행렬을 만드는 또 다른 Constant를 생성합니다.
matrix2 = tf.constant([[2.],[2.]])

 'matrix1'과 'matrix2'를 입력으로 받는 Matmul 연산을 생성합니다.
 반환값인 'product'는 행렬을 곱한 결과를 나타냅니다.
product = tf.matmul(matrix1, matrix2)


기본 그래프는 이제 두 개의 constant() 연산과 하나의 matmul() 연산을 합해, 총 세 개의 노드를 가지게 되었습니다. 실제로 행렬을 곱해서 결과를 얻으려면 세션에 그래프를 올려야 합니다.

2. <graph의 op를 실행시키는 실행단계를 갖습니다.>
 그래프는 연산을 표현해 놓은 것이기 때문에 session상에서 실행시켜야 합니다.
그래프를 세션에 올리려면 먼저 Session 객체를 만들어야 합니다. 아무런 인자를 넘기지 않으면 세션 생성자는 기본 그래프를 사용하게 됩니다.

import tensorflow as tf
 기본 그래프로 세션을 생성.
sess = tf.Session()

 matmul 연산을 실행하려면 matmul 연산의 출력을 나타내는 'product'를
 인자로 넘겨주면서 세션의 'run()' 메소드를 호출합니다. 이렇게 호출하면
 matmul 연산의 출력을 다시 얻고 싶다는 뜻입니다.

 연산이 필요로 하는 모든 입력은 세션에 의해 자동으로 실행됩니다.
 일반적으로 병렬적으로 실행되지요.

 따라서 'run(product)' 호출은 그래프 내의 세 개 연산을 실행하게 됩니다.
 두 개의 상수와 matmul이 바로 그 연산이지요.

 연산의 출력은 'result'에 numpy의 `ndarray` 객체 형태로 저장됩니다. 
result = sess.run(product)
print(result)
 ==> [[ 12.]]

// 다 끝났으면 세션을 닫아줍니다.
sess.close()

# 총 라인 수
![pre1](https://user-images.githubusercontent.com/28051014/29596179-fcf65d9c-87f6-11e7-8dab-9d5f7b353285.jpg)

# 프로젝트 폴더 구성
![pre2](https://user-images.githubusercontent.com/28051014/29596186-07912502-87f7-11e7-8236-78a3743a6aa5.png)

# 내부 폴더 구조
![pre3](https://user-images.githubusercontent.com/28051014/29596191-0faa54ca-87f7-11e7-89bb-6992925250e8.png)
