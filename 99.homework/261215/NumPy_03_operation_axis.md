# NumPy 실습 03 | 배열 연산과 axis

문제별로 셀을 나누어 코드를 작성하세요. 빈칸(____)이 있으면 채우고, 실행 결과가 제시된 문제는 출력값을 비교하세요. 모든 셀을 순서대로 실행한 뒤 결과가 저장된 노트북(.ipynb) 한 개를 제출하세요.

## 문제 1. 과일별 판매량

두 분기의 판매량을 같은 과일끼리 더해 과일별 총판매량과 분기 평균 판매량을 각각 출력하세요. 과일 순서는 사과, 배, 오렌지, 바나나입니다.

```python
import numpy as np

q1 = np.array([200, 340, 150, 400])
q2 = np.array([220, 300, 180, 420])
```

**실행 결과**

```text
[420 640 330 820]
[210. 320. 165. 410.]
```
(정답)

# 과일별 총판매량
total = q1 + q2
print(total)

# 과일별 분기 평균 판매량
average = (q1 + q2) / 2
print(average)

## 문제 2. 열별 브로드캐스팅

각 행에 bonus를 더하세요. 두 입력 배열의 shape와 연산 결과의 값 및 shape를 출력하세요.

```python
import numpy as np

arr = np.array([[1, 2, 3], [4, 5, 6]])
bonus = np.array([10, 20, 30])
```

**실행 결과**

```text
arr.shape: (2, 3)
bonus.shape: (3,)
[[11 22 33]
 [14 25 36]]
shape: (2, 3)
```
(정답)
import numpy as np

arr = np.array([[1, 2, 3], [4, 5, 6]])
bonus = np.array([10, 20, 30])

print("arr.shape:", arr.shape)
print("bonus.shape:", bonus.shape)

result = arr + bonus

print(result)
print("shape:", result.shape)

## 문제 3. 빈칸 채우기

학생 두 명(행)의 세 과목(열) 점수에 과목별 가산점과 학생별 가산점을 각각 더하도록 빈칸을 채우세요.

```python
import numpy as np

scores = np.array([[80, 90, 70],
                   [60, 75, 85]])
subject_bonus = np.array([5, 0, 10])
print(scores + ____)

student_bonus = np.array(____)
print(student_bonus.shape)
print(scores + student_bonus)
```

**실행 결과**

```text
[[85 90 80]
 [65 75 95]]
(2, 1)
[[81 91 71]
 [62 77 87]]
```
(정답)
import numpy as np

scores = np.array([[80, 90, 70],
                   [60, 75, 85]])

subject_bonus = np.array([5, 0, 10])
print(scores + subject_bonus)

student_bonus = np.array([[1], [2]])
print(student_bonus.shape)
print(scores + student_bonus)

## 문제 4. 실행 결과에 맞춰 코드 작성

`a`와 `b`의 원소별 곱과 행렬곱을 차례로 출력해 아래 실행 결과가 나오게 하세요.

```python
import numpy as np

a = np.array([[1, 2], [3, 4]])
b = np.array([[2, 0], [1, 3]])
```

**실행 결과**

```text
[[ 2  0]
 [ 3 12]]
[[ 4  6]
 [10 12]]
```
import numpy as np

a = np.array([[1, 2], [3, 4]])
b = np.array([[2, 0], [1, 3]])

# 원소별 곱
print(a * b)

# 행렬곱
print(a @ b)

## 문제 5. 빈칸 채우기

분 단위 시간을 시간과 남은 분으로 나누고, 실수 배열에 내림(작은 정수 방향)과 버림(0 방향)을 각각 적용하도록 빈칸을 채우세요.

```python
import numpy as np

minutes = np.array([75, 130, 45])
print(minutes ____ 60)
print(minutes ____ 60)

values = np.array([1.7, -1.7, 2.5])
print(np.____(values))
print(np.____(values))
```

**실행 결과**

```text
[1 2 0]
[15 10 45]
[ 1. -2.  2.]
[ 1. -1.  2.]
```
(정답)
import numpy as np

minutes = np.array([75, 130, 45])
print(minutes // 60)
print(minutes % 60)

values = np.array([1.7, -1.7, 2.5])
print(np.floor(values))
print(np.trunc(values))


## 문제 6. 행별 최솟값과 열별 최솟값

axis를 지정해 각 행의 최솟값과 각 열의 최솟값을 차례로 구하세요. 두 결과의 값과 shape를 출력하세요.

```python
import numpy as np

arr = np.array([[1, 2, 3], [4, 5, 6]])
```

**실행 결과**

```text
[1 4]
shape: (2,)
[1 2 3]
shape: (3,)
```
(정답)
row_min = np.min(arr, axis=1)
print(row_min)
print("shape:", row_min.shape)

col_min = np.min(arr, axis=0)
print(col_min)
print("shape:", col_min.shape)

## 문제 7. 빈칸 채우기

지점 두 곳(행)의 사흘(열) 판매량에서 날짜별 합계, 지점별 합계, 날짜별 최솟값을 구하도록 빈칸을 채우세요.

```python
import numpy as np

sales = np.array([[3, 5, 2],
                  [4, 1, 6]])
print(sales.sum(axis=____))
print(sales.sum(axis=____))
print(sales.min(axis=____))
```

**실행 결과**

```text
[7 6 8]
[10 11]
[3 1 2]
```
(정답)
import numpy as np

sales = np.array([[3, 5, 2],
                  [4, 1, 6]])

print(sales.sum(axis=0))
print(sales.sum(axis=1))
print(sales.min(axis=0))

## 문제 8. 실행 결과에 맞춰 코드 작성

`arr`의 행별 평균을 축을 유지한 채 구하고, 각 행에서 그 행의 평균을 뺀 결과를 출력해 아래 실행 결과가 나오게 하세요. 첫 줄은 행별 평균의 shape입니다.

```python
import numpy as np

arr = np.array([[2, 4, 6],
                [1, 2, 3]])
```

**실행 결과**

```text
(2, 1)
[[-2.  0.  2.]
 [-1.  0.  1.]]
```
(정답)
row_mean = arr.mean(axis=1, keepdims=True)
print(row_mean.shape)

result = arr - row_mean
print(result)