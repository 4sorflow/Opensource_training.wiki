## Issue 소개

### Issue number : #12492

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