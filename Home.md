# R Programming

# R Basic Quiz 1 
Q1. x는 무슨 종류의 함수인가

Q2. 숫자도 value의 이름이 될 수 있는가.

Q3. boolean값. 1+2=3 / 1+2==3 의 결과는?

Q4. 밸류값 x의 길이는?

Q5. 숫자열 == 문자열 그결과는?

Q6. value name x에 상수 1~100까지 한 번에 넣어라.

Q7. 해당 y의 39번째 값은 무엇인가?

Q8 해당 y의 5번째부터 40번째 값을 가져와라.

Q9. JAVA나 파이썬과 같은 프로그래밍언어는 일반적으로 0부터 시작한다. R은 0에서 시작하는가?

Q10. 함수x의 총합은?

Q11. 함수x의 평균은?

Q12. 함수x의 최대와 최소는?

Q13. 함수x를 1번째에서 15번째까지 출력해보아라

## Quiz Answer 1 

A1. str(x)

A2. 숫자는 value의 이름이 될 수 없다.

A3. 1+2=3 (error)

A4. length(x)

A5. 

A6. x <- c(1:100)

A7. y[39]

A8. y[5:45]

A9. 1부터 시작한다.

A10.sum(x)

A11.mean(x) 

A12.max(x), min(x) 

A13.x[1:15]

# R Quiz 2
Q1. 10보다 큰 값은 있는지 true, false로 나타내어라

Q2. 10보다 큰 값은 몇 개 있는가

Q3. 10보다 큰 값을 전부 합하면 몇인가

Q4. 10보다 큰 값들의 위치는 어디인가

## R Answer 2
A1. x > 10

A2. sum (x>10)

A3. sum (x[x>10])

A4. which (x>10)

# R Quiz 3
Q1. 1~6번의 숫자가 들어있는 주사위를 무작위로 100번 던져라

Q2. 그 주사위를 반올림하라.

Q3. 100번을 던졌을 때 1~6번의 숫자는 각각 얼마나 나왔는가.

Q4. Q3을 bar타입의 그래프를 그려라

## R Answer 3
uniform distribution stimulate

p = 1/n, n of die = 6

roll <- 100

num <- 6

a <- runif(roll) * num


ceiling(a)

die <- ceiling(a)

table(die)

b <- table(die)

barplot(b)

barplot(table(die))

# R Quiz 4
Q1.member변수에 모든 변수를 넣은 프레임을 만들어라.

Q2.name의 첫번째는 무엇인가

Q3.member변수의 2행3열에는 무엇이 있는가.

Q4.직업만 출력해보아라.

Q5.2행만 출력하면?

Q6.3열만 출력하면?

Q7.1행 3열의 f를 m으로 바꿔보아라

## R Answer 4
Q1. member <- data.frame(name,occup,sex,age)

Q2. name[1]

Q3. member[2,3]

Q4. member$occup

Q5. member[2,]

Q6. member[,3]

Q7. member[1,3] <- 'm'


# Library install
install.packages("tidyr") // library 설치

library(tidyr) #data를 빠르게 정리함

library(dplyr) #자료를 빨리 찾아보거나 바꿀때
