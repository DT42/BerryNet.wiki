# Install OpenVINO

1. [Setup BerryNet repository](https://github.com/DT42/BerryNet-repo)
1. Install OpenVINO packages

    ```
    $ sudo apt-get install openvino
    ```

1. (Optional) Install example classification or detection models for Intel NCS2 (FP16 model)

    ```
    # classification
    $ sudo apt-get install mobilenet-1.0-224-fp16-openvino

    # detection
    $ sudo apt-get install mobilenet-ssd-openvino
    ```