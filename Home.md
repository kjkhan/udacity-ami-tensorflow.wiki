Welcome to the udacity-ami-tensorflow wiki!

The problem:  TensorFlow’s version 1.3 release does not run correctly in the current Udacity AIND AMI. The AMI does not have new enough NVIDIA cuDNN libraries to support v1.3, and unfortunately, its not a one step solution to get it working.

So we have two choices:

A. Use TensorFlow v1.2 or lower. To do this, it probably best to reuse a conda environment from a previous AIND project. Most of these have the requirement for tensorflow == 1.0 or 1.1.

B. Use TensorFlow v1.3. This requires upgrading cuDNN to version 6.0 or higher. Here’s my step-by-step way of doing this, starting with a new instance of the Udacity AIND2 AMI image:

So we have two choices:  

A. Use TensorFlow v1.2 or lower.  To do this, it probably best to reuse a conda environment from a previous project.  Most of these have the requirement for tensorflow == 1.0 or 1.1.

B.  Use TensorFlow v1.3.  This requires upgrading cuDNN to version 6.0 or higher.  Here's my step-by-step way of doing this, starting with a new instance of the Udacity AIND2 AMI image:

1.  Create a new instance following the project's instruction step 1.

1. Register with NVIDIA as a developer (its free and takes < 1 min) and confirm your account by clicking on the e-mail they send you.  Within a few minutes NVIDIA will email you again saying your application is approved.

1. On your local machine, download the "cuDNN v6.0 Runtime Library for Ubuntu16.04 (Deb)" from NVIDIA at: [https://developer.nvidia.com/rdp/cudnn-download](https://developer.nvidia.com/rdp/cudnn-download)

1. Transfer the downloaded file to your AWS EC2 instance.  On Mac and Linux, you can use “scp” (secure copy).  For example (replace xx.xx.xx.xx with your instance's public IP address):
	`scp libcudnn6_6.0.21-1+cuda8.0_amd64.deb aind2@xx.xx.xx.xx:~/`

1. Log into the AWS EC2 instance:
	`ssh aind2@xx.xx.xx.xx`

1. Upgrade the software distribution and cuds-drivers:
        `sudo apt-get update`
	`sudo apt-get upgrade`
       `sudo apt-get install cuda-drivers`

1. Install the cuDNN deb file:
       `sudo dpkg -i libcudnn6_6.0.21-1+cuda8.0_amd64.deb`

1. Add the path and environment variable to the bashrc script:
	    `cd ~`
            `vim .bashrc`
        
	Insert the following two lines (the "export LD_LIBRARY..." is one line):
	> export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/usr/local/cuda/lib64"
        > export CUDA_HOME=/usr/local/cuda

1. Reboot the AWS EC2 instance:
	`sudo reboot`

1. Wait 1 minute, log back in, and follow the rest of the project setup instructions, starting with step 2.

1. To check if the GPU is set up correctly, type:
	`nvidia-smi -q | head`

Optional:  You can “boost” your GPU by the following commands (see http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/accelerated-computing-instances.html#optimize_gpu):

    `sudo nvidia-smi -pm 1`
    `sudo nvidia-smi --auto-boost-default=0`
    `sudo nvidia-smi -ac 2505,875`

Experimental:  You can also install the latest cuDNN (v7.0) and create symbolic links to v6.0.  I read of the improvements in v7.0 and it may be worth the extra step:

    `cd /usr/lib/x86_64-linux-gnu/`
    `sudo ln -s libcudnn.so.7 libcudnn.so.6`