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
