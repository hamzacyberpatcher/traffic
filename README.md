Training models is like "fuck around to find out bitch"

For convolutional layers it was observed that filter size should be increased sequentially by a factor of 2. Removing
pooling after last filtering layers also improved results to some extent. But removing pooling layers also make the network train a whole
lot slower.

In hidden layers to avoid over fitting the nodes should be like a funnel, i.e., the amount of nodes after each hidden layer
should decrease by a factor of 2 with damping decreasing as well from 0.5 to 0.2.

The max accuracy I was able to hit was 97%.