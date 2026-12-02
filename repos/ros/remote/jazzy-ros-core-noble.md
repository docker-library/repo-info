## `ros:jazzy-ros-core-noble`

```console
$ docker pull ros@sha256:7b9ccba83ab1c6128fb4c168b6ec4a46f805b509f3169fc1bc3d3b3087be7d77
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:jazzy-ros-core-noble` - linux; amd64

```console
$ docker pull ros@sha256:6b984aab87f13b4edb77bb2d1ab3a20b63d548d54a5a0d4b5a76ac64a880c9c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **160.5 MB (160457823 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e6cf1fa7c08130c4144dd5d65e3327bf3986224eddc576aa6dbcf69e5c57a3e4`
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

### `ros:jazzy-ros-core-noble` - unknown; unknown

```console
$ docker pull ros@sha256:20bab522fd5d217f071d6891e3d6d36eababb29551af3d099b9b44df5c275855
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.6 MB (18618105 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ecc4d3832c42a80a2c4eb1e306a7ef2e5defcb3536fe52042569fc4f2bfcd4db`

```dockerfile
```

-	Layers:
	-	`sha256:38763ff2f350567cc379f634c2d6bbaf52cccf9ec651ddb00ec26ef5588ca35b`  
		Last Modified: Wed, 02 Dec 2026 05:20:05 GMT  
		Size: 18.6 MB (18603497 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bd5aa6e367656ca28d4aeec749c63eab7f78b8db1917312dd84de2a21a4f7537`  
		Last Modified: Wed, 02 Dec 2026 05:20:04 GMT  
		Size: 14.6 KB (14608 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:jazzy-ros-core-noble` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:ef9c335bd6e6cf7fccc0a8b62e4b086f724e813d725b398119a5e6454d8e6be2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **154.3 MB (154326069 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33495bb0473f4641ac46dc99e189cbc762f35849b075e4f5d18b2364508c5e8b`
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

### `ros:jazzy-ros-core-noble` - unknown; unknown

```console
$ docker pull ros@sha256:d18870afdaeae5b81b2fb27af6935152f09c1ed3f798e5fc49708fbd4676829a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.6 MB (18592236 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e827d8c4738053c2e1dedaaf452ff9ebfbf19b3c3fbf59d0d5f4175e64548fcb`

```dockerfile
```

-	Layers:
	-	`sha256:c408c86e8d15dd3c0c5fe0a2db0b5fdd35b679e8de2234dc7dc133d4a21b1c16`  
		Last Modified: Wed, 02 Dec 2026 05:19:52 GMT  
		Size: 18.6 MB (18577503 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3c9d795d385218988f5a7881982f8105ab9458fa61a23ae2bf738827dab32db7`  
		Last Modified: Wed, 02 Dec 2026 05:19:51 GMT  
		Size: 14.7 KB (14733 bytes)  
		MIME: application/vnd.in-toto+json
