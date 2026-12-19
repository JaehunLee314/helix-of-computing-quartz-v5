**Prerequisites:** [[Random Variable and its Usage]], [[Interventionist Causality and its Formalization (1)]]

## Causal Diagram and Directed Acyclic Graph

SCM의 각 assignment $V_i = f_i(Pa(V_i), U_i)$는 $V_i$가 어떤 변수들로부터 만들어지는지를 말해 준다. 따라서 $Pa(V_i)$의 각 원소에서 $V_i$로 화살표를 그리면 SCM의 인과 구조를 하나의 그래프로 나타낼 수 있다. 이를 causal diagram이라고 부른다. (Peters et al. 2017, p. 84)

예를 들어 [[Interventionist Causality and its Formalization (1)]]의 기압 예시에서 실제 기압을 $P$, 기압계에 표시되는 기압을 $B$, 강수량을 $R$이라고 하자. 이 상황은 다음 SCM으로 적을 수 있다.

$$  
P = f_P(U_P), \qquad B = f_B(P, U_B), \qquad R = f_R(P, U_R)  
$$

이것의 causal diagram은 $B \leftarrow P \rightarrow R$이다. 그래프에는 함수 $f_i$의 형태나 노이즈의 분포가 나타나지 않는다. 즉 causal diagram은 누가 누구에게 영향을 주는지만을 기록하며 어떻게 영향을 주는지는 기록하지 않는다.

우리는 어떤 변수도 자기 자신의 원인이 되지 않는다고 가정한다. 다시 말해 화살표를 따라가서 출발한 변수로 돌아오는 경로가 없다고 가정한다. 이러한 그래프를 directed acyclic graph(DAG)라고 부른다. (Peters et al. 2017, p. 84) 반대로 causal DAG를 그린다는 것은 '이 그래프와 같은 부모 관계를 가지면서 [[Interventionist Causality and its Formalization (1)]]의 조건들을 만족하는 SCM이 존재한다'고 주장하는 것이다.

피드백 루프 $X \rightleftarrows Y$는 이 가정에 어긋나는 것처럼 보인다. 하지만 SCM은 시간 속에서 일어나는 과정의 추상화이며, 충분히 짧은 시간 단위에서 피드백 루프는 $X_1 \to Y_2 \to X_3 \to \cdots$와 같이 시간을 따라 펼쳐진다. (Peters et al. 2017, p. 27) 다만 시간에 의존하지 않는 양으로 요약한 SCM은 순환을 가질 수 있고, 이때는 관측 분포가 정해지지 않을 수도 있다. (pp. 27–28) 이곳에서는 비순환인 경우만 다룬다.

이제 그래프에 관한 몇 가지 용어를 정의하자. 용례는 Peters et al.(2017, §6.1, p. 82)을 따른 것이다.

_(Parent and Child)_ $i \to j$이면 $i$를 $j$의 parent, $j$를 $i$의 child라고 부른다. 두 노드 사이에 화살표가 있으면 두 노드는 adjacent하다.

_(Path)_ 인접한 서로 다른 노드들의 나열 $i_1, ..., i_m$을 path라고 부른다. 이때 화살표의 방향은 상관없다. 예를 들어 $B \leftarrow P \rightarrow R$은 $B$와 $R$ 사이의 path이다. 방향 그래프에서 화살표의 방향을 따르는 경로만을 path라고 부르는 통상적인 graph theory의 정의와는 다르다는 점에 유의하자.

_(Directed Path, Ancestor and Descendant)_ 모든 $k$에 대해 $i_k \to i_{k+1}$인 path를 directed path라고 부른다. 이때 $i_1$은 $i_m$의 ancestor, $i_m$은 $i_1$의 descendant이다. 이 글에서는 Peters et al.의 관례를 따라 노드는 자기 자신의 ancestor나 descendant가 아니며, descendant가 아닌 노드들(non-descendant)에는 parent가 포함된다. $V$의 parent의 집합을 $Pa(V)$, non-descendant의 집합을 $ND(V)$로 적고, 확률밀도 안에서는 이들이 가지는 값을 각각 $pa(v)$, $nd(v)$로 적는다.

_(Collider)_ 어느 path 위의 노드 $i_k$에 대해 $i_{k-1} \to i_k \leftarrow i_{k+1}$이면 $i_k$를 그 path에 대한 collider라고 부른다. 같은 노드라도 어떤 path를 보느냐에 따라 collider일 수도 아닐 수도 있다.

_(v-structure)_ $A \to B \leftarrow C$이면서 $A$와 $C$가 인접하지 않은 세 노드를 v-structure 또는 immorality라고 부른다.

_(Topological Ordering)_ 모든 화살표가 앞에서 뒤로 향하도록 노드를 나열한 순서를 topological ordering 또는 causal ordering이라고 부른다. DAG는 항상 topological ordering을 가진다.

## Intervention on SCM

[[Interventionist Causality and its Formalization (1)]]에서 interventionist의 관점은 '$A$를 바꾸었을 때 $B$가 어떻게 바뀌는가'라고 했다. 이제 이것을 SCM 위에서 정의해 보자.

SCM의 assignment 중 하나 이상을 다른 assignment로 교체하여 새로운 SCM을 얻었다고 하자. 이 새로운 SCM이 정하는 분포를 intervention distribution이라고 부른다. 이때 교체된 SCM에서도 모든 노이즈는 서로 독립이어야 하고 그래프는 비순환이어야 한다. (Peters et al. 2017, Def. 6.8, pp. 88–89) 특히 $V_k$의 assignment를 상수로 교체하는 경우를 atomic intervention이라고 하며 다음과 같이 적는다.

$$  
do(V_k = a) \qquad \text{ means } \qquad V_k = a, \qquad V_j = f_j(Pa(V_j), U_j) \quad (j \neq k)  
$$

이 글에서는 이렇게 만든 분포를 $P(\cdot \mid do(V_k = a))$로 적는다. 그래프에서 atomic intervention은 $V_k$로 들어오는 모든 화살표를 지우는 것과 같다. $V_k$의 새로운 assignment에는 parent가 없기 때문이다.

이 정의가 Woodward의 조건 M1–M4와 어떻게 대응하는지 살펴보자. $V_k$의 assignment를 교체하면 $V_k$의 값은 전적으로 개입에 의해 정해진다(M1). 나머지 assignment는 그대로 두므로 개입은 $V_k$를 거치지 않고는 다른 변수에 영향을 주지 않는다(M3). 새로운 값은 다른 변수의 노이즈와 독립적으로 정해지므로 개입은 다른 원인들과 상관되어 있지 않다(M4). 즉 SCM에서의 intervention은 Woodward가 요구한 성질을 만족하도록 구성되어 있으며, 이것이 가능한 이유는 [[Interventionist Causality and its Formalization (1)]]에서 논의한 modularity와 노이즈의 독립성 덕분이다.

이제 예시를 살펴보자. 앞선 기압과 강수확률에 대한 예제에서, 기압계의 눈금을 압력 챔버로 조작하는 것은 $do(B = b)$로 표현할 수 있다.

$$  
P = f_P(U_P), \qquad B = b, \qquad R = f_R(P, U_R)  
$$

$R$의 assignment는 그대로이고 $R$은 $B$를 입력으로 받지 않으므로, $b$를 어떻게 바꾸어도 $R$의 분포는 변하지 않는다. 반면 기후 조작 시스템으로 기압을 바꾸는 것은 $do(P = p)$이며, 이때 $R = f_R(p, U_R)$의 분포는 $p$에 따라 바뀐다.

Intervention은 일반적으로 conditioning과 다르다. $C = U_C$, $E = 4C + U_E$ ($U_C, U_E \sim N(0,1)$)인 SCM을 생각해 보자. $C$에 개입하면 $E$의 분포가 바뀌지만, $E$에 아무리 강하게 개입해도 $C$의 분포는 $N(0,1)$로 그대로이다. 반면 $E = 2$를 관측하는 것은 $C$의 분포를 바꾼다. (Peters et al. 2017, Example 3.2, pp. 34–35) 즉 원인과 결과의 비대칭은 관측이 아니라 개입에서 드러난다.

또한 어떤 변수가 다른 변수를 잘 예측한다고 해서 그 변수에 개입하는 것이 효과를 가지는 것은 아니다. $X_1 \to Y \to X_2$에서 $X_2$는 $Y$의 좋은 예측 변수이지만, $X_2$에 대한 어떤 개입도 $Y$의 분포를 바꾸지 않는다. (Peters et al. 2017, Example 6.10, p. 90) 기압계 눈금이 비를 잘 예측하지만 비의 원인은 아닌 것과 같다.

이제 [[Interventionist Causality and its Formalization (1)]]의 change-relating 조건을 SCM의 언어로 적을 수 있다. $X$에서 $Y$로 total causal effect가 있다는 것은 다음과 같은 의미로 정의한다. (Peters et al. 2017, Def. 6.12, p. 91; Prop. 6.13, p. 92)

$$  
\exists\, x, x' : P(Y \mid do(X = x)) \neq P(Y \mid do(X = x'))  
$$

그래프에서 $X$에서 $Y$로 가는 directed path가 없다면 total causal effect도 없다. 하지만 directed path가 있다고 해서 반드시 total causal effect가 있는 것은 아니다. (Prop. 6.14, p. 92) 여러 경로의 효과가 서로 상쇄될 수 있기 때문이다.

무작위 실험은 처치 $T$의 assignment를 무작위 변수 $\tilde{U}_T$로 교체하는 intervention $do(T = \tilde{U}_T)$로 이해할 수 있다. 이 분포에서 여전히 처치와 결과 사이에 의존성이 있다면, $T$는 결과에 대해 total causal effect를 가진다고 결론 내린다. (Peters et al. 2017, Example 6.15, pp. 92–93)

SCM 위에서는 어떤 assignment든 교체할 수 있지만, 현실에서 그런 개입이 가능한 것은 아니다. McElreath는 한 예측 변수만 바꾸고 나머지를 고정하는 counterfactual plot이 모델을 이해하는 데 도움이 되지만, 현실에서는 한 변수만 따로 조작하는 것이 불가능할 수 있다고 지적한다. 예를 들어 결혼 연령을 늦추면 결혼율도 함께 바뀔 것이다. (McElreath 2016, pp. 129–131) 따라서 현실에서 어떻게 무작위화하거나 개입할 수 있는지 불분명한 변수에 대해 SCM을 적을 때는 주의해야 한다. (Peters et al. 2017, p. 121)

## d-separation

SCM은 관측 분포에 대해서도 무언가를 말해 준다. 특히 그래프의 구조로부터 어떤 변수들이 (조건부) 독립인지를 읽어 낼 수 있다. 이를 위해 먼저 세 변수로 이루어진 세 가지 기본 구조를 살펴보자. Path 위의 각 중간 노드는 앞뒤의 노드와 함께 반드시 이 세 구조 중 하나를 이룬다. 아래 표에서 독립($\perp$)은 그래프로부터 항상 따라 나오지만, 의존($\not\perp$)은 일반적인 경우에 성립한다는 뜻이다. 경로들의 효과가 정확히 상쇄되는 특수한 경우에는 의존이 나타나지 않을 수 있다.

|구조|그래프|성질|
|---|---|---|
|Fork|$X \leftarrow Z \rightarrow Y$|$X \not\perp Y$, $X \perp Y \mid Z$|
|Chain|$X \rightarrow Z \rightarrow Y$|$X \not\perp Y$, $X \perp Y \mid Z$|
|Collider|$X \rightarrow Z \leftarrow Y$|$X \perp Y$, $X \not\perp Y \mid Z$|

_(Fork)_ 공통 원인 $Z$는 $X$와 $Y$ 사이에 상관관계를 만든다. 기압 예시의 $B \leftarrow P \rightarrow R$이 이 구조이다. 미국의 주별 Waffle House의 수와 이혼율은 상관관계를 가지지만, 이는 두 변수가 모두 미국 남부라는 공통 요인과 연관되어 있기 때문으로 보인다. (McElreath 2016, p. 119) 같은 맥락에서 주의 중위 결혼 연령을 알고 나면 결혼율은 이혼율에 대해 추가적인 예측력을 거의 주지 않는다. (p. 126) $Z$로 stratify하면 $X$와 $Y$의 상관관계는 사라진다.

_(Chain)_ 매개 변수 $Z$는 $X$의 효과를 $Y$에 전달한다. 식물에 대한 항균 처치는 곰팡이를 줄이고, 곰팡이는 성장을 방해한다. 처치의 효과를 알고 싶은데 곰팡이 여부를 회귀 모델에 넣으면, 모델은 '곰팡이가 생겼는지 이미 안다면 처치가 중요한가?'라는 질문에 답하게 되고 처치의 효과는 사라진다. McElreath는 이를 post-treatment bias라고 부른다. (McElreath 2016, pp. 150–152) $Z$로 stratify하면 $X$의 효과가 가려진다.

_(Collider)_ 공통 결과 $Z$로 stratify하면 원래 독립이던 $X$와 $Y$ 사이에 의존성이 생긴다. 남성이 연애 중인지($R$)가 외모($H$)와 친절함($F$)에 의해서만 결정된다고 하자. $H$와 $F$가 서로 독립이더라도, 연애 중이 아닌 남성($R = 0$)만 보면 외모가 좋을수록 불친절할 가능성이 크다. 외모도 좋고 친절했다면 연애 중이었을 것이기 때문이다. (Peters et al. 2017, Example 6.30, pp. 104–105) 이를 Berkson's paradox라고 하며, 표본을 결과에 따라 선택하는 것(selection bias)은 collider에 대해 conditioning하는 것과 같다. (Remark 6.29, p. 104)

세 구조를 보면 conditioning이 path를 막는 경우와 여는 경우가 있다. Fork와 chain은 가운데 노드로 conditioning하면 막히고, collider는 conditioning하지 않으면 막혀 있다가 가운데 노드(또는 그 descendant)로 conditioning하면 열린다. 이것을 일반적인 path에 대해 정리한 것이 d-separation이다.

> **Definition 6.1 (d-separation)** DAG에서 노드 집합 $S$가 path $i_1, ..., i_m$을 막는다(block)는 것은 path 위의 어느 노드 $i_k$에 대해 다음 중 하나가 성립하는 것이다. (단, $i_1, i_m \notin S$) 
> 
> (i) $i_k \in S$이고, $i_{k-1} \to i_k \to i_{k+1}$ 또는 $i_{k-1} \leftarrow i_k \leftarrow i_{k+1}$ 또는 $i_{k-1} \leftarrow i_k \to i_{k+1}$이다. 
> (ii) $i_k$와 그 descendant가 모두 $S$에 속하지 않고, $i_{k-1} \to i_k \leftarrow i_{k+1}$이다.
> 
> 서로소인 노드 집합 $A, B$ 사이의 모든 path가 $S$에 의해 막히면, $A$와 $B$가 $S$에 의해 d-separated되었다고 하고 $A \perp_G B \mid S$로 적는다. (Peters et al. 2017, p. 83)

기압과 강수확률 예시에서 $B$와 $R$ 사이의 path는 $B \leftarrow P \rightarrow R$ 하나뿐이다. $P$는 이 path에서 collider가 아니므로 $S = \{P\}$는 이 path를 막는다. 따라서 $B \perp_G R \mid P$이다. 반면 $S = \emptyset$은 이 path를 막지 못하므로 $B$와 $R$은 d-separated되지 않는다.

d-separation은 그래프에 대한 성질이다. 이것이 확률분포의 조건부 독립과 어떻게 연결되는지는 다음 절에서 살펴볼 것이다. 또한 이 표에서 보듯이 회귀 모델에 변수를 더하는 것은 path를 막을 수도 있고 열 수도 있다.

## Local Markov Property and Markov Factorization

DAG $G$와 확률분포 $P$에 대해 다음 세 가지 성질을 정의하자. (Peters et al. 2017, Def. 6.21, p. 101)

> (i) **Global Markov property**: 모든 서로소인 노드 집합 $A, B, C$에 대해 $A \perp_G B \mid C \Rightarrow A \perp B \mid C$이다. 
> (ii) **Local Markov property**: 각 변수는 자신의 parent가 주어지면 자신의 non-descendant와 독립이다. 
> (iii) **Markov factorization property**: $P$가 밀도 $p$를 가지고 다음이 성립한다.
> 
> $$p(v_1, ..., v_n) = \prod_{i=1}^{n} p(v_i \mid pa(v_i))$$

확률분포가 확률밀도를 가질 때 세 성질은 서로 동치이다. (Peters et al. 2017, Thm. 6.22, p. 101) 이 성질을 만족하는 분포를 $G$에 대해 Markovian이라고 한다. SCM이 정하는 분포는 그 DAG에 대해 Markovian하다. (Peters et al. 2017, Prop. 6.31, p. 105) 이제 그 이유를 살펴보자.

### Local Markov Property

SCM에서 local Markov property가 성립하는 이유는 노이즈의 독립성에서 유도된다. Topological ordering을 따라 assignment를 반복해서 대입하면, 각 변수는 자기 자신과 ancestor들의 노이즈만의 함수가 된다. 그런데 $U_i$는 오직 $V_i$와 그 descendant의 assignment에만 사용되므로, $V_i$의 non-descendant $ND(V_i)$는 모두 $U_i$를 사용하지 않는 함수이다. 노이즈가 서로 독립이므로 $U_i \perp ND(V_i)$이고, parent도 non-descendant이므로,

$$  
\begin{aligned}  
(V_i \mid Pa(V_i) = pa(v_i),\ ND(V_i) = nd(v_i))\ \sim \ &\text{distribution of } (f_i(pa(v_i), U_i) \mid ND(V_i) = nd(v_i)) \\  
&= \text{distribution of } (f_i(pa(v_i), U_i))  
\end{aligned}  
$$

가 성립한다. 이것은 [[Random Variable and its Usage]]의 random functional relation에서 $X \perp U$인 경우에 해당한다. 즉 parent의 값이 주어지면, 그 parent가 어떤 역사를 거쳐 그 값이 되었는지는 $V_i$의 분포에 영향을 주지 않는다. 이것은 [[Interventionist Causality and its Formalization (1)]]의 invariance under intervention 조건에 대응하는 관측적 성질이다. 개입에 대해서도 같은 성질이 성립한다는 것은 노이즈의 독립성이 아니라 modularity에서 나오며, 이는 아래의 'Markov Factorization and Intervention'에서 다룬다.

### Markov Factorization

변수를 topological ordering에 따라 $V_1, ..., V_n$으로 나열하면 $V_i$보다 앞의 변수는 모두 $V_i$의 non-descendant이다. 따라서 chain rule과 local Markov property로부터

$$  
p(v_1, ..., v_n) = \prod_{i=1}^{n} p(v_i \mid v_1, ..., v_{i-1}) = \prod_{i=1}^{n} p(v_i \mid pa(v_i))  
$$

를 얻는다. 즉 결합분포는 인과적 메커니즘 하나당 하나의 인자로 분해된다.

기압 예시의 결합분포는 다음과 같이 분해된다.

$$  
p(p, b, r) = p(p)\, p(b \mid p)\, p(r \mid p)  
$$

Local Markov property에 의해 $B \perp R \mid P$이며, 이는 앞에서 d-separation으로 얻은 $B \perp_G R \mid P$와 일치한다. 즉 실제 기압을 알고 나면 기압계의 눈금은 비에 대해 추가적인 정보를 주지 않는다.

### Reichenbach's Common Cause Principle

Markov property로부터 다음을 얻을 수 있다. SCM이 정하는 분포에서 두 변수 $X$와 $Y$가 상관되어 있다면 그래프에는 이들을 잇는 막히지 않은 path가 있어야 한다. 이 path는 collider를 포함할 수 없으므로 (빈 집합에 의해 막히므로), $X$에서 $Y$로 가는 directed path, $Y$에서 $X$로 가는 directed path, 또는 어떤 노드 $Z$에서 $X$와 $Y$로 가는 directed path 중 하나가 존재한다. (Peters et al. 2017, Prop. 6.28, p. 104) 다만 표본이 암묵적으로 어떤 변수에 대해 conditioning되어 있다면(selection bias) 이 결론은 성립하지 않는다. (Remark 6.29, p. 104)

### Markov Factorization and Intervention

Markov factorization은 intervention distribution을 계산할 때에도 쓰인다. Modularity에 의해 $V_j$에 개입하지 않는 한 $p(v_j \mid pa(v_j))$는 다른 변수에 대한 개입 하에서도 변하지 않는다. 즉 $do(V_k = a)$ 하에서의 확률밀도를 $p^{do(V_k = a)}$로 적으면 다음이 성립한다. (Peters et al. 2017, Eq. 6.7, p. 109)

$$  
p^{do(V_k = a)}(v_j \mid pa(v_j)) = p(v_j \mid pa(v_j)) \qquad (j \neq k)  
$$

따라서 $do(V_k = a)$ 하에서는 $V_k$의 인자만 제거되고 나머지 인자는 관측 분포의 것과 같다. 이를 truncated factorization이라고 한다. (Eq. 6.9, p. 110)

$$  
p(v_1, ..., v_n \mid do(V_k = a)) =  
\begin{cases}  
\prod_{j \neq k} p(v_j \mid pa(v_j)) & v_k = a \\  
0 & \text{otherwise}  
\end{cases}  
$$

이 식은 관측해 본 적 없는 intervention distribution을 관측 분포로부터 계산할 수 있게 해 준다. (p. 110) 기압 예시에 적용하면 다음을 얻는다.

$$  
p(p, r \mid do(B = b)) = p(p)\, p(r \mid p), \qquad p(b, r \mid do(P = p)) = p(b \mid p)\, p(r \mid p)  
$$

첫 번째 식에는 $b$가 나타나지 않으므로 기압계에 대한 개입은 $R$의 분포를 바꾸지 않는다. 두 번째 식에서 $R$의 분포는 $p(r \mid p)$로 $p$에 따라 바뀐다. 또한 $P$처럼 parent가 없는 변수에 대해서는 intervention과 conditioning이 같다. (Peters et al. 2017, Eq. 6.10, p. 110) 실제로 $p(b, r \mid P = p) = p(p)\,p(b \mid p)\,p(r \mid p) / p(p) = p(b \mid p)\, p(r \mid p)$이다.

## References

- McElreath, R. (2016). _Statistical Rethinking: A Bayesian Course with Examples in R and Stan_. CRC Press.
- Peters, J., Janzing, D., & Schölkopf, B. (2017). _Elements of Causal Inference: Foundations and Learning Algorithms_. MIT Press.
- Schad, D. J., Betancourt, M., & Vasishth, S. (2020). Toward a principled Bayesian workflow in cognitive science. arXiv:1904.12765v3.
- Woodward, J. (2000). Explanation and invariance in the special sciences. _British Journal for the Philosophy of Science_ 51, 197–254.