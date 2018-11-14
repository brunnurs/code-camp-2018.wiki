### There are several ways to set up an Environment:

* Set Up your own environment:
Depending on your needs: [Python based](https://machinelearningmastery.com/setup-python-environment-machine-learning-deep-learning-anaconda/) or work with [R Studio](https://www.rstudio.com/) and download the packages you need.
It is advisable to use [Anaconda](https://www.anaconda.com/distribution/) to manage packages and dependencies.
Note: For GPU support you need a Nvidia GPU and install CUDA + CUDNN. Refer to your ML Framework of your choice to properly set it up

* Use our [Docker Image](https://github.com/habichta/Dockerfiles/tree/master/Deeplearning) which contains the most important Packages (CPU only, based on Python 3.6). Feel free to modify the Dockerfile.

* Use [Google Colaboratory](https://colab.research.google.com/notebooks/welcome.ipynb#recent=true): 
This is a free environment provided by Google (based on Jupyter Notebook). Data needs to be Uploaded to Google Drive. GPUs and TPUs are available for limited amounts of time

* Use [Kaggle Kernels](https://www.kaggle.com/kernels): 
A Free environment provided by Kaggle. Traditional Python Scripts or Jupyter Notebook. GPU support available (Beta)

* Use our AWS Cloud Instance once you need more compute power