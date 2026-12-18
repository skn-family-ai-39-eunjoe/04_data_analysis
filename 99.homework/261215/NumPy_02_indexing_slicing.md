# NumPy 실습 02 | 인덱싱과 슬라이싱

문제별로 셀을 나누어 코드를 작성하세요. 빈칸(____)이 있으면 채우고, 실행 결과가 제시된 문제는 출력값을 비교하세요. 모든 셀을 순서대로 실행한 뒤 결과가 저장된 노트북(.ipynb) 한 개를 제출하세요.

## 문제 1. 빈칸 채우기

`arr`에서 마지막 값, 30부터 50까지, 100부터 거꾸로 한 칸씩 건너뛴 값을 출력하도록 빈칸을 채우세요.

```python
import numpy as np

arr = np.arange(10, 101, 10)
print(arr[____])
print(arr[____])
print(arr[____])
```

**실행 결과**

```text
100
[30 40 50]
[100  80  60  40  20]
```
(정답)

import numpy as np

arr = np.arange(10, 101, 10)

print(arr[-1])
print(arr[2:5])
print(arr[::-2])

## 문제 2. 실행 결과에 맞춰 코드 작성

3행 4열 배열 `arr`에서 값 7, 둘째 열 전체, 오른쪽 아래의 2행 2열 부분을 차례로 출력해 아래 실행 결과가 나오게 하세요.

```python
import numpy as np

arr = np.arange(1, 13).reshape(3, 4)
```

**실행 결과**

```text
7
[ 2  6 10]
[[ 7  8]
 [11 12]]
```
(정답)
import numpy as np

arr = np.arange(1, 13).reshape(3, 4)

print(arr[1, 2])
print(arr[:, 1])
print(arr[1:3, 2:4])

## 문제 3. 빈칸 채우기

`part`를 고치면 원본도 바뀌고 `safe`를 고치면 원본이 그대로 남도록 빈칸을 채우세요.

```python
import numpy as np

arr = np.arange(1, 6)
part = arr[1:4]
safe = arr[1:4].____
part[0] = 100
safe[0] = -1
print(arr)
print(np.____(arr, part), np.shares_memory(arr, safe))
```

**실행 결과**

```text
[  1 100   3   4   5]
True False
```
 (정답)

 import numpy as np

arr = np.arange(1, 6)
part = arr[1:4]
safe = arr[1:4].copy()

part[0] = 100
safe[0] = -1

print(arr)
print(np.shares_memory(arr, part), np.shares_memory(arr, safe))

## 문제 4. 실행 결과에 맞춰 코드 작성

`arr`에서 (0행, 1열)과 (2행, 3열)의 두 값, 2행과 0행을 이 순서로 담은 표를 차례로 출력해 아래 실행 결과가 나오게 하세요. 행과 열의 인덱스는 0부터 시작합니다. 정수 목록으로 위치를 지정합니다.

```python
import numpy as np

arr = np.array([[5, 10, 15, 20],
                [25, 30, 35, 40],
                [45, 50, 55, 60]])
```

**실행 결과**

```text
[10 60]
[[45 50 55 60]
 [ 5 10 15 20]]
```
(정답)
import numpy as np

arr = np.array([[5, 10, 15, 20],
                [25, 30, 35, 40],
                [45, 50, 55, 60]])

print(arr[[0, 2], [1, 3]])
print(arr[[2, 0]])

## 문제 5. 빈칸 채우기

30도 이상인 기온, 20도 이상 30도 미만인 기온을 고르고, 20도 미만인 기온을 0으로 바꾸도록 빈칸을 채우세요.

```python
import numpy as np

temps = np.array([18, 30, 25, 31, 20, 35, 15, 28])
print(temps[____])
print(temps[____])
temps[____] = 0
print(temps)
```

**실행 결과**

```text
[30 31 35]
[25 20 28]
[ 0 30 25 31 20 35  0 28]
```
(정답)

import numpy as np

temps = np.array([18, 30, 25, 31, 20, 35, 15, 28])

print(temps[temps >= 30])
print(temps[(temps >= 20) & (temps < 30)])
temps[temps < 20] = 0

print(temps)

## 문제 6. 제품별 월간 판매량

행은 제품, 열은 1월부터 3월까지의 판매량입니다. 불리언 인덱싱으로 다음 결과를 각각 출력하세요.

1. 전체 판매량 중 200 이상인 값만 담은 1차원 배열
2. 3월 판매량이 100 이하인 제품의 1월과 2월 판매량
3. 2월 판매량이 150 이상인 제품의 세 달 판매량

```python
import numpy as np

sales = np.array([[120, 150, 100],
                  [80, 90, 110],
                  [200, 180, 220],
                  [50, 45, 70],
                  [300, 320, 310]])
```

**실행 결과**

```text
[200 220 300 320 310]
[[120 150]
 [ 50  45]]
[[120 150 100]
 [200 180 220]
 [300 320 310]]
```
(정답)

import numpy as np

sales = np.array([[120, 150, 100],
                  [80, 90, 110],
                  [200, 180, 220],
                  [50, 45, 70],
                  [300, 320, 310]])

# 1. 전체 판매량 중 200 이상인 값
print(sales[sales >= 200])

# 2. 3월 판매량이 100 이하인 제품의 1월, 2월 판매량
print(sales[sales[:, 2] <= 100, :2])

# 3. 2월 판매량이 150 이상인 제품의 세 달 판매량
print(sales[sales[:, 1] >= 150])
