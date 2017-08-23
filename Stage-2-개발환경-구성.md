# Mac OSX
요구사항

python

virtualenv 혹은 "native" pip 혹은 Docker


<python 설치하기>

1.Homebrew 설치하기

/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"를 터미널에 붙여넣는다.

2.$brew install python


<Tensorflow 설치>

virtualenv, "native" pip, Docker

세 개의 메커니즘 중 하나를 선택해 tensorflow를 설치한다.

-Docker를 이용한 설치법

1.https://docs.docker.com/engine/installation/ 에 들어가 Mac OSX 버전으로 Docker설치

2.TensorFlow binary image를 포함한 Docker를 실행하기위해 터미널에 다음을 입력한다.

$ docker run -it -p hostPort:containerPort TensorFlowImage 

$ docker run -it gcr.io/tensorflow/tensorflow bash

$ docker run -it -p 8888:8888 gcr.io/tensorflow/tensorflow


<Tensorflow 설치 유효 확인>

1.TensorFlow programs이 동작할 수 있는 환경이 되었는지 확인

2.TensorFlow programs 동작


<environment 준비>

1.터미널 실행

2.$ docker run -it gcr.io/tensorflow/tensorflow bash 입력


<개발 IDE 설치 (PyCharm)>

1.https://www.jetbrains.com/pycharm/ 에서 다운

2.설치 후에 새로운 프로젝트 생성 후 환경설정

interpreter에 tensorflow 밑 python파일 적용

<img width="774" alt="2017-08-23 2 13 04" src="https://user-images.githubusercontent.com/30612084/29599895-9cac795a-880d-11e7-83e3-4f0792b0fe90.png">


# 동작 테스트(Mac OSX)

Code 내용


<img width="494" alt="2017-08-23 2 21 34" src="https://user-images.githubusercontent.com/30612084/29600135-1e782cbc-880f-11e7-9b63-6ba9fbc03f18.png">

실행


<img width="305" alt="2017-08-23 2 24 29" src="https://user-images.githubusercontent.com/30612084/29600138-1f7cf4bc-880f-11e7-9913-f3586b1e7b03.png">


# Window
요구사항

3.5 Python(링크: https://www.python.org/downloads/release/python-352/)

아나콘다(링크: https://www.continuum.io/downloads)

위 두 개의 설치가 끝나면 Anaconda Prompt를 실행한 뒤 다음 커맨드를 입력한다.

    python -m pip install --upgrade pip
    conda create -n tenstorflow python=<파이썬 버전>

입력하면 다음과 같이 계속 진행하겠냐고 묻는다.

    Proceed ( [y]/n )?

y를 입력하면 다음 그림과 같이 설치가 진행된다.

![pre4](https://user-images.githubusercontent.com/28051014/29597980-0c82384e-8801-11e7-8237-d87017aab874.png)

이후 프롬프트에 다음 커맨드를 입력한다.

    activate tensorflow
    pip install tensorflow

그럼 다음과 같은 창과 함께 설치가 완료된다.

![pre5](https://user-images.githubusercontent.com/28051014/29598068-9917398a-8801-11e7-987e-d46ef45bf230.png)

# 동작 테스트(Window)
![pre6](https://user-images.githubusercontent.com/28051014/29599634-197c15fa-880c-11e7-9253-94bd1b2ce0d8.png)



# Git 환경 구성
내용