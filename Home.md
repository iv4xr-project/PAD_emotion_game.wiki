## Training the Model
To train the predictive model using the traces already collected from a user study with 91 participants, all one has to do is to download the code from the previously linked GitHub repository and run the following on the terminal when on the parent folder of the repository:

`python3 predictor.py train_model`

Once this runs successfully, three new files will appear. They will be named “trained_forest_Pleasure.pkl”, “trained_forest_Arousal.pkl” and “trained_forest_Dominance.pkl”. Each of them represents a trained predictive model for each of the emotional dimensions of the PAD model.

## Predicting Using the Model

To predict one of the emotional dimensions using one of the trained models, one can write the following on the terminal:

`python3 predictor.py predict_using_trained_model DIMENSION`

where DIMENSION can be either “pleasure”, “arousal” or “dominance”, depending on which emotional dimension one wishes to predict. This will read the traces present in the “/Traces” folder and print a prediction of the emotional classes (Increasing or Decreasing/Steady) for each 4 second slice of the trace. To predict the classes for the arousal emotional dimension, one would therefore write:

`python3 predictor.py predict_using_trained_model arousal`
