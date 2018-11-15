What can you do if your local machine has not enough power to train the sophisticated deep learning model with the huge amount of training data you have?
Exactly, you bring it to the cloud! For the code camp we prepared a powerful machine (see EC2 details) on Amazon AWS which you can use to train your model.

The machine is a public available AWS image designated to deep learning:  
_Deep Learning AMI (Ubuntu) Version 17.0 With latest deep learning frameworks pre-installed: MXNet, TensorFlow, PyTorch, Keras, Chainer, Caffe/2, Theano & CNTK, configured with NVIDIA CUDA, cuDNN, NCCL & Intel MKL-DNN._
  
It also comes with all kind of nice tools you might need (GIT, Jupiter Notebook, Z shell, etc.) and pre-installed tutorials (see folder _tutorials_)

Currently the profile _TensorFlow(+Keras2) with Python3 (CUDA 9.0 and Intel MKL-DNN)_ is activated. If you wanna work with a different framework (e.g. PyTorch) please approach Arthur/Ursin.


## How to connect?
**First make sure the machine is running. As it is charged on a hourly base, we might have shut it down. Approach Arthur/Ursin if you wann use it.**
1. Get the private key (_Codecamp.pem_) which allows you to connect via SSH and move it to your .ssh directory
2. Connect via SSH `ssh -i "~/.ssh/Codecamp.pem" ubuntu@ec2-3-120-126-181.eu-central-1.compute.amazonaws.com`

## How to get my data/sources on the machine?
* you might wanna login via ssh and _git pull_ it directly from your github repo - very convenient
* Use scp: `scp -r -i "~/.ssh/Codecamp.pem" local_folder ubuntu@ec2-3-120-126-181.eu-central-1.compute.amazonaws.com:/home/ubuntu/projects/your_project_folder/`

## How to run plain python code?
* Login via ssh and activate the right anaconda environment `source activate tensorflow_p36`
* Run any python script by `python your_file_.py`. The python version is 3.6 and the command is configured with all necessary frameworks (Tensorflow, Keras)

## How to run a Jupiter notebook?
* Login via ssh, navigate to your folder and run `jupyter notebook`. We configured Jupiter Notebook to be accessible form outside, so you can just open your browser and access [http://ec2-3-120-126-181.eu-central-1.compute.amazonaws.com:8888/](http://ec2-3-120-126-181.eu-central-1.compute.amazonaws.com:8888/)
* You might wann try it out with some pre-installed tutorials (see folder _~/tutorials_)

***

### EC2 details

The ec2 machine provides the following hardware: 
* GPU card: NVIDIA Tesla K80 
* Total GPUs: 2 x Kepler	
* CUDA cores: 4992	
* Memory size: 61 GB of GDDR5	
* Memory bandwidth: 480GB/sec 
* Clock speed: 875 MHz


### AWS Account Login Details
Login Name: _ursin.brunner@ti8m.ch_  
Password: _ask me_


### Interesting links regarding Machine Learning on AWS

[Should I use Amazon SageMaker for Deep Learning?](https://hackernoon.com/should-i-use-amazon-sagemaker-for-deep-learning-dc4ae6b98fab)  
[Keras with GPU on Amazon EC2 – a step-by-step instruction](https://hackernoon.com/keras-with-gpu-on-amazon-ec2-a-step-by-step-instruction-4f90364e49ac)  
[Build, Train, and Deploy a Machine Learning Model with Amazon SageMaker](https://aws.amazon.com/getting-started/tutorials/build-train-deploy-machine-learning-model-sagemaker/)

[New G3 Instances in AWS – Worth it for Machine Learning?](https://blog.dominodatalab.com/new-g3-instances-in-aws-worth-it-for-ml/)

[Whats important when accessing Jupiter notebooks from outside](https://stackoverflow.com/questions/42848130/why-i-cant-access-remote-jupyter-notebook-server)

