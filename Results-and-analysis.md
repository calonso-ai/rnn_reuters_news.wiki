This project is about RNN implementation which main goal is to classify Reuters news. 

Firstly, a simple LSTM network is implemented. This simple network has a 10 units single LSTM layer as it´s defined in recurrentnet.py. Below graphs represents the accuracy and loss function for a simple LSTM network. 

After 20 epochs, the training set accuracy reaches 65% and the accuracy when test set is used as a validation set reaches 55%,
#approximately. These results could improve, if samples or epochs number increase, introducing dropout layers, etc.

In addition, the model presents overfitting, since early epochs accuracy obtained with the training and test set are similar, however, when we increase the epochs number, the accuracy with both sets diverges. As conclusion, after being trained with the training set, model is not able to generalize properly.

![Simple LSTM network accuracy](https://user-images.githubusercontent.com/42323322/88069086-4fdf5200-cb71-11ea-9f58-c7fa161d527a.png)


![Simple LSTM loss function](https://user-images.githubusercontent.com/42323322/88070436-f710b900-cb72-11ea-83fa-c625c98b1c2b.png)

