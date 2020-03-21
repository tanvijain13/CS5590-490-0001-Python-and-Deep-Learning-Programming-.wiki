# In-class programming:

### Question 1:Use the use case in the class: Add more dense layers to the existing code and check how the accuracy changes
I have added more dense layers in the given source code by using the below code.
my_first_nn.add(Dense(90, input_dim=8, activation='relu'))

![](https://github.com/tanvijain13/CS5590-490-0001-Python-and-Deep-Learning-Programming-/blob/master/ICP8/Documentation/q1.png)

### Output:
![](https://github.com/tanvijain13/CS5590-490-0001-Python-and-Deep-Learning-Programming-/blob/master/ICP8/Documentation/q1_output.png)

### Question 2:Change the data source to Breast Cancerdataset * available in the source folder and make required changes
I have changed the dataset to breast cancer in the below code:
dataset = pd.read_csv("breastcancer.csv")
Encoding the categorical data
from sklearn.preprocessing import LabelEncoder
labelencoder_X_1 = LabelEncoder()
y = labelencoder_X_1.fit_transform(y)
### Question 3: Normalize the data before feeding the data to the model and check how the normalization change your accuracy (code given below).
`from sklearn.preprocessing import StandardScaler`
`sc = StandardScaler()`

![](https://github.com/tanvijain13/CS5590-490-0001-Python-and-Deep-Learning-Programming-/blob/master/ICP8/Documentation/q2.png)

### Output:
![](https://github.com/tanvijain13/CS5590-490-0001-Python-and-Deep-Learning-Programming-/blob/master/ICP8/Documentation/q2_output.png)
