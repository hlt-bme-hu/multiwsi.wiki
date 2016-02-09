## How to install on fred & george w/ GPU support

1. Create a virtualenv
1. Activate it!
1. Install tensorflow as [written here](https://www.tensorflow.org/versions/0.6.0/get_started/os_setup.html#virtualenv_install):

   ```
   pip install --upgrade https://storage.googleapis.com/tensorflow/linux/gpu/tensorflow-0.6.0-cp27-none-linux_x86_64.whl
   ```
1. Set up the [following variables](https://www.tensorflow.org/versions/0.6.0/get_started/os_setup.html#test_install) (e.g. in your _.bashrc_):

    ```
    export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/usr/local/cuda/lib64"
    export CUDA_HOME=/usr/local/cuda
    ```
1. Profit!