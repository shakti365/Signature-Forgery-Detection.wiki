Welcome to the Signature-Forgery-Detection wiki!

I have evaluated the effort required for serving Keras model with tensorflow serving. There is less official documentation but some blogs are doing it. So, I guess we can work that out and that won't be an issue because TF Serving is just an extra thing and the whole system can be implemented even without Serving.

I also evaluated the triplet loss implementation in Keras. In order to implement the way loss functions are written in Model functional API, we will have to define a dummy loss function and create triplet loss function as layer. The auto-differentation will take care of the rest. 

These guys implemented triplet loss ( https://github.com/maciejkula/triplet_recommendations_keras/blob/master/triplet_keras.ipynb and https://github.com/keras-team/keras/issues/9498#issuecomment-381473318 )but the problem is that we are using Keras2.0 where the layers.merge method is deprecated. In order to do the same thing which they have done we will have to implement a customer keras layer. This defeats the purpose of using Keras over Tensorflow. However I have put all these things in the notebook notebooks/model.ipynb and leave it upto you to decide how to implement it. There can be an alternate strategy where I start implementation in tensorflow and you try in keras.

If nothing works out in the end we will fall back to contrastive loss which will be easier.

Our goal for this week is to have a working system ready by Saturday. By working system what I mean is that all the components (front end, backend, training code, model serving) are ready however hacky the code is.

| Day       | Tasks - Apeksha             | Tasks - Shivam               |
| --------- | --------------------------- | ---------------------------- |
| Monday    | basic model code            | basic model code             |
| Tuesday   |                             | complete model training code |
| Wednesday | hyperparameter optimization | basic model serving          |
| Thursday  | hyperparameter optimization | complete model serving       |
| Friday    | hyperparameter optimization | flask  API                   |
| Saturday  | hyperparameter optimization | frontend + integration       |




