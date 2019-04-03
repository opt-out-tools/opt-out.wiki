### Step 1 - Normalization 
Prepares the data for work

### Step 2 - Create a dictionary 
Lower numbers most common

### Step 3 - Padding

### Step 4 - Embedding
Neural nets deal with numbers, so numbers we shall create. This is done by mapping the words to their position in word vector space.

vocab_size = 100000

model = keras.Sequential()
model.add(keras.layers.Embedding(vocab_size, 16)) will plot all words in 16D
model.add(keras.layers.GlobalAveragePooling1D()) flattens
model.add(keras.layers.Dense(16, activation=tf.nn.relu)) feeds into nodes
model.add(keras.layers.Dense(1, activation=tf.nn.sigmoid)) activation function for node

model.summary()
