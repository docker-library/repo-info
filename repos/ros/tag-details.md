<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `ros`

-	[`ros:humble`](#roshumble)
-	[`ros:humble-perception`](#roshumble-perception)
-	[`ros:humble-perception-jammy`](#roshumble-perception-jammy)
-	[`ros:humble-ros-base`](#roshumble-ros-base)
-	[`ros:humble-ros-base-jammy`](#roshumble-ros-base-jammy)
-	[`ros:humble-ros-core`](#roshumble-ros-core)
-	[`ros:humble-ros-core-jammy`](#roshumble-ros-core-jammy)
-	[`ros:jazzy`](#rosjazzy)
-	[`ros:jazzy-perception`](#rosjazzy-perception)
-	[`ros:jazzy-perception-noble`](#rosjazzy-perception-noble)
-	[`ros:jazzy-ros-base`](#rosjazzy-ros-base)
-	[`ros:jazzy-ros-base-noble`](#rosjazzy-ros-base-noble)
-	[`ros:jazzy-ros-core`](#rosjazzy-ros-core)
-	[`ros:jazzy-ros-core-noble`](#rosjazzy-ros-core-noble)
-	[`ros:kilted`](#roskilted)
-	[`ros:kilted-perception`](#roskilted-perception)
-	[`ros:kilted-perception-noble`](#roskilted-perception-noble)
-	[`ros:kilted-ros-base`](#roskilted-ros-base)
-	[`ros:kilted-ros-base-noble`](#roskilted-ros-base-noble)
-	[`ros:kilted-ros-core`](#roskilted-ros-core)
-	[`ros:kilted-ros-core-noble`](#roskilted-ros-core-noble)
-	[`ros:latest`](#roslatest)
-	[`ros:lyrical`](#roslyrical)
-	[`ros:lyrical-perception`](#roslyrical-perception)
-	[`ros:lyrical-perception-resolute`](#roslyrical-perception-resolute)
-	[`ros:lyrical-ros-base`](#roslyrical-ros-base)
-	[`ros:lyrical-ros-base-resolute`](#roslyrical-ros-base-resolute)
-	[`ros:lyrical-ros-core`](#roslyrical-ros-core)
-	[`ros:lyrical-ros-core-resolute`](#roslyrical-ros-core-resolute)
-	[`ros:rolling`](#rosrolling)
-	[`ros:rolling-perception`](#rosrolling-perception)
-	[`ros:rolling-perception-resolute`](#rosrolling-perception-resolute)
-	[`ros:rolling-ros-base`](#rosrolling-ros-base)
-	[`ros:rolling-ros-base-resolute`](#rosrolling-ros-base-resolute)
-	[`ros:rolling-ros-core`](#rosrolling-ros-core)
-	[`ros:rolling-ros-core-resolute`](#rosrolling-ros-core-resolute)

## `ros:humble`

```console
$ docker pull ros@sha256:8e702b87749590be2c77dff5445624015f3a6637b6757da1b9984ec8cd3fc9b3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:humble` - linux; amd64

```console
$ docker pull ros@sha256:d36111ed657a123a8fc14cdb8affe2c57c54bca584402ffc2d7b9bd7aa7d09c8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **272.1 MB (272147115 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc14f0d6cc09bfbff35b10e9b9d1fb9d4729c875f490211536898a495945fcea`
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

### `ros:humble` - unknown; unknown

```console
$ docker pull ros@sha256:86a51c8486c6a9f8766145fc495634d91f28062cab8884e5d6327a68f4096e13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.2 MB (24156194 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cedcfe6aa33d18837770b55e5fe792fcec29cfc3ad5eba08b8ccf440f5fbd786`

```dockerfile
```

-	Layers:
	-	`sha256:2b53ea9d20da97eb16842b8d6363d85e859d7e115f3afe0f07cdb40ba1497dba`  
		Last Modified: Sat, 26 Dec 2026 23:01:19 GMT  
		Size: 24.1 MB (24139842 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:17c974f6c786b454670746076549c29490b62a9f420b9f4f5301149a03b5d66d`  
		Last Modified: Sat, 26 Dec 2026 23:01:17 GMT  
		Size: 16.4 KB (16352 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:humble` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:830a83ab5396b39e86b472519e908c591fc55a21eabe8d1028ecc8575a9e0b0c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.8 MB (263764054 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:210e99535b7b55859be548f13b14682b177a9d46c51d57dfe2377aa6422da18c`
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

### `ros:humble` - unknown; unknown

```console
$ docker pull ros@sha256:00b9a3fd6f9832cf3a09001b9fc2874307a3875733c0df41284c375554f4f31d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.2 MB (24169344 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc43c4045c772f4f1c5bd6812d59cb2e7ba7e9d830b5e176b55c6b905cf64363`

```dockerfile
```

-	Layers:
	-	`sha256:0ceeb3038a8a7221a5095fc9de6030bd1243ebf420f653a8417e0d4b077757f9`  
		Last Modified: Sat, 26 Dec 2026 23:01:15 GMT  
		Size: 24.2 MB (24152859 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a0b15d652fbcf2fea6d002131c5fe6406dd2502b282afb26ddec6116ecbbe858`  
		Last Modified: Sat, 26 Dec 2026 23:01:14 GMT  
		Size: 16.5 KB (16485 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:humble-perception`

```console
$ docker pull ros@sha256:59fd04a7390a9541232497c0cf13563c3c744b1b9a60868d01fd36166a8b09e6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:humble-perception` - linux; amd64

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

### `ros:humble-perception` - unknown; unknown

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

### `ros:humble-perception` - linux; arm64 variant v8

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

### `ros:humble-perception` - unknown; unknown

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

## `ros:humble-ros-base`

```console
$ docker pull ros@sha256:8e702b87749590be2c77dff5445624015f3a6637b6757da1b9984ec8cd3fc9b3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:humble-ros-base` - linux; amd64

```console
$ docker pull ros@sha256:d36111ed657a123a8fc14cdb8affe2c57c54bca584402ffc2d7b9bd7aa7d09c8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **272.1 MB (272147115 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc14f0d6cc09bfbff35b10e9b9d1fb9d4729c875f490211536898a495945fcea`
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

### `ros:humble-ros-base` - unknown; unknown

```console
$ docker pull ros@sha256:86a51c8486c6a9f8766145fc495634d91f28062cab8884e5d6327a68f4096e13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.2 MB (24156194 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cedcfe6aa33d18837770b55e5fe792fcec29cfc3ad5eba08b8ccf440f5fbd786`

```dockerfile
```

-	Layers:
	-	`sha256:2b53ea9d20da97eb16842b8d6363d85e859d7e115f3afe0f07cdb40ba1497dba`  
		Last Modified: Sat, 26 Dec 2026 23:01:19 GMT  
		Size: 24.1 MB (24139842 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:17c974f6c786b454670746076549c29490b62a9f420b9f4f5301149a03b5d66d`  
		Last Modified: Sat, 26 Dec 2026 23:01:17 GMT  
		Size: 16.4 KB (16352 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:humble-ros-base` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:830a83ab5396b39e86b472519e908c591fc55a21eabe8d1028ecc8575a9e0b0c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.8 MB (263764054 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:210e99535b7b55859be548f13b14682b177a9d46c51d57dfe2377aa6422da18c`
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

### `ros:humble-ros-base` - unknown; unknown

```console
$ docker pull ros@sha256:00b9a3fd6f9832cf3a09001b9fc2874307a3875733c0df41284c375554f4f31d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.2 MB (24169344 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc43c4045c772f4f1c5bd6812d59cb2e7ba7e9d830b5e176b55c6b905cf64363`

```dockerfile
```

-	Layers:
	-	`sha256:0ceeb3038a8a7221a5095fc9de6030bd1243ebf420f653a8417e0d4b077757f9`  
		Last Modified: Sat, 26 Dec 2026 23:01:15 GMT  
		Size: 24.2 MB (24152859 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a0b15d652fbcf2fea6d002131c5fe6406dd2502b282afb26ddec6116ecbbe858`  
		Last Modified: Sat, 26 Dec 2026 23:01:14 GMT  
		Size: 16.5 KB (16485 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:humble-ros-base-jammy`

```console
$ docker pull ros@sha256:8e702b87749590be2c77dff5445624015f3a6637b6757da1b9984ec8cd3fc9b3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:humble-ros-base-jammy` - linux; amd64

```console
$ docker pull ros@sha256:d36111ed657a123a8fc14cdb8affe2c57c54bca584402ffc2d7b9bd7aa7d09c8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **272.1 MB (272147115 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc14f0d6cc09bfbff35b10e9b9d1fb9d4729c875f490211536898a495945fcea`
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

### `ros:humble-ros-base-jammy` - unknown; unknown

```console
$ docker pull ros@sha256:86a51c8486c6a9f8766145fc495634d91f28062cab8884e5d6327a68f4096e13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.2 MB (24156194 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cedcfe6aa33d18837770b55e5fe792fcec29cfc3ad5eba08b8ccf440f5fbd786`

```dockerfile
```

-	Layers:
	-	`sha256:2b53ea9d20da97eb16842b8d6363d85e859d7e115f3afe0f07cdb40ba1497dba`  
		Last Modified: Sat, 26 Dec 2026 23:01:19 GMT  
		Size: 24.1 MB (24139842 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:17c974f6c786b454670746076549c29490b62a9f420b9f4f5301149a03b5d66d`  
		Last Modified: Sat, 26 Dec 2026 23:01:17 GMT  
		Size: 16.4 KB (16352 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:humble-ros-base-jammy` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:830a83ab5396b39e86b472519e908c591fc55a21eabe8d1028ecc8575a9e0b0c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.8 MB (263764054 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:210e99535b7b55859be548f13b14682b177a9d46c51d57dfe2377aa6422da18c`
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

### `ros:humble-ros-base-jammy` - unknown; unknown

```console
$ docker pull ros@sha256:00b9a3fd6f9832cf3a09001b9fc2874307a3875733c0df41284c375554f4f31d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.2 MB (24169344 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc43c4045c772f4f1c5bd6812d59cb2e7ba7e9d830b5e176b55c6b905cf64363`

```dockerfile
```

-	Layers:
	-	`sha256:0ceeb3038a8a7221a5095fc9de6030bd1243ebf420f653a8417e0d4b077757f9`  
		Last Modified: Sat, 26 Dec 2026 23:01:15 GMT  
		Size: 24.2 MB (24152859 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a0b15d652fbcf2fea6d002131c5fe6406dd2502b282afb26ddec6116ecbbe858`  
		Last Modified: Sat, 26 Dec 2026 23:01:14 GMT  
		Size: 16.5 KB (16485 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:humble-ros-core`

```console
$ docker pull ros@sha256:355ffb40f8b55177c8c2018171ff5d5ad07b3b6e6390888739d7c3acf0746f31
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:humble-ros-core` - linux; amd64

```console
$ docker pull ros@sha256:574c711a65610cad0a3f6d4b224cbc18f3f6c157e7de026d6ce1633cb34287e4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.0 MB (148019164 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f131daf07c69c1094de312318eb436cd3be3d9987e2d3f754370a2addd634530`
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

### `ros:humble-ros-core` - unknown; unknown

```console
$ docker pull ros@sha256:9e40ee38690a875cb54027edcff0ad75e999e0c5bb6d8e8446dc92ff9b9566a4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.0 MB (18037534 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8b76eb5386d79aec8068bbb7292f25dd7fcbb2cf0351d1f25e8935fbba7ab725`

```dockerfile
```

-	Layers:
	-	`sha256:77687c396b59898aea66b4b72e4426d4c1a740cf91a49187ccfcafd5ee81a481`  
		Last Modified: Sat, 26 Dec 2026 22:44:27 GMT  
		Size: 18.0 MB (18022908 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5a50d0000ccb0d2ff2cbb4b6eed630bf84ead45b265c4c00be0c16ec8e5274a2`  
		Last Modified: Sat, 26 Dec 2026 22:44:26 GMT  
		Size: 14.6 KB (14626 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:humble-ros-core` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:336866183aed7122f1d9108f48dead780fac17ae676c28f47c38922057c1e0bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.7 MB (142661091 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc371a130243f5ec5c5770fa55f94115cf38e11a1ad81339636e168a47435ecb`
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

### `ros:humble-ros-core` - unknown; unknown

```console
$ docker pull ros@sha256:b3138cb1e82ab8329cc3c33deaa0e5fc539ec5035d4e43c05eb484f2c7228895
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.0 MB (18022546 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf04b40b8a15c3b63fd09e1f1812bdc919c72e160180c9f993a35eecaff8acfb`

```dockerfile
```

-	Layers:
	-	`sha256:39e846954a7e55831307ed45b3dbc3b5c29e61d4997cc2933722b97da4c0af55`  
		Last Modified: Sat, 26 Dec 2026 22:44:59 GMT  
		Size: 18.0 MB (18007795 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:665234d4c012dd42828868fd5fbc99f2ef54f6dc4b46bcadd6cfb2ccafffafb4`  
		Last Modified: Sat, 26 Dec 2026 22:44:58 GMT  
		Size: 14.8 KB (14751 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:humble-ros-core-jammy`

```console
$ docker pull ros@sha256:355ffb40f8b55177c8c2018171ff5d5ad07b3b6e6390888739d7c3acf0746f31
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:humble-ros-core-jammy` - linux; amd64

```console
$ docker pull ros@sha256:574c711a65610cad0a3f6d4b224cbc18f3f6c157e7de026d6ce1633cb34287e4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.0 MB (148019164 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f131daf07c69c1094de312318eb436cd3be3d9987e2d3f754370a2addd634530`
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

### `ros:humble-ros-core-jammy` - unknown; unknown

```console
$ docker pull ros@sha256:9e40ee38690a875cb54027edcff0ad75e999e0c5bb6d8e8446dc92ff9b9566a4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.0 MB (18037534 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8b76eb5386d79aec8068bbb7292f25dd7fcbb2cf0351d1f25e8935fbba7ab725`

```dockerfile
```

-	Layers:
	-	`sha256:77687c396b59898aea66b4b72e4426d4c1a740cf91a49187ccfcafd5ee81a481`  
		Last Modified: Sat, 26 Dec 2026 22:44:27 GMT  
		Size: 18.0 MB (18022908 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5a50d0000ccb0d2ff2cbb4b6eed630bf84ead45b265c4c00be0c16ec8e5274a2`  
		Last Modified: Sat, 26 Dec 2026 22:44:26 GMT  
		Size: 14.6 KB (14626 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:humble-ros-core-jammy` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:336866183aed7122f1d9108f48dead780fac17ae676c28f47c38922057c1e0bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.7 MB (142661091 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc371a130243f5ec5c5770fa55f94115cf38e11a1ad81339636e168a47435ecb`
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

### `ros:humble-ros-core-jammy` - unknown; unknown

```console
$ docker pull ros@sha256:b3138cb1e82ab8329cc3c33deaa0e5fc539ec5035d4e43c05eb484f2c7228895
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.0 MB (18022546 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf04b40b8a15c3b63fd09e1f1812bdc919c72e160180c9f993a35eecaff8acfb`

```dockerfile
```

-	Layers:
	-	`sha256:39e846954a7e55831307ed45b3dbc3b5c29e61d4997cc2933722b97da4c0af55`  
		Last Modified: Sat, 26 Dec 2026 22:44:59 GMT  
		Size: 18.0 MB (18007795 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:665234d4c012dd42828868fd5fbc99f2ef54f6dc4b46bcadd6cfb2ccafffafb4`  
		Last Modified: Sat, 26 Dec 2026 22:44:58 GMT  
		Size: 14.8 KB (14751 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:jazzy`

```console
$ docker pull ros@sha256:87607f86c5b50042f4f0c966554e0e0b8ebf31b95834b7fd37855a81995be363
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:jazzy` - linux; amd64

```console
$ docker pull ros@sha256:5d9ea0b0c69ebbedb74ca51a841bbbfdcbae373bf3f6721480c56004606499aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **306.3 MB (306293835 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3776eabf3c439385021689d854ef73db0f76caa310a233166fd13fe69d8cd92c`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 22:42:30 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:42:57 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:00 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.noble_all.deb     && echo "f31d84adf5054c7d60ded0e82c0f776a77ea33af53d08f40b9ad7c94cca55296 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:44:56 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:44:56 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:44:56 GMT
ENV ROS_DISTRO=jazzy
# Sat, 26 Dec 2026 22:44:56 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-core=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:44:56 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:44:56 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:44:56 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 23:00:26 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:28 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 23:00:30 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:01:32 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-base=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c92f7b662a1757fc9fc43c858b6fc90e19119fe6edffb4d77c96cbab9ef7aae`  
		Last Modified: Sat, 26 Dec 2026 22:45:33 GMT  
		Size: 683.5 KB (683474 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9523d3c325c21cf4c471569ace796b025bce30b81e41a0c314523361b55bb2ca`  
		Last Modified: Sat, 26 Dec 2026 22:45:33 GMT  
		Size: 6.7 MB (6705280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9381cf5d3586fe78cfd8fc15916a1f2409e0387672629d1be73931dd2093882c`  
		Last Modified: Sat, 26 Dec 2026 22:45:33 GMT  
		Size: 94.9 KB (94886 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c544f4921f7dd11322feaf99227982494fb795205989da102e60d09e1619fe2c`  
		Last Modified: Sat, 26 Dec 2026 22:45:36 GMT  
		Size: 127.3 MB (127319193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77dce4ea9dd7899e2fe26afd46896d77d4ecc20e9ece8c728c8c4409f1a0fbcb`  
		Last Modified: Sat, 26 Dec 2026 22:45:34 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14b12b060f0bf137862ef9b505cc1dfeb6fcfa019eb44eaea8bdcdf18242a0e4`  
		Last Modified: Sat, 26 Dec 2026 23:02:22 GMT  
		Size: 113.2 MB (113169264 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfb3a47afcfc40f81b058f58bd488391148361341f03519e76accb48ba8c39c5`  
		Last Modified: Sat, 26 Dec 2026 23:02:18 GMT  
		Size: 422.0 KB (421992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a00397eef28e848156a7ae551fbef511f1c5108fa36cb5cf887048d43f0a3a52`  
		Last Modified: Sat, 26 Dec 2026 23:02:18 GMT  
		Size: 2.7 KB (2671 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bec58d4d726683c0a4a8cfc95f0db52df4678fc4ab0e39b57a80428fb3474dd`  
		Last Modified: Sat, 26 Dec 2026 23:02:20 GMT  
		Size: 28.1 MB (28101055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:jazzy` - unknown; unknown

```console
$ docker pull ros@sha256:1a0e57691258be4b55beb26ca2535d4702933fd8430c5691d3ca8da667f8baea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.1 MB (25139754 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61e006f343bf0987fbc639d97dc8e704dd7e2a6ebef01339c85096821b647786`

```dockerfile
```

-	Layers:
	-	`sha256:209c6da998006f28cc40dae996edf26552791287be5d00e6e40ff1507ccd3650`  
		Last Modified: Sat, 26 Dec 2026 23:02:19 GMT  
		Size: 25.1 MB (25123425 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f069a51dd2888de85f825c0c63e25fee15717afc6a1d6d0a65117d5e6a6066cc`  
		Last Modified: Sat, 26 Dec 2026 23:02:18 GMT  
		Size: 16.3 KB (16329 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:jazzy` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:bee8749db010911a3c605b68cefbb9468163b196ea36dede752506f56272b535
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **294.6 MB (294622562 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dcec4c7bb0b556e83a9a0f9e96860d6f98ce557601838551a2e56693a683c472`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 22:43:17 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:45 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:49 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.noble_all.deb     && echo "f31d84adf5054c7d60ded0e82c0f776a77ea33af53d08f40b9ad7c94cca55296 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:39 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:45:39 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:45:39 GMT
ENV ROS_DISTRO=jazzy
# Sat, 26 Dec 2026 22:45:39 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-core=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:39 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:45:39 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:45:39 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 22:59:35 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:59:38 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 22:59:40 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:00:22 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-base=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78c9a5eefb2ec20de2e637347a8bde32f2dd2aef2f57f45d4a93b9afd24db3f2`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 683.6 KB (683590 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aec1fb4c651ba006a9d67943fcde8cfeeca5a2fbf2a8ca9023e78dc06b7df37`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 6.7 MB (6717175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a6fa4a8d8ee6245488f5ff6d779aca22297b900576df00fc070810e1bf75f4e`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 95.0 KB (95002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b345c645cfa9327533e1fc009f604a41aa10e348dd155969806447ce1c19a37c`  
		Last Modified: Sat, 26 Dec 2026 22:46:25 GMT  
		Size: 121.9 MB (121944625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3572ca1b7208170131ec9da3cc99780716d81e2e3f6964c6e910cb17aa42ba5e`  
		Last Modified: Sat, 26 Dec 2026 22:46:23 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43775bb1597b48f55a9cbefbec1df2283e739b905a9baa3c27da64f09694953a`  
		Last Modified: Sat, 26 Dec 2026 23:01:16 GMT  
		Size: 108.6 MB (108571904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ee2bb7d984dadcfb26094eae753543a3aaa32ead741ff96944ced425e29ea46`  
		Last Modified: Sat, 26 Dec 2026 23:01:13 GMT  
		Size: 422.0 KB (421996 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:433ad4efd350b047c8bdd33d76840dd4ce302ea69bd8aed961c36476c4c0eec5`  
		Last Modified: Sat, 26 Dec 2026 23:01:13 GMT  
		Size: 2.6 KB (2648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd56a8733a3d715ca5cb910a7908b9cc9c72bfeb50cb816617a36925f0660077`  
		Last Modified: Sat, 26 Dec 2026 23:01:14 GMT  
		Size: 27.2 MB (27217711 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:jazzy` - unknown; unknown

```console
$ docker pull ros@sha256:f729256a2a14f2b4a79e0a0aa8f7bca55e2df73e39ada067f3f93f393c5e7774
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.2 MB (25160672 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e07eedc59b6daecbd66c381c148ee8c8d214126f5ac08eaa48afa1240673b05`

```dockerfile
```

-	Layers:
	-	`sha256:e46e0d78844f2899bf4107d9617524ebe33b2ff37bdff56d9eaaeefb9a73ec86`  
		Last Modified: Sat, 26 Dec 2026 23:01:14 GMT  
		Size: 25.1 MB (25144206 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:53e9dac7136786560796bc2047d4749be610dea2873befeef4a58d8c0cf20b95`  
		Last Modified: Sat, 26 Dec 2026 23:01:13 GMT  
		Size: 16.5 KB (16466 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:jazzy-perception`

```console
$ docker pull ros@sha256:d72a097c0378dfa35e2baf7f214aa9b7012c0d7c76a99238376ec084d47c2f3d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:jazzy-perception` - linux; amd64

```console
$ docker pull ros@sha256:fd46da565bea82a2e433e502f0fd077a345d6487689eff1fb258e956b9ba0266
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 GB (1091660723 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d620b9a10bdde23cff2ae261299d572084ff3cf935f629570c9135e08d2adcb2`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 22:42:30 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:42:57 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:00 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.noble_all.deb     && echo "f31d84adf5054c7d60ded0e82c0f776a77ea33af53d08f40b9ad7c94cca55296 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:44:56 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:44:56 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:44:56 GMT
ENV ROS_DISTRO=jazzy
# Sat, 26 Dec 2026 22:44:56 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-core=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:44:56 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:44:56 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:44:56 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 23:00:26 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:28 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 23:00:30 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:01:32 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-base=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:34:36 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-perception=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c92f7b662a1757fc9fc43c858b6fc90e19119fe6edffb4d77c96cbab9ef7aae`  
		Last Modified: Sat, 26 Dec 2026 22:45:33 GMT  
		Size: 683.5 KB (683474 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9523d3c325c21cf4c471569ace796b025bce30b81e41a0c314523361b55bb2ca`  
		Last Modified: Sat, 26 Dec 2026 22:45:33 GMT  
		Size: 6.7 MB (6705280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9381cf5d3586fe78cfd8fc15916a1f2409e0387672629d1be73931dd2093882c`  
		Last Modified: Sat, 26 Dec 2026 22:45:33 GMT  
		Size: 94.9 KB (94886 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c544f4921f7dd11322feaf99227982494fb795205989da102e60d09e1619fe2c`  
		Last Modified: Sat, 26 Dec 2026 22:45:36 GMT  
		Size: 127.3 MB (127319193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77dce4ea9dd7899e2fe26afd46896d77d4ecc20e9ece8c728c8c4409f1a0fbcb`  
		Last Modified: Sat, 26 Dec 2026 22:45:34 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14b12b060f0bf137862ef9b505cc1dfeb6fcfa019eb44eaea8bdcdf18242a0e4`  
		Last Modified: Sat, 26 Dec 2026 23:02:22 GMT  
		Size: 113.2 MB (113169264 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfb3a47afcfc40f81b058f58bd488391148361341f03519e76accb48ba8c39c5`  
		Last Modified: Sat, 26 Dec 2026 23:02:18 GMT  
		Size: 422.0 KB (421992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a00397eef28e848156a7ae551fbef511f1c5108fa36cb5cf887048d43f0a3a52`  
		Last Modified: Sat, 26 Dec 2026 23:02:18 GMT  
		Size: 2.7 KB (2671 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bec58d4d726683c0a4a8cfc95f0db52df4678fc4ab0e39b57a80428fb3474dd`  
		Last Modified: Sat, 26 Dec 2026 23:02:20 GMT  
		Size: 28.1 MB (28101055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3402e69fe33d48e9f299bca854c81123ba9fd5affaa562b913641a1466e952d8`  
		Last Modified: Sat, 26 Dec 2026 23:37:56 GMT  
		Size: 785.4 MB (785366888 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:jazzy-perception` - unknown; unknown

```console
$ docker pull ros@sha256:46bfa057095ac3dcccdc7c998190983489c1484b06179ff795d8cb6f54d0ad1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.8 MB (61786560 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8fcda574968d59776311f353a94c6895d5ce636ae627f14bb186df6f45483f61`

```dockerfile
```

-	Layers:
	-	`sha256:3a714c796214c204e8149f9fc1440d0dbbdefc5097c3d48539798cbb1d1f5f6c`  
		Last Modified: Sat, 26 Dec 2026 23:37:45 GMT  
		Size: 61.8 MB (61777221 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6558fca3ed14bd5d5341f50b4bf965380a4c7d0648185e9f4cea3764e1b03ffc`  
		Last Modified: Sat, 26 Dec 2026 23:37:43 GMT  
		Size: 9.3 KB (9339 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:jazzy-perception` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:5f04573367dd2afbb99f00af6b40655b3e46800d40262e0ad22a2ab95fad52a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **994.2 MB (994156943 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:23eb71e3b50c63bba0965d47b8b8367cd9b888e9cc524168254da5a1d59f62ee`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 22:43:17 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:45 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:49 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.noble_all.deb     && echo "f31d84adf5054c7d60ded0e82c0f776a77ea33af53d08f40b9ad7c94cca55296 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:39 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:45:39 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:45:39 GMT
ENV ROS_DISTRO=jazzy
# Sat, 26 Dec 2026 22:45:39 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-core=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:39 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:45:39 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:45:39 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 22:59:35 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:59:38 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 22:59:40 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:00:22 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-base=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:44 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-perception=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78c9a5eefb2ec20de2e637347a8bde32f2dd2aef2f57f45d4a93b9afd24db3f2`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 683.6 KB (683590 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aec1fb4c651ba006a9d67943fcde8cfeeca5a2fbf2a8ca9023e78dc06b7df37`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 6.7 MB (6717175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a6fa4a8d8ee6245488f5ff6d779aca22297b900576df00fc070810e1bf75f4e`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 95.0 KB (95002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b345c645cfa9327533e1fc009f604a41aa10e348dd155969806447ce1c19a37c`  
		Last Modified: Sat, 26 Dec 2026 22:46:25 GMT  
		Size: 121.9 MB (121944625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3572ca1b7208170131ec9da3cc99780716d81e2e3f6964c6e910cb17aa42ba5e`  
		Last Modified: Sat, 26 Dec 2026 22:46:23 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43775bb1597b48f55a9cbefbec1df2283e739b905a9baa3c27da64f09694953a`  
		Last Modified: Sat, 26 Dec 2026 23:01:16 GMT  
		Size: 108.6 MB (108571904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ee2bb7d984dadcfb26094eae753543a3aaa32ead741ff96944ced425e29ea46`  
		Last Modified: Sat, 26 Dec 2026 23:01:13 GMT  
		Size: 422.0 KB (421996 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:433ad4efd350b047c8bdd33d76840dd4ce302ea69bd8aed961c36476c4c0eec5`  
		Last Modified: Sat, 26 Dec 2026 23:01:13 GMT  
		Size: 2.6 KB (2648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd56a8733a3d715ca5cb910a7908b9cc9c72bfeb50cb816617a36925f0660077`  
		Last Modified: Sat, 26 Dec 2026 23:01:14 GMT  
		Size: 27.2 MB (27217711 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5c2b6ec6dd11ea9f06511c9612d31507ebed29f70a0a4250486ba27f03f74a4`  
		Last Modified: Sat, 26 Dec 2026 23:26:03 GMT  
		Size: 699.5 MB (699534381 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:jazzy-perception` - unknown; unknown

```console
$ docker pull ros@sha256:69355eb621126cfcba12f27017b04d9c13cd54b139360eb31782c29c8a720d9a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.7 MB (61717119 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b14801870708e2802b204ef4e0326229e7dd37b118e4c947eccae93640f93294`

```dockerfile
```

-	Layers:
	-	`sha256:afe34fcde8f7456134b91ad7b80d8e2bbf4da5bc60e8682cc60a3daf5c2600b9`  
		Last Modified: Sat, 26 Dec 2026 23:25:52 GMT  
		Size: 61.7 MB (61707700 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4704b53d4a42311c345ce8d040d8f67f68884380107eb444d45aa2bbb8e32817`  
		Last Modified: Sat, 26 Dec 2026 23:25:49 GMT  
		Size: 9.4 KB (9419 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:jazzy-perception-noble`

```console
$ docker pull ros@sha256:d72a097c0378dfa35e2baf7f214aa9b7012c0d7c76a99238376ec084d47c2f3d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:jazzy-perception-noble` - linux; amd64

```console
$ docker pull ros@sha256:fd46da565bea82a2e433e502f0fd077a345d6487689eff1fb258e956b9ba0266
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 GB (1091660723 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d620b9a10bdde23cff2ae261299d572084ff3cf935f629570c9135e08d2adcb2`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 22:42:30 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:42:57 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:00 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.noble_all.deb     && echo "f31d84adf5054c7d60ded0e82c0f776a77ea33af53d08f40b9ad7c94cca55296 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:44:56 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:44:56 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:44:56 GMT
ENV ROS_DISTRO=jazzy
# Sat, 26 Dec 2026 22:44:56 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-core=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:44:56 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:44:56 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:44:56 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 23:00:26 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:28 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 23:00:30 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:01:32 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-base=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:34:36 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-perception=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c92f7b662a1757fc9fc43c858b6fc90e19119fe6edffb4d77c96cbab9ef7aae`  
		Last Modified: Sat, 26 Dec 2026 22:45:33 GMT  
		Size: 683.5 KB (683474 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9523d3c325c21cf4c471569ace796b025bce30b81e41a0c314523361b55bb2ca`  
		Last Modified: Sat, 26 Dec 2026 22:45:33 GMT  
		Size: 6.7 MB (6705280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9381cf5d3586fe78cfd8fc15916a1f2409e0387672629d1be73931dd2093882c`  
		Last Modified: Sat, 26 Dec 2026 22:45:33 GMT  
		Size: 94.9 KB (94886 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c544f4921f7dd11322feaf99227982494fb795205989da102e60d09e1619fe2c`  
		Last Modified: Sat, 26 Dec 2026 22:45:36 GMT  
		Size: 127.3 MB (127319193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77dce4ea9dd7899e2fe26afd46896d77d4ecc20e9ece8c728c8c4409f1a0fbcb`  
		Last Modified: Sat, 26 Dec 2026 22:45:34 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14b12b060f0bf137862ef9b505cc1dfeb6fcfa019eb44eaea8bdcdf18242a0e4`  
		Last Modified: Sat, 26 Dec 2026 23:02:22 GMT  
		Size: 113.2 MB (113169264 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfb3a47afcfc40f81b058f58bd488391148361341f03519e76accb48ba8c39c5`  
		Last Modified: Sat, 26 Dec 2026 23:02:18 GMT  
		Size: 422.0 KB (421992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a00397eef28e848156a7ae551fbef511f1c5108fa36cb5cf887048d43f0a3a52`  
		Last Modified: Sat, 26 Dec 2026 23:02:18 GMT  
		Size: 2.7 KB (2671 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bec58d4d726683c0a4a8cfc95f0db52df4678fc4ab0e39b57a80428fb3474dd`  
		Last Modified: Sat, 26 Dec 2026 23:02:20 GMT  
		Size: 28.1 MB (28101055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3402e69fe33d48e9f299bca854c81123ba9fd5affaa562b913641a1466e952d8`  
		Last Modified: Sat, 26 Dec 2026 23:37:56 GMT  
		Size: 785.4 MB (785366888 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:jazzy-perception-noble` - unknown; unknown

```console
$ docker pull ros@sha256:46bfa057095ac3dcccdc7c998190983489c1484b06179ff795d8cb6f54d0ad1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.8 MB (61786560 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8fcda574968d59776311f353a94c6895d5ce636ae627f14bb186df6f45483f61`

```dockerfile
```

-	Layers:
	-	`sha256:3a714c796214c204e8149f9fc1440d0dbbdefc5097c3d48539798cbb1d1f5f6c`  
		Last Modified: Sat, 26 Dec 2026 23:37:45 GMT  
		Size: 61.8 MB (61777221 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6558fca3ed14bd5d5341f50b4bf965380a4c7d0648185e9f4cea3764e1b03ffc`  
		Last Modified: Sat, 26 Dec 2026 23:37:43 GMT  
		Size: 9.3 KB (9339 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:jazzy-perception-noble` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:5f04573367dd2afbb99f00af6b40655b3e46800d40262e0ad22a2ab95fad52a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **994.2 MB (994156943 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:23eb71e3b50c63bba0965d47b8b8367cd9b888e9cc524168254da5a1d59f62ee`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 22:43:17 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:45 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:49 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.noble_all.deb     && echo "f31d84adf5054c7d60ded0e82c0f776a77ea33af53d08f40b9ad7c94cca55296 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:39 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:45:39 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:45:39 GMT
ENV ROS_DISTRO=jazzy
# Sat, 26 Dec 2026 22:45:39 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-core=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:39 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:45:39 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:45:39 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 22:59:35 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:59:38 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 22:59:40 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:00:22 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-base=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:22:44 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-perception=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78c9a5eefb2ec20de2e637347a8bde32f2dd2aef2f57f45d4a93b9afd24db3f2`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 683.6 KB (683590 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aec1fb4c651ba006a9d67943fcde8cfeeca5a2fbf2a8ca9023e78dc06b7df37`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 6.7 MB (6717175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a6fa4a8d8ee6245488f5ff6d779aca22297b900576df00fc070810e1bf75f4e`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 95.0 KB (95002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b345c645cfa9327533e1fc009f604a41aa10e348dd155969806447ce1c19a37c`  
		Last Modified: Sat, 26 Dec 2026 22:46:25 GMT  
		Size: 121.9 MB (121944625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3572ca1b7208170131ec9da3cc99780716d81e2e3f6964c6e910cb17aa42ba5e`  
		Last Modified: Sat, 26 Dec 2026 22:46:23 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43775bb1597b48f55a9cbefbec1df2283e739b905a9baa3c27da64f09694953a`  
		Last Modified: Sat, 26 Dec 2026 23:01:16 GMT  
		Size: 108.6 MB (108571904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ee2bb7d984dadcfb26094eae753543a3aaa32ead741ff96944ced425e29ea46`  
		Last Modified: Sat, 26 Dec 2026 23:01:13 GMT  
		Size: 422.0 KB (421996 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:433ad4efd350b047c8bdd33d76840dd4ce302ea69bd8aed961c36476c4c0eec5`  
		Last Modified: Sat, 26 Dec 2026 23:01:13 GMT  
		Size: 2.6 KB (2648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd56a8733a3d715ca5cb910a7908b9cc9c72bfeb50cb816617a36925f0660077`  
		Last Modified: Sat, 26 Dec 2026 23:01:14 GMT  
		Size: 27.2 MB (27217711 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5c2b6ec6dd11ea9f06511c9612d31507ebed29f70a0a4250486ba27f03f74a4`  
		Last Modified: Sat, 26 Dec 2026 23:26:03 GMT  
		Size: 699.5 MB (699534381 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:jazzy-perception-noble` - unknown; unknown

```console
$ docker pull ros@sha256:69355eb621126cfcba12f27017b04d9c13cd54b139360eb31782c29c8a720d9a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.7 MB (61717119 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b14801870708e2802b204ef4e0326229e7dd37b118e4c947eccae93640f93294`

```dockerfile
```

-	Layers:
	-	`sha256:afe34fcde8f7456134b91ad7b80d8e2bbf4da5bc60e8682cc60a3daf5c2600b9`  
		Last Modified: Sat, 26 Dec 2026 23:25:52 GMT  
		Size: 61.7 MB (61707700 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4704b53d4a42311c345ce8d040d8f67f68884380107eb444d45aa2bbb8e32817`  
		Last Modified: Sat, 26 Dec 2026 23:25:49 GMT  
		Size: 9.4 KB (9419 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:jazzy-ros-base`

```console
$ docker pull ros@sha256:87607f86c5b50042f4f0c966554e0e0b8ebf31b95834b7fd37855a81995be363
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:jazzy-ros-base` - linux; amd64

```console
$ docker pull ros@sha256:5d9ea0b0c69ebbedb74ca51a841bbbfdcbae373bf3f6721480c56004606499aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **306.3 MB (306293835 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3776eabf3c439385021689d854ef73db0f76caa310a233166fd13fe69d8cd92c`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 22:42:30 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:42:57 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:00 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.noble_all.deb     && echo "f31d84adf5054c7d60ded0e82c0f776a77ea33af53d08f40b9ad7c94cca55296 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:44:56 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:44:56 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:44:56 GMT
ENV ROS_DISTRO=jazzy
# Sat, 26 Dec 2026 22:44:56 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-core=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:44:56 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:44:56 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:44:56 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 23:00:26 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:28 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 23:00:30 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:01:32 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-base=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c92f7b662a1757fc9fc43c858b6fc90e19119fe6edffb4d77c96cbab9ef7aae`  
		Last Modified: Sat, 26 Dec 2026 22:45:33 GMT  
		Size: 683.5 KB (683474 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9523d3c325c21cf4c471569ace796b025bce30b81e41a0c314523361b55bb2ca`  
		Last Modified: Sat, 26 Dec 2026 22:45:33 GMT  
		Size: 6.7 MB (6705280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9381cf5d3586fe78cfd8fc15916a1f2409e0387672629d1be73931dd2093882c`  
		Last Modified: Sat, 26 Dec 2026 22:45:33 GMT  
		Size: 94.9 KB (94886 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c544f4921f7dd11322feaf99227982494fb795205989da102e60d09e1619fe2c`  
		Last Modified: Sat, 26 Dec 2026 22:45:36 GMT  
		Size: 127.3 MB (127319193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77dce4ea9dd7899e2fe26afd46896d77d4ecc20e9ece8c728c8c4409f1a0fbcb`  
		Last Modified: Sat, 26 Dec 2026 22:45:34 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14b12b060f0bf137862ef9b505cc1dfeb6fcfa019eb44eaea8bdcdf18242a0e4`  
		Last Modified: Sat, 26 Dec 2026 23:02:22 GMT  
		Size: 113.2 MB (113169264 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfb3a47afcfc40f81b058f58bd488391148361341f03519e76accb48ba8c39c5`  
		Last Modified: Sat, 26 Dec 2026 23:02:18 GMT  
		Size: 422.0 KB (421992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a00397eef28e848156a7ae551fbef511f1c5108fa36cb5cf887048d43f0a3a52`  
		Last Modified: Sat, 26 Dec 2026 23:02:18 GMT  
		Size: 2.7 KB (2671 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bec58d4d726683c0a4a8cfc95f0db52df4678fc4ab0e39b57a80428fb3474dd`  
		Last Modified: Sat, 26 Dec 2026 23:02:20 GMT  
		Size: 28.1 MB (28101055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:jazzy-ros-base` - unknown; unknown

```console
$ docker pull ros@sha256:1a0e57691258be4b55beb26ca2535d4702933fd8430c5691d3ca8da667f8baea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.1 MB (25139754 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61e006f343bf0987fbc639d97dc8e704dd7e2a6ebef01339c85096821b647786`

```dockerfile
```

-	Layers:
	-	`sha256:209c6da998006f28cc40dae996edf26552791287be5d00e6e40ff1507ccd3650`  
		Last Modified: Sat, 26 Dec 2026 23:02:19 GMT  
		Size: 25.1 MB (25123425 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f069a51dd2888de85f825c0c63e25fee15717afc6a1d6d0a65117d5e6a6066cc`  
		Last Modified: Sat, 26 Dec 2026 23:02:18 GMT  
		Size: 16.3 KB (16329 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:jazzy-ros-base` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:bee8749db010911a3c605b68cefbb9468163b196ea36dede752506f56272b535
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **294.6 MB (294622562 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dcec4c7bb0b556e83a9a0f9e96860d6f98ce557601838551a2e56693a683c472`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 22:43:17 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:45 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:49 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.noble_all.deb     && echo "f31d84adf5054c7d60ded0e82c0f776a77ea33af53d08f40b9ad7c94cca55296 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:39 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:45:39 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:45:39 GMT
ENV ROS_DISTRO=jazzy
# Sat, 26 Dec 2026 22:45:39 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-core=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:39 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:45:39 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:45:39 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 22:59:35 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:59:38 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 22:59:40 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:00:22 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-base=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78c9a5eefb2ec20de2e637347a8bde32f2dd2aef2f57f45d4a93b9afd24db3f2`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 683.6 KB (683590 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aec1fb4c651ba006a9d67943fcde8cfeeca5a2fbf2a8ca9023e78dc06b7df37`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 6.7 MB (6717175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a6fa4a8d8ee6245488f5ff6d779aca22297b900576df00fc070810e1bf75f4e`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 95.0 KB (95002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b345c645cfa9327533e1fc009f604a41aa10e348dd155969806447ce1c19a37c`  
		Last Modified: Sat, 26 Dec 2026 22:46:25 GMT  
		Size: 121.9 MB (121944625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3572ca1b7208170131ec9da3cc99780716d81e2e3f6964c6e910cb17aa42ba5e`  
		Last Modified: Sat, 26 Dec 2026 22:46:23 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43775bb1597b48f55a9cbefbec1df2283e739b905a9baa3c27da64f09694953a`  
		Last Modified: Sat, 26 Dec 2026 23:01:16 GMT  
		Size: 108.6 MB (108571904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ee2bb7d984dadcfb26094eae753543a3aaa32ead741ff96944ced425e29ea46`  
		Last Modified: Sat, 26 Dec 2026 23:01:13 GMT  
		Size: 422.0 KB (421996 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:433ad4efd350b047c8bdd33d76840dd4ce302ea69bd8aed961c36476c4c0eec5`  
		Last Modified: Sat, 26 Dec 2026 23:01:13 GMT  
		Size: 2.6 KB (2648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd56a8733a3d715ca5cb910a7908b9cc9c72bfeb50cb816617a36925f0660077`  
		Last Modified: Sat, 26 Dec 2026 23:01:14 GMT  
		Size: 27.2 MB (27217711 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:jazzy-ros-base` - unknown; unknown

```console
$ docker pull ros@sha256:f729256a2a14f2b4a79e0a0aa8f7bca55e2df73e39ada067f3f93f393c5e7774
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.2 MB (25160672 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e07eedc59b6daecbd66c381c148ee8c8d214126f5ac08eaa48afa1240673b05`

```dockerfile
```

-	Layers:
	-	`sha256:e46e0d78844f2899bf4107d9617524ebe33b2ff37bdff56d9eaaeefb9a73ec86`  
		Last Modified: Sat, 26 Dec 2026 23:01:14 GMT  
		Size: 25.1 MB (25144206 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:53e9dac7136786560796bc2047d4749be610dea2873befeef4a58d8c0cf20b95`  
		Last Modified: Sat, 26 Dec 2026 23:01:13 GMT  
		Size: 16.5 KB (16466 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:jazzy-ros-base-noble`

```console
$ docker pull ros@sha256:87607f86c5b50042f4f0c966554e0e0b8ebf31b95834b7fd37855a81995be363
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:jazzy-ros-base-noble` - linux; amd64

```console
$ docker pull ros@sha256:5d9ea0b0c69ebbedb74ca51a841bbbfdcbae373bf3f6721480c56004606499aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **306.3 MB (306293835 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3776eabf3c439385021689d854ef73db0f76caa310a233166fd13fe69d8cd92c`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 22:42:30 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:42:57 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:00 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.noble_all.deb     && echo "f31d84adf5054c7d60ded0e82c0f776a77ea33af53d08f40b9ad7c94cca55296 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:44:56 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:44:56 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:44:56 GMT
ENV ROS_DISTRO=jazzy
# Sat, 26 Dec 2026 22:44:56 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-core=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:44:56 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:44:56 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:44:56 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 23:00:26 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:00:28 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 23:00:30 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:01:32 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-base=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c92f7b662a1757fc9fc43c858b6fc90e19119fe6edffb4d77c96cbab9ef7aae`  
		Last Modified: Sat, 26 Dec 2026 22:45:33 GMT  
		Size: 683.5 KB (683474 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9523d3c325c21cf4c471569ace796b025bce30b81e41a0c314523361b55bb2ca`  
		Last Modified: Sat, 26 Dec 2026 22:45:33 GMT  
		Size: 6.7 MB (6705280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9381cf5d3586fe78cfd8fc15916a1f2409e0387672629d1be73931dd2093882c`  
		Last Modified: Sat, 26 Dec 2026 22:45:33 GMT  
		Size: 94.9 KB (94886 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c544f4921f7dd11322feaf99227982494fb795205989da102e60d09e1619fe2c`  
		Last Modified: Sat, 26 Dec 2026 22:45:36 GMT  
		Size: 127.3 MB (127319193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77dce4ea9dd7899e2fe26afd46896d77d4ecc20e9ece8c728c8c4409f1a0fbcb`  
		Last Modified: Sat, 26 Dec 2026 22:45:34 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14b12b060f0bf137862ef9b505cc1dfeb6fcfa019eb44eaea8bdcdf18242a0e4`  
		Last Modified: Sat, 26 Dec 2026 23:02:22 GMT  
		Size: 113.2 MB (113169264 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfb3a47afcfc40f81b058f58bd488391148361341f03519e76accb48ba8c39c5`  
		Last Modified: Sat, 26 Dec 2026 23:02:18 GMT  
		Size: 422.0 KB (421992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a00397eef28e848156a7ae551fbef511f1c5108fa36cb5cf887048d43f0a3a52`  
		Last Modified: Sat, 26 Dec 2026 23:02:18 GMT  
		Size: 2.7 KB (2671 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bec58d4d726683c0a4a8cfc95f0db52df4678fc4ab0e39b57a80428fb3474dd`  
		Last Modified: Sat, 26 Dec 2026 23:02:20 GMT  
		Size: 28.1 MB (28101055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:jazzy-ros-base-noble` - unknown; unknown

```console
$ docker pull ros@sha256:1a0e57691258be4b55beb26ca2535d4702933fd8430c5691d3ca8da667f8baea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.1 MB (25139754 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61e006f343bf0987fbc639d97dc8e704dd7e2a6ebef01339c85096821b647786`

```dockerfile
```

-	Layers:
	-	`sha256:209c6da998006f28cc40dae996edf26552791287be5d00e6e40ff1507ccd3650`  
		Last Modified: Sat, 26 Dec 2026 23:02:19 GMT  
		Size: 25.1 MB (25123425 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f069a51dd2888de85f825c0c63e25fee15717afc6a1d6d0a65117d5e6a6066cc`  
		Last Modified: Sat, 26 Dec 2026 23:02:18 GMT  
		Size: 16.3 KB (16329 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:jazzy-ros-base-noble` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:bee8749db010911a3c605b68cefbb9468163b196ea36dede752506f56272b535
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **294.6 MB (294622562 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dcec4c7bb0b556e83a9a0f9e96860d6f98ce557601838551a2e56693a683c472`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 22:43:17 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:45 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:49 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.noble_all.deb     && echo "f31d84adf5054c7d60ded0e82c0f776a77ea33af53d08f40b9ad7c94cca55296 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:39 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:45:39 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:45:39 GMT
ENV ROS_DISTRO=jazzy
# Sat, 26 Dec 2026 22:45:39 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-core=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:39 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:45:39 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:45:39 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 22:59:35 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:59:38 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 22:59:40 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:00:22 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-base=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78c9a5eefb2ec20de2e637347a8bde32f2dd2aef2f57f45d4a93b9afd24db3f2`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 683.6 KB (683590 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aec1fb4c651ba006a9d67943fcde8cfeeca5a2fbf2a8ca9023e78dc06b7df37`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 6.7 MB (6717175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a6fa4a8d8ee6245488f5ff6d779aca22297b900576df00fc070810e1bf75f4e`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 95.0 KB (95002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b345c645cfa9327533e1fc009f604a41aa10e348dd155969806447ce1c19a37c`  
		Last Modified: Sat, 26 Dec 2026 22:46:25 GMT  
		Size: 121.9 MB (121944625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3572ca1b7208170131ec9da3cc99780716d81e2e3f6964c6e910cb17aa42ba5e`  
		Last Modified: Sat, 26 Dec 2026 22:46:23 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43775bb1597b48f55a9cbefbec1df2283e739b905a9baa3c27da64f09694953a`  
		Last Modified: Sat, 26 Dec 2026 23:01:16 GMT  
		Size: 108.6 MB (108571904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ee2bb7d984dadcfb26094eae753543a3aaa32ead741ff96944ced425e29ea46`  
		Last Modified: Sat, 26 Dec 2026 23:01:13 GMT  
		Size: 422.0 KB (421996 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:433ad4efd350b047c8bdd33d76840dd4ce302ea69bd8aed961c36476c4c0eec5`  
		Last Modified: Sat, 26 Dec 2026 23:01:13 GMT  
		Size: 2.6 KB (2648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd56a8733a3d715ca5cb910a7908b9cc9c72bfeb50cb816617a36925f0660077`  
		Last Modified: Sat, 26 Dec 2026 23:01:14 GMT  
		Size: 27.2 MB (27217711 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:jazzy-ros-base-noble` - unknown; unknown

```console
$ docker pull ros@sha256:f729256a2a14f2b4a79e0a0aa8f7bca55e2df73e39ada067f3f93f393c5e7774
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.2 MB (25160672 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e07eedc59b6daecbd66c381c148ee8c8d214126f5ac08eaa48afa1240673b05`

```dockerfile
```

-	Layers:
	-	`sha256:e46e0d78844f2899bf4107d9617524ebe33b2ff37bdff56d9eaaeefb9a73ec86`  
		Last Modified: Sat, 26 Dec 2026 23:01:14 GMT  
		Size: 25.1 MB (25144206 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:53e9dac7136786560796bc2047d4749be610dea2873befeef4a58d8c0cf20b95`  
		Last Modified: Sat, 26 Dec 2026 23:01:13 GMT  
		Size: 16.5 KB (16466 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:jazzy-ros-core`

```console
$ docker pull ros@sha256:885b17f20c86b1217a9d4f4caee65069828fa0141d8d64e1bb3b85fa8af61765
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:jazzy-ros-core` - linux; amd64

```console
$ docker pull ros@sha256:d58cfa54fb3f16e99a622685588c420cb43dcdbbdcb2a6eb73116903bcc42780
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **164.6 MB (164598853 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:847f32cbd9995ed6fba14669d773668a4fea2f2d7bc8204eff40e7e0bee7d295`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 22:42:30 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:42:57 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:00 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.noble_all.deb     && echo "f31d84adf5054c7d60ded0e82c0f776a77ea33af53d08f40b9ad7c94cca55296 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:44:56 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:44:56 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:44:56 GMT
ENV ROS_DISTRO=jazzy
# Sat, 26 Dec 2026 22:44:56 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-core=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:44:56 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:44:56 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:44:56 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c92f7b662a1757fc9fc43c858b6fc90e19119fe6edffb4d77c96cbab9ef7aae`  
		Last Modified: Sat, 26 Dec 2026 22:45:33 GMT  
		Size: 683.5 KB (683474 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9523d3c325c21cf4c471569ace796b025bce30b81e41a0c314523361b55bb2ca`  
		Last Modified: Sat, 26 Dec 2026 22:45:33 GMT  
		Size: 6.7 MB (6705280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9381cf5d3586fe78cfd8fc15916a1f2409e0387672629d1be73931dd2093882c`  
		Last Modified: Sat, 26 Dec 2026 22:45:33 GMT  
		Size: 94.9 KB (94886 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c544f4921f7dd11322feaf99227982494fb795205989da102e60d09e1619fe2c`  
		Last Modified: Sat, 26 Dec 2026 22:45:36 GMT  
		Size: 127.3 MB (127319193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77dce4ea9dd7899e2fe26afd46896d77d4ecc20e9ece8c728c8c4409f1a0fbcb`  
		Last Modified: Sat, 26 Dec 2026 22:45:34 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:jazzy-ros-core` - unknown; unknown

```console
$ docker pull ros@sha256:4f542bfb67a7a32b501c88e2c020ae2f4d7441e605b2caa3d2fb338c91f4b582
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.7 MB (18731920 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:948c07fbda92a87de2f3f928ae7d92e27fc96c93ec70ed0adf43e73e6b35321b`

```dockerfile
```

-	Layers:
	-	`sha256:4230d063bcebe173120954e8cfe2603f7db15db02f91c0bb0fa5864d5072bda3`  
		Last Modified: Sat, 26 Dec 2026 22:45:34 GMT  
		Size: 18.7 MB (18717312 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9839d8d58eaf56546d981a8a18b381441593c9388a5d190341462afe8856c963`  
		Last Modified: Sat, 26 Dec 2026 22:45:33 GMT  
		Size: 14.6 KB (14608 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:jazzy-ros-core` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:b14c9c34eafcf548ea380a6cc65409184365b9e29207b69c6c052a1ed3f2ecce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.4 MB (158408303 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5f6b7896c7b7405eaa003d77d8a86f72ab229bbe0e2b0b63e07b41280f6c326`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 22:43:17 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:45 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:49 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.noble_all.deb     && echo "f31d84adf5054c7d60ded0e82c0f776a77ea33af53d08f40b9ad7c94cca55296 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:39 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:45:39 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:45:39 GMT
ENV ROS_DISTRO=jazzy
# Sat, 26 Dec 2026 22:45:39 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-core=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:39 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:45:39 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:45:39 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78c9a5eefb2ec20de2e637347a8bde32f2dd2aef2f57f45d4a93b9afd24db3f2`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 683.6 KB (683590 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aec1fb4c651ba006a9d67943fcde8cfeeca5a2fbf2a8ca9023e78dc06b7df37`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 6.7 MB (6717175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a6fa4a8d8ee6245488f5ff6d779aca22297b900576df00fc070810e1bf75f4e`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 95.0 KB (95002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b345c645cfa9327533e1fc009f604a41aa10e348dd155969806447ce1c19a37c`  
		Last Modified: Sat, 26 Dec 2026 22:46:25 GMT  
		Size: 121.9 MB (121944625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3572ca1b7208170131ec9da3cc99780716d81e2e3f6964c6e910cb17aa42ba5e`  
		Last Modified: Sat, 26 Dec 2026 22:46:23 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:jazzy-ros-core` - unknown; unknown

```console
$ docker pull ros@sha256:863e4ba21c82418b4dbef063e31b53eb9998c208d8503f1c11c530c7eadfa21b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.7 MB (18706051 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3537b6d6d33df9c0bc338ea2f25bef7753a43df1e87a79e91d0be8aa1b56667`

```dockerfile
```

-	Layers:
	-	`sha256:d7e1e19c212cdd44d88240075f1ab7ee1c1d7e517d5994dd2fed61b3904db49f`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 18.7 MB (18691318 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:12274a9f8085e3282adaf5fafe1ba10d9cbf0645546f43ed1f518b4b1c66abcb`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 14.7 KB (14733 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:jazzy-ros-core-noble`

```console
$ docker pull ros@sha256:885b17f20c86b1217a9d4f4caee65069828fa0141d8d64e1bb3b85fa8af61765
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:jazzy-ros-core-noble` - linux; amd64

```console
$ docker pull ros@sha256:d58cfa54fb3f16e99a622685588c420cb43dcdbbdcb2a6eb73116903bcc42780
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **164.6 MB (164598853 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:847f32cbd9995ed6fba14669d773668a4fea2f2d7bc8204eff40e7e0bee7d295`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 22:42:30 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:42:57 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:00 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.noble_all.deb     && echo "f31d84adf5054c7d60ded0e82c0f776a77ea33af53d08f40b9ad7c94cca55296 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:44:56 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:44:56 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:44:56 GMT
ENV ROS_DISTRO=jazzy
# Sat, 26 Dec 2026 22:44:56 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-core=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:44:56 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:44:56 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:44:56 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c92f7b662a1757fc9fc43c858b6fc90e19119fe6edffb4d77c96cbab9ef7aae`  
		Last Modified: Sat, 26 Dec 2026 22:45:33 GMT  
		Size: 683.5 KB (683474 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9523d3c325c21cf4c471569ace796b025bce30b81e41a0c314523361b55bb2ca`  
		Last Modified: Sat, 26 Dec 2026 22:45:33 GMT  
		Size: 6.7 MB (6705280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9381cf5d3586fe78cfd8fc15916a1f2409e0387672629d1be73931dd2093882c`  
		Last Modified: Sat, 26 Dec 2026 22:45:33 GMT  
		Size: 94.9 KB (94886 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c544f4921f7dd11322feaf99227982494fb795205989da102e60d09e1619fe2c`  
		Last Modified: Sat, 26 Dec 2026 22:45:36 GMT  
		Size: 127.3 MB (127319193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77dce4ea9dd7899e2fe26afd46896d77d4ecc20e9ece8c728c8c4409f1a0fbcb`  
		Last Modified: Sat, 26 Dec 2026 22:45:34 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:jazzy-ros-core-noble` - unknown; unknown

```console
$ docker pull ros@sha256:4f542bfb67a7a32b501c88e2c020ae2f4d7441e605b2caa3d2fb338c91f4b582
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.7 MB (18731920 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:948c07fbda92a87de2f3f928ae7d92e27fc96c93ec70ed0adf43e73e6b35321b`

```dockerfile
```

-	Layers:
	-	`sha256:4230d063bcebe173120954e8cfe2603f7db15db02f91c0bb0fa5864d5072bda3`  
		Last Modified: Sat, 26 Dec 2026 22:45:34 GMT  
		Size: 18.7 MB (18717312 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9839d8d58eaf56546d981a8a18b381441593c9388a5d190341462afe8856c963`  
		Last Modified: Sat, 26 Dec 2026 22:45:33 GMT  
		Size: 14.6 KB (14608 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:jazzy-ros-core-noble` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:b14c9c34eafcf548ea380a6cc65409184365b9e29207b69c6c052a1ed3f2ecce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.4 MB (158408303 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5f6b7896c7b7405eaa003d77d8a86f72ab229bbe0e2b0b63e07b41280f6c326`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 22:43:17 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:45 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:49 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.noble_all.deb     && echo "f31d84adf5054c7d60ded0e82c0f776a77ea33af53d08f40b9ad7c94cca55296 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:39 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:45:39 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:45:39 GMT
ENV ROS_DISTRO=jazzy
# Sat, 26 Dec 2026 22:45:39 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-core=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:39 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:45:39 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:45:39 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78c9a5eefb2ec20de2e637347a8bde32f2dd2aef2f57f45d4a93b9afd24db3f2`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 683.6 KB (683590 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aec1fb4c651ba006a9d67943fcde8cfeeca5a2fbf2a8ca9023e78dc06b7df37`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 6.7 MB (6717175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a6fa4a8d8ee6245488f5ff6d779aca22297b900576df00fc070810e1bf75f4e`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 95.0 KB (95002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b345c645cfa9327533e1fc009f604a41aa10e348dd155969806447ce1c19a37c`  
		Last Modified: Sat, 26 Dec 2026 22:46:25 GMT  
		Size: 121.9 MB (121944625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3572ca1b7208170131ec9da3cc99780716d81e2e3f6964c6e910cb17aa42ba5e`  
		Last Modified: Sat, 26 Dec 2026 22:46:23 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:jazzy-ros-core-noble` - unknown; unknown

```console
$ docker pull ros@sha256:863e4ba21c82418b4dbef063e31b53eb9998c208d8503f1c11c530c7eadfa21b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.7 MB (18706051 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3537b6d6d33df9c0bc338ea2f25bef7753a43df1e87a79e91d0be8aa1b56667`

```dockerfile
```

-	Layers:
	-	`sha256:d7e1e19c212cdd44d88240075f1ab7ee1c1d7e517d5994dd2fed61b3904db49f`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 18.7 MB (18691318 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:12274a9f8085e3282adaf5fafe1ba10d9cbf0645546f43ed1f518b4b1c66abcb`  
		Last Modified: Sat, 26 Dec 2026 22:46:22 GMT  
		Size: 14.7 KB (14733 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:kilted`

```console
$ docker pull ros@sha256:a92a7e36a48b6df1c0c6efdc1bd3d32387a86e18192200840f5c0e60a912b5b1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:kilted` - linux; amd64

```console
$ docker pull ros@sha256:3c4eb8820f36f1100ae3a7d10b5d81151907fede70a93a55bb1caa251260f305
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **297.7 MB (297696652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:402e36ca60448f013edfb192dc4f3216752f3ed0cff33bccf92c919bd8a1a7ba`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:54:29 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:54:35 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:54:39 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.noble_all.deb     && echo "0804d9b13db770eb87019be414cd78378835228ad5fa801fc88758596dd8f7e5 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:55:43 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 02:55:43 GMT
ENV LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 02:55:43 GMT
ENV ROS_DISTRO=kilted
# Wed, 16 Dec 2026 02:55:43 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-core=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:55:43 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:55:43 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 16 Dec 2026 02:55:43 GMT
CMD ["bash"]
# Wed, 16 Dec 2026 03:46:01 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:46:04 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 16 Dec 2026 03:46:05 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 16 Dec 2026 03:47:05 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-base=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37b5a34b3536abdec1777a8ea5fb9f1aa81983f5c254fa81232c19f290e56049`  
		Last Modified: Wed, 16 Dec 2026 02:56:18 GMT  
		Size: 683.4 KB (683439 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ba5dca1c6ec74c43019eb3b9f234fffac15657dad54842d046af050a09daa8e`  
		Last Modified: Wed, 16 Dec 2026 02:56:19 GMT  
		Size: 6.7 MB (6704004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b142619aedf9c59ab1306e6f717fc09890dd961ae25d77addbb9717817df4873`  
		Last Modified: Wed, 16 Dec 2026 02:56:18 GMT  
		Size: 94.8 KB (94759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:514da194ff5bbc7716f9ff2a60cf29855387d6168ea8125f1b8ef7d83289a850`  
		Last Modified: Wed, 16 Dec 2026 02:56:21 GMT  
		Size: 121.4 MB (121389540 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d70bc12454c4cc8e420ca68e890a0e6a60f9940bf2ddc38bd32edcc626a1bdbd`  
		Last Modified: Wed, 16 Dec 2026 02:56:19 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f6e294b540c007960fc5366f4bbe415a9daf95802c254d2aa0d4808a0024e7d`  
		Last Modified: Wed, 16 Dec 2026 03:47:54 GMT  
		Size: 110.7 MB (110724074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0324edf1eb191d050bd0a65b546a0950dffbb0fcbf9ad6497c542a5e7ca3bb23`  
		Last Modified: Wed, 16 Dec 2026 03:47:50 GMT  
		Size: 364.7 KB (364655 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:418796aab1a299b1e3b0bfeb50d1d49f94c63f30ae89de313eafc53e735af9e5`  
		Last Modified: Wed, 16 Dec 2026 03:47:51 GMT  
		Size: 2.7 KB (2662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a6fef47836d1e3100db59f2708a71b77e1fb4e7b0e8efbe3502546b8a3dd0e1`  
		Last Modified: Wed, 16 Dec 2026 03:47:52 GMT  
		Size: 27.9 MB (27937499 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:kilted` - unknown; unknown

```console
$ docker pull ros@sha256:bf8051328e95a2d0dba793df7032ab7cba8faa70dbc06f0fb11b233a29b27db2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.1 MB (25095359 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:83b029a869e82d213a3aa60220fb03e5df2c67235cda9fcf12a987b9224f38f4`

```dockerfile
```

-	Layers:
	-	`sha256:804a44cfd968ed6ed6c936340324ffe77fd4b366cb35b85699a3b3ed8e9d00a9`  
		Last Modified: Wed, 16 Dec 2026 03:47:52 GMT  
		Size: 25.1 MB (25079012 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b57b875553c84698cddd688da239f535ac618fb36fa3747bca3bfa25fdd06a4f`  
		Last Modified: Wed, 16 Dec 2026 03:47:50 GMT  
		Size: 16.3 KB (16347 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:kilted` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:840a35b390d6bd9ad3c61d554bb65d1494b686578127d3b1f49903cd4d46627a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.6 MB (288620510 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c379d0b951fed747f0a8c26e6f351e44df65ab4a6deb22608acf02fc88ea6be1`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:04:14 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:04:21 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:04:25 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.noble_all.deb     && echo "0804d9b13db770eb87019be414cd78378835228ad5fa801fc88758596dd8f7e5 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:05:49 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:05:49 GMT
ENV LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 03:05:49 GMT
ENV ROS_DISTRO=kilted
# Wed, 16 Dec 2026 03:05:49 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-core=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:05:49 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 03:05:49 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 16 Dec 2026 03:05:49 GMT
CMD ["bash"]
# Wed, 16 Dec 2026 04:16:50 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:16:53 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 16 Dec 2026 04:16:55 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 16 Dec 2026 04:17:52 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-base=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a099c0c0cdee8edd6f8302eec06e2690fe9617af2484cd92801e1ef8cb6da662`  
		Last Modified: Wed, 16 Dec 2026 03:06:32 GMT  
		Size: 683.6 KB (683573 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d21d45d1de3822a0b855e56d4ca13bd0d57d93d9f0bf43d4280d06e5802b0f3c`  
		Last Modified: Wed, 16 Dec 2026 03:06:32 GMT  
		Size: 6.7 MB (6715998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:579e2816c236a8249dd5f915a79f1a10bc471b30de8df4605e52e5e3ba9e5169`  
		Last Modified: Wed, 16 Dec 2026 03:06:31 GMT  
		Size: 94.9 KB (94855 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c84f75e463f757b07652a5d35b1ee633cbd4b9e63bb363cb8b53e6fa0aa86d33`  
		Last Modified: Wed, 16 Dec 2026 03:06:35 GMT  
		Size: 116.2 MB (116194790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:034c752925178820ecf2d818ba0d1bf6ab1f1882f9d89f7f94dfa7c07f820ae4`  
		Last Modified: Wed, 16 Dec 2026 03:06:33 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f08c70568169df9e08b04ee3aeaaa21283fec9e553465c013648dac723bbaff`  
		Last Modified: Wed, 16 Dec 2026 04:18:47 GMT  
		Size: 108.6 MB (108555874 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1289eb89c73c6bfe6a8d60d1106e5bafa2eecd221a8fa7d138a14d7d971260d9`  
		Last Modified: Wed, 16 Dec 2026 04:18:43 GMT  
		Size: 364.7 KB (364663 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5dc29e4f86ceddb1e4deb988efe5c137b01c5b8f9fc9c87625ed75c8e42e48b`  
		Last Modified: Wed, 16 Dec 2026 04:18:43 GMT  
		Size: 2.7 KB (2651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6adac99e910f8d475850a489731122f6d22d30004add2861972e83478f5c9cb0`  
		Last Modified: Wed, 16 Dec 2026 04:18:45 GMT  
		Size: 27.0 MB (27040195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:kilted` - unknown; unknown

```console
$ docker pull ros@sha256:23b264d295cc55d5b2e93c7cd9e6abe0585f0b83a6e1018fa2d1c40d4cc7bd54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.1 MB (25116282 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4021b6027084f27c0340a79969ec8f23eac8fae09fc8da167b7820b5cc19769`

```dockerfile
```

-	Layers:
	-	`sha256:47df9f56740bdddea21c5fd0664b390c7768bf8721c9c0284dd079ddee4f82d4`  
		Last Modified: Wed, 16 Dec 2026 04:18:45 GMT  
		Size: 25.1 MB (25099798 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:41a678cf1bedbe5dac9b623df1f9088aca2f2c6b0eb37c0b7d5c9be64c2e7c8b`  
		Last Modified: Wed, 16 Dec 2026 04:18:43 GMT  
		Size: 16.5 KB (16484 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:kilted-perception`

```console
$ docker pull ros@sha256:fd750ddaec7e181c80fa4ea73a02fe4905a509ace1f93afca6d77a7ef87dba94
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:kilted-perception` - linux; amd64

```console
$ docker pull ros@sha256:78ff4a7ced6cc571f454df340b123b0c69a43e5806612c5c7697376522b27323
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 GB (1083051758 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eb0b56c380f81042bcae54880ff2ac14ebbd7927be11d6829adda1716a632686`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:54:29 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:54:35 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:54:39 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.noble_all.deb     && echo "0804d9b13db770eb87019be414cd78378835228ad5fa801fc88758596dd8f7e5 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:55:43 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 02:55:43 GMT
ENV LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 02:55:43 GMT
ENV ROS_DISTRO=kilted
# Wed, 16 Dec 2026 02:55:43 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-core=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:55:43 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:55:43 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 16 Dec 2026 02:55:43 GMT
CMD ["bash"]
# Wed, 16 Dec 2026 03:46:01 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:46:04 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 16 Dec 2026 03:46:05 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 16 Dec 2026 03:47:05 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-base=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:48:16 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-perception=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37b5a34b3536abdec1777a8ea5fb9f1aa81983f5c254fa81232c19f290e56049`  
		Last Modified: Wed, 16 Dec 2026 02:56:18 GMT  
		Size: 683.4 KB (683439 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ba5dca1c6ec74c43019eb3b9f234fffac15657dad54842d046af050a09daa8e`  
		Last Modified: Wed, 16 Dec 2026 02:56:19 GMT  
		Size: 6.7 MB (6704004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b142619aedf9c59ab1306e6f717fc09890dd961ae25d77addbb9717817df4873`  
		Last Modified: Wed, 16 Dec 2026 02:56:18 GMT  
		Size: 94.8 KB (94759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:514da194ff5bbc7716f9ff2a60cf29855387d6168ea8125f1b8ef7d83289a850`  
		Last Modified: Wed, 16 Dec 2026 02:56:21 GMT  
		Size: 121.4 MB (121389540 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d70bc12454c4cc8e420ca68e890a0e6a60f9940bf2ddc38bd32edcc626a1bdbd`  
		Last Modified: Wed, 16 Dec 2026 02:56:19 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f6e294b540c007960fc5366f4bbe415a9daf95802c254d2aa0d4808a0024e7d`  
		Last Modified: Wed, 16 Dec 2026 03:47:54 GMT  
		Size: 110.7 MB (110724074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0324edf1eb191d050bd0a65b546a0950dffbb0fcbf9ad6497c542a5e7ca3bb23`  
		Last Modified: Wed, 16 Dec 2026 03:47:50 GMT  
		Size: 364.7 KB (364655 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:418796aab1a299b1e3b0bfeb50d1d49f94c63f30ae89de313eafc53e735af9e5`  
		Last Modified: Wed, 16 Dec 2026 03:47:51 GMT  
		Size: 2.7 KB (2662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a6fef47836d1e3100db59f2708a71b77e1fb4e7b0e8efbe3502546b8a3dd0e1`  
		Last Modified: Wed, 16 Dec 2026 03:47:52 GMT  
		Size: 27.9 MB (27937499 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59db335a19ec54a2957c8243db369038e0f544b68492cb84226c4cbb80ae72f7`  
		Last Modified: Wed, 16 Dec 2026 04:51:35 GMT  
		Size: 785.4 MB (785355106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:kilted-perception` - unknown; unknown

```console
$ docker pull ros@sha256:bc5aa4bc6d3b992ae229255a7946c94c8b8f270ee274aa4aa37bc91618f775f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.7 MB (61746804 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f2273b6ded7836301786dabf4bc8e1f697e71525028ef5ac76f4a172b13c570`

```dockerfile
```

-	Layers:
	-	`sha256:f64cbcc3cb619d25d6d3f40d1d7b2d000d374338674de07c70b1384ba2dbbdf5`  
		Last Modified: Wed, 16 Dec 2026 04:51:21 GMT  
		Size: 61.7 MB (61737452 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca52d1802b4d896e1e42f0b5e52bd38ce7704f295b5c3a0715392defea18f2b4`  
		Last Modified: Wed, 16 Dec 2026 04:51:18 GMT  
		Size: 9.4 KB (9352 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:kilted-perception` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:4b31979dbf9ecf641e4964d8c9828d8a95159043a0e5e984045e650838244729
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **988.1 MB (988119222 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea67ab954d040e6ea0236b6bb8a8bc104eb693fba12cbb3661c99832850f4a3e`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:04:14 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:04:21 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:04:25 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.noble_all.deb     && echo "0804d9b13db770eb87019be414cd78378835228ad5fa801fc88758596dd8f7e5 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:05:49 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:05:49 GMT
ENV LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 03:05:49 GMT
ENV ROS_DISTRO=kilted
# Wed, 16 Dec 2026 03:05:49 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-core=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:05:49 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 03:05:49 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 16 Dec 2026 03:05:49 GMT
CMD ["bash"]
# Wed, 16 Dec 2026 04:16:50 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:16:53 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 16 Dec 2026 04:16:55 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 16 Dec 2026 04:17:52 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-base=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 05:25:31 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-perception=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a099c0c0cdee8edd6f8302eec06e2690fe9617af2484cd92801e1ef8cb6da662`  
		Last Modified: Wed, 16 Dec 2026 03:06:32 GMT  
		Size: 683.6 KB (683573 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d21d45d1de3822a0b855e56d4ca13bd0d57d93d9f0bf43d4280d06e5802b0f3c`  
		Last Modified: Wed, 16 Dec 2026 03:06:32 GMT  
		Size: 6.7 MB (6715998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:579e2816c236a8249dd5f915a79f1a10bc471b30de8df4605e52e5e3ba9e5169`  
		Last Modified: Wed, 16 Dec 2026 03:06:31 GMT  
		Size: 94.9 KB (94855 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c84f75e463f757b07652a5d35b1ee633cbd4b9e63bb363cb8b53e6fa0aa86d33`  
		Last Modified: Wed, 16 Dec 2026 03:06:35 GMT  
		Size: 116.2 MB (116194790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:034c752925178820ecf2d818ba0d1bf6ab1f1882f9d89f7f94dfa7c07f820ae4`  
		Last Modified: Wed, 16 Dec 2026 03:06:33 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f08c70568169df9e08b04ee3aeaaa21283fec9e553465c013648dac723bbaff`  
		Last Modified: Wed, 16 Dec 2026 04:18:47 GMT  
		Size: 108.6 MB (108555874 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1289eb89c73c6bfe6a8d60d1106e5bafa2eecd221a8fa7d138a14d7d971260d9`  
		Last Modified: Wed, 16 Dec 2026 04:18:43 GMT  
		Size: 364.7 KB (364663 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5dc29e4f86ceddb1e4deb988efe5c137b01c5b8f9fc9c87625ed75c8e42e48b`  
		Last Modified: Wed, 16 Dec 2026 04:18:43 GMT  
		Size: 2.7 KB (2651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6adac99e910f8d475850a489731122f6d22d30004add2861972e83478f5c9cb0`  
		Last Modified: Wed, 16 Dec 2026 04:18:45 GMT  
		Size: 27.0 MB (27040195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b893f7fcf581df512be0ae56206f643774c7a5f786493358259902f56996aa7b`  
		Last Modified: Wed, 16 Dec 2026 05:28:41 GMT  
		Size: 699.5 MB (699498712 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:kilted-perception` - unknown; unknown

```console
$ docker pull ros@sha256:34988ce1d5afc35fc80e71564ec5e5cec401ea77ad2709e55681edafa53aff9e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.7 MB (61677368 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfd94a1150ea32aeef99647626d727f5e79298671078b6fb31ad40df013d1d01`

```dockerfile
```

-	Layers:
	-	`sha256:0a7259d367efc8ad1072fedbdab7c951d9a8391a40fcee4374b1c788ba2eb0a3`  
		Last Modified: Wed, 16 Dec 2026 05:28:29 GMT  
		Size: 61.7 MB (61667936 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6d271cb82eed404bddb009631be9ef58451ac57ff280135703c4e4114dcb0ab6`  
		Last Modified: Wed, 16 Dec 2026 05:28:26 GMT  
		Size: 9.4 KB (9432 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:kilted-perception-noble`

```console
$ docker pull ros@sha256:fd750ddaec7e181c80fa4ea73a02fe4905a509ace1f93afca6d77a7ef87dba94
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:kilted-perception-noble` - linux; amd64

```console
$ docker pull ros@sha256:78ff4a7ced6cc571f454df340b123b0c69a43e5806612c5c7697376522b27323
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 GB (1083051758 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eb0b56c380f81042bcae54880ff2ac14ebbd7927be11d6829adda1716a632686`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:54:29 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:54:35 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:54:39 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.noble_all.deb     && echo "0804d9b13db770eb87019be414cd78378835228ad5fa801fc88758596dd8f7e5 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:55:43 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 02:55:43 GMT
ENV LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 02:55:43 GMT
ENV ROS_DISTRO=kilted
# Wed, 16 Dec 2026 02:55:43 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-core=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:55:43 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:55:43 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 16 Dec 2026 02:55:43 GMT
CMD ["bash"]
# Wed, 16 Dec 2026 03:46:01 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:46:04 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 16 Dec 2026 03:46:05 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 16 Dec 2026 03:47:05 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-base=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:48:16 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-perception=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37b5a34b3536abdec1777a8ea5fb9f1aa81983f5c254fa81232c19f290e56049`  
		Last Modified: Wed, 16 Dec 2026 02:56:18 GMT  
		Size: 683.4 KB (683439 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ba5dca1c6ec74c43019eb3b9f234fffac15657dad54842d046af050a09daa8e`  
		Last Modified: Wed, 16 Dec 2026 02:56:19 GMT  
		Size: 6.7 MB (6704004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b142619aedf9c59ab1306e6f717fc09890dd961ae25d77addbb9717817df4873`  
		Last Modified: Wed, 16 Dec 2026 02:56:18 GMT  
		Size: 94.8 KB (94759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:514da194ff5bbc7716f9ff2a60cf29855387d6168ea8125f1b8ef7d83289a850`  
		Last Modified: Wed, 16 Dec 2026 02:56:21 GMT  
		Size: 121.4 MB (121389540 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d70bc12454c4cc8e420ca68e890a0e6a60f9940bf2ddc38bd32edcc626a1bdbd`  
		Last Modified: Wed, 16 Dec 2026 02:56:19 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f6e294b540c007960fc5366f4bbe415a9daf95802c254d2aa0d4808a0024e7d`  
		Last Modified: Wed, 16 Dec 2026 03:47:54 GMT  
		Size: 110.7 MB (110724074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0324edf1eb191d050bd0a65b546a0950dffbb0fcbf9ad6497c542a5e7ca3bb23`  
		Last Modified: Wed, 16 Dec 2026 03:47:50 GMT  
		Size: 364.7 KB (364655 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:418796aab1a299b1e3b0bfeb50d1d49f94c63f30ae89de313eafc53e735af9e5`  
		Last Modified: Wed, 16 Dec 2026 03:47:51 GMT  
		Size: 2.7 KB (2662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a6fef47836d1e3100db59f2708a71b77e1fb4e7b0e8efbe3502546b8a3dd0e1`  
		Last Modified: Wed, 16 Dec 2026 03:47:52 GMT  
		Size: 27.9 MB (27937499 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59db335a19ec54a2957c8243db369038e0f544b68492cb84226c4cbb80ae72f7`  
		Last Modified: Wed, 16 Dec 2026 04:51:35 GMT  
		Size: 785.4 MB (785355106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:kilted-perception-noble` - unknown; unknown

```console
$ docker pull ros@sha256:bc5aa4bc6d3b992ae229255a7946c94c8b8f270ee274aa4aa37bc91618f775f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.7 MB (61746804 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f2273b6ded7836301786dabf4bc8e1f697e71525028ef5ac76f4a172b13c570`

```dockerfile
```

-	Layers:
	-	`sha256:f64cbcc3cb619d25d6d3f40d1d7b2d000d374338674de07c70b1384ba2dbbdf5`  
		Last Modified: Wed, 16 Dec 2026 04:51:21 GMT  
		Size: 61.7 MB (61737452 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca52d1802b4d896e1e42f0b5e52bd38ce7704f295b5c3a0715392defea18f2b4`  
		Last Modified: Wed, 16 Dec 2026 04:51:18 GMT  
		Size: 9.4 KB (9352 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:kilted-perception-noble` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:4b31979dbf9ecf641e4964d8c9828d8a95159043a0e5e984045e650838244729
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **988.1 MB (988119222 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea67ab954d040e6ea0236b6bb8a8bc104eb693fba12cbb3661c99832850f4a3e`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:04:14 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:04:21 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:04:25 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.noble_all.deb     && echo "0804d9b13db770eb87019be414cd78378835228ad5fa801fc88758596dd8f7e5 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:05:49 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:05:49 GMT
ENV LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 03:05:49 GMT
ENV ROS_DISTRO=kilted
# Wed, 16 Dec 2026 03:05:49 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-core=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:05:49 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 03:05:49 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 16 Dec 2026 03:05:49 GMT
CMD ["bash"]
# Wed, 16 Dec 2026 04:16:50 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:16:53 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 16 Dec 2026 04:16:55 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 16 Dec 2026 04:17:52 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-base=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 05:25:31 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-perception=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a099c0c0cdee8edd6f8302eec06e2690fe9617af2484cd92801e1ef8cb6da662`  
		Last Modified: Wed, 16 Dec 2026 03:06:32 GMT  
		Size: 683.6 KB (683573 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d21d45d1de3822a0b855e56d4ca13bd0d57d93d9f0bf43d4280d06e5802b0f3c`  
		Last Modified: Wed, 16 Dec 2026 03:06:32 GMT  
		Size: 6.7 MB (6715998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:579e2816c236a8249dd5f915a79f1a10bc471b30de8df4605e52e5e3ba9e5169`  
		Last Modified: Wed, 16 Dec 2026 03:06:31 GMT  
		Size: 94.9 KB (94855 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c84f75e463f757b07652a5d35b1ee633cbd4b9e63bb363cb8b53e6fa0aa86d33`  
		Last Modified: Wed, 16 Dec 2026 03:06:35 GMT  
		Size: 116.2 MB (116194790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:034c752925178820ecf2d818ba0d1bf6ab1f1882f9d89f7f94dfa7c07f820ae4`  
		Last Modified: Wed, 16 Dec 2026 03:06:33 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f08c70568169df9e08b04ee3aeaaa21283fec9e553465c013648dac723bbaff`  
		Last Modified: Wed, 16 Dec 2026 04:18:47 GMT  
		Size: 108.6 MB (108555874 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1289eb89c73c6bfe6a8d60d1106e5bafa2eecd221a8fa7d138a14d7d971260d9`  
		Last Modified: Wed, 16 Dec 2026 04:18:43 GMT  
		Size: 364.7 KB (364663 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5dc29e4f86ceddb1e4deb988efe5c137b01c5b8f9fc9c87625ed75c8e42e48b`  
		Last Modified: Wed, 16 Dec 2026 04:18:43 GMT  
		Size: 2.7 KB (2651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6adac99e910f8d475850a489731122f6d22d30004add2861972e83478f5c9cb0`  
		Last Modified: Wed, 16 Dec 2026 04:18:45 GMT  
		Size: 27.0 MB (27040195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b893f7fcf581df512be0ae56206f643774c7a5f786493358259902f56996aa7b`  
		Last Modified: Wed, 16 Dec 2026 05:28:41 GMT  
		Size: 699.5 MB (699498712 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:kilted-perception-noble` - unknown; unknown

```console
$ docker pull ros@sha256:34988ce1d5afc35fc80e71564ec5e5cec401ea77ad2709e55681edafa53aff9e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.7 MB (61677368 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfd94a1150ea32aeef99647626d727f5e79298671078b6fb31ad40df013d1d01`

```dockerfile
```

-	Layers:
	-	`sha256:0a7259d367efc8ad1072fedbdab7c951d9a8391a40fcee4374b1c788ba2eb0a3`  
		Last Modified: Wed, 16 Dec 2026 05:28:29 GMT  
		Size: 61.7 MB (61667936 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6d271cb82eed404bddb009631be9ef58451ac57ff280135703c4e4114dcb0ab6`  
		Last Modified: Wed, 16 Dec 2026 05:28:26 GMT  
		Size: 9.4 KB (9432 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:kilted-ros-base`

```console
$ docker pull ros@sha256:a92a7e36a48b6df1c0c6efdc1bd3d32387a86e18192200840f5c0e60a912b5b1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:kilted-ros-base` - linux; amd64

```console
$ docker pull ros@sha256:3c4eb8820f36f1100ae3a7d10b5d81151907fede70a93a55bb1caa251260f305
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **297.7 MB (297696652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:402e36ca60448f013edfb192dc4f3216752f3ed0cff33bccf92c919bd8a1a7ba`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:54:29 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:54:35 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:54:39 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.noble_all.deb     && echo "0804d9b13db770eb87019be414cd78378835228ad5fa801fc88758596dd8f7e5 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:55:43 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 02:55:43 GMT
ENV LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 02:55:43 GMT
ENV ROS_DISTRO=kilted
# Wed, 16 Dec 2026 02:55:43 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-core=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:55:43 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:55:43 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 16 Dec 2026 02:55:43 GMT
CMD ["bash"]
# Wed, 16 Dec 2026 03:46:01 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:46:04 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 16 Dec 2026 03:46:05 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 16 Dec 2026 03:47:05 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-base=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37b5a34b3536abdec1777a8ea5fb9f1aa81983f5c254fa81232c19f290e56049`  
		Last Modified: Wed, 16 Dec 2026 02:56:18 GMT  
		Size: 683.4 KB (683439 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ba5dca1c6ec74c43019eb3b9f234fffac15657dad54842d046af050a09daa8e`  
		Last Modified: Wed, 16 Dec 2026 02:56:19 GMT  
		Size: 6.7 MB (6704004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b142619aedf9c59ab1306e6f717fc09890dd961ae25d77addbb9717817df4873`  
		Last Modified: Wed, 16 Dec 2026 02:56:18 GMT  
		Size: 94.8 KB (94759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:514da194ff5bbc7716f9ff2a60cf29855387d6168ea8125f1b8ef7d83289a850`  
		Last Modified: Wed, 16 Dec 2026 02:56:21 GMT  
		Size: 121.4 MB (121389540 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d70bc12454c4cc8e420ca68e890a0e6a60f9940bf2ddc38bd32edcc626a1bdbd`  
		Last Modified: Wed, 16 Dec 2026 02:56:19 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f6e294b540c007960fc5366f4bbe415a9daf95802c254d2aa0d4808a0024e7d`  
		Last Modified: Wed, 16 Dec 2026 03:47:54 GMT  
		Size: 110.7 MB (110724074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0324edf1eb191d050bd0a65b546a0950dffbb0fcbf9ad6497c542a5e7ca3bb23`  
		Last Modified: Wed, 16 Dec 2026 03:47:50 GMT  
		Size: 364.7 KB (364655 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:418796aab1a299b1e3b0bfeb50d1d49f94c63f30ae89de313eafc53e735af9e5`  
		Last Modified: Wed, 16 Dec 2026 03:47:51 GMT  
		Size: 2.7 KB (2662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a6fef47836d1e3100db59f2708a71b77e1fb4e7b0e8efbe3502546b8a3dd0e1`  
		Last Modified: Wed, 16 Dec 2026 03:47:52 GMT  
		Size: 27.9 MB (27937499 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:kilted-ros-base` - unknown; unknown

```console
$ docker pull ros@sha256:bf8051328e95a2d0dba793df7032ab7cba8faa70dbc06f0fb11b233a29b27db2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.1 MB (25095359 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:83b029a869e82d213a3aa60220fb03e5df2c67235cda9fcf12a987b9224f38f4`

```dockerfile
```

-	Layers:
	-	`sha256:804a44cfd968ed6ed6c936340324ffe77fd4b366cb35b85699a3b3ed8e9d00a9`  
		Last Modified: Wed, 16 Dec 2026 03:47:52 GMT  
		Size: 25.1 MB (25079012 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b57b875553c84698cddd688da239f535ac618fb36fa3747bca3bfa25fdd06a4f`  
		Last Modified: Wed, 16 Dec 2026 03:47:50 GMT  
		Size: 16.3 KB (16347 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:kilted-ros-base` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:840a35b390d6bd9ad3c61d554bb65d1494b686578127d3b1f49903cd4d46627a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.6 MB (288620510 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c379d0b951fed747f0a8c26e6f351e44df65ab4a6deb22608acf02fc88ea6be1`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:04:14 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:04:21 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:04:25 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.noble_all.deb     && echo "0804d9b13db770eb87019be414cd78378835228ad5fa801fc88758596dd8f7e5 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:05:49 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:05:49 GMT
ENV LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 03:05:49 GMT
ENV ROS_DISTRO=kilted
# Wed, 16 Dec 2026 03:05:49 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-core=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:05:49 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 03:05:49 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 16 Dec 2026 03:05:49 GMT
CMD ["bash"]
# Wed, 16 Dec 2026 04:16:50 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:16:53 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 16 Dec 2026 04:16:55 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 16 Dec 2026 04:17:52 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-base=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a099c0c0cdee8edd6f8302eec06e2690fe9617af2484cd92801e1ef8cb6da662`  
		Last Modified: Wed, 16 Dec 2026 03:06:32 GMT  
		Size: 683.6 KB (683573 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d21d45d1de3822a0b855e56d4ca13bd0d57d93d9f0bf43d4280d06e5802b0f3c`  
		Last Modified: Wed, 16 Dec 2026 03:06:32 GMT  
		Size: 6.7 MB (6715998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:579e2816c236a8249dd5f915a79f1a10bc471b30de8df4605e52e5e3ba9e5169`  
		Last Modified: Wed, 16 Dec 2026 03:06:31 GMT  
		Size: 94.9 KB (94855 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c84f75e463f757b07652a5d35b1ee633cbd4b9e63bb363cb8b53e6fa0aa86d33`  
		Last Modified: Wed, 16 Dec 2026 03:06:35 GMT  
		Size: 116.2 MB (116194790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:034c752925178820ecf2d818ba0d1bf6ab1f1882f9d89f7f94dfa7c07f820ae4`  
		Last Modified: Wed, 16 Dec 2026 03:06:33 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f08c70568169df9e08b04ee3aeaaa21283fec9e553465c013648dac723bbaff`  
		Last Modified: Wed, 16 Dec 2026 04:18:47 GMT  
		Size: 108.6 MB (108555874 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1289eb89c73c6bfe6a8d60d1106e5bafa2eecd221a8fa7d138a14d7d971260d9`  
		Last Modified: Wed, 16 Dec 2026 04:18:43 GMT  
		Size: 364.7 KB (364663 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5dc29e4f86ceddb1e4deb988efe5c137b01c5b8f9fc9c87625ed75c8e42e48b`  
		Last Modified: Wed, 16 Dec 2026 04:18:43 GMT  
		Size: 2.7 KB (2651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6adac99e910f8d475850a489731122f6d22d30004add2861972e83478f5c9cb0`  
		Last Modified: Wed, 16 Dec 2026 04:18:45 GMT  
		Size: 27.0 MB (27040195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:kilted-ros-base` - unknown; unknown

```console
$ docker pull ros@sha256:23b264d295cc55d5b2e93c7cd9e6abe0585f0b83a6e1018fa2d1c40d4cc7bd54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.1 MB (25116282 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4021b6027084f27c0340a79969ec8f23eac8fae09fc8da167b7820b5cc19769`

```dockerfile
```

-	Layers:
	-	`sha256:47df9f56740bdddea21c5fd0664b390c7768bf8721c9c0284dd079ddee4f82d4`  
		Last Modified: Wed, 16 Dec 2026 04:18:45 GMT  
		Size: 25.1 MB (25099798 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:41a678cf1bedbe5dac9b623df1f9088aca2f2c6b0eb37c0b7d5c9be64c2e7c8b`  
		Last Modified: Wed, 16 Dec 2026 04:18:43 GMT  
		Size: 16.5 KB (16484 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:kilted-ros-base-noble`

```console
$ docker pull ros@sha256:a92a7e36a48b6df1c0c6efdc1bd3d32387a86e18192200840f5c0e60a912b5b1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:kilted-ros-base-noble` - linux; amd64

```console
$ docker pull ros@sha256:3c4eb8820f36f1100ae3a7d10b5d81151907fede70a93a55bb1caa251260f305
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **297.7 MB (297696652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:402e36ca60448f013edfb192dc4f3216752f3ed0cff33bccf92c919bd8a1a7ba`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:54:29 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:54:35 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:54:39 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.noble_all.deb     && echo "0804d9b13db770eb87019be414cd78378835228ad5fa801fc88758596dd8f7e5 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:55:43 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 02:55:43 GMT
ENV LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 02:55:43 GMT
ENV ROS_DISTRO=kilted
# Wed, 16 Dec 2026 02:55:43 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-core=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:55:43 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:55:43 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 16 Dec 2026 02:55:43 GMT
CMD ["bash"]
# Wed, 16 Dec 2026 03:46:01 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:46:04 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 16 Dec 2026 03:46:05 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 16 Dec 2026 03:47:05 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-base=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37b5a34b3536abdec1777a8ea5fb9f1aa81983f5c254fa81232c19f290e56049`  
		Last Modified: Wed, 16 Dec 2026 02:56:18 GMT  
		Size: 683.4 KB (683439 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ba5dca1c6ec74c43019eb3b9f234fffac15657dad54842d046af050a09daa8e`  
		Last Modified: Wed, 16 Dec 2026 02:56:19 GMT  
		Size: 6.7 MB (6704004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b142619aedf9c59ab1306e6f717fc09890dd961ae25d77addbb9717817df4873`  
		Last Modified: Wed, 16 Dec 2026 02:56:18 GMT  
		Size: 94.8 KB (94759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:514da194ff5bbc7716f9ff2a60cf29855387d6168ea8125f1b8ef7d83289a850`  
		Last Modified: Wed, 16 Dec 2026 02:56:21 GMT  
		Size: 121.4 MB (121389540 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d70bc12454c4cc8e420ca68e890a0e6a60f9940bf2ddc38bd32edcc626a1bdbd`  
		Last Modified: Wed, 16 Dec 2026 02:56:19 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f6e294b540c007960fc5366f4bbe415a9daf95802c254d2aa0d4808a0024e7d`  
		Last Modified: Wed, 16 Dec 2026 03:47:54 GMT  
		Size: 110.7 MB (110724074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0324edf1eb191d050bd0a65b546a0950dffbb0fcbf9ad6497c542a5e7ca3bb23`  
		Last Modified: Wed, 16 Dec 2026 03:47:50 GMT  
		Size: 364.7 KB (364655 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:418796aab1a299b1e3b0bfeb50d1d49f94c63f30ae89de313eafc53e735af9e5`  
		Last Modified: Wed, 16 Dec 2026 03:47:51 GMT  
		Size: 2.7 KB (2662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a6fef47836d1e3100db59f2708a71b77e1fb4e7b0e8efbe3502546b8a3dd0e1`  
		Last Modified: Wed, 16 Dec 2026 03:47:52 GMT  
		Size: 27.9 MB (27937499 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:kilted-ros-base-noble` - unknown; unknown

```console
$ docker pull ros@sha256:bf8051328e95a2d0dba793df7032ab7cba8faa70dbc06f0fb11b233a29b27db2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.1 MB (25095359 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:83b029a869e82d213a3aa60220fb03e5df2c67235cda9fcf12a987b9224f38f4`

```dockerfile
```

-	Layers:
	-	`sha256:804a44cfd968ed6ed6c936340324ffe77fd4b366cb35b85699a3b3ed8e9d00a9`  
		Last Modified: Wed, 16 Dec 2026 03:47:52 GMT  
		Size: 25.1 MB (25079012 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b57b875553c84698cddd688da239f535ac618fb36fa3747bca3bfa25fdd06a4f`  
		Last Modified: Wed, 16 Dec 2026 03:47:50 GMT  
		Size: 16.3 KB (16347 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:kilted-ros-base-noble` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:840a35b390d6bd9ad3c61d554bb65d1494b686578127d3b1f49903cd4d46627a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.6 MB (288620510 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c379d0b951fed747f0a8c26e6f351e44df65ab4a6deb22608acf02fc88ea6be1`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:04:14 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:04:21 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:04:25 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.noble_all.deb     && echo "0804d9b13db770eb87019be414cd78378835228ad5fa801fc88758596dd8f7e5 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:05:49 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:05:49 GMT
ENV LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 03:05:49 GMT
ENV ROS_DISTRO=kilted
# Wed, 16 Dec 2026 03:05:49 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-core=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:05:49 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 03:05:49 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 16 Dec 2026 03:05:49 GMT
CMD ["bash"]
# Wed, 16 Dec 2026 04:16:50 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:16:53 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 16 Dec 2026 04:16:55 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 16 Dec 2026 04:17:52 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-base=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a099c0c0cdee8edd6f8302eec06e2690fe9617af2484cd92801e1ef8cb6da662`  
		Last Modified: Wed, 16 Dec 2026 03:06:32 GMT  
		Size: 683.6 KB (683573 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d21d45d1de3822a0b855e56d4ca13bd0d57d93d9f0bf43d4280d06e5802b0f3c`  
		Last Modified: Wed, 16 Dec 2026 03:06:32 GMT  
		Size: 6.7 MB (6715998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:579e2816c236a8249dd5f915a79f1a10bc471b30de8df4605e52e5e3ba9e5169`  
		Last Modified: Wed, 16 Dec 2026 03:06:31 GMT  
		Size: 94.9 KB (94855 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c84f75e463f757b07652a5d35b1ee633cbd4b9e63bb363cb8b53e6fa0aa86d33`  
		Last Modified: Wed, 16 Dec 2026 03:06:35 GMT  
		Size: 116.2 MB (116194790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:034c752925178820ecf2d818ba0d1bf6ab1f1882f9d89f7f94dfa7c07f820ae4`  
		Last Modified: Wed, 16 Dec 2026 03:06:33 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f08c70568169df9e08b04ee3aeaaa21283fec9e553465c013648dac723bbaff`  
		Last Modified: Wed, 16 Dec 2026 04:18:47 GMT  
		Size: 108.6 MB (108555874 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1289eb89c73c6bfe6a8d60d1106e5bafa2eecd221a8fa7d138a14d7d971260d9`  
		Last Modified: Wed, 16 Dec 2026 04:18:43 GMT  
		Size: 364.7 KB (364663 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5dc29e4f86ceddb1e4deb988efe5c137b01c5b8f9fc9c87625ed75c8e42e48b`  
		Last Modified: Wed, 16 Dec 2026 04:18:43 GMT  
		Size: 2.7 KB (2651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6adac99e910f8d475850a489731122f6d22d30004add2861972e83478f5c9cb0`  
		Last Modified: Wed, 16 Dec 2026 04:18:45 GMT  
		Size: 27.0 MB (27040195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:kilted-ros-base-noble` - unknown; unknown

```console
$ docker pull ros@sha256:23b264d295cc55d5b2e93c7cd9e6abe0585f0b83a6e1018fa2d1c40d4cc7bd54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.1 MB (25116282 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4021b6027084f27c0340a79969ec8f23eac8fae09fc8da167b7820b5cc19769`

```dockerfile
```

-	Layers:
	-	`sha256:47df9f56740bdddea21c5fd0664b390c7768bf8721c9c0284dd079ddee4f82d4`  
		Last Modified: Wed, 16 Dec 2026 04:18:45 GMT  
		Size: 25.1 MB (25099798 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:41a678cf1bedbe5dac9b623df1f9088aca2f2c6b0eb37c0b7d5c9be64c2e7c8b`  
		Last Modified: Wed, 16 Dec 2026 04:18:43 GMT  
		Size: 16.5 KB (16484 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:kilted-ros-core`

```console
$ docker pull ros@sha256:b9e3835fda61ac7601028d7a5a15c22d9f32bb0902a718f09f9d711f78f72180
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:kilted-ros-core` - linux; amd64

```console
$ docker pull ros@sha256:c1be38a4c16c2b49558ef17aa3e61b8202b857669f69bc1003b90c8365cf76fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.7 MB (158667762 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:269a2f5da5e7ac485844681358e885bb3bb1d2ba480e2d7335474741e492af19`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:54:29 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:54:35 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:54:39 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.noble_all.deb     && echo "0804d9b13db770eb87019be414cd78378835228ad5fa801fc88758596dd8f7e5 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:55:43 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 02:55:43 GMT
ENV LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 02:55:43 GMT
ENV ROS_DISTRO=kilted
# Wed, 16 Dec 2026 02:55:43 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-core=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:55:43 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:55:43 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 16 Dec 2026 02:55:43 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37b5a34b3536abdec1777a8ea5fb9f1aa81983f5c254fa81232c19f290e56049`  
		Last Modified: Wed, 16 Dec 2026 02:56:18 GMT  
		Size: 683.4 KB (683439 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ba5dca1c6ec74c43019eb3b9f234fffac15657dad54842d046af050a09daa8e`  
		Last Modified: Wed, 16 Dec 2026 02:56:19 GMT  
		Size: 6.7 MB (6704004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b142619aedf9c59ab1306e6f717fc09890dd961ae25d77addbb9717817df4873`  
		Last Modified: Wed, 16 Dec 2026 02:56:18 GMT  
		Size: 94.8 KB (94759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:514da194ff5bbc7716f9ff2a60cf29855387d6168ea8125f1b8ef7d83289a850`  
		Last Modified: Wed, 16 Dec 2026 02:56:21 GMT  
		Size: 121.4 MB (121389540 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d70bc12454c4cc8e420ca68e890a0e6a60f9940bf2ddc38bd32edcc626a1bdbd`  
		Last Modified: Wed, 16 Dec 2026 02:56:19 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:kilted-ros-core` - unknown; unknown

```console
$ docker pull ros@sha256:0aa36cce0944af9bc53c992a516e955326203674e053a54b45fed4fe80ceb012
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.7 MB (18741560 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8324de8560b74f51615630704afabfab23927749e575c922af197095b3228340`

```dockerfile
```

-	Layers:
	-	`sha256:74a5841781349a430ba494953b69f5662571df2a67ed7a39f27ab7253360a1b2`  
		Last Modified: Wed, 16 Dec 2026 02:56:19 GMT  
		Size: 18.7 MB (18726939 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:35f2b0896cc523c5cc15292640ed229a7bde5a10bfd444bccbc2cafe675dbe55`  
		Last Modified: Wed, 16 Dec 2026 02:56:18 GMT  
		Size: 14.6 KB (14621 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:kilted-ros-core` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:ab31d57a4dc5f92b423be89bcab0023253890b412682fcc779a00c3a223b8930
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **152.7 MB (152657127 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68b35f20c13da2b07e8c822b020307df08587ae813858fcbde6d645935684021`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:04:14 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:04:21 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:04:25 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.noble_all.deb     && echo "0804d9b13db770eb87019be414cd78378835228ad5fa801fc88758596dd8f7e5 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:05:49 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:05:49 GMT
ENV LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 03:05:49 GMT
ENV ROS_DISTRO=kilted
# Wed, 16 Dec 2026 03:05:49 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-core=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:05:49 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 03:05:49 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 16 Dec 2026 03:05:49 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a099c0c0cdee8edd6f8302eec06e2690fe9617af2484cd92801e1ef8cb6da662`  
		Last Modified: Wed, 16 Dec 2026 03:06:32 GMT  
		Size: 683.6 KB (683573 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d21d45d1de3822a0b855e56d4ca13bd0d57d93d9f0bf43d4280d06e5802b0f3c`  
		Last Modified: Wed, 16 Dec 2026 03:06:32 GMT  
		Size: 6.7 MB (6715998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:579e2816c236a8249dd5f915a79f1a10bc471b30de8df4605e52e5e3ba9e5169`  
		Last Modified: Wed, 16 Dec 2026 03:06:31 GMT  
		Size: 94.9 KB (94855 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c84f75e463f757b07652a5d35b1ee633cbd4b9e63bb363cb8b53e6fa0aa86d33`  
		Last Modified: Wed, 16 Dec 2026 03:06:35 GMT  
		Size: 116.2 MB (116194790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:034c752925178820ecf2d818ba0d1bf6ab1f1882f9d89f7f94dfa7c07f820ae4`  
		Last Modified: Wed, 16 Dec 2026 03:06:33 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:kilted-ros-core` - unknown; unknown

```console
$ docker pull ros@sha256:1734c8dfe6d8e7203d7a122970c091c75d6178ef06ddf858e565809b05e4e39b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.7 MB (18715696 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6ec32c44e64d4ff5b5c3fa3da28077d6e347d8d6b4691d874e5f8f4d63257a74`

```dockerfile
```

-	Layers:
	-	`sha256:f88281671d3cbc233dee6e5c834e70293bb16e7a3ed5a0c9a09254bcd96d8962`  
		Last Modified: Wed, 16 Dec 2026 03:06:32 GMT  
		Size: 18.7 MB (18700950 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d788c8bcf8d4645fca485bb40dc6f71d42288df5f73d04b7116a7383f9dd4b4e`  
		Last Modified: Wed, 16 Dec 2026 03:06:31 GMT  
		Size: 14.7 KB (14746 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:kilted-ros-core-noble`

```console
$ docker pull ros@sha256:b9e3835fda61ac7601028d7a5a15c22d9f32bb0902a718f09f9d711f78f72180
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:kilted-ros-core-noble` - linux; amd64

```console
$ docker pull ros@sha256:c1be38a4c16c2b49558ef17aa3e61b8202b857669f69bc1003b90c8365cf76fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.7 MB (158667762 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:269a2f5da5e7ac485844681358e885bb3bb1d2ba480e2d7335474741e492af19`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:54:29 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:54:35 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:54:39 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.noble_all.deb     && echo "0804d9b13db770eb87019be414cd78378835228ad5fa801fc88758596dd8f7e5 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:55:43 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 02:55:43 GMT
ENV LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 02:55:43 GMT
ENV ROS_DISTRO=kilted
# Wed, 16 Dec 2026 02:55:43 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-core=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:55:43 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:55:43 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 16 Dec 2026 02:55:43 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37b5a34b3536abdec1777a8ea5fb9f1aa81983f5c254fa81232c19f290e56049`  
		Last Modified: Wed, 16 Dec 2026 02:56:18 GMT  
		Size: 683.4 KB (683439 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ba5dca1c6ec74c43019eb3b9f234fffac15657dad54842d046af050a09daa8e`  
		Last Modified: Wed, 16 Dec 2026 02:56:19 GMT  
		Size: 6.7 MB (6704004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b142619aedf9c59ab1306e6f717fc09890dd961ae25d77addbb9717817df4873`  
		Last Modified: Wed, 16 Dec 2026 02:56:18 GMT  
		Size: 94.8 KB (94759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:514da194ff5bbc7716f9ff2a60cf29855387d6168ea8125f1b8ef7d83289a850`  
		Last Modified: Wed, 16 Dec 2026 02:56:21 GMT  
		Size: 121.4 MB (121389540 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d70bc12454c4cc8e420ca68e890a0e6a60f9940bf2ddc38bd32edcc626a1bdbd`  
		Last Modified: Wed, 16 Dec 2026 02:56:19 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:kilted-ros-core-noble` - unknown; unknown

```console
$ docker pull ros@sha256:0aa36cce0944af9bc53c992a516e955326203674e053a54b45fed4fe80ceb012
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.7 MB (18741560 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8324de8560b74f51615630704afabfab23927749e575c922af197095b3228340`

```dockerfile
```

-	Layers:
	-	`sha256:74a5841781349a430ba494953b69f5662571df2a67ed7a39f27ab7253360a1b2`  
		Last Modified: Wed, 16 Dec 2026 02:56:19 GMT  
		Size: 18.7 MB (18726939 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:35f2b0896cc523c5cc15292640ed229a7bde5a10bfd444bccbc2cafe675dbe55`  
		Last Modified: Wed, 16 Dec 2026 02:56:18 GMT  
		Size: 14.6 KB (14621 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:kilted-ros-core-noble` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:ab31d57a4dc5f92b423be89bcab0023253890b412682fcc779a00c3a223b8930
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **152.7 MB (152657127 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68b35f20c13da2b07e8c822b020307df08587ae813858fcbde6d645935684021`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:04:14 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:04:21 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:04:25 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.noble_all.deb     && echo "0804d9b13db770eb87019be414cd78378835228ad5fa801fc88758596dd8f7e5 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:05:49 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:05:49 GMT
ENV LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 03:05:49 GMT
ENV ROS_DISTRO=kilted
# Wed, 16 Dec 2026 03:05:49 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-core=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:05:49 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 03:05:49 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 16 Dec 2026 03:05:49 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a099c0c0cdee8edd6f8302eec06e2690fe9617af2484cd92801e1ef8cb6da662`  
		Last Modified: Wed, 16 Dec 2026 03:06:32 GMT  
		Size: 683.6 KB (683573 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d21d45d1de3822a0b855e56d4ca13bd0d57d93d9f0bf43d4280d06e5802b0f3c`  
		Last Modified: Wed, 16 Dec 2026 03:06:32 GMT  
		Size: 6.7 MB (6715998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:579e2816c236a8249dd5f915a79f1a10bc471b30de8df4605e52e5e3ba9e5169`  
		Last Modified: Wed, 16 Dec 2026 03:06:31 GMT  
		Size: 94.9 KB (94855 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c84f75e463f757b07652a5d35b1ee633cbd4b9e63bb363cb8b53e6fa0aa86d33`  
		Last Modified: Wed, 16 Dec 2026 03:06:35 GMT  
		Size: 116.2 MB (116194790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:034c752925178820ecf2d818ba0d1bf6ab1f1882f9d89f7f94dfa7c07f820ae4`  
		Last Modified: Wed, 16 Dec 2026 03:06:33 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:kilted-ros-core-noble` - unknown; unknown

```console
$ docker pull ros@sha256:1734c8dfe6d8e7203d7a122970c091c75d6178ef06ddf858e565809b05e4e39b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.7 MB (18715696 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6ec32c44e64d4ff5b5c3fa3da28077d6e347d8d6b4691d874e5f8f4d63257a74`

```dockerfile
```

-	Layers:
	-	`sha256:f88281671d3cbc233dee6e5c834e70293bb16e7a3ed5a0c9a09254bcd96d8962`  
		Last Modified: Wed, 16 Dec 2026 03:06:32 GMT  
		Size: 18.7 MB (18700950 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d788c8bcf8d4645fca485bb40dc6f71d42288df5f73d04b7116a7383f9dd4b4e`  
		Last Modified: Wed, 16 Dec 2026 03:06:31 GMT  
		Size: 14.7 KB (14746 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:latest`

```console
$ docker pull ros@sha256:fcc6bb91c41241d25100fd7129cc3d290de08d43befef14f6fa091c7ff4bfed5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:latest` - linux; amd64

```console
$ docker pull ros@sha256:dd8f56c89c992f029f9763a542ed58fd305643c1563fc548ffc636ce366e2ee6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **357.1 MB (357065212 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0491c272c489199ac55b6e443e0ec10e54fc07d11b1ed48fa32d186dde10d8b`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Sat, 26 Dec 2026 22:45:04 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:43 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:47 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.resolute_all.deb     && echo "e70bc980395f4a3b366b9c5e7f8f9b4d63a4064fb115f6ff3bc52f7faa02ef69 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:13 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:48:13 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:48:13 GMT
ENV ROS_DISTRO=lyrical
# Sat, 26 Dec 2026 22:48:13 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:14 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:48:14 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:48:14 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 23:08:30 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:08:32 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 23:08:36 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:09:36 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7cb508ec39878cbfb714fd1f5ed6234a41dd3b850aea2b3c2db94297676f7f1`  
		Last Modified: Sat, 26 Dec 2026 22:49:01 GMT  
		Size: 741.8 KB (741802 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca00bd141797f6d1ddaf06230219b0f68e251e84a53c6878058de91de0222c8a`  
		Last Modified: Sat, 26 Dec 2026 22:49:02 GMT  
		Size: 12.7 MB (12721361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e98a2fb8bac3080930cf6b5d9c561e8cdba4a96d67d67f9639d9c832a21630fa`  
		Last Modified: Sat, 26 Dec 2026 22:49:02 GMT  
		Size: 92.2 KB (92186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f61e876d90b816459fecbec461f5fc57f507d33bcf35ca311aac30a5866edae`  
		Last Modified: Sat, 26 Dec 2026 22:49:05 GMT  
		Size: 146.7 MB (146745225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d3a04f740593db6a122ceea30717ccdf7518f1b274aec090f278fea311147ec`  
		Last Modified: Sat, 26 Dec 2026 22:49:03 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6a2b1dfdadf5b991a09629306ac8204d9b405f8729b8262cb8314bf30e7ff10`  
		Last Modified: Sat, 26 Dec 2026 23:10:32 GMT  
		Size: 127.9 MB (127875850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af67f9c80da9d5f783538242b918d9d609537079187bfdca52ccbf4b253abd42`  
		Last Modified: Sat, 26 Dec 2026 23:10:28 GMT  
		Size: 421.7 KB (421667 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d4c8249e06b94f1931fe15b4f05fa6acb94b4db37541278cac028f5d2972c1`  
		Last Modified: Sat, 26 Dec 2026 23:10:29 GMT  
		Size: 130.9 KB (130908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b06b45c669e069daa88db32fa18a0854e30f4291913951563a7d6b255e5c7335`  
		Last Modified: Sat, 26 Dec 2026 23:10:30 GMT  
		Size: 26.2 MB (26168205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:latest` - unknown; unknown

```console
$ docker pull ros@sha256:f5e8aeebebf8ec222bf9219814104b2ec6b7c021559414a10a54c8c839d5df80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.6 MB (29567460 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70f0e37670387d7776f5b8f54b94a4b38bf220db79b594d398e423d60f6aba62`

```dockerfile
```

-	Layers:
	-	`sha256:b39f1dc5554a611c65162566216ee92f884fbc85176b5cd09697b92874044f8d`  
		Last Modified: Sat, 26 Dec 2026 23:10:30 GMT  
		Size: 29.6 MB (29550005 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:525249ef4858aba6e615cca933246eb1f1afd18c9e9e905a96a07df66d58ff5b`  
		Last Modified: Sat, 26 Dec 2026 23:10:28 GMT  
		Size: 17.5 KB (17455 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:latest` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:e4a616fab5bc5d062444e950096f8f85084ac942bc8ce4f114a84bec2b741a86
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **341.6 MB (341601185 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f29da71b36bfc19480d3f25a33740f13935713652d32bec560b15319f9b20c2`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Sat, 26 Dec 2026 22:46:00 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:46:35 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:46:38 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.resolute_all.deb     && echo "e70bc980395f4a3b366b9c5e7f8f9b4d63a4064fb115f6ff3bc52f7faa02ef69 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:48:36 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:48:36 GMT
ENV ROS_DISTRO=lyrical
# Sat, 26 Dec 2026 22:48:36 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:48:36 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 23:15:28 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:15:31 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 23:15:35 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:16:38 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:845c5ec3c127d5ab6203b57e051fcc12e3120a46159ea805bd21bf6e9c1093e8`  
		Last Modified: Sat, 26 Dec 2026 22:49:21 GMT  
		Size: 742.3 KB (742293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bf8ce3af354674e5de7151b99c160f704fe1a021f2429d2391cd9f86ec749e4`  
		Last Modified: Sat, 26 Dec 2026 22:49:22 GMT  
		Size: 12.9 MB (12904072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb35596ee0b16c30e88d2436729102267b7cb6a476a496be9b6640165dae7012`  
		Last Modified: Sat, 26 Dec 2026 22:49:21 GMT  
		Size: 92.6 KB (92639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d9e80ee7c706992e60dd9ab4db77e7e98154be3dad6202580c71e0aa5726d2b`  
		Last Modified: Sat, 26 Dec 2026 22:49:25 GMT  
		Size: 139.9 MB (139854151 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a6e886f835180635a5ff1b39b8f357d1b97aff330055cc21d2ec8264a9061db`  
		Last Modified: Sat, 26 Dec 2026 22:49:23 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f085623592b93f210c36cf7e919c308f3593462cabf5784f2d598e2c1675d919`  
		Last Modified: Sat, 26 Dec 2026 23:17:38 GMT  
		Size: 121.2 MB (121230911 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c7471a311365e5c25d0ab3188967b4e0dedc10abf4b00fe036e85a7219f996d`  
		Last Modified: Sat, 26 Dec 2026 23:17:35 GMT  
		Size: 421.7 KB (421678 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8534005b4fe90a6a951395470f9b7a70a2442933f6d1d3381602b1180b0c1e2b`  
		Last Modified: Sat, 26 Dec 2026 23:17:35 GMT  
		Size: 130.9 KB (130910 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:294e4e40104c9260469a818aa9319148e9bc6c04338eb6ff5c9c237c90948bc9`  
		Last Modified: Sat, 26 Dec 2026 23:17:36 GMT  
		Size: 25.1 MB (25076772 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:latest` - unknown; unknown

```console
$ docker pull ros@sha256:a1f4b5fd7424349dcd3a5688af3dac202a4b95aa39c6eb09454009c93e5e7ad8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.6 MB (29630775 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:29ac69c072a5cbf6a8ff231b231c2a9cedaf2b3c913207f469f8b88c2457d23a`

```dockerfile
```

-	Layers:
	-	`sha256:d4c1549ffb40c5f3dff3bbfaa7c9f33997279c5d8bae20bb79a609b6df50c6b5`  
		Last Modified: Sat, 26 Dec 2026 23:17:36 GMT  
		Size: 29.6 MB (29613172 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6a5975a7e6abd521a2a2666e0d8becf124858b78fbdcd046d7f508f7d7676e0a`  
		Last Modified: Sat, 26 Dec 2026 23:17:35 GMT  
		Size: 17.6 KB (17603 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:lyrical`

```console
$ docker pull ros@sha256:fcc6bb91c41241d25100fd7129cc3d290de08d43befef14f6fa091c7ff4bfed5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:lyrical` - linux; amd64

```console
$ docker pull ros@sha256:dd8f56c89c992f029f9763a542ed58fd305643c1563fc548ffc636ce366e2ee6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **357.1 MB (357065212 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0491c272c489199ac55b6e443e0ec10e54fc07d11b1ed48fa32d186dde10d8b`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Sat, 26 Dec 2026 22:45:04 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:43 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:47 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.resolute_all.deb     && echo "e70bc980395f4a3b366b9c5e7f8f9b4d63a4064fb115f6ff3bc52f7faa02ef69 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:13 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:48:13 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:48:13 GMT
ENV ROS_DISTRO=lyrical
# Sat, 26 Dec 2026 22:48:13 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:14 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:48:14 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:48:14 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 23:08:30 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:08:32 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 23:08:36 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:09:36 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7cb508ec39878cbfb714fd1f5ed6234a41dd3b850aea2b3c2db94297676f7f1`  
		Last Modified: Sat, 26 Dec 2026 22:49:01 GMT  
		Size: 741.8 KB (741802 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca00bd141797f6d1ddaf06230219b0f68e251e84a53c6878058de91de0222c8a`  
		Last Modified: Sat, 26 Dec 2026 22:49:02 GMT  
		Size: 12.7 MB (12721361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e98a2fb8bac3080930cf6b5d9c561e8cdba4a96d67d67f9639d9c832a21630fa`  
		Last Modified: Sat, 26 Dec 2026 22:49:02 GMT  
		Size: 92.2 KB (92186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f61e876d90b816459fecbec461f5fc57f507d33bcf35ca311aac30a5866edae`  
		Last Modified: Sat, 26 Dec 2026 22:49:05 GMT  
		Size: 146.7 MB (146745225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d3a04f740593db6a122ceea30717ccdf7518f1b274aec090f278fea311147ec`  
		Last Modified: Sat, 26 Dec 2026 22:49:03 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6a2b1dfdadf5b991a09629306ac8204d9b405f8729b8262cb8314bf30e7ff10`  
		Last Modified: Sat, 26 Dec 2026 23:10:32 GMT  
		Size: 127.9 MB (127875850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af67f9c80da9d5f783538242b918d9d609537079187bfdca52ccbf4b253abd42`  
		Last Modified: Sat, 26 Dec 2026 23:10:28 GMT  
		Size: 421.7 KB (421667 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d4c8249e06b94f1931fe15b4f05fa6acb94b4db37541278cac028f5d2972c1`  
		Last Modified: Sat, 26 Dec 2026 23:10:29 GMT  
		Size: 130.9 KB (130908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b06b45c669e069daa88db32fa18a0854e30f4291913951563a7d6b255e5c7335`  
		Last Modified: Sat, 26 Dec 2026 23:10:30 GMT  
		Size: 26.2 MB (26168205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical` - unknown; unknown

```console
$ docker pull ros@sha256:f5e8aeebebf8ec222bf9219814104b2ec6b7c021559414a10a54c8c839d5df80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.6 MB (29567460 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70f0e37670387d7776f5b8f54b94a4b38bf220db79b594d398e423d60f6aba62`

```dockerfile
```

-	Layers:
	-	`sha256:b39f1dc5554a611c65162566216ee92f884fbc85176b5cd09697b92874044f8d`  
		Last Modified: Sat, 26 Dec 2026 23:10:30 GMT  
		Size: 29.6 MB (29550005 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:525249ef4858aba6e615cca933246eb1f1afd18c9e9e905a96a07df66d58ff5b`  
		Last Modified: Sat, 26 Dec 2026 23:10:28 GMT  
		Size: 17.5 KB (17455 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:lyrical` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:e4a616fab5bc5d062444e950096f8f85084ac942bc8ce4f114a84bec2b741a86
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **341.6 MB (341601185 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f29da71b36bfc19480d3f25a33740f13935713652d32bec560b15319f9b20c2`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Sat, 26 Dec 2026 22:46:00 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:46:35 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:46:38 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.resolute_all.deb     && echo "e70bc980395f4a3b366b9c5e7f8f9b4d63a4064fb115f6ff3bc52f7faa02ef69 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:48:36 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:48:36 GMT
ENV ROS_DISTRO=lyrical
# Sat, 26 Dec 2026 22:48:36 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:48:36 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 23:15:28 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:15:31 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 23:15:35 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:16:38 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:845c5ec3c127d5ab6203b57e051fcc12e3120a46159ea805bd21bf6e9c1093e8`  
		Last Modified: Sat, 26 Dec 2026 22:49:21 GMT  
		Size: 742.3 KB (742293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bf8ce3af354674e5de7151b99c160f704fe1a021f2429d2391cd9f86ec749e4`  
		Last Modified: Sat, 26 Dec 2026 22:49:22 GMT  
		Size: 12.9 MB (12904072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb35596ee0b16c30e88d2436729102267b7cb6a476a496be9b6640165dae7012`  
		Last Modified: Sat, 26 Dec 2026 22:49:21 GMT  
		Size: 92.6 KB (92639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d9e80ee7c706992e60dd9ab4db77e7e98154be3dad6202580c71e0aa5726d2b`  
		Last Modified: Sat, 26 Dec 2026 22:49:25 GMT  
		Size: 139.9 MB (139854151 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a6e886f835180635a5ff1b39b8f357d1b97aff330055cc21d2ec8264a9061db`  
		Last Modified: Sat, 26 Dec 2026 22:49:23 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f085623592b93f210c36cf7e919c308f3593462cabf5784f2d598e2c1675d919`  
		Last Modified: Sat, 26 Dec 2026 23:17:38 GMT  
		Size: 121.2 MB (121230911 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c7471a311365e5c25d0ab3188967b4e0dedc10abf4b00fe036e85a7219f996d`  
		Last Modified: Sat, 26 Dec 2026 23:17:35 GMT  
		Size: 421.7 KB (421678 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8534005b4fe90a6a951395470f9b7a70a2442933f6d1d3381602b1180b0c1e2b`  
		Last Modified: Sat, 26 Dec 2026 23:17:35 GMT  
		Size: 130.9 KB (130910 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:294e4e40104c9260469a818aa9319148e9bc6c04338eb6ff5c9c237c90948bc9`  
		Last Modified: Sat, 26 Dec 2026 23:17:36 GMT  
		Size: 25.1 MB (25076772 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical` - unknown; unknown

```console
$ docker pull ros@sha256:a1f4b5fd7424349dcd3a5688af3dac202a4b95aa39c6eb09454009c93e5e7ad8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.6 MB (29630775 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:29ac69c072a5cbf6a8ff231b231c2a9cedaf2b3c913207f469f8b88c2457d23a`

```dockerfile
```

-	Layers:
	-	`sha256:d4c1549ffb40c5f3dff3bbfaa7c9f33997279c5d8bae20bb79a609b6df50c6b5`  
		Last Modified: Sat, 26 Dec 2026 23:17:36 GMT  
		Size: 29.6 MB (29613172 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6a5975a7e6abd521a2a2666e0d8becf124858b78fbdcd046d7f508f7d7676e0a`  
		Last Modified: Sat, 26 Dec 2026 23:17:35 GMT  
		Size: 17.6 KB (17603 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:lyrical-perception`

```console
$ docker pull ros@sha256:d1df9b6018bbd64880d58bb8f86e55d087db6bd28bfb25c524c0c3db0de15fea
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:lyrical-perception` - linux; amd64

```console
$ docker pull ros@sha256:97064008964b6a5af51370abee8ffb9e75e8c8af04905bc5841bdc73d450f3c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 GB (1602737421 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61aab32c883276acb3910ad0a6d652840541ca1337a85e6b1719662b52464642`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Sat, 26 Dec 2026 22:45:04 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:43 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:47 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.resolute_all.deb     && echo "e70bc980395f4a3b366b9c5e7f8f9b4d63a4064fb115f6ff3bc52f7faa02ef69 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:13 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:48:13 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:48:13 GMT
ENV ROS_DISTRO=lyrical
# Sat, 26 Dec 2026 22:48:13 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:14 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:48:14 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:48:14 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 23:08:30 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:08:32 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 23:08:36 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:09:36 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sun, 27 Dec 2026 00:23:08 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-perception=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7cb508ec39878cbfb714fd1f5ed6234a41dd3b850aea2b3c2db94297676f7f1`  
		Last Modified: Sat, 26 Dec 2026 22:49:01 GMT  
		Size: 741.8 KB (741802 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca00bd141797f6d1ddaf06230219b0f68e251e84a53c6878058de91de0222c8a`  
		Last Modified: Sat, 26 Dec 2026 22:49:02 GMT  
		Size: 12.7 MB (12721361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e98a2fb8bac3080930cf6b5d9c561e8cdba4a96d67d67f9639d9c832a21630fa`  
		Last Modified: Sat, 26 Dec 2026 22:49:02 GMT  
		Size: 92.2 KB (92186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f61e876d90b816459fecbec461f5fc57f507d33bcf35ca311aac30a5866edae`  
		Last Modified: Sat, 26 Dec 2026 22:49:05 GMT  
		Size: 146.7 MB (146745225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d3a04f740593db6a122ceea30717ccdf7518f1b274aec090f278fea311147ec`  
		Last Modified: Sat, 26 Dec 2026 22:49:03 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6a2b1dfdadf5b991a09629306ac8204d9b405f8729b8262cb8314bf30e7ff10`  
		Last Modified: Sat, 26 Dec 2026 23:10:32 GMT  
		Size: 127.9 MB (127875850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af67f9c80da9d5f783538242b918d9d609537079187bfdca52ccbf4b253abd42`  
		Last Modified: Sat, 26 Dec 2026 23:10:28 GMT  
		Size: 421.7 KB (421667 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d4c8249e06b94f1931fe15b4f05fa6acb94b4db37541278cac028f5d2972c1`  
		Last Modified: Sat, 26 Dec 2026 23:10:29 GMT  
		Size: 130.9 KB (130908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b06b45c669e069daa88db32fa18a0854e30f4291913951563a7d6b255e5c7335`  
		Last Modified: Sat, 26 Dec 2026 23:10:30 GMT  
		Size: 26.2 MB (26168205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d9ff59bf7dd06c8d82337dc84d85941316a5d96f1ab9d983e76e415a0055936`  
		Last Modified: Sun, 27 Dec 2026 00:27:05 GMT  
		Size: 1.2 GB (1245672209 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-perception` - unknown; unknown

```console
$ docker pull ros@sha256:5a71520e6c8b901d65ecb1321c59fa02e8f4fa8c1f5e6b99e17ddcf5c7e2bacb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.4 MB (65404667 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:52828370b13c629fcef115fb3430fbaf4d23fe13423e04e8ed3175250c5edd5e`

```dockerfile
```

-	Layers:
	-	`sha256:250577d650ecd52a9bcdffe171ab73714b4313848320aca9749efb82cf4a3e19`  
		Last Modified: Sun, 27 Dec 2026 00:26:47 GMT  
		Size: 65.4 MB (65394972 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c0e933bda393ce75ba23fb7a40260e6ea90af3b0ba7f7cfe34a605ffe1815069`  
		Last Modified: Sun, 27 Dec 2026 00:26:44 GMT  
		Size: 9.7 KB (9695 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:lyrical-perception` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:bebc161126bf9dc1c56a9c7202af5631ca409cfcd09867db54a4b9f7d7329bd5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.5 GB (1543962523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0871822df6ef7388f0523b768b8e4ed0b184102f4a663e9d5d449c1f74a3fe3a`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Sat, 26 Dec 2026 22:46:00 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:46:35 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:46:38 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.resolute_all.deb     && echo "e70bc980395f4a3b366b9c5e7f8f9b4d63a4064fb115f6ff3bc52f7faa02ef69 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:48:36 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:48:36 GMT
ENV ROS_DISTRO=lyrical
# Sat, 26 Dec 2026 22:48:36 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:48:36 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 23:15:28 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:15:31 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 23:15:35 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:16:38 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sun, 27 Dec 2026 00:23:08 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-perception=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:845c5ec3c127d5ab6203b57e051fcc12e3120a46159ea805bd21bf6e9c1093e8`  
		Last Modified: Sat, 26 Dec 2026 22:49:21 GMT  
		Size: 742.3 KB (742293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bf8ce3af354674e5de7151b99c160f704fe1a021f2429d2391cd9f86ec749e4`  
		Last Modified: Sat, 26 Dec 2026 22:49:22 GMT  
		Size: 12.9 MB (12904072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb35596ee0b16c30e88d2436729102267b7cb6a476a496be9b6640165dae7012`  
		Last Modified: Sat, 26 Dec 2026 22:49:21 GMT  
		Size: 92.6 KB (92639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d9e80ee7c706992e60dd9ab4db77e7e98154be3dad6202580c71e0aa5726d2b`  
		Last Modified: Sat, 26 Dec 2026 22:49:25 GMT  
		Size: 139.9 MB (139854151 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a6e886f835180635a5ff1b39b8f357d1b97aff330055cc21d2ec8264a9061db`  
		Last Modified: Sat, 26 Dec 2026 22:49:23 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f085623592b93f210c36cf7e919c308f3593462cabf5784f2d598e2c1675d919`  
		Last Modified: Sat, 26 Dec 2026 23:17:38 GMT  
		Size: 121.2 MB (121230911 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c7471a311365e5c25d0ab3188967b4e0dedc10abf4b00fe036e85a7219f996d`  
		Last Modified: Sat, 26 Dec 2026 23:17:35 GMT  
		Size: 421.7 KB (421678 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8534005b4fe90a6a951395470f9b7a70a2442933f6d1d3381602b1180b0c1e2b`  
		Last Modified: Sat, 26 Dec 2026 23:17:35 GMT  
		Size: 130.9 KB (130910 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:294e4e40104c9260469a818aa9319148e9bc6c04338eb6ff5c9c237c90948bc9`  
		Last Modified: Sat, 26 Dec 2026 23:17:36 GMT  
		Size: 25.1 MB (25076772 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35e7cfeb5375f2b3a1f22a512e5d55999b6abf9a17a6d6912efb0b70fb3da37b`  
		Last Modified: Sun, 27 Dec 2026 00:27:25 GMT  
		Size: 1.2 GB (1202361338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-perception` - unknown; unknown

```console
$ docker pull ros@sha256:154382629ba7814460362262ee9deab14d49019a7b36884370a5dab175ebbd30
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.3 MB (65317202 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:013d349bb1df2133f9fdb770dc0bee3c58509f4758f0f1475fb55d79424b799b`

```dockerfile
```

-	Layers:
	-	`sha256:3f131bb062d36bd0f88b5c435b44865cd121e67183fd5950e0e3f7f61e774198`  
		Last Modified: Sun, 27 Dec 2026 00:27:06 GMT  
		Size: 65.3 MB (65307427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:75b8d66f9e2be6a99e46bec07a924291719be341575b68b611c83f201d994dfa`  
		Last Modified: Sun, 27 Dec 2026 00:27:03 GMT  
		Size: 9.8 KB (9775 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:lyrical-perception-resolute`

```console
$ docker pull ros@sha256:d1df9b6018bbd64880d58bb8f86e55d087db6bd28bfb25c524c0c3db0de15fea
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:lyrical-perception-resolute` - linux; amd64

```console
$ docker pull ros@sha256:97064008964b6a5af51370abee8ffb9e75e8c8af04905bc5841bdc73d450f3c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 GB (1602737421 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61aab32c883276acb3910ad0a6d652840541ca1337a85e6b1719662b52464642`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Sat, 26 Dec 2026 22:45:04 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:43 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:47 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.resolute_all.deb     && echo "e70bc980395f4a3b366b9c5e7f8f9b4d63a4064fb115f6ff3bc52f7faa02ef69 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:13 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:48:13 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:48:13 GMT
ENV ROS_DISTRO=lyrical
# Sat, 26 Dec 2026 22:48:13 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:14 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:48:14 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:48:14 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 23:08:30 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:08:32 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 23:08:36 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:09:36 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sun, 27 Dec 2026 00:23:08 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-perception=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7cb508ec39878cbfb714fd1f5ed6234a41dd3b850aea2b3c2db94297676f7f1`  
		Last Modified: Sat, 26 Dec 2026 22:49:01 GMT  
		Size: 741.8 KB (741802 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca00bd141797f6d1ddaf06230219b0f68e251e84a53c6878058de91de0222c8a`  
		Last Modified: Sat, 26 Dec 2026 22:49:02 GMT  
		Size: 12.7 MB (12721361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e98a2fb8bac3080930cf6b5d9c561e8cdba4a96d67d67f9639d9c832a21630fa`  
		Last Modified: Sat, 26 Dec 2026 22:49:02 GMT  
		Size: 92.2 KB (92186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f61e876d90b816459fecbec461f5fc57f507d33bcf35ca311aac30a5866edae`  
		Last Modified: Sat, 26 Dec 2026 22:49:05 GMT  
		Size: 146.7 MB (146745225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d3a04f740593db6a122ceea30717ccdf7518f1b274aec090f278fea311147ec`  
		Last Modified: Sat, 26 Dec 2026 22:49:03 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6a2b1dfdadf5b991a09629306ac8204d9b405f8729b8262cb8314bf30e7ff10`  
		Last Modified: Sat, 26 Dec 2026 23:10:32 GMT  
		Size: 127.9 MB (127875850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af67f9c80da9d5f783538242b918d9d609537079187bfdca52ccbf4b253abd42`  
		Last Modified: Sat, 26 Dec 2026 23:10:28 GMT  
		Size: 421.7 KB (421667 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d4c8249e06b94f1931fe15b4f05fa6acb94b4db37541278cac028f5d2972c1`  
		Last Modified: Sat, 26 Dec 2026 23:10:29 GMT  
		Size: 130.9 KB (130908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b06b45c669e069daa88db32fa18a0854e30f4291913951563a7d6b255e5c7335`  
		Last Modified: Sat, 26 Dec 2026 23:10:30 GMT  
		Size: 26.2 MB (26168205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d9ff59bf7dd06c8d82337dc84d85941316a5d96f1ab9d983e76e415a0055936`  
		Last Modified: Sun, 27 Dec 2026 00:27:05 GMT  
		Size: 1.2 GB (1245672209 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-perception-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:5a71520e6c8b901d65ecb1321c59fa02e8f4fa8c1f5e6b99e17ddcf5c7e2bacb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.4 MB (65404667 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:52828370b13c629fcef115fb3430fbaf4d23fe13423e04e8ed3175250c5edd5e`

```dockerfile
```

-	Layers:
	-	`sha256:250577d650ecd52a9bcdffe171ab73714b4313848320aca9749efb82cf4a3e19`  
		Last Modified: Sun, 27 Dec 2026 00:26:47 GMT  
		Size: 65.4 MB (65394972 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c0e933bda393ce75ba23fb7a40260e6ea90af3b0ba7f7cfe34a605ffe1815069`  
		Last Modified: Sun, 27 Dec 2026 00:26:44 GMT  
		Size: 9.7 KB (9695 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:lyrical-perception-resolute` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:bebc161126bf9dc1c56a9c7202af5631ca409cfcd09867db54a4b9f7d7329bd5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.5 GB (1543962523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0871822df6ef7388f0523b768b8e4ed0b184102f4a663e9d5d449c1f74a3fe3a`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Sat, 26 Dec 2026 22:46:00 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:46:35 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:46:38 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.resolute_all.deb     && echo "e70bc980395f4a3b366b9c5e7f8f9b4d63a4064fb115f6ff3bc52f7faa02ef69 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:48:36 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:48:36 GMT
ENV ROS_DISTRO=lyrical
# Sat, 26 Dec 2026 22:48:36 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:48:36 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 23:15:28 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:15:31 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 23:15:35 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:16:38 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sun, 27 Dec 2026 00:23:08 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-perception=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:845c5ec3c127d5ab6203b57e051fcc12e3120a46159ea805bd21bf6e9c1093e8`  
		Last Modified: Sat, 26 Dec 2026 22:49:21 GMT  
		Size: 742.3 KB (742293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bf8ce3af354674e5de7151b99c160f704fe1a021f2429d2391cd9f86ec749e4`  
		Last Modified: Sat, 26 Dec 2026 22:49:22 GMT  
		Size: 12.9 MB (12904072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb35596ee0b16c30e88d2436729102267b7cb6a476a496be9b6640165dae7012`  
		Last Modified: Sat, 26 Dec 2026 22:49:21 GMT  
		Size: 92.6 KB (92639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d9e80ee7c706992e60dd9ab4db77e7e98154be3dad6202580c71e0aa5726d2b`  
		Last Modified: Sat, 26 Dec 2026 22:49:25 GMT  
		Size: 139.9 MB (139854151 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a6e886f835180635a5ff1b39b8f357d1b97aff330055cc21d2ec8264a9061db`  
		Last Modified: Sat, 26 Dec 2026 22:49:23 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f085623592b93f210c36cf7e919c308f3593462cabf5784f2d598e2c1675d919`  
		Last Modified: Sat, 26 Dec 2026 23:17:38 GMT  
		Size: 121.2 MB (121230911 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c7471a311365e5c25d0ab3188967b4e0dedc10abf4b00fe036e85a7219f996d`  
		Last Modified: Sat, 26 Dec 2026 23:17:35 GMT  
		Size: 421.7 KB (421678 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8534005b4fe90a6a951395470f9b7a70a2442933f6d1d3381602b1180b0c1e2b`  
		Last Modified: Sat, 26 Dec 2026 23:17:35 GMT  
		Size: 130.9 KB (130910 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:294e4e40104c9260469a818aa9319148e9bc6c04338eb6ff5c9c237c90948bc9`  
		Last Modified: Sat, 26 Dec 2026 23:17:36 GMT  
		Size: 25.1 MB (25076772 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35e7cfeb5375f2b3a1f22a512e5d55999b6abf9a17a6d6912efb0b70fb3da37b`  
		Last Modified: Sun, 27 Dec 2026 00:27:25 GMT  
		Size: 1.2 GB (1202361338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-perception-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:154382629ba7814460362262ee9deab14d49019a7b36884370a5dab175ebbd30
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.3 MB (65317202 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:013d349bb1df2133f9fdb770dc0bee3c58509f4758f0f1475fb55d79424b799b`

```dockerfile
```

-	Layers:
	-	`sha256:3f131bb062d36bd0f88b5c435b44865cd121e67183fd5950e0e3f7f61e774198`  
		Last Modified: Sun, 27 Dec 2026 00:27:06 GMT  
		Size: 65.3 MB (65307427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:75b8d66f9e2be6a99e46bec07a924291719be341575b68b611c83f201d994dfa`  
		Last Modified: Sun, 27 Dec 2026 00:27:03 GMT  
		Size: 9.8 KB (9775 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:lyrical-ros-base`

```console
$ docker pull ros@sha256:fcc6bb91c41241d25100fd7129cc3d290de08d43befef14f6fa091c7ff4bfed5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:lyrical-ros-base` - linux; amd64

```console
$ docker pull ros@sha256:dd8f56c89c992f029f9763a542ed58fd305643c1563fc548ffc636ce366e2ee6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **357.1 MB (357065212 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0491c272c489199ac55b6e443e0ec10e54fc07d11b1ed48fa32d186dde10d8b`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Sat, 26 Dec 2026 22:45:04 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:43 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:47 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.resolute_all.deb     && echo "e70bc980395f4a3b366b9c5e7f8f9b4d63a4064fb115f6ff3bc52f7faa02ef69 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:13 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:48:13 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:48:13 GMT
ENV ROS_DISTRO=lyrical
# Sat, 26 Dec 2026 22:48:13 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:14 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:48:14 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:48:14 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 23:08:30 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:08:32 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 23:08:36 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:09:36 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7cb508ec39878cbfb714fd1f5ed6234a41dd3b850aea2b3c2db94297676f7f1`  
		Last Modified: Sat, 26 Dec 2026 22:49:01 GMT  
		Size: 741.8 KB (741802 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca00bd141797f6d1ddaf06230219b0f68e251e84a53c6878058de91de0222c8a`  
		Last Modified: Sat, 26 Dec 2026 22:49:02 GMT  
		Size: 12.7 MB (12721361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e98a2fb8bac3080930cf6b5d9c561e8cdba4a96d67d67f9639d9c832a21630fa`  
		Last Modified: Sat, 26 Dec 2026 22:49:02 GMT  
		Size: 92.2 KB (92186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f61e876d90b816459fecbec461f5fc57f507d33bcf35ca311aac30a5866edae`  
		Last Modified: Sat, 26 Dec 2026 22:49:05 GMT  
		Size: 146.7 MB (146745225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d3a04f740593db6a122ceea30717ccdf7518f1b274aec090f278fea311147ec`  
		Last Modified: Sat, 26 Dec 2026 22:49:03 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6a2b1dfdadf5b991a09629306ac8204d9b405f8729b8262cb8314bf30e7ff10`  
		Last Modified: Sat, 26 Dec 2026 23:10:32 GMT  
		Size: 127.9 MB (127875850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af67f9c80da9d5f783538242b918d9d609537079187bfdca52ccbf4b253abd42`  
		Last Modified: Sat, 26 Dec 2026 23:10:28 GMT  
		Size: 421.7 KB (421667 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d4c8249e06b94f1931fe15b4f05fa6acb94b4db37541278cac028f5d2972c1`  
		Last Modified: Sat, 26 Dec 2026 23:10:29 GMT  
		Size: 130.9 KB (130908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b06b45c669e069daa88db32fa18a0854e30f4291913951563a7d6b255e5c7335`  
		Last Modified: Sat, 26 Dec 2026 23:10:30 GMT  
		Size: 26.2 MB (26168205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-ros-base` - unknown; unknown

```console
$ docker pull ros@sha256:f5e8aeebebf8ec222bf9219814104b2ec6b7c021559414a10a54c8c839d5df80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.6 MB (29567460 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70f0e37670387d7776f5b8f54b94a4b38bf220db79b594d398e423d60f6aba62`

```dockerfile
```

-	Layers:
	-	`sha256:b39f1dc5554a611c65162566216ee92f884fbc85176b5cd09697b92874044f8d`  
		Last Modified: Sat, 26 Dec 2026 23:10:30 GMT  
		Size: 29.6 MB (29550005 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:525249ef4858aba6e615cca933246eb1f1afd18c9e9e905a96a07df66d58ff5b`  
		Last Modified: Sat, 26 Dec 2026 23:10:28 GMT  
		Size: 17.5 KB (17455 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:lyrical-ros-base` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:e4a616fab5bc5d062444e950096f8f85084ac942bc8ce4f114a84bec2b741a86
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **341.6 MB (341601185 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f29da71b36bfc19480d3f25a33740f13935713652d32bec560b15319f9b20c2`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Sat, 26 Dec 2026 22:46:00 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:46:35 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:46:38 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.resolute_all.deb     && echo "e70bc980395f4a3b366b9c5e7f8f9b4d63a4064fb115f6ff3bc52f7faa02ef69 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:48:36 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:48:36 GMT
ENV ROS_DISTRO=lyrical
# Sat, 26 Dec 2026 22:48:36 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:48:36 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 23:15:28 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:15:31 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 23:15:35 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:16:38 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:845c5ec3c127d5ab6203b57e051fcc12e3120a46159ea805bd21bf6e9c1093e8`  
		Last Modified: Sat, 26 Dec 2026 22:49:21 GMT  
		Size: 742.3 KB (742293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bf8ce3af354674e5de7151b99c160f704fe1a021f2429d2391cd9f86ec749e4`  
		Last Modified: Sat, 26 Dec 2026 22:49:22 GMT  
		Size: 12.9 MB (12904072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb35596ee0b16c30e88d2436729102267b7cb6a476a496be9b6640165dae7012`  
		Last Modified: Sat, 26 Dec 2026 22:49:21 GMT  
		Size: 92.6 KB (92639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d9e80ee7c706992e60dd9ab4db77e7e98154be3dad6202580c71e0aa5726d2b`  
		Last Modified: Sat, 26 Dec 2026 22:49:25 GMT  
		Size: 139.9 MB (139854151 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a6e886f835180635a5ff1b39b8f357d1b97aff330055cc21d2ec8264a9061db`  
		Last Modified: Sat, 26 Dec 2026 22:49:23 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f085623592b93f210c36cf7e919c308f3593462cabf5784f2d598e2c1675d919`  
		Last Modified: Sat, 26 Dec 2026 23:17:38 GMT  
		Size: 121.2 MB (121230911 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c7471a311365e5c25d0ab3188967b4e0dedc10abf4b00fe036e85a7219f996d`  
		Last Modified: Sat, 26 Dec 2026 23:17:35 GMT  
		Size: 421.7 KB (421678 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8534005b4fe90a6a951395470f9b7a70a2442933f6d1d3381602b1180b0c1e2b`  
		Last Modified: Sat, 26 Dec 2026 23:17:35 GMT  
		Size: 130.9 KB (130910 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:294e4e40104c9260469a818aa9319148e9bc6c04338eb6ff5c9c237c90948bc9`  
		Last Modified: Sat, 26 Dec 2026 23:17:36 GMT  
		Size: 25.1 MB (25076772 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-ros-base` - unknown; unknown

```console
$ docker pull ros@sha256:a1f4b5fd7424349dcd3a5688af3dac202a4b95aa39c6eb09454009c93e5e7ad8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.6 MB (29630775 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:29ac69c072a5cbf6a8ff231b231c2a9cedaf2b3c913207f469f8b88c2457d23a`

```dockerfile
```

-	Layers:
	-	`sha256:d4c1549ffb40c5f3dff3bbfaa7c9f33997279c5d8bae20bb79a609b6df50c6b5`  
		Last Modified: Sat, 26 Dec 2026 23:17:36 GMT  
		Size: 29.6 MB (29613172 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6a5975a7e6abd521a2a2666e0d8becf124858b78fbdcd046d7f508f7d7676e0a`  
		Last Modified: Sat, 26 Dec 2026 23:17:35 GMT  
		Size: 17.6 KB (17603 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:lyrical-ros-base-resolute`

```console
$ docker pull ros@sha256:fcc6bb91c41241d25100fd7129cc3d290de08d43befef14f6fa091c7ff4bfed5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:lyrical-ros-base-resolute` - linux; amd64

```console
$ docker pull ros@sha256:dd8f56c89c992f029f9763a542ed58fd305643c1563fc548ffc636ce366e2ee6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **357.1 MB (357065212 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0491c272c489199ac55b6e443e0ec10e54fc07d11b1ed48fa32d186dde10d8b`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Sat, 26 Dec 2026 22:45:04 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:43 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:47 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.resolute_all.deb     && echo "e70bc980395f4a3b366b9c5e7f8f9b4d63a4064fb115f6ff3bc52f7faa02ef69 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:13 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:48:13 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:48:13 GMT
ENV ROS_DISTRO=lyrical
# Sat, 26 Dec 2026 22:48:13 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:14 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:48:14 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:48:14 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 23:08:30 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:08:32 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 23:08:36 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:09:36 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7cb508ec39878cbfb714fd1f5ed6234a41dd3b850aea2b3c2db94297676f7f1`  
		Last Modified: Sat, 26 Dec 2026 22:49:01 GMT  
		Size: 741.8 KB (741802 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca00bd141797f6d1ddaf06230219b0f68e251e84a53c6878058de91de0222c8a`  
		Last Modified: Sat, 26 Dec 2026 22:49:02 GMT  
		Size: 12.7 MB (12721361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e98a2fb8bac3080930cf6b5d9c561e8cdba4a96d67d67f9639d9c832a21630fa`  
		Last Modified: Sat, 26 Dec 2026 22:49:02 GMT  
		Size: 92.2 KB (92186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f61e876d90b816459fecbec461f5fc57f507d33bcf35ca311aac30a5866edae`  
		Last Modified: Sat, 26 Dec 2026 22:49:05 GMT  
		Size: 146.7 MB (146745225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d3a04f740593db6a122ceea30717ccdf7518f1b274aec090f278fea311147ec`  
		Last Modified: Sat, 26 Dec 2026 22:49:03 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6a2b1dfdadf5b991a09629306ac8204d9b405f8729b8262cb8314bf30e7ff10`  
		Last Modified: Sat, 26 Dec 2026 23:10:32 GMT  
		Size: 127.9 MB (127875850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af67f9c80da9d5f783538242b918d9d609537079187bfdca52ccbf4b253abd42`  
		Last Modified: Sat, 26 Dec 2026 23:10:28 GMT  
		Size: 421.7 KB (421667 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d4c8249e06b94f1931fe15b4f05fa6acb94b4db37541278cac028f5d2972c1`  
		Last Modified: Sat, 26 Dec 2026 23:10:29 GMT  
		Size: 130.9 KB (130908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b06b45c669e069daa88db32fa18a0854e30f4291913951563a7d6b255e5c7335`  
		Last Modified: Sat, 26 Dec 2026 23:10:30 GMT  
		Size: 26.2 MB (26168205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-ros-base-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:f5e8aeebebf8ec222bf9219814104b2ec6b7c021559414a10a54c8c839d5df80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.6 MB (29567460 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70f0e37670387d7776f5b8f54b94a4b38bf220db79b594d398e423d60f6aba62`

```dockerfile
```

-	Layers:
	-	`sha256:b39f1dc5554a611c65162566216ee92f884fbc85176b5cd09697b92874044f8d`  
		Last Modified: Sat, 26 Dec 2026 23:10:30 GMT  
		Size: 29.6 MB (29550005 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:525249ef4858aba6e615cca933246eb1f1afd18c9e9e905a96a07df66d58ff5b`  
		Last Modified: Sat, 26 Dec 2026 23:10:28 GMT  
		Size: 17.5 KB (17455 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:lyrical-ros-base-resolute` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:e4a616fab5bc5d062444e950096f8f85084ac942bc8ce4f114a84bec2b741a86
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **341.6 MB (341601185 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f29da71b36bfc19480d3f25a33740f13935713652d32bec560b15319f9b20c2`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Sat, 26 Dec 2026 22:46:00 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:46:35 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:46:38 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.resolute_all.deb     && echo "e70bc980395f4a3b366b9c5e7f8f9b4d63a4064fb115f6ff3bc52f7faa02ef69 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:48:36 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:48:36 GMT
ENV ROS_DISTRO=lyrical
# Sat, 26 Dec 2026 22:48:36 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:48:36 GMT
CMD ["bash"]
# Sat, 26 Dec 2026 23:15:28 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:15:31 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Sat, 26 Dec 2026 23:15:35 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Sat, 26 Dec 2026 23:16:38 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:845c5ec3c127d5ab6203b57e051fcc12e3120a46159ea805bd21bf6e9c1093e8`  
		Last Modified: Sat, 26 Dec 2026 22:49:21 GMT  
		Size: 742.3 KB (742293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bf8ce3af354674e5de7151b99c160f704fe1a021f2429d2391cd9f86ec749e4`  
		Last Modified: Sat, 26 Dec 2026 22:49:22 GMT  
		Size: 12.9 MB (12904072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb35596ee0b16c30e88d2436729102267b7cb6a476a496be9b6640165dae7012`  
		Last Modified: Sat, 26 Dec 2026 22:49:21 GMT  
		Size: 92.6 KB (92639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d9e80ee7c706992e60dd9ab4db77e7e98154be3dad6202580c71e0aa5726d2b`  
		Last Modified: Sat, 26 Dec 2026 22:49:25 GMT  
		Size: 139.9 MB (139854151 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a6e886f835180635a5ff1b39b8f357d1b97aff330055cc21d2ec8264a9061db`  
		Last Modified: Sat, 26 Dec 2026 22:49:23 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f085623592b93f210c36cf7e919c308f3593462cabf5784f2d598e2c1675d919`  
		Last Modified: Sat, 26 Dec 2026 23:17:38 GMT  
		Size: 121.2 MB (121230911 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c7471a311365e5c25d0ab3188967b4e0dedc10abf4b00fe036e85a7219f996d`  
		Last Modified: Sat, 26 Dec 2026 23:17:35 GMT  
		Size: 421.7 KB (421678 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8534005b4fe90a6a951395470f9b7a70a2442933f6d1d3381602b1180b0c1e2b`  
		Last Modified: Sat, 26 Dec 2026 23:17:35 GMT  
		Size: 130.9 KB (130910 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:294e4e40104c9260469a818aa9319148e9bc6c04338eb6ff5c9c237c90948bc9`  
		Last Modified: Sat, 26 Dec 2026 23:17:36 GMT  
		Size: 25.1 MB (25076772 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-ros-base-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:a1f4b5fd7424349dcd3a5688af3dac202a4b95aa39c6eb09454009c93e5e7ad8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.6 MB (29630775 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:29ac69c072a5cbf6a8ff231b231c2a9cedaf2b3c913207f469f8b88c2457d23a`

```dockerfile
```

-	Layers:
	-	`sha256:d4c1549ffb40c5f3dff3bbfaa7c9f33997279c5d8bae20bb79a609b6df50c6b5`  
		Last Modified: Sat, 26 Dec 2026 23:17:36 GMT  
		Size: 29.6 MB (29613172 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6a5975a7e6abd521a2a2666e0d8becf124858b78fbdcd046d7f508f7d7676e0a`  
		Last Modified: Sat, 26 Dec 2026 23:17:35 GMT  
		Size: 17.6 KB (17603 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:lyrical-ros-core`

```console
$ docker pull ros@sha256:f23796e56651cae1abfcace9f60d92874ff3fb55dffd20c205ae35ce2aea17ab
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:lyrical-ros-core` - linux; amd64

```console
$ docker pull ros@sha256:c2317d800a40b35d63bc9503cdd435c6fea7ffbce5d35b13c1e8248209b67543
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **202.5 MB (202468582 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b1d41e70ad6a1d5c8a88cbc181185a05e7b7ce11139c8f4820e40ac196a6fc80`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Sat, 26 Dec 2026 22:45:04 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:43 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:47 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.resolute_all.deb     && echo "e70bc980395f4a3b366b9c5e7f8f9b4d63a4064fb115f6ff3bc52f7faa02ef69 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:13 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:48:13 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:48:13 GMT
ENV ROS_DISTRO=lyrical
# Sat, 26 Dec 2026 22:48:13 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:14 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:48:14 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:48:14 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7cb508ec39878cbfb714fd1f5ed6234a41dd3b850aea2b3c2db94297676f7f1`  
		Last Modified: Sat, 26 Dec 2026 22:49:01 GMT  
		Size: 741.8 KB (741802 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca00bd141797f6d1ddaf06230219b0f68e251e84a53c6878058de91de0222c8a`  
		Last Modified: Sat, 26 Dec 2026 22:49:02 GMT  
		Size: 12.7 MB (12721361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e98a2fb8bac3080930cf6b5d9c561e8cdba4a96d67d67f9639d9c832a21630fa`  
		Last Modified: Sat, 26 Dec 2026 22:49:02 GMT  
		Size: 92.2 KB (92186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f61e876d90b816459fecbec461f5fc57f507d33bcf35ca311aac30a5866edae`  
		Last Modified: Sat, 26 Dec 2026 22:49:05 GMT  
		Size: 146.7 MB (146745225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d3a04f740593db6a122ceea30717ccdf7518f1b274aec090f278fea311147ec`  
		Last Modified: Sat, 26 Dec 2026 22:49:03 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-ros-core` - unknown; unknown

```console
$ docker pull ros@sha256:0c6f8172488860ca040c2f6330cf827683e00d0f8870e928614ac29ec97a17e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.1 MB (23065394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:625e7e27186bd4c01ca63fa8792175b06f18a280a1b5491f1ae4c4b6343ec402`

```dockerfile
```

-	Layers:
	-	`sha256:340e69c7bef1e472d327b247b9ef692edbd86762363928af1dcfa1380d2c3ece`  
		Last Modified: Sat, 26 Dec 2026 22:49:03 GMT  
		Size: 23.0 MB (23049807 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:331841198296dba30defc986178ea4e1c42dfea23a11618d77dc4303be0703f9`  
		Last Modified: Sat, 26 Dec 2026 22:49:02 GMT  
		Size: 15.6 KB (15587 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:lyrical-ros-core` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:1771d5dcbcea29a258f1e9e7b950dab8bfaf2e988ec35cfc6e4f5d685fa06d84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.7 MB (194740914 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d75b4df213b117aafb9b26f19efe2fd06b158cff767023bd9a18a48b6ffee584`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Sat, 26 Dec 2026 22:46:00 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:46:35 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:46:38 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.resolute_all.deb     && echo "e70bc980395f4a3b366b9c5e7f8f9b4d63a4064fb115f6ff3bc52f7faa02ef69 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:48:36 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:48:36 GMT
ENV ROS_DISTRO=lyrical
# Sat, 26 Dec 2026 22:48:36 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:48:36 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:845c5ec3c127d5ab6203b57e051fcc12e3120a46159ea805bd21bf6e9c1093e8`  
		Last Modified: Sat, 26 Dec 2026 22:49:21 GMT  
		Size: 742.3 KB (742293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bf8ce3af354674e5de7151b99c160f704fe1a021f2429d2391cd9f86ec749e4`  
		Last Modified: Sat, 26 Dec 2026 22:49:22 GMT  
		Size: 12.9 MB (12904072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb35596ee0b16c30e88d2436729102267b7cb6a476a496be9b6640165dae7012`  
		Last Modified: Sat, 26 Dec 2026 22:49:21 GMT  
		Size: 92.6 KB (92639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d9e80ee7c706992e60dd9ab4db77e7e98154be3dad6202580c71e0aa5726d2b`  
		Last Modified: Sat, 26 Dec 2026 22:49:25 GMT  
		Size: 139.9 MB (139854151 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a6e886f835180635a5ff1b39b8f357d1b97aff330055cc21d2ec8264a9061db`  
		Last Modified: Sat, 26 Dec 2026 22:49:23 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-ros-core` - unknown; unknown

```console
$ docker pull ros@sha256:54beca82d2f4547895f651f2815ce164dccb4a02beafaa2dd94d46a7f5a0eeb7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.0 MB (23038211 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:92ce384e92641be121db4fdfc370c0230e106200cbbff1d11ec38cbbfe52b103`

```dockerfile
```

-	Layers:
	-	`sha256:bf1e40ae328d1e1fc9c756feaeb107b8cacbcd112b2871270a874270d1dde8a9`  
		Last Modified: Sat, 26 Dec 2026 22:49:22 GMT  
		Size: 23.0 MB (23022499 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3d67a502d67264b45ce77380ef10cbd30247103557e8d0b54e884d16a2d85561`  
		Last Modified: Sat, 26 Dec 2026 22:49:21 GMT  
		Size: 15.7 KB (15712 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:lyrical-ros-core-resolute`

```console
$ docker pull ros@sha256:f23796e56651cae1abfcace9f60d92874ff3fb55dffd20c205ae35ce2aea17ab
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:lyrical-ros-core-resolute` - linux; amd64

```console
$ docker pull ros@sha256:c2317d800a40b35d63bc9503cdd435c6fea7ffbce5d35b13c1e8248209b67543
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **202.5 MB (202468582 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b1d41e70ad6a1d5c8a88cbc181185a05e7b7ce11139c8f4820e40ac196a6fc80`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Sat, 26 Dec 2026 22:45:04 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:43 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:45:47 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.resolute_all.deb     && echo "e70bc980395f4a3b366b9c5e7f8f9b4d63a4064fb115f6ff3bc52f7faa02ef69 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:13 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:48:13 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:48:13 GMT
ENV ROS_DISTRO=lyrical
# Sat, 26 Dec 2026 22:48:13 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:14 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:48:14 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:48:14 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7cb508ec39878cbfb714fd1f5ed6234a41dd3b850aea2b3c2db94297676f7f1`  
		Last Modified: Sat, 26 Dec 2026 22:49:01 GMT  
		Size: 741.8 KB (741802 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca00bd141797f6d1ddaf06230219b0f68e251e84a53c6878058de91de0222c8a`  
		Last Modified: Sat, 26 Dec 2026 22:49:02 GMT  
		Size: 12.7 MB (12721361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e98a2fb8bac3080930cf6b5d9c561e8cdba4a96d67d67f9639d9c832a21630fa`  
		Last Modified: Sat, 26 Dec 2026 22:49:02 GMT  
		Size: 92.2 KB (92186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f61e876d90b816459fecbec461f5fc57f507d33bcf35ca311aac30a5866edae`  
		Last Modified: Sat, 26 Dec 2026 22:49:05 GMT  
		Size: 146.7 MB (146745225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d3a04f740593db6a122ceea30717ccdf7518f1b274aec090f278fea311147ec`  
		Last Modified: Sat, 26 Dec 2026 22:49:03 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-ros-core-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:0c6f8172488860ca040c2f6330cf827683e00d0f8870e928614ac29ec97a17e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.1 MB (23065394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:625e7e27186bd4c01ca63fa8792175b06f18a280a1b5491f1ae4c4b6343ec402`

```dockerfile
```

-	Layers:
	-	`sha256:340e69c7bef1e472d327b247b9ef692edbd86762363928af1dcfa1380d2c3ece`  
		Last Modified: Sat, 26 Dec 2026 22:49:03 GMT  
		Size: 23.0 MB (23049807 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:331841198296dba30defc986178ea4e1c42dfea23a11618d77dc4303be0703f9`  
		Last Modified: Sat, 26 Dec 2026 22:49:02 GMT  
		Size: 15.6 KB (15587 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:lyrical-ros-core-resolute` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:1771d5dcbcea29a258f1e9e7b950dab8bfaf2e988ec35cfc6e4f5d685fa06d84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.7 MB (194740914 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d75b4df213b117aafb9b26f19efe2fd06b158cff767023bd9a18a48b6ffee584`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Sat, 26 Dec 2026 22:46:00 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:46:35 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:46:38 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.resolute_all.deb     && echo "e70bc980395f4a3b366b9c5e7f8f9b4d63a4064fb115f6ff3bc52f7faa02ef69 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:48:36 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:48:36 GMT
ENV ROS_DISTRO=lyrical
# Sat, 26 Dec 2026 22:48:36 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:48:36 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:48:36 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:845c5ec3c127d5ab6203b57e051fcc12e3120a46159ea805bd21bf6e9c1093e8`  
		Last Modified: Sat, 26 Dec 2026 22:49:21 GMT  
		Size: 742.3 KB (742293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bf8ce3af354674e5de7151b99c160f704fe1a021f2429d2391cd9f86ec749e4`  
		Last Modified: Sat, 26 Dec 2026 22:49:22 GMT  
		Size: 12.9 MB (12904072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb35596ee0b16c30e88d2436729102267b7cb6a476a496be9b6640165dae7012`  
		Last Modified: Sat, 26 Dec 2026 22:49:21 GMT  
		Size: 92.6 KB (92639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d9e80ee7c706992e60dd9ab4db77e7e98154be3dad6202580c71e0aa5726d2b`  
		Last Modified: Sat, 26 Dec 2026 22:49:25 GMT  
		Size: 139.9 MB (139854151 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a6e886f835180635a5ff1b39b8f357d1b97aff330055cc21d2ec8264a9061db`  
		Last Modified: Sat, 26 Dec 2026 22:49:23 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-ros-core-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:54beca82d2f4547895f651f2815ce164dccb4a02beafaa2dd94d46a7f5a0eeb7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.0 MB (23038211 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:92ce384e92641be121db4fdfc370c0230e106200cbbff1d11ec38cbbfe52b103`

```dockerfile
```

-	Layers:
	-	`sha256:bf1e40ae328d1e1fc9c756feaeb107b8cacbcd112b2871270a874270d1dde8a9`  
		Last Modified: Sat, 26 Dec 2026 22:49:22 GMT  
		Size: 23.0 MB (23022499 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3d67a502d67264b45ce77380ef10cbd30247103557e8d0b54e884d16a2d85561`  
		Last Modified: Sat, 26 Dec 2026 22:49:21 GMT  
		Size: 15.7 KB (15712 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:rolling`

```console
$ docker pull ros@sha256:302c8389cf66783fd1d00e66ee0a32b69d45a04efcfe25663c6b5f2845b3a7d4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:rolling` - linux; amd64

```console
$ docker pull ros@sha256:055b49c2b461054b64423276a4b76f7c5de334ebc27fd4e16c20b17ef1380622
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **342.3 MB (342257750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e42c0cfcdd5cbab5a66f7843905e138c3fb213c170670b4265202aee82be51da`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Wed, 02 Dec 2026 05:21:56 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:04 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:52 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:52 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:05 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:07 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:08 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:26 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-base=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f7905f2bb78366a9fcd3f2441ae27b647150dbd2a039c1f98604f731324e706`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 741.8 KB (741843 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6439eb80d0c47e049519f35c3984e0e953cd45486c60bfa4fbe2695e1d22b9a2`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 9.8 MB (9764637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef472a27a1a78319638a9ee77c69f13b4e137186b1afa17b51084612541ac536`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 91.9 KB (91869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:571db4aa318a3cdf7a320bda1bc45cb97697ea046aa6a0d54c947ba9b3182b74`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 138.1 MB (138118318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c80c4a24503caef34ddc9d6c5b65dd6b5ff7f62a2fca519ec0bd765c37e36272`  
		Last Modified: Wed, 02 Dec 2026 05:23:31 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:402c4e96f0e9effa696a2ba65147be0d97d690d23bb19a0a1607ef8fe15ab821`  
		Last Modified: Wed, 02 Dec 2026 06:23:25 GMT  
		Size: 124.9 MB (124908335 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fdf89793035d07bb9aeabb4bf48eddcb8ad4ddc02e29020b390242ee2690c48`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 371.1 KB (371104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1a28c4f6296299b4b52a79d101fc2cc2d342b3d48070ad6b97286292e186ee7`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 130.9 KB (130892 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e04fb53c539892b73b6b19c90766f1bb1089696669d41634142e36f50bd2973c`  
		Last Modified: Wed, 02 Dec 2026 06:23:23 GMT  
		Size: 26.0 MB (25962743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling` - unknown; unknown

```console
$ docker pull ros@sha256:176d5bc3c00d39e6493e4cf5f56fa4b48a96ed9e0be7419e9344f3311ea7f215
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.4 MB (29358133 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba7456781d08968e41cb7c3d11f1bebbc9023ab811394b73dc1f0557acddc29f`

```dockerfile
```

-	Layers:
	-	`sha256:9a89a44633cb4f26b52c51d3459cafedb28d862736600a709b4476b2893efa01`  
		Last Modified: Wed, 02 Dec 2026 06:23:23 GMT  
		Size: 29.3 MB (29340975 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:15e7fcde47e6e510255c5a541ea79762870357f1132382ebb7c0df3a7d4192ed`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 17.2 KB (17158 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:rolling` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:815f80b709f13c9829e72c57769f397af3593864690fbee4acba1b9bef43c0dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **326.8 MB (326760280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6347d8ba40d310ef1ebe70793de21139744560ab25bba1acc9519c3fdf74b04`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Wed, 02 Dec 2026 05:21:55 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:03 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:54 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:54 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:28 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:31 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:32 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:50 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-base=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd39e5c88360bdf8032148769471431df02d6b77cbd9183f12c3bf249a0dccfa`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 742.3 KB (742300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d4e2b96c46932bb36b117dd256d8c8ecb69957474108cf214a0a2b70c1f12ee`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 9.6 MB (9586290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dacfd6781f98cac1ec17a75a39ca04b1af1f67959124017db369a83726e36d7`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 92.4 KB (92359 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa4ca07c89df4f1e5e7b930ba77416aa5cea5e999cb4edf799dc3eb1b065fef5`  
		Last Modified: Wed, 02 Dec 2026 05:23:36 GMT  
		Size: 131.5 MB (131450790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59dfd4794c8480439f96ee9f96c10679d37f1e0fd649c5513614b8e30e8c1817`  
		Last Modified: Wed, 02 Dec 2026 05:23:34 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a766d20271d808449105d3d842bf858e589cb0b6fc26ce0fbe2eafd36f2ffd2`  
		Last Modified: Wed, 02 Dec 2026 06:23:42 GMT  
		Size: 118.3 MB (118328926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7becafe80960dd5c1706b1a408bcf8fe08295dd7a898ac5f3843833d9a355bfe`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 371.1 KB (371108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ec7d72fe2d0badca860e85a64c91947f568b79662649a5729973fc3a5792af1`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 130.9 KB (130889 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c1c14043f3f04ed547e06467fdb842b1b0f66da2e149a36437f56e373854140`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 24.9 MB (24909859 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling` - unknown; unknown

```console
$ docker pull ros@sha256:e63075ca40dea71d34c8dc7ad29f6f4b55fa588b77ca170060e25136201cf646
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.4 MB (29422890 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:613180b98c750f7a1080245ba179110216a1958d69478f323bbc0ccce2bf1add`

```dockerfile
```

-	Layers:
	-	`sha256:6b7a5d820281dd298d04b95851931fbde75d7d4fbb3ff47aaab8144579f7cfa9`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 29.4 MB (29405595 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a12943281adb507c5f179f97771c277270505d4749fdd8fa951af872960a64c`  
		Last Modified: Wed, 02 Dec 2026 06:23:38 GMT  
		Size: 17.3 KB (17295 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:rolling-perception`

```console
$ docker pull ros@sha256:fecec76505ec249b35c79f050161c634b28101ad4312788fd87cf2a60f3a6071
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:rolling-perception` - linux; amd64

```console
$ docker pull ros@sha256:ef2ca88931faed8667bd87a1854161bb9082237acda9db7bd386802c9d784eea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.5 GB (1530447905 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f8b72e2ea8e46b8fe7392dbd650e792861e4a53946abe6fccb34b278cb55b68`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Wed, 02 Dec 2026 05:21:56 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:04 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:52 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:52 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:05 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:07 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:08 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:26 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-base=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 07:15:47 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-perception=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f7905f2bb78366a9fcd3f2441ae27b647150dbd2a039c1f98604f731324e706`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 741.8 KB (741843 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6439eb80d0c47e049519f35c3984e0e953cd45486c60bfa4fbe2695e1d22b9a2`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 9.8 MB (9764637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef472a27a1a78319638a9ee77c69f13b4e137186b1afa17b51084612541ac536`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 91.9 KB (91869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:571db4aa318a3cdf7a320bda1bc45cb97697ea046aa6a0d54c947ba9b3182b74`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 138.1 MB (138118318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c80c4a24503caef34ddc9d6c5b65dd6b5ff7f62a2fca519ec0bd765c37e36272`  
		Last Modified: Wed, 02 Dec 2026 05:23:31 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:402c4e96f0e9effa696a2ba65147be0d97d690d23bb19a0a1607ef8fe15ab821`  
		Last Modified: Wed, 02 Dec 2026 06:23:25 GMT  
		Size: 124.9 MB (124908335 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fdf89793035d07bb9aeabb4bf48eddcb8ad4ddc02e29020b390242ee2690c48`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 371.1 KB (371104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1a28c4f6296299b4b52a79d101fc2cc2d342b3d48070ad6b97286292e186ee7`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 130.9 KB (130892 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e04fb53c539892b73b6b19c90766f1bb1089696669d41634142e36f50bd2973c`  
		Last Modified: Wed, 02 Dec 2026 06:23:23 GMT  
		Size: 26.0 MB (25962743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce82e4f557e96b392568e3cdacbf4e13ea1812ead404a37bfae87be267a402bc`  
		Last Modified: Wed, 02 Dec 2026 07:20:40 GMT  
		Size: 1.2 GB (1188190155 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling-perception` - unknown; unknown

```console
$ docker pull ros@sha256:87abc7ed0371f72e33c2518d4ce91af854462b96c027d56596bb17d81ab5603b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.6 MB (64571137 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7fa46fb3a799fdf68546a5444d8468c6c7b475fbdf0b8711db9f4a9b6a2c442`

```dockerfile
```

-	Layers:
	-	`sha256:89f8762ea9ae2b008b7fcd53b56e64973bc2ce43e466fbee538a68f2928acb94`  
		Last Modified: Wed, 02 Dec 2026 07:20:21 GMT  
		Size: 64.6 MB (64561444 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5ed93eed57fb1d0907fe1baf30815d310916536827f996fcb91276686f39753d`  
		Last Modified: Wed, 02 Dec 2026 07:20:18 GMT  
		Size: 9.7 KB (9693 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:rolling-perception` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:ed001d67db2dc56082fb3fbc6d5bcad336cc18cddc926a5de27e44595b90608e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.5 GB (1473554813 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3e6785c2534aa1fa4ccb593c53cc8065b2e1b737ee327330bbde33123bb5011`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Wed, 02 Dec 2026 05:21:55 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:03 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:54 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:54 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:28 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:31 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:32 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:50 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-base=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 07:15:47 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-perception=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd39e5c88360bdf8032148769471431df02d6b77cbd9183f12c3bf249a0dccfa`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 742.3 KB (742300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d4e2b96c46932bb36b117dd256d8c8ecb69957474108cf214a0a2b70c1f12ee`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 9.6 MB (9586290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dacfd6781f98cac1ec17a75a39ca04b1af1f67959124017db369a83726e36d7`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 92.4 KB (92359 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa4ca07c89df4f1e5e7b930ba77416aa5cea5e999cb4edf799dc3eb1b065fef5`  
		Last Modified: Wed, 02 Dec 2026 05:23:36 GMT  
		Size: 131.5 MB (131450790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59dfd4794c8480439f96ee9f96c10679d37f1e0fd649c5513614b8e30e8c1817`  
		Last Modified: Wed, 02 Dec 2026 05:23:34 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a766d20271d808449105d3d842bf858e589cb0b6fc26ce0fbe2eafd36f2ffd2`  
		Last Modified: Wed, 02 Dec 2026 06:23:42 GMT  
		Size: 118.3 MB (118328926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7becafe80960dd5c1706b1a408bcf8fe08295dd7a898ac5f3843833d9a355bfe`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 371.1 KB (371108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ec7d72fe2d0badca860e85a64c91947f568b79662649a5729973fc3a5792af1`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 130.9 KB (130889 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c1c14043f3f04ed547e06467fdb842b1b0f66da2e149a36437f56e373854140`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 24.9 MB (24909859 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fec111127e82a390b47d2a9fa45b88ddfbe8cbdde7ff9cac8b17e1fb7b477673`  
		Last Modified: Wed, 02 Dec 2026 07:20:40 GMT  
		Size: 1.1 GB (1146794533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling-perception` - unknown; unknown

```console
$ docker pull ros@sha256:c7858b94b1400bbb06ac13f0d1b0275a0a872bc754376e07d7d7dd2cd9bfe089
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.5 MB (64485435 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f62b30e2bec9ee22502631164b2b927d43b3d5da66592bcc324d6881c89fdf48`

```dockerfile
```

-	Layers:
	-	`sha256:8ec0dba96ce131d90a2e765a9f8e66a3a3bf05d3091389cf26ba03a0f2cc2637`  
		Last Modified: Wed, 02 Dec 2026 07:20:21 GMT  
		Size: 64.5 MB (64475662 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d936b95062bb7d4f349eec708ec097f7029da7bebd4ffc8be24d1b0f23adcec1`  
		Last Modified: Wed, 02 Dec 2026 07:20:18 GMT  
		Size: 9.8 KB (9773 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:rolling-perception-resolute`

```console
$ docker pull ros@sha256:fecec76505ec249b35c79f050161c634b28101ad4312788fd87cf2a60f3a6071
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:rolling-perception-resolute` - linux; amd64

```console
$ docker pull ros@sha256:ef2ca88931faed8667bd87a1854161bb9082237acda9db7bd386802c9d784eea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.5 GB (1530447905 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f8b72e2ea8e46b8fe7392dbd650e792861e4a53946abe6fccb34b278cb55b68`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Wed, 02 Dec 2026 05:21:56 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:04 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:52 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:52 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:05 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:07 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:08 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:26 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-base=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 07:15:47 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-perception=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f7905f2bb78366a9fcd3f2441ae27b647150dbd2a039c1f98604f731324e706`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 741.8 KB (741843 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6439eb80d0c47e049519f35c3984e0e953cd45486c60bfa4fbe2695e1d22b9a2`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 9.8 MB (9764637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef472a27a1a78319638a9ee77c69f13b4e137186b1afa17b51084612541ac536`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 91.9 KB (91869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:571db4aa318a3cdf7a320bda1bc45cb97697ea046aa6a0d54c947ba9b3182b74`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 138.1 MB (138118318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c80c4a24503caef34ddc9d6c5b65dd6b5ff7f62a2fca519ec0bd765c37e36272`  
		Last Modified: Wed, 02 Dec 2026 05:23:31 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:402c4e96f0e9effa696a2ba65147be0d97d690d23bb19a0a1607ef8fe15ab821`  
		Last Modified: Wed, 02 Dec 2026 06:23:25 GMT  
		Size: 124.9 MB (124908335 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fdf89793035d07bb9aeabb4bf48eddcb8ad4ddc02e29020b390242ee2690c48`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 371.1 KB (371104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1a28c4f6296299b4b52a79d101fc2cc2d342b3d48070ad6b97286292e186ee7`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 130.9 KB (130892 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e04fb53c539892b73b6b19c90766f1bb1089696669d41634142e36f50bd2973c`  
		Last Modified: Wed, 02 Dec 2026 06:23:23 GMT  
		Size: 26.0 MB (25962743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce82e4f557e96b392568e3cdacbf4e13ea1812ead404a37bfae87be267a402bc`  
		Last Modified: Wed, 02 Dec 2026 07:20:40 GMT  
		Size: 1.2 GB (1188190155 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling-perception-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:87abc7ed0371f72e33c2518d4ce91af854462b96c027d56596bb17d81ab5603b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.6 MB (64571137 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7fa46fb3a799fdf68546a5444d8468c6c7b475fbdf0b8711db9f4a9b6a2c442`

```dockerfile
```

-	Layers:
	-	`sha256:89f8762ea9ae2b008b7fcd53b56e64973bc2ce43e466fbee538a68f2928acb94`  
		Last Modified: Wed, 02 Dec 2026 07:20:21 GMT  
		Size: 64.6 MB (64561444 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5ed93eed57fb1d0907fe1baf30815d310916536827f996fcb91276686f39753d`  
		Last Modified: Wed, 02 Dec 2026 07:20:18 GMT  
		Size: 9.7 KB (9693 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:rolling-perception-resolute` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:ed001d67db2dc56082fb3fbc6d5bcad336cc18cddc926a5de27e44595b90608e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.5 GB (1473554813 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3e6785c2534aa1fa4ccb593c53cc8065b2e1b737ee327330bbde33123bb5011`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Wed, 02 Dec 2026 05:21:55 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:03 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:54 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:54 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:28 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:31 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:32 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:50 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-base=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 07:15:47 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-perception=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd39e5c88360bdf8032148769471431df02d6b77cbd9183f12c3bf249a0dccfa`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 742.3 KB (742300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d4e2b96c46932bb36b117dd256d8c8ecb69957474108cf214a0a2b70c1f12ee`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 9.6 MB (9586290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dacfd6781f98cac1ec17a75a39ca04b1af1f67959124017db369a83726e36d7`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 92.4 KB (92359 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa4ca07c89df4f1e5e7b930ba77416aa5cea5e999cb4edf799dc3eb1b065fef5`  
		Last Modified: Wed, 02 Dec 2026 05:23:36 GMT  
		Size: 131.5 MB (131450790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59dfd4794c8480439f96ee9f96c10679d37f1e0fd649c5513614b8e30e8c1817`  
		Last Modified: Wed, 02 Dec 2026 05:23:34 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a766d20271d808449105d3d842bf858e589cb0b6fc26ce0fbe2eafd36f2ffd2`  
		Last Modified: Wed, 02 Dec 2026 06:23:42 GMT  
		Size: 118.3 MB (118328926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7becafe80960dd5c1706b1a408bcf8fe08295dd7a898ac5f3843833d9a355bfe`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 371.1 KB (371108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ec7d72fe2d0badca860e85a64c91947f568b79662649a5729973fc3a5792af1`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 130.9 KB (130889 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c1c14043f3f04ed547e06467fdb842b1b0f66da2e149a36437f56e373854140`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 24.9 MB (24909859 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fec111127e82a390b47d2a9fa45b88ddfbe8cbdde7ff9cac8b17e1fb7b477673`  
		Last Modified: Wed, 02 Dec 2026 07:20:40 GMT  
		Size: 1.1 GB (1146794533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling-perception-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:c7858b94b1400bbb06ac13f0d1b0275a0a872bc754376e07d7d7dd2cd9bfe089
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.5 MB (64485435 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f62b30e2bec9ee22502631164b2b927d43b3d5da66592bcc324d6881c89fdf48`

```dockerfile
```

-	Layers:
	-	`sha256:8ec0dba96ce131d90a2e765a9f8e66a3a3bf05d3091389cf26ba03a0f2cc2637`  
		Last Modified: Wed, 02 Dec 2026 07:20:21 GMT  
		Size: 64.5 MB (64475662 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d936b95062bb7d4f349eec708ec097f7029da7bebd4ffc8be24d1b0f23adcec1`  
		Last Modified: Wed, 02 Dec 2026 07:20:18 GMT  
		Size: 9.8 KB (9773 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:rolling-ros-base`

```console
$ docker pull ros@sha256:302c8389cf66783fd1d00e66ee0a32b69d45a04efcfe25663c6b5f2845b3a7d4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:rolling-ros-base` - linux; amd64

```console
$ docker pull ros@sha256:055b49c2b461054b64423276a4b76f7c5de334ebc27fd4e16c20b17ef1380622
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **342.3 MB (342257750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e42c0cfcdd5cbab5a66f7843905e138c3fb213c170670b4265202aee82be51da`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Wed, 02 Dec 2026 05:21:56 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:04 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:52 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:52 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:05 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:07 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:08 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:26 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-base=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f7905f2bb78366a9fcd3f2441ae27b647150dbd2a039c1f98604f731324e706`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 741.8 KB (741843 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6439eb80d0c47e049519f35c3984e0e953cd45486c60bfa4fbe2695e1d22b9a2`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 9.8 MB (9764637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef472a27a1a78319638a9ee77c69f13b4e137186b1afa17b51084612541ac536`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 91.9 KB (91869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:571db4aa318a3cdf7a320bda1bc45cb97697ea046aa6a0d54c947ba9b3182b74`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 138.1 MB (138118318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c80c4a24503caef34ddc9d6c5b65dd6b5ff7f62a2fca519ec0bd765c37e36272`  
		Last Modified: Wed, 02 Dec 2026 05:23:31 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:402c4e96f0e9effa696a2ba65147be0d97d690d23bb19a0a1607ef8fe15ab821`  
		Last Modified: Wed, 02 Dec 2026 06:23:25 GMT  
		Size: 124.9 MB (124908335 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fdf89793035d07bb9aeabb4bf48eddcb8ad4ddc02e29020b390242ee2690c48`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 371.1 KB (371104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1a28c4f6296299b4b52a79d101fc2cc2d342b3d48070ad6b97286292e186ee7`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 130.9 KB (130892 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e04fb53c539892b73b6b19c90766f1bb1089696669d41634142e36f50bd2973c`  
		Last Modified: Wed, 02 Dec 2026 06:23:23 GMT  
		Size: 26.0 MB (25962743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling-ros-base` - unknown; unknown

```console
$ docker pull ros@sha256:176d5bc3c00d39e6493e4cf5f56fa4b48a96ed9e0be7419e9344f3311ea7f215
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.4 MB (29358133 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba7456781d08968e41cb7c3d11f1bebbc9023ab811394b73dc1f0557acddc29f`

```dockerfile
```

-	Layers:
	-	`sha256:9a89a44633cb4f26b52c51d3459cafedb28d862736600a709b4476b2893efa01`  
		Last Modified: Wed, 02 Dec 2026 06:23:23 GMT  
		Size: 29.3 MB (29340975 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:15e7fcde47e6e510255c5a541ea79762870357f1132382ebb7c0df3a7d4192ed`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 17.2 KB (17158 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:rolling-ros-base` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:815f80b709f13c9829e72c57769f397af3593864690fbee4acba1b9bef43c0dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **326.8 MB (326760280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6347d8ba40d310ef1ebe70793de21139744560ab25bba1acc9519c3fdf74b04`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Wed, 02 Dec 2026 05:21:55 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:03 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:54 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:54 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:28 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:31 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:32 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:50 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-base=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd39e5c88360bdf8032148769471431df02d6b77cbd9183f12c3bf249a0dccfa`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 742.3 KB (742300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d4e2b96c46932bb36b117dd256d8c8ecb69957474108cf214a0a2b70c1f12ee`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 9.6 MB (9586290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dacfd6781f98cac1ec17a75a39ca04b1af1f67959124017db369a83726e36d7`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 92.4 KB (92359 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa4ca07c89df4f1e5e7b930ba77416aa5cea5e999cb4edf799dc3eb1b065fef5`  
		Last Modified: Wed, 02 Dec 2026 05:23:36 GMT  
		Size: 131.5 MB (131450790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59dfd4794c8480439f96ee9f96c10679d37f1e0fd649c5513614b8e30e8c1817`  
		Last Modified: Wed, 02 Dec 2026 05:23:34 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a766d20271d808449105d3d842bf858e589cb0b6fc26ce0fbe2eafd36f2ffd2`  
		Last Modified: Wed, 02 Dec 2026 06:23:42 GMT  
		Size: 118.3 MB (118328926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7becafe80960dd5c1706b1a408bcf8fe08295dd7a898ac5f3843833d9a355bfe`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 371.1 KB (371108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ec7d72fe2d0badca860e85a64c91947f568b79662649a5729973fc3a5792af1`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 130.9 KB (130889 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c1c14043f3f04ed547e06467fdb842b1b0f66da2e149a36437f56e373854140`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 24.9 MB (24909859 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling-ros-base` - unknown; unknown

```console
$ docker pull ros@sha256:e63075ca40dea71d34c8dc7ad29f6f4b55fa588b77ca170060e25136201cf646
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.4 MB (29422890 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:613180b98c750f7a1080245ba179110216a1958d69478f323bbc0ccce2bf1add`

```dockerfile
```

-	Layers:
	-	`sha256:6b7a5d820281dd298d04b95851931fbde75d7d4fbb3ff47aaab8144579f7cfa9`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 29.4 MB (29405595 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a12943281adb507c5f179f97771c277270505d4749fdd8fa951af872960a64c`  
		Last Modified: Wed, 02 Dec 2026 06:23:38 GMT  
		Size: 17.3 KB (17295 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:rolling-ros-base-resolute`

```console
$ docker pull ros@sha256:302c8389cf66783fd1d00e66ee0a32b69d45a04efcfe25663c6b5f2845b3a7d4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:rolling-ros-base-resolute` - linux; amd64

```console
$ docker pull ros@sha256:055b49c2b461054b64423276a4b76f7c5de334ebc27fd4e16c20b17ef1380622
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **342.3 MB (342257750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e42c0cfcdd5cbab5a66f7843905e138c3fb213c170670b4265202aee82be51da`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Wed, 02 Dec 2026 05:21:56 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:04 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:52 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:52 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:05 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:07 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:08 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:26 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-base=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f7905f2bb78366a9fcd3f2441ae27b647150dbd2a039c1f98604f731324e706`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 741.8 KB (741843 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6439eb80d0c47e049519f35c3984e0e953cd45486c60bfa4fbe2695e1d22b9a2`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 9.8 MB (9764637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef472a27a1a78319638a9ee77c69f13b4e137186b1afa17b51084612541ac536`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 91.9 KB (91869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:571db4aa318a3cdf7a320bda1bc45cb97697ea046aa6a0d54c947ba9b3182b74`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 138.1 MB (138118318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c80c4a24503caef34ddc9d6c5b65dd6b5ff7f62a2fca519ec0bd765c37e36272`  
		Last Modified: Wed, 02 Dec 2026 05:23:31 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:402c4e96f0e9effa696a2ba65147be0d97d690d23bb19a0a1607ef8fe15ab821`  
		Last Modified: Wed, 02 Dec 2026 06:23:25 GMT  
		Size: 124.9 MB (124908335 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fdf89793035d07bb9aeabb4bf48eddcb8ad4ddc02e29020b390242ee2690c48`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 371.1 KB (371104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1a28c4f6296299b4b52a79d101fc2cc2d342b3d48070ad6b97286292e186ee7`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 130.9 KB (130892 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e04fb53c539892b73b6b19c90766f1bb1089696669d41634142e36f50bd2973c`  
		Last Modified: Wed, 02 Dec 2026 06:23:23 GMT  
		Size: 26.0 MB (25962743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling-ros-base-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:176d5bc3c00d39e6493e4cf5f56fa4b48a96ed9e0be7419e9344f3311ea7f215
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.4 MB (29358133 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba7456781d08968e41cb7c3d11f1bebbc9023ab811394b73dc1f0557acddc29f`

```dockerfile
```

-	Layers:
	-	`sha256:9a89a44633cb4f26b52c51d3459cafedb28d862736600a709b4476b2893efa01`  
		Last Modified: Wed, 02 Dec 2026 06:23:23 GMT  
		Size: 29.3 MB (29340975 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:15e7fcde47e6e510255c5a541ea79762870357f1132382ebb7c0df3a7d4192ed`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 17.2 KB (17158 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:rolling-ros-base-resolute` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:815f80b709f13c9829e72c57769f397af3593864690fbee4acba1b9bef43c0dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **326.8 MB (326760280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6347d8ba40d310ef1ebe70793de21139744560ab25bba1acc9519c3fdf74b04`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Wed, 02 Dec 2026 05:21:55 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:03 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:54 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:54 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:28 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:31 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:32 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:50 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-base=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd39e5c88360bdf8032148769471431df02d6b77cbd9183f12c3bf249a0dccfa`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 742.3 KB (742300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d4e2b96c46932bb36b117dd256d8c8ecb69957474108cf214a0a2b70c1f12ee`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 9.6 MB (9586290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dacfd6781f98cac1ec17a75a39ca04b1af1f67959124017db369a83726e36d7`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 92.4 KB (92359 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa4ca07c89df4f1e5e7b930ba77416aa5cea5e999cb4edf799dc3eb1b065fef5`  
		Last Modified: Wed, 02 Dec 2026 05:23:36 GMT  
		Size: 131.5 MB (131450790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59dfd4794c8480439f96ee9f96c10679d37f1e0fd649c5513614b8e30e8c1817`  
		Last Modified: Wed, 02 Dec 2026 05:23:34 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a766d20271d808449105d3d842bf858e589cb0b6fc26ce0fbe2eafd36f2ffd2`  
		Last Modified: Wed, 02 Dec 2026 06:23:42 GMT  
		Size: 118.3 MB (118328926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7becafe80960dd5c1706b1a408bcf8fe08295dd7a898ac5f3843833d9a355bfe`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 371.1 KB (371108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ec7d72fe2d0badca860e85a64c91947f568b79662649a5729973fc3a5792af1`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 130.9 KB (130889 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c1c14043f3f04ed547e06467fdb842b1b0f66da2e149a36437f56e373854140`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 24.9 MB (24909859 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling-ros-base-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:e63075ca40dea71d34c8dc7ad29f6f4b55fa588b77ca170060e25136201cf646
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.4 MB (29422890 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:613180b98c750f7a1080245ba179110216a1958d69478f323bbc0ccce2bf1add`

```dockerfile
```

-	Layers:
	-	`sha256:6b7a5d820281dd298d04b95851931fbde75d7d4fbb3ff47aaab8144579f7cfa9`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 29.4 MB (29405595 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a12943281adb507c5f179f97771c277270505d4749fdd8fa951af872960a64c`  
		Last Modified: Wed, 02 Dec 2026 06:23:38 GMT  
		Size: 17.3 KB (17295 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:rolling-ros-core`

```console
$ docker pull ros@sha256:85a86bf932d7ceff3e6540b5dc1a3635cc7bb369de5e2a614bb4c6971f38e34a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:rolling-ros-core` - linux; amd64

```console
$ docker pull ros@sha256:d55785f6e2b0afe8d4351c3571ed74c5cea400fa861898b984b57bf1835c25ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **190.9 MB (190884676 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d30f837e8230cc1eb54c4c1f6cdd5c13b31e9827252980d772618c63e40c9fc`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Wed, 02 Dec 2026 05:21:56 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:04 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:52 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:52 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f7905f2bb78366a9fcd3f2441ae27b647150dbd2a039c1f98604f731324e706`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 741.8 KB (741843 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6439eb80d0c47e049519f35c3984e0e953cd45486c60bfa4fbe2695e1d22b9a2`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 9.8 MB (9764637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef472a27a1a78319638a9ee77c69f13b4e137186b1afa17b51084612541ac536`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 91.9 KB (91869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:571db4aa318a3cdf7a320bda1bc45cb97697ea046aa6a0d54c947ba9b3182b74`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 138.1 MB (138118318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c80c4a24503caef34ddc9d6c5b65dd6b5ff7f62a2fca519ec0bd765c37e36272`  
		Last Modified: Wed, 02 Dec 2026 05:23:31 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling-ros-core` - unknown; unknown

```console
$ docker pull ros@sha256:d5ab2f85919567d93e908aad4ad6aef7b09bec6e98a3c17a50360499e1789c71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.9 MB (22879763 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b0fa4fa3887fb51ffa72590ffee0c2c4205bdee0b75b7b304df70677e064cfa`

```dockerfile
```

-	Layers:
	-	`sha256:c53308e602de13fc935b3f43fef77f58dfe10a4ebc5dd9066f287ce89a5301ee`  
		Last Modified: Wed, 02 Dec 2026 05:23:31 GMT  
		Size: 22.9 MB (22864084 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0d3a0f03a7b01538ea17d7a7aba48f1aa3b54e9998f9764800a0f142f7899c53`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 15.7 KB (15679 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:rolling-ros-core` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:7e36d284772d47c88b202499a351914ac42e5cae1ae25541ea817f118adf0ba4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **183.0 MB (183019498 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bde9f85fbfd12ca73187674cd752f11e87bc5fe81ea18dba025b7b0160ed82f9`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Wed, 02 Dec 2026 05:21:55 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:03 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:54 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:54 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd39e5c88360bdf8032148769471431df02d6b77cbd9183f12c3bf249a0dccfa`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 742.3 KB (742300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d4e2b96c46932bb36b117dd256d8c8ecb69957474108cf214a0a2b70c1f12ee`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 9.6 MB (9586290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dacfd6781f98cac1ec17a75a39ca04b1af1f67959124017db369a83726e36d7`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 92.4 KB (92359 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa4ca07c89df4f1e5e7b930ba77416aa5cea5e999cb4edf799dc3eb1b065fef5`  
		Last Modified: Wed, 02 Dec 2026 05:23:36 GMT  
		Size: 131.5 MB (131450790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59dfd4794c8480439f96ee9f96c10679d37f1e0fd649c5513614b8e30e8c1817`  
		Last Modified: Wed, 02 Dec 2026 05:23:34 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling-ros-core` - unknown; unknown

```console
$ docker pull ros@sha256:4144f3effcc0ff6ab1ee7e58b9e80cbb50bc73cf6e476282c31d26c507afeed8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.9 MB (22852580 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a87dd5b1723b239270eb12a5d7b0fe413eb43883f3d542bbf25f22fd8fcf4155`

```dockerfile
```

-	Layers:
	-	`sha256:2b5609683758027d77702bcfd22b8b33c323c542bcab646a8fac600529732a40`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 22.8 MB (22836776 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8daf26ae75050fee2dae8b07eb6ba6e8282efad6cb54b4446d1d3636dfd328b7`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 15.8 KB (15804 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:rolling-ros-core-resolute`

```console
$ docker pull ros@sha256:85a86bf932d7ceff3e6540b5dc1a3635cc7bb369de5e2a614bb4c6971f38e34a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:rolling-ros-core-resolute` - linux; amd64

```console
$ docker pull ros@sha256:d55785f6e2b0afe8d4351c3571ed74c5cea400fa861898b984b57bf1835c25ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **190.9 MB (190884676 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d30f837e8230cc1eb54c4c1f6cdd5c13b31e9827252980d772618c63e40c9fc`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Wed, 02 Dec 2026 05:21:56 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:04 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:52 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:52 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f7905f2bb78366a9fcd3f2441ae27b647150dbd2a039c1f98604f731324e706`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 741.8 KB (741843 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6439eb80d0c47e049519f35c3984e0e953cd45486c60bfa4fbe2695e1d22b9a2`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 9.8 MB (9764637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef472a27a1a78319638a9ee77c69f13b4e137186b1afa17b51084612541ac536`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 91.9 KB (91869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:571db4aa318a3cdf7a320bda1bc45cb97697ea046aa6a0d54c947ba9b3182b74`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 138.1 MB (138118318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c80c4a24503caef34ddc9d6c5b65dd6b5ff7f62a2fca519ec0bd765c37e36272`  
		Last Modified: Wed, 02 Dec 2026 05:23:31 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling-ros-core-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:d5ab2f85919567d93e908aad4ad6aef7b09bec6e98a3c17a50360499e1789c71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.9 MB (22879763 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b0fa4fa3887fb51ffa72590ffee0c2c4205bdee0b75b7b304df70677e064cfa`

```dockerfile
```

-	Layers:
	-	`sha256:c53308e602de13fc935b3f43fef77f58dfe10a4ebc5dd9066f287ce89a5301ee`  
		Last Modified: Wed, 02 Dec 2026 05:23:31 GMT  
		Size: 22.9 MB (22864084 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0d3a0f03a7b01538ea17d7a7aba48f1aa3b54e9998f9764800a0f142f7899c53`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 15.7 KB (15679 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:rolling-ros-core-resolute` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:7e36d284772d47c88b202499a351914ac42e5cae1ae25541ea817f118adf0ba4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **183.0 MB (183019498 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bde9f85fbfd12ca73187674cd752f11e87bc5fe81ea18dba025b7b0160ed82f9`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Wed, 02 Dec 2026 05:21:55 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:03 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:54 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:54 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd39e5c88360bdf8032148769471431df02d6b77cbd9183f12c3bf249a0dccfa`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 742.3 KB (742300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d4e2b96c46932bb36b117dd256d8c8ecb69957474108cf214a0a2b70c1f12ee`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 9.6 MB (9586290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dacfd6781f98cac1ec17a75a39ca04b1af1f67959124017db369a83726e36d7`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 92.4 KB (92359 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa4ca07c89df4f1e5e7b930ba77416aa5cea5e999cb4edf799dc3eb1b065fef5`  
		Last Modified: Wed, 02 Dec 2026 05:23:36 GMT  
		Size: 131.5 MB (131450790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59dfd4794c8480439f96ee9f96c10679d37f1e0fd649c5513614b8e30e8c1817`  
		Last Modified: Wed, 02 Dec 2026 05:23:34 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling-ros-core-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:4144f3effcc0ff6ab1ee7e58b9e80cbb50bc73cf6e476282c31d26c507afeed8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.9 MB (22852580 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a87dd5b1723b239270eb12a5d7b0fe413eb43883f3d542bbf25f22fd8fcf4155`

```dockerfile
```

-	Layers:
	-	`sha256:2b5609683758027d77702bcfd22b8b33c323c542bcab646a8fac600529732a40`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 22.8 MB (22836776 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8daf26ae75050fee2dae8b07eb6ba6e8282efad6cb54b4446d1d3636dfd328b7`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 15.8 KB (15804 bytes)  
		MIME: application/vnd.in-toto+json
