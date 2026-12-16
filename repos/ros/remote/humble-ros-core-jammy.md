## `ros:humble-ros-core-jammy`

```console
$ docker pull ros@sha256:aac2b4215b5564fefc86da71cddfb2bb1486804777e0a532f2fec93a2978c0d6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:humble-ros-core-jammy` - linux; amd64

```console
$ docker pull ros@sha256:3cbe8bddee9c0f4fc144d03231dcf65d2d17e83692139d4479cbe3a0faa67c91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.4 MB (142391880 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e1d34cd8fb366284783fed4dee964a1a082098331c8f389babbf38cabf92a8c`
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
# Wed, 16 Dec 2026 02:53:51 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:53:58 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:54:02 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.jammy_all.deb     && echo "767884cf4ed03116b9d64438930a832ed854147ae435279a7924dfdf60f94433 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:55:39 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 02:55:39 GMT
ENV LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 02:55:39 GMT
ENV ROS_DISTRO=humble
# Wed, 16 Dec 2026 02:55:39 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-ros-core=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:55:39 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:55:39 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 16 Dec 2026 02:55:39 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:962acbff4693afa345a59a1eb4631495676db69beaaa05f524cd6bc98737080c`  
		Last Modified: Wed, 16 Dec 2026 02:56:12 GMT  
		Size: 1.2 MB (1212173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6506eaecce637ae2b2b0097553c6e152b39c3b053b65458468394455af1e386`  
		Last Modified: Wed, 16 Dec 2026 02:56:12 GMT  
		Size: 5.9 MB (5936676 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a134928d31b3e1667718c8bdaa50e456ce6998baf4b9aa75bca48d3538dccb3e`  
		Last Modified: Wed, 16 Dec 2026 02:56:11 GMT  
		Size: 98.0 KB (97985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6b0d50f618bc63037bf7b6d232b814418562f958b5fa88f6e4ea2ecbb7eca1b`  
		Last Modified: Wed, 16 Dec 2026 02:56:15 GMT  
		Size: 105.3 MB (105267642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64a4e4fd69a00794dbf88512fcd5bce57eb99b4acbe1873688f0ca3448a72032`  
		Last Modified: Wed, 16 Dec 2026 02:56:13 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:humble-ros-core-jammy` - unknown; unknown

```console
$ docker pull ros@sha256:30ca2106d8126cbcdc65fadd1a274ed98ca6ec5a8b5fcac2ee1fdecd926d1e37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.0 MB (18038044 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9950c0a81bd7932c4b078bdb843bf2bb4d7028201f42a23bb95a0d06904628f5`

```dockerfile
```

-	Layers:
	-	`sha256:148045937fa98d9b0d3a0f9b38aa2ad1923a60cd5d377896124af7d957278e0d`  
		Last Modified: Wed, 16 Dec 2026 02:56:12 GMT  
		Size: 18.0 MB (18023418 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9596d7ea923e97f71885cef54b439764af340def32f768516b4dcf2ff2b05441`  
		Last Modified: Wed, 16 Dec 2026 02:56:11 GMT  
		Size: 14.6 KB (14626 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:humble-ros-core-jammy` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:8f9b5c6fcf5ba806087556ff7a66033c9bb45b3082270cef5684d239a4f54045
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **138.1 MB (138117183 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e3db6bf16ccbcc360b6d794856eb399584b90b7e0df3e8915475e3c6fb2f5f0`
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
# Wed, 16 Dec 2026 03:03:47 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:04:15 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:04:20 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.jammy_all.deb     && echo "767884cf4ed03116b9d64438930a832ed854147ae435279a7924dfdf60f94433 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:05:59 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:05:59 GMT
ENV LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 03:05:59 GMT
ENV ROS_DISTRO=humble
# Wed, 16 Dec 2026 03:05:59 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-ros-core=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:05:59 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 03:05:59 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 16 Dec 2026 03:05:59 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f80dd429d703275fc00b0aa85408707b631a36e488bc2091a20581824c57b25`  
		Last Modified: Wed, 16 Dec 2026 03:06:37 GMT  
		Size: 1.2 MB (1212240 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e10e5a495baba769b070ab67d6a55ff905db91c6e89b4d7f3f4ab078e09c354c`  
		Last Modified: Wed, 16 Dec 2026 03:06:37 GMT  
		Size: 5.9 MB (5898193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b92d62424da3e145f1aa378ed68d8b7e6978c3fcfc228112ec28b5814a7c5e52`  
		Last Modified: Wed, 16 Dec 2026 03:06:37 GMT  
		Size: 98.0 KB (98050 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6dc067b5c9f70258614f1d86fcd125fe6f1ec35c5371d097344a857b743294ff`  
		Last Modified: Wed, 16 Dec 2026 03:06:39 GMT  
		Size: 103.1 MB (103098137 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c1c9a66782a36638a9ffde45655196d0830a645eb2c02ed70f75e3c8fd0979c`  
		Last Modified: Wed, 16 Dec 2026 03:06:38 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:humble-ros-core-jammy` - unknown; unknown

```console
$ docker pull ros@sha256:5268a0026bf5b2946d3ae51aaa3d4e320bb190c4868efed98fbebab1ee13cf71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.0 MB (18023056 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86ac5b4c48cc1c6a36df35e8550fa600a062fb65762b7aceab9922af0a8a7d0f`

```dockerfile
```

-	Layers:
	-	`sha256:1bf3b087bf11554f975a0e3114c1a4afecea9fb3e03e0226138babf3d5d87c07`  
		Last Modified: Wed, 16 Dec 2026 03:06:38 GMT  
		Size: 18.0 MB (18008305 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0698fabec4a6809c2e4678cd7ef053ecdd05831d9d51143cda05e1285aed10e3`  
		Last Modified: Wed, 16 Dec 2026 03:06:37 GMT  
		Size: 14.8 KB (14751 bytes)  
		MIME: application/vnd.in-toto+json
