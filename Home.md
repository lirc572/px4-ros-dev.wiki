## Jetson Docker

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

## PX4 Docker

PX4 UDP Ports ([reference](https://docs.px4.io/main/en/simulation/#sitl-simulation-environment)):

- 14580/udp: Offboard
  - MAVROS fcu_url: `udp://ros:14540@px4:14580`
- 18570/udp: GCS
  - QGC comm link configuration: port: `14550`, server address: `127.0.0.1:18570` (see screenshot below)

![image](https://user-images.githubusercontent.com/34601854/220738311-d9740d08-efb3-467a-9dd4-3ad12b0e38dc.png)
