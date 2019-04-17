알파고 논문에 나온 내용에서 트레이닝을 어떤 방법으로 했는지를 중점으로 살펴 본 내용

1. Reinforcement learning of policy networks에서 Self Play 방법을 이용하여 학습을 했고, 학습된 Policy Network를 이용하여 Value Network를 학습

2. RL Policy Network Self Play
```
We play games between the current policy network pρ and a randomly selected previous iteration of the policy network

Randomizing from a pool of opponents in this way stabilizes training by preventing overfitting to the current policy
```
Pool of Opponents에 상대할 Player를 랜덤하게 가져와 대전하면서 학습, 이렇게 하면 Overfitting을 막을 수 있다고 설명함
```
Each iteration consisted of a minibatch of n games played in parallel,

between the current policy network pρ that is being trained,

and an opponent ρ p − that uses parameters ρ− from a previous iteration, randomly sampled from a pool of opponents,

so as to increase the stability of training
```
학습된 현재 Policy 네트워크(pp)와 랜덤하게 선택된 Opponent Pool에서 꺼내진 이전 Policy 네트워크(pp-1)끼리 여러 바둑 게임이 진행 됨
```
Weights were initialized to ρ=ρ− =σ
Every 500 iterations, we added the current parameters ρ to the opponent pool
```
500번 학습하고, 학습된 모델을 Opponent Pool에 추가. 그리고 랜덤하게 다음 상대로 선택된 후 또 학습
```
The policy network was trained in this way for 10,000 minibatches of 128 games, using 50 GPUs, for one day
```
하루에 50개의 CPU를 이용하여 128바둑 게임 데이터에서 10000 크기의 Minibatch로 Policy 네트워크를 트레이닝 시켰다고 함

## Paper

https://www.nature.com/articles/nature16961

[PDF](http://airesearch.com/wp-content/uploads/2016/01/deepmind-mastering-go.pdf)