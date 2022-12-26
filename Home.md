# PAD Model of Emotion

## Training the Model
To train the predictive model using the traces already collected from a user study with 91 participants, all one has to do is to download the code from the previously linked GitHub repository and run the following on the terminal when on the parent folder of the repository:

`python3 predictor.py train_model`

Once this runs successfully, three new files will appear. They will be named “trained_forest_Pleasure.pkl”, “trained_forest_Arousal.pkl” and “trained_forest_Dominance.pkl”. Each of them represents a trained predictive model for each of the emotional dimensions of the PAD model.

## Predicting Using the Model

To predict one of the emotional dimensions using one of the trained models, one can write the following on the terminal:

`python3 predictor.py predict_using_trained_model DIMENSION`

where DIMENSION can be either “pleasure”, “arousal” or “dominance”, depending on which emotional dimension one wishes to predict. This will read the traces present in the “/Traces” folder and print a prediction of the emotional classes (Increasing or Decreasing/Steady) for each 4 second slice of the trace. To predict the classes for the arousal emotional dimension, one would therefore write:

`python3 predictor.py predict_using_trained_model arousal`

# Persona Agents

## Clustering the Traces
To cluster the traces from the user study present on the previously mentioned GitHub repository, one can write the following on the terminal:

`python3 trace_processor.py`

This will cluster the traces of a specific level into folders inside the “/Clusters” folder, which can then be used to evolve the Persona Agents.

## Evolving the Agents
To evolve a set of agents, one can write the following on the terminal:

`python3 evolution.py`

This will use the clusters saved in the “/Saved_Clusters” folder and evolve agents to behave like each of the exemplars of each cluster. The parameter evolution will be saved on the “/Saved_Personas” folder. The parameters of the agents of the last generation with the greatest fitness can then be used when deploying the agents.

## Deploying the Agents
To deploy an agent, one needs only to write the following on the terminal:

`python3 flower_hunter.py`

This will run 8 different agents that represent 8 clusters found when clustering the user traces collected over the 3 levels that were used for the data collection.

