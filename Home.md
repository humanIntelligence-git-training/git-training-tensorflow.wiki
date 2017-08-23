**프로젝트명:** 텐서플로우

**분야 및 한줄 정의:** AI 분야. 머신러닝을 쉽게 할 수 있도록 해주는 오픈소스 라이브러리

**사용 언어:** C++(코어 파트) / Python(프론트 엔드)

# 사용법

### 1. graph를 조립하는 구성단계를 갖습니다.작업(op)들을 반환될 데이터(tensor)를 고려하여 구성합니다.

    import tensorflow as tf

    //이 연산자는 기본 그래프의 노드로 추가됩니다.

    matrix1 = tf.constant([[3., 3.]])

    matrix2 = tf.constant([[2.],[2.]])

    product = tf.matmul(matrix1, matrix2)

### 2. graph의 op를 실행시키는 실행단계를 갖습니다.

그래프는 연산을 표현해 놓은 것이기 때문에 session상에서 실행시켜야 합니다.

    import tensorflow as tf

    sess = tf.Session()
 
    result = sess.run(product)

    print(result)
    // 다 끝났으면 세션을 닫아줍니다.
    sess.close()

 ==> [[ 12.]]

# 총 라인 수
![pre1](https://user-images.githubusercontent.com/28051014/29596179-fcf65d9c-87f6-11e7-8dab-9d5f7b353285.jpg)

# 프로젝트 폴더 구성
![pre2](https://user-images.githubusercontent.com/28051014/29596186-07912502-87f7-11e7-8236-78a3743a6aa5.png)

# 내부 폴더 구조
![pre3](https://user-images.githubusercontent.com/28051014/29596191-0faa54ca-87f7-11e7-89bb-6992925250e8.png)
