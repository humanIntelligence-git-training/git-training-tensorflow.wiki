# Mac OSX

<Homebrew 설치 및 업그레이드>

/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

혹은 이미 설치되어있는 경우 최신버전으로 업그레이드하기 위해

$ brew update

$ brew upgrade 를 터미널에 붙여넣는다.



<python 설치>

$brew install python


<java 설치>

http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html에 들어가 Mac OSX버전으로 다운로드받는다.

<bazel 설치>

$ brew install bazel


<Tensorflow 설치>

$ git clone https://github.com/tensorflow/tensorflow

<빌드 설정>

$ cd tensorflow

$ ./configure

$ bazel build --config=opt //tensorflow/tools/pip_package:build_pip_package 

설정에 따라 yes/no 선택합니다.

<img width="1440" alt="2017-08-23 4 44 05" src="https://user-images.githubusercontent.com/30612084/29605165-e0056380-8824-11e7-858c-8f76510172eb.png">


빌드합니다. 
<img width="1440" alt="2017-08-23 4 45 58" src="https://user-images.githubusercontent.com/30612084/29605225-12962bae-8825-11e7-889a-02cf00a699c6.png">


<pip 이용한 패킹>	
$ bazel-bin/tensorflow/tools/pip_package/build_pip_package /tmp/tensorflow_pkg


<pip 이용한 다운로드>
sudo pip2(파이썬3이면 pip3) install /tmp/tensorflow_pkg/ 한다음에 tab키 쳐주시면 자동으로 뜨는데 그리고 엔터 눌러주세요.


성공적인 설치...!

<img width="1440" alt="2017-08-23 5 07 37" src="https://user-images.githubusercontent.com/30612084/29605375-95b44d04-8825-11e7-83b2-3bf0dc5892d7.png">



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