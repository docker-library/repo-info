## `ros:humble-perception-jammy`

```console
$ docker pull ros@sha256:366793f50bf93a5eb128d836ab075e6b76543fb48e746212bc06cb7386f090c7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:humble-perception-jammy` - linux; amd64

```console
$ docker pull ros@sha256:3fa0fab77bda96aa6790828090b56cc95dbb7c143fcbbac022f644d212694e3b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **956.4 MB (956384598 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e6aa1b1859a40a899c6de78d2ac648732066ad01a12783791dce7a518cc922b8`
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
# Wed, 16 Dec 2026 03:45:37 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:45:40 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 16 Dec 2026 03:45:44 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 16 Dec 2026 03:46:43 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-ros-base=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:47:28 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-perception=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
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
	-	`sha256:bafb83980fc5ea93f783b4e899eaab57029f32695720120104bc2540d5d4d53d`  
		Last Modified: Wed, 16 Dec 2026 03:47:31 GMT  
		Size: 98.0 MB (98035646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6922eac4de2691805d45304ccdd0545859c09b373c94442c7f974a07c14fe8ee`  
		Last Modified: Wed, 16 Dec 2026 03:47:28 GMT  
		Size: 379.8 KB (379758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7daad3be7aa832915172ee8758e83c01f93a8ea8899594e1865e86465a921a5`  
		Last Modified: Wed, 16 Dec 2026 03:47:28 GMT  
		Size: 2.7 KB (2692 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c3085fab340d46efcc6026525fa76b8830ecc9205438fd3b9ed5ac5019574a5`  
		Last Modified: Wed, 16 Dec 2026 03:47:29 GMT  
		Size: 23.4 MB (23352704 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0071a37c4b4f9928f8befc4a10c615b55483a7cd49ee6bf5c6d8cac02fbb1866`  
		Last Modified: Wed, 16 Dec 2026 04:50:22 GMT  
		Size: 692.2 MB (692221918 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:humble-perception-jammy` - unknown; unknown

```console
$ docker pull ros@sha256:fadbd9367f8fd4eb00c5abdd1c23a1b8111d34db6f400b8709dbe2f5e34f76c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.7 MB (59697456 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:637b646959378c4a11cae086e7fe70db8bdbac1436a2bc8193e399e8e4c8b20e`

```dockerfile
```

-	Layers:
	-	`sha256:1720fb0ec642bceadd715e08ac56950400e745abe930ec8e7f5e8fdb4ed86f18`  
		Last Modified: Wed, 16 Dec 2026 04:50:10 GMT  
		Size: 59.7 MB (59688105 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d59edde3820ca375f45654f41290092542807650eaba6f3d00e66aff43704867`  
		Last Modified: Wed, 16 Dec 2026 04:50:07 GMT  
		Size: 9.4 KB (9351 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:humble-perception-jammy` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:61515cb7ddcfdc526f37dbad2c3b8f971991a186eb8e79427d00e210dfbb5bb4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **919.4 MB (919438740 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d9e6b70d030ba1c2eb68c8dff8b7f0bb8c2b4bb8efccf65944d277156b0eb95`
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
# Wed, 16 Dec 2026 04:16:29 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:16:33 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 16 Dec 2026 04:16:37 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 16 Dec 2026 04:17:31 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-ros-base=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 05:21:04 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-perception=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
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
	-	`sha256:16f6ba8d4fc16bca58f5e35ae1e15baa7152d0b7ef1bc5f388f114ec352275e1`  
		Last Modified: Wed, 16 Dec 2026 04:18:23 GMT  
		Size: 98.0 MB (97952874 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:010b252abfe5138318d8765dace7285845233d11e3e3217140075fa945eb3b7b`  
		Last Modified: Wed, 16 Dec 2026 04:18:20 GMT  
		Size: 379.8 KB (379758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d5c3247c0234729c5e40709c395986eaf90169428dea4d1eff967a8bf44bd78`  
		Last Modified: Wed, 16 Dec 2026 04:18:20 GMT  
		Size: 2.7 KB (2686 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:589680376a3814d9d64ba85d7808d6ce521812dbdc87f7989ba916622a11e9f5`  
		Last Modified: Wed, 16 Dec 2026 04:18:21 GMT  
		Size: 22.8 MB (22756317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00fb5193f5e0def0a40aa3129a7b6460f488e82dee1ed595a12866a673abce4d`  
		Last Modified: Wed, 16 Dec 2026 05:24:07 GMT  
		Size: 660.2 MB (660229922 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:humble-perception-jammy` - unknown; unknown

```console
$ docker pull ros@sha256:9cc674a6615abe7549d84ee64258223b43f1733246d5c3cb7491e77cf5fede49
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.7 MB (59681798 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4de58d43a80293827b908cfdf938fbd99c52f02a63359bc162911e22b9517058`

```dockerfile
```

-	Layers:
	-	`sha256:2cb82ee29be53b1ed333d1e102ddaf7fd917237786b88469e075425b4c9bb109`  
		Last Modified: Wed, 16 Dec 2026 05:23:54 GMT  
		Size: 59.7 MB (59672366 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1e00b7a8e598ae1362119b92fa821ce2aa97775348285c4cbf8d5c19980ead87`  
		Last Modified: Wed, 16 Dec 2026 05:23:51 GMT  
		Size: 9.4 KB (9432 bytes)  
		MIME: application/vnd.in-toto+json
