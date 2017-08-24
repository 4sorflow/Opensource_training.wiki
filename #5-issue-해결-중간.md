# issue number : 11519

기존에 유사한 문제들 중에 해결책이 제시되어 해결된 소스들을 링크하여 comment했습니다.

![image](https://user-images.githubusercontent.com/19599591/29652571-00f3bf80-88e1-11e7-8d90-2bc072b7ccd4.png)

https://github.com/tensorflow/tensorflow/issues/11519


# issue number : 12403
https://github.com/tensorflow/tensorflow/issues/12403

![image](https://user-images.githubusercontent.com/29457193/29651937-26f9f666-88de-11e7-8fdb-ed99c75e0d62.png)


### 코드의 내용 중 오류 처리 부분에서 '<' 와 '<=' 가 잘못된 것 같다고 issue를 올림

문제가 되는 함수 'tf.scan()'

(참조 : https://www.tensorflow.org/api_docs/python/tf/scan)

![image](https://user-images.githubusercontent.com/29457193/29651452-d111f9c6-88db-11e7-97f9-aec7b36a8a52.png)

### 참조 코드의 링크가 잘못되어 다시 찾아 올렸다.

(링크 : https://github.com/tensorflow/tensorflow/blob/master/tensorflow/core/kernels/tensor_array_ops.cc#L1072)
![image](https://user-images.githubusercontent.com/29457193/29652057-aab038e4-88de-11e7-99b9-59ed087bb631.png)


### 잘못 되었다고 언급 된 부분을 찾아 확인하였다. 

![image](https://user-images.githubusercontent.com/29457193/29652098-d7bffa54-88de-11e7-91f2-4bf8ccec850a.png)


### 어떤 부분에서 오류가 났는지에 대한 코드가 없어서 함수의 사용법을 찾아보았다.

![image](https://user-images.githubusercontent.com/29457193/29652017-8025b842-88de-11e7-9c17-742aa2af5f89.png)


### 오류 메시지가 발생하는 조건을 찾아 보았다.

하지만 찾지 못하여 질문자에게 오류가 난 코드를 요청하였다.
![image](https://user-images.githubusercontent.com/29457193/29656209-bd9eea4e-88ee-11e7-8487-a1737d2eb4c8.png)



