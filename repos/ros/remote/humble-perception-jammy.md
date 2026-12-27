## `ros:humble-perception-jammy`

```console
$ docker pull ros@sha256:59fd04a7390a9541232497c0cf13563c3c744b1b9a60868d01fd36166a8b09e6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:humble-perception-jammy` - linux; amd64

```console
$ docker pull ros@sha256:f7e9dd1d1c1e1a511952587ce0ddb104173796443969bb43f391f50760c0232e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **964.4 MB (964365812 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:28a486fa70a919d2f55d0b118c16c5bb87c78d58ef3ccf81bb0b377d8c5183ac`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 22:41:30 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:41:58 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:42:03 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.jammy_all.deb     && echo "110b9a462d55252decb8b7c816f61c2ba0d9890ce5fb93ac504e97cae5860d76 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:53 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:43:53 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:43:53 GMT
ENV ROS_DISTRO=humble
# Sat, 26 Dec 2026 22:43:53 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-ros-core=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:53 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:43:53 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:43:53 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 22:59:29 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:59:32 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 22:59:34 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:00:35 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-ros-base=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:16:23 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-perception=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06140c8050d35f1cd00b1c044dd99ce4a5bbd61d4f5e1f6e609c583d6676eef6`  
		Last Modified: Sat, 26 Dec 2026 22:44:26 GMT  
		Size: 1.2 MB (1212167 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:624b265b77ad186258f8478a24e5ca0b57d44ff093dc97a62b147ea4afaca983`  
		Last Modified: Sat, 26 Dec 2026 22:44:26 GMT  
		Size: 5.9 MB (5937414 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:961903fce16f4473cfa44f3be44fb015744abe8127cfb5be86bfb492fa30b162`  
		Last Modified: Sat, 26 Dec 2026 22:44:26 GMT  
		Size: 98.1 KB (98137 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24c34d03cf69bac9fd64f1e654b1fd4918d31e93835bfc1364a902c3b92cc319`  
		Last Modified: Sat, 26 Dec 2026 22:44:29 GMT  
		Size: 110.9 MB (110894042 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8b6257e3f3f366c80c03cbe9ea3259896856b6792b0e7dae5c71238396f47c0`  
		Last Modified: Sat, 26 Dec 2026 22:44:27 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e65f95c9b175247282a377307b87f4e1ebf03d8b377994a8cbacb5c83ebecdaf`  
		Last Modified: Sat, 26 Dec 2026 23:01:20 GMT  
		Size: 100.4 MB (100391518 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b896220943a21242e41f409505c49f0d53c2a898914a59bf1130b0a261824e46`  
		Last Modified: Sat, 26 Dec 2026 23:01:17 GMT  
		Size: 381.1 KB (381131 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1aac07313743ab9a1455c027c179360fe1823d1a607bade85e59e5e9769cc6d`  
		Last Modified: Sat, 26 Dec 2026 23:01:17 GMT  
		Size: 2.7 KB (2652 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16bce07d1d5cc4d8b790fad0ffc0152410690faae4f6725608315b8046af7a64`  
		Last Modified: Sat, 26 Dec 2026 23:01:19 GMT  
		Size: 23.4 MB (23352650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f761e3c0f6df0d4e8eb65381eab3e10cbc6efb529ad92c1401351aa87a42e6d7`  
		Last Modified: Sat, 26 Dec 2026 23:19:23 GMT  
		Size: 692.2 MB (692218697 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:humble-perception-jammy` - unknown; unknown

```console
$ docker pull ros@sha256:b2b087c41f00075ba6d9d8a347451147dfeda13ca6ee7af3704c39356e245768
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.7 MB (59696979 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8de6161666ffbf6a91d921950a92bc61d14f9b45cda8753a6bc66356f5b2dda`

```dockerfile
```

-	Layers:
	-	`sha256:710e2d13b1dd535bc7498d700c42e652e6fb33365ec9e67d1005def4143d3546`  
		Last Modified: Sat, 26 Dec 2026 23:19:13 GMT  
		Size: 59.7 MB (59687625 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:baa714ced1a1c4d2ab30430ab7b36ecf8bf275b4a94ac9d3aebb4a44a09aca0b`  
		Last Modified: Sat, 26 Dec 2026 23:19:11 GMT  
		Size: 9.4 KB (9354 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:humble-perception-jammy` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:95753dc337806d9fbf7e7a22632ef4815ff6d20c97f5c13b8624ac585e601e78
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **924.0 MB (924016149 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c20db9ccfdd7f1f3a5569851f26570df2226460c4c21ca1421c4ab720e560f0`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 22:42:10 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:42:38 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:42:43 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.jammy_all.deb     && echo "110b9a462d55252decb8b7c816f61c2ba0d9890ce5fb93ac504e97cae5860d76 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:44:20 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:44:20 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:44:20 GMT
ENV ROS_DISTRO=humble
# Sat, 26 Dec 2026 22:44:20 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-ros-core=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:44:21 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:44:21 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:44:21 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 22:59:26 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:59:30 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 22:59:33 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:00:28 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-ros-base=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:10 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-perception=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa44ecf9dc3d8344bcc375d8b67d003290c6a1c122d0b88f92213a4d6729824d`  
		Last Modified: Sat, 26 Dec 2026 22:44:58 GMT  
		Size: 1.2 MB (1212258 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b9a9bc758ee4275f60ad8c87b0d5f1ca45facbe98040fecafbfddafc124683a`  
		Last Modified: Sat, 26 Dec 2026 22:44:58 GMT  
		Size: 5.9 MB (5898845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b9b91c6a7a57926593a07212033743db2c6412c370946052a8b4b903e1f0f81`  
		Last Modified: Sat, 26 Dec 2026 22:44:58 GMT  
		Size: 98.2 KB (98166 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5d9e59951344edf73b42e917065a2a2689a26e7614942801a303a53bc8c6c10`  
		Last Modified: Sat, 26 Dec 2026 22:45:00 GMT  
		Size: 107.6 MB (107641260 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd457cde8b4b94fc6cb5d9d4296ac52e05eb4900a51dbe40dad4111c41a18e7e`  
		Last Modified: Sat, 26 Dec 2026 22:44:59 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:649c48c173c7a6a8460d0a832cc81309368ef2f11abfd1695394abba12b6083e`  
		Last Modified: Sat, 26 Dec 2026 23:01:17 GMT  
		Size: 98.0 MB (97962663 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae472fa28b00cc3ded079b47b236460caa643172bdec9d96397123e844f7dc86`  
		Last Modified: Sat, 26 Dec 2026 23:01:14 GMT  
		Size: 381.1 KB (381132 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e207f81276fa380c38446bfa4fd3a8e5d6c859050df164c449412a1aa4c338e2`  
		Last Modified: Sat, 26 Dec 2026 23:01:14 GMT  
		Size: 2.7 KB (2677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee1ed1ace0b8c3df39d143259d586417e2467bb9a492e20e06f567fcf558cd9b`  
		Last Modified: Sat, 26 Dec 2026 23:01:15 GMT  
		Size: 22.8 MB (22756491 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2403ac4555ee7bee4a8818e659945aa8b6fad19105d9332f967f1ff4a88235c5`  
		Last Modified: Sat, 26 Dec 2026 23:25:11 GMT  
		Size: 660.3 MB (660252095 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:humble-perception-jammy` - unknown; unknown

```console
$ docker pull ros@sha256:c8a829a6e58325a686705a4f6d8d06e06ca01625def4ffd487fd3835d77031a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.7 MB (59681318 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f3c85b7d85398ebeed6465aa503140fbe8f29a6e20b92b7dba232af284c5dfc`

```dockerfile
```

-	Layers:
	-	`sha256:81cd41de4e85612ddb3ed653c107c1698129bf157a44e6ab5bd5e480f1629a26`  
		Last Modified: Sat, 26 Dec 2026 23:25:01 GMT  
		Size: 59.7 MB (59671886 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b895a40a3b9cc35b046749a4dde1b9fbee59a17b7370d73badf241140d5f4469`  
		Last Modified: Sat, 26 Dec 2026 23:24:58 GMT  
		Size: 9.4 KB (9432 bytes)  
		MIME: application/vnd.in-toto+json
