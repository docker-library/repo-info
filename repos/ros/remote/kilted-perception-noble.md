## `ros:kilted-perception-noble`

```console
$ docker pull ros@sha256:58ca9ddffab370a36cf979b8e4debea8d0f09a83428ceee2cd79dc4f5a243ea5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:kilted-perception-noble` - linux; amd64

```console
$ docker pull ros@sha256:eeeb29dab56574c6a87ac990220b5e48b6a3d51c91bb86c416787609d77ca6e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 GB (1085056543 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf73c2c804d52d437fbec7d6faae1d3d90d87dae14fb64892ddcf6a9b51ad710`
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
# Wed, 02 Dec 2026 05:20:54 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:20:54 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:20:54 GMT
ENV ROS_DISTRO=kilted
# Wed, 02 Dec 2026 05:20:54 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-core=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:20:54 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:20:54 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:20:54 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:08 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:10 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:11 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:27 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-ros-base=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 07:15:19 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-kilted-perception=0.12.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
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
	-	`sha256:ced097c422c73cf24f4acf18b9260f02c1a6b2db2af0697028fbacd263b201dc`  
		Last Modified: Wed, 02 Dec 2026 05:21:24 GMT  
		Size: 121.5 MB (121471991 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0012b11241890cc970b1f59621eb24735ee230938c13b7b128765052fd42ad88`  
		Last Modified: Wed, 02 Dec 2026 05:21:21 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a09a23e1b467eb3d5cafaf43dbf6bf2c4b19835d9274a090038f9d2da668356d`  
		Last Modified: Wed, 02 Dec 2026 06:23:03 GMT  
		Size: 110.3 MB (110256589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea8356998edca861c4dfcd5f34b7ba7bd6e65c95224a0be77bf8c39ec56b82ab`  
		Last Modified: Wed, 02 Dec 2026 06:23:00 GMT  
		Size: 363.8 KB (363773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a1e261fcc5408b543d40d9886feeeeafc450cdef888d4e752c4dccd9397bd01`  
		Last Modified: Wed, 02 Dec 2026 06:23:00 GMT  
		Size: 2.7 KB (2662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c2c0a4fb37af3aef4d850528cd50b2038aa395193df4cf79a2ff3b53f38a7ab`  
		Last Modified: Wed, 02 Dec 2026 06:23:01 GMT  
		Size: 27.9 MB (27933035 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52324ea0fcd57aef9880cc91337f18794a5f5ac4149cfe8e5fb0fccf822637bc`  
		Last Modified: Wed, 02 Dec 2026 07:18:13 GMT  
		Size: 785.3 MB (785345529 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:kilted-perception-noble` - unknown; unknown

```console
$ docker pull ros@sha256:8bea227dff91de68f2a7980faa109f687bfcf9322f9f553e5dbbcea10266bce1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.1 MB (61068872 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2ba1eb8a4ad4b7a257349618e0a0b5b2b276fb7e8904cfc21a29666e93c6bb09`

```dockerfile
```

-	Layers:
	-	`sha256:21e6f5a57cf97af43f04e5de0c7c90a6a08848034a74334627410f5950c0744f`  
		Last Modified: Wed, 02 Dec 2026 07:17:57 GMT  
		Size: 61.1 MB (61059520 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ead4117c1cfa4ea0d27e3d98071f2aa26915b8cdb1b7075aae73ddc6ffcb349d`  
		Last Modified: Wed, 02 Dec 2026 07:17:54 GMT  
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
