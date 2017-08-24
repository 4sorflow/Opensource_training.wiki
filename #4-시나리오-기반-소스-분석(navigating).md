기존 tensorflow 소스 중 import_pb_to_tensorboard.py에서 74라인에 type에러가 발생하는 문제가 있습니다.

https://github.com/tensorflow/tensorflow/issues/11519

해당 문제에 대해 두가지 제안이 있습니다.

1. try catch를 이용한 예외처리

2. model_dir를 model_path로 재설정

https://github.com/tensorflow/tensorflow/pull/11520

