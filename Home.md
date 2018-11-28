This repository is created to teach specific group of people who ask me to show them how to create predictive model.

# Goal
Create a predictive model that can predict next distance based on given raw data found [here](/NattapongSiri/ds_ml_euclidean.py/blob/master/processed.txt)
The raw data is derived from other [repository](/NattapongSiri/ds_prep_euclidean.rs) that responsible for transforming another raw data into euclidean distance of each entry inside a record.
The structure of raw data here is:
- Each line contains a list
- Each list contains 10 comma separated value
- Each value represent euclidean distance of target

# Process 
1. [Investigate the data](../1.-Investigation)
2. [Train the models](../2.-Training)
3. [Test all the models](../3.-Test)
4. [Visualize the predictions](../4.Visualize)