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
