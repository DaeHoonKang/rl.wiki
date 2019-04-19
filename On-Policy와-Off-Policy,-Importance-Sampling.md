### On-policy vs Off-policy
* on-policy는 행동에 사용되는 policy(behavior policy)와 업데이트되서 improved policy(target policy)가 같다는 뜻
* off-policy는 행동에 사용되는 policy(behavior policy)와 업데이트되서  policy(target policy)가 다르다는 뜻


Off-policy 방법은 다음과 같은 4가지의 장점있다고 함
* Learn from observing humans or other agents
* Re-use experience generated from old policies π1, π2, ..., πt-1
* Learn about Optimal Policy while following exploratory policy
* Learn about multiple policies while following one policy

중요한 것은 3번째인데, exploration을 계속 하면서도 optimal policy를 학습할 수 있다는 것