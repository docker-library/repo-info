## `ros:kilted-perception-noble`

```console
$ docker pull ros@sha256:c5fb9b96842d4364ddbc3ced9d3e0a755920857c09041c17a237707c8f22c7a2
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
$ docker pull ros@sha256:d1dd872356d3f50a4a781e8c1b2c21f84321184b9cb883f2d0feaf91c9407f64
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **987.5 MB (987540200 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:93ceb23d4e985de2776b8278b4e6c686be141348f60d456365557ff19d71b4ee`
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
# Wed, 02 Dec 2026 05:20:40 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:20:40 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:20:40 GMT
ENV ROS_DISTRO=kilted
# Wed, 02 Dec 2026 05:20:40 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-core=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:20:40 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:20:40 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:20:40 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:15 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:18 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:19 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:35 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-base=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 07:15:13 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-perception=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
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
	-	`sha256:f9cd780527bec91b6da3d26ecbbd9503016ada58b4d01580a871fddeaaf5d858`  
		Last Modified: Wed, 02 Dec 2026 05:21:11 GMT  
		Size: 116.3 MB (116265880 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a778e4022315ef4ed4c7eb63d70f60b97b108e2e90de79b9d1f5ee29e3849b4`  
		Last Modified: Wed, 02 Dec 2026 05:21:08 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fdf16544abc437df9b9cb791391c82ded8f458a5f7cb7ed5376b446a7cce900`  
		Last Modified: Wed, 02 Dec 2026 06:23:13 GMT  
		Size: 105.7 MB (105680258 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d92d9f6d0c44c6a2257e4020e73e8024de3c7a85874609487b3b3b650f078b0`  
		Last Modified: Wed, 02 Dec 2026 06:23:10 GMT  
		Size: 363.8 KB (363783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f4e240eab336ba4b46947daa40ebf7a899f773cf8ae0c27a3ff2b3e037aed15`  
		Last Modified: Wed, 02 Dec 2026 06:23:10 GMT  
		Size: 2.7 KB (2654 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6210c8d84d057b796281fd598a982d7133aa7f26a3323293980f9a68221db960`  
		Last Modified: Wed, 02 Dec 2026 06:23:11 GMT  
		Size: 27.0 MB (27036896 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c1d4b821719d213983475399d6d394a6d507c56eaba3ba8cc0378522e09412f`  
		Last Modified: Wed, 02 Dec 2026 07:18:15 GMT  
		Size: 699.5 MB (699468726 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:kilted-perception-noble` - unknown; unknown

```console
$ docker pull ros@sha256:c4b3af8cb184d753e6cd0ce80da8e713d081c5c5b67791b83cfe143d308dc1d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.0 MB (60999476 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c373c40119b19a0515374eb839cdf9e1ccd1dd5d25d5e7be5a57918fad4a02e`

```dockerfile
```

-	Layers:
	-	`sha256:ebf936c3584b49c0aa5e93bd8c581fafa50a2f104cd1b40d449471afd9ae3cec`  
		Last Modified: Wed, 02 Dec 2026 07:18:04 GMT  
		Size: 61.0 MB (60990044 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:72da702e13bf7ac0aa3b8b1988bc563320c6a4609e3a244faeda69b1a5405f9d`  
		Last Modified: Wed, 02 Dec 2026 07:18:02 GMT  
		Size: 9.4 KB (9432 bytes)  
		MIME: application/vnd.in-toto+json
