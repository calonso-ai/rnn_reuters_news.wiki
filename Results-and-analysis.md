This project is about RNN implementation which main goal is to classify Reuters news. 

Firstly, a simple LSTM network is implemented. This simple network has a 10 units single LSTM layer as it´s defined in recurrentnet.py. Below graphs represents the accuracy and loss function for a simple LSTM network. 

After 20 epochs, the training set accuracy reaches 65% and the accuracy when test set is used as a validation set reaches 55%,
approximately. These results could improve, if samples or epochs number increase, introducing dropout layers, etc.

In addition, the model presents overfitting, since early epochs accuracy obtained with the training and test set are similar, however, when we increase the epochs number, the accuracy with both sets diverges. As conclusion, after being trained with the training set, model is not able to generalize properly.

![Simple LSTM network accuracy](https://user-images.githubusercontent.com/42323322/88069086-4fdf5200-cb71-11ea-9f58-c7fa161d527a.png)

![Simple LSTM loss function](https://user-images.githubusercontent.com/42323322/88070436-f710b900-cb72-11ea-83fa-c625c98b1c2b.png)


Secondly, a deep LSTM network architecture is designed using eight different input length sequence, so as result eight models are implemented. The basic architecture for eight model is:

* Input layer with sequences of length L.
* Embedding layer with 32 units.
* LSTM layer with 32 units.
* LSTM layer with 32 units.
* Fully connected layer with 46 neurons.

After train eight models, in below graphs it´s possible to see each accuracy and loss function evolution depending on the input length.

Note that the accuracy increases and the loss function decreases as the input length sequence to the neural network increases. It makes sense since by increasing the number of words introduced into the neural network, it can classify more accurately among the 46 categories.

Since when working with texts, a RNN uses each text word as neuronal network input, and it is iterated until it has just went over the text, according configured length. So, the greater the input length sequence, the more times the neural network will run, therefore the more time and more computational cost we will use. Additionally, when we increase input length sequence, the embedding matrix increases, therefore, for each iteration we will work with a larger matrix, and as consequence, we will have more execution time.

![Deep LSTM network Accuracy](https://user-images.githubusercontent.com/42323322/88074184-5f619980-cb77-11ea-8552-0621de82d1f1.png)

![Deep LSTM network Loss function](https://user-images.githubusercontent.com/42323322/88073962-1873a400-cb77-11ea-91e3-12e0f93043ae.png)

Finally, in the optimization step, it´s found an accuracy maximum (73%) when GRU cells and input length sequence of 300 words are performed.