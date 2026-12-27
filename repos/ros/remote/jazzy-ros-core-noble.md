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
