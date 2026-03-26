# 조건문 
## 1. 조건문을 쓰려면?
- if,else    elif(삼항 연산자 이상일때)
## 2. 사용법?
### if(조건) : 출력하고 싶은 값 else 조건에 충족하지 않는 모든 것

  ``` javascript
   // 예시
  a=3
  b=3
   if(a>b):
     print(1)
  else:
    print(2)
  ```
## 3. 주의점
### 과연 if문은 단독으로 사용해도 될까? (꼭 else를 써야할까?) 아님
### 그냥 외워 if,else,elif <- 세트
# 반복문
## 1. 반복문의 종류
### 1.1 for,while
  - for: 특정 range까지 반복한다.
  - while: 특정 조건까지 **무한** 반복한다.
```javascript
a='hello world'
for i in range(5):
  print(a)
// hello world
// hello world
// hello world
// hello world
// hello world
````
엥? 왜 5번임? -> range안에 5가 들어갔으니까 
엥? i가 뭐임? -> i 쉽게말하면 for문 안에서 쓰는 변수 (굳이 i일 필요는 없는데 i가 국룰이긴함)
### for i in range <-세트
