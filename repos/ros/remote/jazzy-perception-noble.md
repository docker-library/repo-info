## `ros:jazzy-perception-noble`

```console
$ docker pull ros@sha256:fd43c653364b56b9bf9be4d0dcfe9ae0c40317b409e4f3fa8510f570772b0dee
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:jazzy-perception-noble` - linux; amd64

```console
$ docker pull ros@sha256:c47d137d808e1894c9312145934202b6a4935d140c4f47917c2a943e9d064be4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 GB (1082593864 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:813780c34a2d2fa61047c2e186f5e5a5a22817c94c4c123b1ecb98c696487c65`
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
# Wed, 16 Dec 2026 02:54:11 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:54:17 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:54:20 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.noble_all.deb     && echo "0804d9b13db770eb87019be414cd78378835228ad5fa801fc88758596dd8f7e5 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:55:41 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 02:55:41 GMT
ENV LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 02:55:41 GMT
ENV ROS_DISTRO=jazzy
# Wed, 16 Dec 2026 02:55:41 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-core=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:55:41 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:55:41 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 16 Dec 2026 02:55:41 GMT
CMD ["bash"]
# Wed, 16 Dec 2026 03:46:00 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:46:02 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 16 Dec 2026 03:46:04 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 16 Dec 2026 03:47:04 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-base=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:48:05 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-perception=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79d55448baf224558448a78a8e82450946bda522f89c0d47a86d5dc682306835`  
		Last Modified: Wed, 16 Dec 2026 02:56:16 GMT  
		Size: 683.4 KB (683441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5b11fa0cb337c2a3c4b8dd0018f26f14502154621512aadfaa048603681ad01`  
		Last Modified: Wed, 16 Dec 2026 02:56:17 GMT  
		Size: 6.7 MB (6703861 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d965dfbab644b21cda6f837d673ecc945a094004705992d1086bb7be6a29ba79`  
		Last Modified: Wed, 16 Dec 2026 02:56:16 GMT  
		Size: 94.7 KB (94749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c862f3597f0869dc700ed20e80a40fdd89aee5877719383b65053cc13e64f64d`  
		Last Modified: Wed, 16 Dec 2026 02:56:19 GMT  
		Size: 120.7 MB (120701927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90bce01da804126ec90b4756b56f0b6be53c0fc825a24fe84368cddee67c09f2`  
		Last Modified: Wed, 16 Dec 2026 02:56:17 GMT  
		Size: 194.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9a12cba3cfa5e5d7f188fdc76780021cb4f6a1a9b9114d75be9fbd98f7cdd33`  
		Last Modified: Wed, 16 Dec 2026 03:48:00 GMT  
		Size: 110.7 MB (110721444 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e7e1b6dec1740d365170c7f767204f978a889cbdaa919eecc71cced36b691a6`  
		Last Modified: Wed, 16 Dec 2026 03:47:56 GMT  
		Size: 420.2 KB (420250 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5af7546c5d9dd5656652bcfdeb5e64d6eac0839aa9386180aae7fa513fb7698`  
		Last Modified: Wed, 16 Dec 2026 03:47:56 GMT  
		Size: 2.6 KB (2649 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:836fb606bda7ad0df2b7ab63a57f559c787baf65d330addf89549bfe924f1133`  
		Last Modified: Wed, 16 Dec 2026 03:47:58 GMT  
		Size: 28.1 MB (28101208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:774a4cf0d8f44bc1d4147978294bd72e68eeda0b8fb9b40ccb77ef697242f71d`  
		Last Modified: Wed, 16 Dec 2026 04:51:09 GMT  
		Size: 785.4 MB (785368316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:jazzy-perception-noble` - unknown; unknown

```console
$ docker pull ros@sha256:d0f54f13777d57e21b232a2fe772432741b8f14565602efd661720cfc7538c00
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.8 MB (61786428 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59f8d6938ff507122bb5b9a3ec27729fcfc23e4dee8b2f0d2aebe708c3140e7e`

```dockerfile
```

-	Layers:
	-	`sha256:2fe1297d3f5ca99493ede031afd7c4d9a82fc2c3702dc8fb2aea738e1388e5a1`  
		Last Modified: Wed, 16 Dec 2026 04:50:58 GMT  
		Size: 61.8 MB (61777089 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cfc1b796e2e50821506857e91d1143c223b8b53dd29be02c51ae0a93c93ff1df`  
		Last Modified: Wed, 16 Dec 2026 04:50:55 GMT  
		Size: 9.3 KB (9339 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:jazzy-perception-noble` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:758ea290316983a5541739ddeedd9dddffd11159fb16f9df87dfc86c5f131226
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **987.1 MB (987131946 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a4eef0e59b143f59607ec4237910a9498370f76459262269ee540ac6da9301b`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:18:34 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:18:41 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:18:45 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.noble_all.deb     && echo "0804d9b13db770eb87019be414cd78378835228ad5fa801fc88758596dd8f7e5 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:23 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:19:23 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:19:23 GMT
ENV ROS_DISTRO=jazzy
# Wed, 02 Dec 2026 05:19:23 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-core=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:23 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:19:23 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:19:23 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:02 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:06 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:07 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:25 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-base=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 07:14:54 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-perception=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:991c60b8c43b7317e0b476732178cf14ae6fb5b7830c1d8d6a32f233f223c456`  
		Last Modified: Wed, 02 Dec 2026 05:19:51 GMT  
		Size: 683.6 KB (683598 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af8a74f7c3e6ce58f9b2642cf12c82239b16e51a47b01320334fe393fcfcc9d4`  
		Last Modified: Wed, 02 Dec 2026 05:19:52 GMT  
		Size: 9.0 MB (8978825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9731c9de8c032f15c20fad91452e1f56b1343823bb25f7aa7d329163bc2d4d99`  
		Last Modified: Wed, 02 Dec 2026 05:19:51 GMT  
		Size: 95.0 KB (95005 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3a0ac6dceca6056b5113c1304c23b60e34819778ade23b48690ada64f5c99fb`  
		Last Modified: Wed, 02 Dec 2026 05:19:55 GMT  
		Size: 115.6 MB (115604065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21245e334633efe3d4ac8fb2e0441cb11f80233d3a003b7098edf33e9d5b19bc`  
		Last Modified: Wed, 02 Dec 2026 05:19:52 GMT  
		Size: 197.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f1873e0dd71dd0ae522bcef804ec2ebe05d0a08dbed7e1a14c621b6473fa6c2`  
		Last Modified: Wed, 02 Dec 2026 06:23:02 GMT  
		Size: 105.7 MB (105677561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b84e169a2f2d02a997d9719b081ceda8735be72535e8853ad83fbb2bdf1212a8`  
		Last Modified: Wed, 02 Dec 2026 06:22:58 GMT  
		Size: 416.3 KB (416328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2daaa0f77b478926f0faebad50cd0551bbe0a38773a0b01e11369f88a67ae319`  
		Last Modified: Wed, 02 Dec 2026 06:22:58 GMT  
		Size: 2.7 KB (2654 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6f877fcc8b364ea1c49b92b4f9bb32e2c8b927185080b4fd9c9664d9c4063ea`  
		Last Modified: Wed, 02 Dec 2026 06:23:00 GMT  
		Size: 27.2 MB (27212518 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:950c094bc163ad936221d0aab02bcc99ea1147c55e9067655fc4b03e38176bb9`  
		Last Modified: Wed, 02 Dec 2026 07:17:53 GMT  
		Size: 699.5 MB (699496816 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:jazzy-perception-noble` - unknown; unknown

```console
$ docker pull ros@sha256:a910f12af7556b2fa4d799efe5c93b943831e19f9c0035f373892f3055e48817
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.0 MB (61040558 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9172acf1bbe3d95dac57a1358fc1bf2c66997805703926526137e58406b2b6ea`

```dockerfile
```

-	Layers:
	-	`sha256:0bb655e7642e072563409c1727577cc5982567e6745174a7df865e39e6ae572f`  
		Last Modified: Wed, 02 Dec 2026 07:17:40 GMT  
		Size: 61.0 MB (61031139 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7b4cfe11cd77e62a49deceb54b330ec28dfa44aa2d4f891431176c50b5be3f9e`  
		Last Modified: Wed, 02 Dec 2026 07:17:37 GMT  
		Size: 9.4 KB (9419 bytes)  
		MIME: application/vnd.in-toto+json
