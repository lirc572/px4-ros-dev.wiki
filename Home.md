## Commands

Run the TensorFlow container on Jetson, with GPU support:

```bash
docker run -it --rm --runtime nvidia  nvcr.io/nvidia/l4t-tensorflow:r32.7.1-tf2.7-py3 bash
```

Same thing with docker-compose:

```bash
version: "3.9"
services:
    tf:
        image: nvcr.io/nvidia/l4t-tensorflow:r32.7.1-tf2.7-py3
        runtime: nvidia
        environment:
            - NVIDIA_VISIBLE_DEVICES=all
        command: sleep infinity
```
