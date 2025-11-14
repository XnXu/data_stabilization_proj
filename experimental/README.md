This folder contains data we collected in the lab as well as the neural network controllers we implemented. The folder/*Linear/ contains the neural network control trained with an LTI model; the folder /*Nonlinear/ contains the neural network control trained with the high fidelity lab model.

Each subfolder contains the neural networks that are used as the feedback control law, saved as pkl and txt files for each layer. The txt files were used to be imported as matrices in Simulink real-time hardware-in-loop control system. 

The subfolders '/*/lab_experiment' contains the .mat files of trajectories recorded in Matlab of the experiments. Due to some recording errors, the first colomn corresponds to the time series, the last two columns are the cart position and pendulum position, respectively. Unfortunately, we do not recall what the middle 1-2 columns recorded, but one of them may be a duplicate of the cart position data. 
