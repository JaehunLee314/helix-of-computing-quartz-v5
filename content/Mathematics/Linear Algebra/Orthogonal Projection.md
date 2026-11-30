
**Prerequisites**: [[Basis and Coordinate]]

## Introduction

Orthogonal projection은 일반적인 벡터 공간에 대해서도 논의될 수 있지만, 논의를 간소화하기 위해 coordinate space $R^m$과 그 부분공간 $W$에 대해서 먼저 논의할 것이다. 물론 $W$도 coordinate space이므로 그 벡터 역시 실수의 배열이다. 

그림을 통해 살펴보자. $v \in R^m$ 이고 $W = \text{span} \{b_1, b_2\}\ (b_i \in R^m)$ 이라고 해 보자. 이때 $v$를 $W$로 orthogonal projection 하면 그 결과로 벡터 $w \in W$를 얻는다.

![[OrthogonalProjection.png]]

이를 식으로 다음과 같이 적는다.

$$
w = \text{proj}_W  v
$$

여기서 $\text{proj}_W : R^m \to R^m$ 인 함수이다. 왜냐하면 $w \in W$이면 부분공간의 정의에 의해 $w \in R^m$이기 때문이다.

## Calculation of Projection

그렇다면 $w$를 어떻게 계산할 수 있을까? 이를 위해 우리는 다음의 두 조건을 이용한다.

- $w \in \text{span} \{ b_1, b_2 \}$ *(정사영의 결과는 사영되는 공간에 속한다.)*
- $(v - w) \cdot b_i = 0$ *(수선의 발은 사영되는 공간과 수직이다.)*

먼저 이들 조건을 행렬로 표현하여 보자. $B = (b_1 \ b_2) \in R^{m \times 2}$ 라고 두면 위의 식은 다음과 같이 적힌다.

$$
\exists k \in R^2.\ w = Bk \qquad B^T (v-w) = 0
$$

이제 두 식을 연립하면 다음을 얻는다.

$$
B^T(v-Bk) = 0 \to B^T v = B^T B k
$$

그런데 $B$의 열이 선형독립이므로 $B^TB$의 null space의 차원이 0이다. 따라서 rank-nullity theorem에 의해 $B^TB$는 full rank를 가지고 따라서 가역이다. 그러므로 다음이 성립한다.

$$
(B^TB)^{-1}B^Tv = k
$$

이를 원래 식에 대입하면 다음을 얻는다.

$$
w  =\text{proj}_W  v = B(B^TB)^{-1}B^Tv 
$$

이처럼 실수 범위의 orthogonal projection은 행렬곱으로 표현할 수 있다. 

## Generalization

앞선 결과는 일반적으로 다음과 같이 적을 수 있다. $W \subseteq R^m$ 이라 하고 $W$의 기저가 $\mathcal{B} = \{b_1, ..., b_n\}\ (b_i \in R^m)$로 주어진다고 하면 행렬 $B = (b_1 \ b_2 \ \cdots \ b_n) \in R^{m \times n}$ 에 대하여 다음이 성립한다.

$$
\text{proj}_{W} v = B(B^TB)^{-1}B^Tv \quad (v \in R^m)
$$

물론 이때 $n \leq m$이다.

## Note on Pseudo Inverse

앞선 정사영 식에서 $(B^TB)^{-1}B^T$는 $B$의 Moore-Penrose pseudo inverse 라고 불리며 아래와 같이 적는다. (이는 각 열이 선형독립일 때 주어지는 left pseudo inverse이며 일반형은 SVD를 통해 정의된다.)

$$
B^+ = (B^TB)^{-1}B^T
$$

이것이 왜 inverse의 의미를 가지는지 살펴보자. 

본래 정사각행렬 $M$은 change of basis $P_{\mathcal{M} \to \mathcal{E}}$를 의미하고 그 행렬의 역행렬 $M^{-1}$가 존재하면 이것이 $P_{\mathcal{E} \to \mathcal{M}}$을 의미했다. 그런데 $B \in R^{m \times n}$의 경우 $n \leq m$인 행렬이므로 서로 다른 벡터 공간 사이의 변환이다. 따라서 벡터 공간과 그 부분 공간 간의 변환으로 일반화되어 정의되는 $P_{\mathcal{B} \to \mathcal{E}_m}$를 의미한다고 볼 수 있다. 즉, 이것은 벡터 공간 $W$의 벡터를 기저 $\mathcal{B}$를 통해 표현한 좌표를 벡터 공간 $R^m$의 벡터를 기저 $\mathcal{E}_m$을 통해 표현한 것으로 바꾸는 변환이다.

이제 $P_{\mathcal{E}_m \to \mathcal{B}}$를 어떻게 정의할 수 있을지 생각해 보자. $\mathcal{E}_m$은 $m$차원 공간 $R^m$의 기저이고 $\mathcal{B}$는 $n$차원 공간 $W$ 기저이므로 전자의 공간에서 표현되는 벡터를 항상 후자의 공간에서 표현할 수 있는 것은 아니다. 따라서 우리는 전자의 공간에서 표현되던 벡터를 후자의 공간에서 표현할 때, 표현하고자 하는 벡터와, 표현으로 얻은 벡터가 가장 가까워지도록 하는 방법을 선택하는 것이 적절하다. 그러므로 우리는 $R^m$의 어느 벡터를 projection한 결과를 $\mathcal{B}$에서 표시하면 된다. 그런데 앞선 유도 과정에 따르면 $v \in R^m$을 $W$로 내린 수선의 발 $w$에 대해 $[w]_\mathcal{B} = B^+ v$이다. 따라서 이것이 Moore-Penrose pseudo inverse의 의미이다.

*(다른 관점)* $B^+$는 $v$가 가지고 있는 $W$와 수직인 성분들을 소거하고 남은 성분을 $\mathcal{B}$로 나타낸 것이다.

## References
(1) David C. Lay, Linear Algebra and Its Applications (6th ed.), Pearson  