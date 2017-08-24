# 문제

기존 tensorflow 소스 중 import_pb_to_tensorboard.py에서 74라인에 type에러가 발생하는 문제가 있습니다.

![image](https://user-images.githubusercontent.com/29457193/29647551-a472ed10-88c4-11e7-8303-fec500df0425.png)

https://github.com/tensorflow/tensorflow/issues/11519

# 진행 상황

해당 문제에 대해 두가지 제안이 있습니다.

1. try catch를 이용한 예외처리

2. model_dir를 model_path로 재설정

![image](https://user-images.githubusercontent.com/29457193/29647586-d4cf96a2-88c4-11e7-9801-9ed19480ba24.png)

https://github.com/tensorflow/tensorflow/pull/11520






































.

.

.

.

.

.

.

.

.

.

.

.

.

.

.

.



:+1: :+1: :+1: :+1:  :middle_finger: :+1: :+1: :+1: :+1: 