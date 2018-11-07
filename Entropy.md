REF:https://www.zhihu.com/question/22178202 thanks to D. Han from Tsinghua University

1. What is entropy?

  "how many questions do we need to ask to clarify a thing (how many bits do we need)" is entropy.

  Suppose we have A B C D for teams in a football game with its probability to win of 1/2, 1/4, 1/8, 1/8. How many questions do we need to ask to know who won the game? to make the questions we ask as least as possible, we start from the most probable.

  if it is A, we need to ask 1 question:"is it A who won the game?"

  if it is B, we need to ask 2 questions:"is it A who won the game?""is it B who won the game?"

  if it is C, we need to ask 3 questions:"is it A?""is it B?""is it C?"

  if it is D, we need to ask *3 questions* too:"is it A? is it B? is it c?"

  So in total, we need to ask:

      1/2*1+1/4*2+1/8*3+1/8*3

  which is -(1/2*log(1/2)+1/4*log(1/4)+1/8*log(1/8)+1/8*log(1/8))

  so we can define the entropy formular to be

    H(x)=-sum(p(x)*log(p(x)))

2. entropy properties

   1. uncertainty function log(p(x)) is a monacially decreasing function, if probability is high, uncertainty will be low.
   1. non-negative: questions need to ask will be greater than 0
   1. entropy of two independent incident is the sum of each entropy. 

3. empirical entropy

how many (questions) bits need to identify/clarify a incident based on training data

4. conditional entropy

when incident A happens, the entropy of incident Y, which means when we know it is A, how many questions do we need to ask to know it is Y? 

If very few questions need to be asked when we knew condition A happened, it means A feature is very useful.

which we define:

    g(Y,A) = H(Y) - H(Y|A)
