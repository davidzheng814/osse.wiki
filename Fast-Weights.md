# Fast Weights, Hypernetworks, and Temporal Convolutions
[Schmidhuber Fast Weights](ftp://ftp.idsia.ch/pub/juergen/fastweights.pdf) 


[Hinton Fast Weights](https://arxiv.org/pdf/1610.06258.pdf): 
**Summary:** Uses attention to recent timesteps as a way of "cacheing" past timesteps. In this way, the current hidden state does not need to encapsulate all past information at once. 
**Implementation:** Fast weights, a matrix that is a function of past time steps that is applied to the current time step's hidden state that helps it attend to past hidden states. 
**Experiments:**
- Input: An alternating sequence of variable names (one-hot) and variable values (one-hot). Output: At the end, the last hidden state is used to output the correct variable value associated with a variable name. 
- Input: Crops of an image at various scales, fed in as a sequence. Output: Classification of the image. 

[Hypernetworks](https://arxiv.org/pdf/1609.09106.pdf): similar to Schmidhuber. 
**Summary:** Uses a hypernetwork that takes in ____ and outputs weights (kernels/RNN weights) for another network that actually ____. 
**Experiments:**
- Problem: Character sequence prediction generative model, similar to traditional LSTM. The hypernetwork is supposed to be more dynamic than a regular LSTM (kinda like a relaxed Markov property). 

[Temporal Convolutions](https://arxiv.org/pdf/1707.03141.pdf): This paper also tries to find the regularities in the input sequence, but does not explicitly try to find a z. Instead, they use temporal convolutions to process the entire sequence of (x, y) pairs to extract relevant information from past observations that would be useful for solving the current query. The z would be implicit the in weights of the temporal convolution kernel.
