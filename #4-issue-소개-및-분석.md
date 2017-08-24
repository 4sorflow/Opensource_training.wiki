# 1. Issue number : #12492

![image](https://user-images.githubusercontent.com/29457193/29646917-45663384-88c1-11e7-9399-4e34a1cd16c2.png)

 Iterative하게 진행되는 for 함수 대신에 parallel하게 진행되는 새로운 함수가 있었으면 좋겠다는 요청이다.

## 해결 방안

with tf.control_dependencies(~) : 
  <body>

위 issue에 나온 with문의 <body> 부분에 나오는 작업이 ~보다 뒤에 실행되게 하는 효과를 갖는다.

(참조 : https://www.tensorflow.org/api_docs/python/tf/Graph#control_dependencies)

with tf.control_dependencies()를 사용하지 않으면 의존성이 제거되므로 parallel하게 사용할 수 있을 것이다.

만약 꼭 with tf.control_dependencies()를 사용해야한다면 

for 대신에 tf.while_loop() 을 이용하여 병렬 처리를 할 수 있다고 한다.

(참조 : https://www.tensorflow.org/api_docs/python/tf/while_loop)


# 2. Issue number : #12514
1. tf.reduce_prod를 쓰면 값이 이상하게 나온다는 이슈를 발견했다
![11](https://user-images.githubusercontent.com/24222361/29647039-e28466c2-88c1-11e7-814f-dc3c809e7e65.png)
2. tf.reduce_prod가 어디있는지 찾아보았다
![22](https://user-images.githubusercontent.com/24222361/29647041-e531be38-88c1-11e7-903e-07e8a7d397b1.png)
![33](https://user-images.githubusercontent.com/24222361/29647043-e56b7de4-88c1-11e7-81a7-a642743db956.png)
4. math_ops.py에서 reduce_prod를 정의한 함수를 찾았다
![44](https://user-images.githubusercontent.com/24222361/29647042-e5693458-88c1-11e7-8fdd-d9258ae70155.png)
5. gen_math_ops.py의 _prod 함수를 찾았다
![55](https://user-images.githubusercontent.com/24222361/29647044-e570f99a-88c1-11e7-8974-7b54c1026a78.png)
6. _op_def_lib.apply_op를 찾았다
![66](https://user-images.githubusercontent.com/24222361/29647045-e573cca6-88c1-11e7-8393-f409b45412ad.png)
7. "Prod"를 빌드하는 커널 함수 reduction_ops_prod.cc를 찾았다.
![77](https://user-images.githubusercontent.com/24222361/29652001-6f61297e-88de-11e7-88f3-f119ac725eb3.png)

# 3. Issue number : #11590

기존 tensorflow 소스 중 import_pb_to_tensorboard.py에서 74라인에 type에러가 발생하는 문제가 있습니다.

![image](https://user-images.githubusercontent.com/29457193/29647551-a472ed10-88c4-11e7-8303-fec500df0425.png)

https://github.com/tensorflow/tensorflow/issues/11519

## 진행 상황

해당 문제에 대해 두가지 제안이 있습니다.

1. try catch를 이용한 예외처리

2. model_dir를 model_path로 재설정

![image](https://user-images.githubusercontent.com/29457193/29647586-d4cf96a2-88c4-11e7-9801-9ed19480ba24.png)

https://github.com/tensorflow/tensorflow/pull/11520


