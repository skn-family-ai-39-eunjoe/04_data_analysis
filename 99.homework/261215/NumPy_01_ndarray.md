# NumPy 실습 01 | ndarray 생성과 자료형

문제별로 셀을 나누어 코드를 작성하세요. 빈칸(____)이 있으면 채우고, 실행 결과가 제시된 문제는 출력값을 비교하세요. 모든 셀을 순서대로 실행한 뒤 결과가 저장된 노트북(.ipynb) 한 개를 제출하세요.

## 문제 1. 빈칸 채우기

2행 3열 배열을 만들고 shape, ndim, size를 출력하도록 빈칸을 채우세요.

```python
import numpy as np

arr = ____([[10, 20, 30], [40, 50, 60]])
print("shape:", arr.____)
print("ndim:", arr.____)
print("size:", arr.____)
```

**실행 결과**

```text
shape: (2, 3)
ndim: 2
size: 6
```
(정답)
import numpy as np

arr = np.array([[10, 20, 30], [40, 50, 60]])
print("shape:", arr.shape)
print("ndim:", arr.ndim)
print("size:", arr.size)

## 문제 2. 실행 결과에 맞춰 코드 작성

리스트 `a`, `b`를 그대로 더한 결과와, 두 리스트를 ndarray로 바꿔 더한 결과를 차례로 출력해 아래 실행 결과가 나오게 하세요.

```python
import numpy as np

a = [1, 2, 3]
b = [10, 20, 30]
```

**실행 결과**

```text
리스트 덧셈: [1, 2, 3, 10, 20, 30]
배열 덧셈: [11 22 33]
```
(정답)
import numpy as np

a = [1, 2, 3]
b = [10, 20, 30]

print("리스트 덧셈:", a + b)
print("배열 덧셈:", np.array(a) + np.array(b))

## 문제 3. 빈칸 채우기

실수 가격을 정수로 바꾸고, 0과 0이 아닌 값을 `bool`로 저장하도록 빈칸을 채우세요.

```python
import numpy as np

prices = np.array([1200.7, 980.2, 1530.9])
int_prices = prices.____(int)
print(int_prices, int_prices.dtype)

flags = np.array([0, 3, 0, 1], dtype=____)
print(flags)
```

**실행 결과**

```text
[1200  980 1530] int64
[False  True False  True]
```
(정답)
import numpy as np

prices = np.array([1200.7, 980.2, 1530.9])
int_prices = prices.astype(int)
print(int_prices, int_prices.dtype)

flags = np.array([0, 3, 0, 1], dtype=bool)
print(flags)

## 문제 4. 실행 결과에 맞춰 코드 작성

`base`의 shape와 dtype을 그대로 쓰고 모든 값을 7로 채운 배열, 2행 4열의 실수 0 배열을 차례로 출력해 아래 실행 결과가 나오게 하세요.

```python
import numpy as np

base = np.array([[1, 2, 3], [4, 5, 6]])
```

**실행 결과**

```text
[[7 7 7]
 [7 7 7]]
[[0. 0. 0. 0.]
 [0. 0. 0. 0.]]
```
(정답)
import numpy as np

base = np.array([[1, 2, 3], [4, 5, 6]])

a = np.full_like(base, 7)
b = np.zeros((2, 4), dtype=float)

print(a)
print(b)

## 문제 5. 빈칸 채우기

실행 결과와 같은 세 배열이 나오도록 빈칸을 채우세요.

```python
import numpy as np

a = np.arange(1, 20, ____)
b = np.linspace(0, 2, ____)
c = np.logspace(0, 4, 5, base=____)
print("a:", a)
print("b:", b)
print("c:", c)
```

**실행 결과**

```text
a: [ 1  4  7 10 13 16 19]
b: [0.  0.5 1.  1.5 2. ]
c: [ 1.  2.  4.  8. 16.]
```
(정답)

import numpy as np

a = np.arange(1, 20, 3)
b = np.linspace(0, 2, 5)
c = np.logspace(0, 4, 5, base=2)

print("a:", a)
print("b:", b)
print("c:", c)

## 문제 6. 배열 생성

NumPy로 다음 배열을 각각 만들고 값과 shape를 출력하세요.

1. 모든 값이 0인 4행 3열 배열
2. 모든 값이 1인 3행 3열 배열
3. 0부터 20까지 5씩 증가하는 1차원 배열
4. 0과 1을 포함해 같은 간격으로 값 4개를 배치한 1차원 배열

**실행 결과**

```text
[[0. 0. 0.]
 [0. 0. 0.]
 [0. 0. 0.]
 [0. 0. 0.]]
shape: (4, 3)
[[1. 1. 1.]
 [1. 1. 1.]
 [1. 1. 1.]]
shape: (3, 3)
[ 0  5 10 15 20]
shape: (5,)
[0.         0.33333333 0.66666667 1.        ]
shape: (4,)
```
(정답)

import numpy as np

# 1. 0으로 채운 4행 3열 배열
a = np.zeros((4, 3))
print(a)
print("shape:", a.shape)

# 2. 1로 채운 3행 3열 배열
b = np.ones((3, 3))
print(b)
print("shape:", b.shape)

# 3. 0부터 20까지 5씩 증가
c = np.arange(0, 21, 5)
print(c)
print("shape:", c.shape)

# 4. 0부터 1까지 같은 간격으로 4개
d = np.linspace(0, 1, 4)
print(d)
print("shape:", d.shape)