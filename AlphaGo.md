Reinforcement learning of policy networks에서 Self Play 방법을 이용하여 학습을 했고, 학습된 Policy Network를 이용하여 Value Network를 학습

RL Policy Network Self Play

We play games between the current policy network pρ and a randomly selected previous iteration of the policy network

Randomizing from a pool of opponents in this way stabilizes training by preventing overfitting to the current policy

Pool of Opponents에 상대할 Player를 랜덤하게 가져와 대전하면서 학습, 이렇게 하면 Overfitting을 막을 수 있다고 설명함

Each iteration consisted of a minibatch of n games played in parallel,

between the current policy network pρ that is being trained,

and an opponent ρ p − that uses parameters ρ− from a previous iteration, randomly sampled from a pool of opponents,

so as to increase the stability of training

위 내용의 부연 설명