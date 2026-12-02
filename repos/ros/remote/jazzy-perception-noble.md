## `ros:jazzy-perception-noble`

```console
$ docker pull ros@sha256:ae4459365724d699a1199001e6b678a4b7f116b15193988801e3324f006aec3a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:jazzy-perception-noble` - linux; amd64

```console
$ docker pull ros@sha256:090e7a568afe78c733ddcbc4b5f02d320720dc7af9923f334fe8e17e0bd643da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 GB (1084564480 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b0fe0ed30ca8a9dcace7a4b54ea26c7a618d3801a9c12dbc2128e493c7cb9d0a`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:18:48 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:18:55 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:18:59 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.noble_all.deb     && echo "0804d9b13db770eb87019be414cd78378835228ad5fa801fc88758596dd8f7e5 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:37 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:19:37 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:19:37 GMT
ENV ROS_DISTRO=jazzy
# Wed, 02 Dec 2026 05:19:37 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-core=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:19:37 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:19:37 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:19:37 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:21:57 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:21:59 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:02 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:19 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-base=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 07:14:57 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-perception=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed20268f5d16288a584877a72cd565ead48f258b7dcc76521ae4602c0a4fe6c6`  
		Last Modified: Wed, 02 Dec 2026 05:20:04 GMT  
		Size: 683.4 KB (683379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc59e4b6026ed06857c187f224edb4b46519c184bdab5ecc8ae4cd2341da64cb`  
		Last Modified: Wed, 02 Dec 2026 05:20:05 GMT  
		Size: 9.1 MB (9110783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2bf4e6c659b718f64ac59c1a2fcad0e7be559e581fdcf6191da6529bc803e00`  
		Last Modified: Wed, 02 Dec 2026 05:20:04 GMT  
		Size: 94.8 KB (94786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:679a9532c445256e8fbbfb403d9cdfbe0e7a86e40c6b764b6f42e1586e6eaa71`  
		Last Modified: Wed, 02 Dec 2026 05:20:08 GMT  
		Size: 120.8 MB (120774858 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:496e3cba336da59b133c6a7bd0e65327c8e6fc18ae9ca178b35d0d360bc89399`  
		Last Modified: Wed, 02 Dec 2026 05:20:06 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:421e68bf1bb5cfe02ede68d0563bf315f8aa1cca8a79656e07b794d5b72128aa`  
		Last Modified: Wed, 02 Dec 2026 06:22:56 GMT  
		Size: 110.3 MB (110254218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95154af607b2dc3379fbc7517fd7a8998b8c7d05bb5f5e829142fb2cae9bdcfe`  
		Last Modified: Wed, 02 Dec 2026 06:22:53 GMT  
		Size: 416.3 KB (416327 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71696cae854a59320910440909260f6f2a81fa5e355240c3524755588ab48eb1`  
		Last Modified: Wed, 02 Dec 2026 06:22:53 GMT  
		Size: 2.7 KB (2671 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:104d04e91517bd897a70df5ac3db1cded5042c9b2fe5054c347aa80e2cbc52d5`  
		Last Modified: Wed, 02 Dec 2026 06:22:55 GMT  
		Size: 28.1 MB (28101511 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38b17c0d04bb54e342f022caedfca645916f7c45b2ce2498571f118c8c47d538`  
		Last Modified: Wed, 02 Dec 2026 07:17:43 GMT  
		Size: 785.3 MB (785331930 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:jazzy-perception-noble` - unknown; unknown

```console
$ docker pull ros@sha256:f778701f9357c0029b6c1d9143dc7bcd34cbe17691afb63a402f708d93fe9617
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.1 MB (61109959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee213a20f437436bd6c454ad3d162c6581e02c0f596e9d6eb7fb923f5acb6ac0`

```dockerfile
```

-	Layers:
	-	`sha256:3114573725780b7521d6a1b4b0ccc42fda3fc7a737c43a741fa0c8aa0ca93382`  
		Last Modified: Wed, 02 Dec 2026 07:17:31 GMT  
		Size: 61.1 MB (61100620 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:69e208ed42dd2c969c87746d446db585adf15317acd4277450ef0ec1971fd259`  
		Last Modified: Wed, 02 Dec 2026 07:17:28 GMT  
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
