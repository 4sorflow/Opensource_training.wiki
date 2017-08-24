# tensorflow issue#12514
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

#