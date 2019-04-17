알파고 제로는 알파고 버전중 하나이며, 2017년에 발표

사람의 데이터(기보)를 사용하지 않고 오로지 강화학습을 사용해서 개발

나중에 Go외에도 체스와 장기를 포함한 알파 제로버전 개발

## differs from previous versions(AlphaGo)

```
AlphaGo Zero only uses the black and white stones from the Go board as its input, 
whereas previous versions of AlphaGo included a small number of hand-engineered features
```
알파고제로는 바둑판의 흑,백돌의 데이터만 가지고 강화학습에 사용됨

알파고는 hand-engineered된 작은 숫자들이 있는 features를 사용

```
It uses one neural network rather than two. 
Earlier versions of AlphaGo used a “policy network” to select the next move to play 
and a ”value network” to predict the winner of the game from each position. 
These are combined in AlphaGo Zero, allowing it to be trained and evaluated more efficiently
```
알파고 제로는 하나의 신경망만 사용

```
AlphaGo Zero does not use “rollouts” - fast, random games used by other Go programs to predict which player will win from the current board position. 
Instead, it relies on its high quality neural networks to evaluate positions
```
알파고 제로는 rollouts를 사용하지 않고, 오로지 신경망으로만 현재 수를 평가했다

### Training
![Training](https://cdn-images-1.medium.com/max/1200/1*ybIwvbV7fgMn955iV86OXg.png)


### Deep network architecture
![Architecture](https://cdn-images-1.medium.com/max/1200/1*WqwAVtTzYNQnlDEf2iJnsg.png)

The output is feed into a policy head and a value function head
```
The policy head composes of a 1×1 convolutional layer output 2 channels. 
The layer is flatten to a vector of 722 elements followed by a FC layers outputting 362 logits 
(move to one of the 19×19 possible locations, or pass)
```
```
The value head composes of a 1×1 convolutional layer output a single channel. 
The layer is flatten to a vector of 361 elements followed by a FC layer outputting 256 elements, 
then another FC layer to a scalar value followed by tanh (output values between -1, 1)
```
### Reference
https://deepmind.com/blog/alphago-zero-learning-scratch/