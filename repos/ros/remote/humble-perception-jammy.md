## `ros:humble-perception-jammy`

```console
$ docker pull ros@sha256:51cde76d847e2b0702a897633171947e86bce8486c024febdb7857edbce911f5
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
$ docker pull ros@sha256:f46990e5efcbc868526525142a6a5dad7efb1ce3633404d54ac0967cb0e90bc4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **917.5 MB (917482787 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:adce7b07d5abd15e665225b1e185d4a11f961693781a5cd3f63130b7dc455ecc`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:30:15 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:30:23 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:30:29 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.jammy_all.deb     && echo "767884cf4ed03116b9d64438930a832ed854147ae435279a7924dfdf60f94433 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:32:00 GMT
ENV LANG=C.UTF-8
# Fri, 20 Nov 2026 03:32:00 GMT
ENV LC_ALL=C.UTF-8
# Fri, 20 Nov 2026 03:32:00 GMT
ENV ROS_DISTRO=humble
# Fri, 20 Nov 2026 03:32:00 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-ros-core=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:32:00 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Fri, 20 Nov 2026 03:32:00 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Fri, 20 Nov 2026 03:32:00 GMT
CMD ["bash"]
# Fri, 20 Nov 2026 04:27:08 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 04:27:11 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Fri, 20 Nov 2026 04:27:14 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Fri, 20 Nov 2026 04:28:06 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-ros-base=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 05:22:19 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-perception=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e9ca9e95881a8cb28512ec3b2400b15f438f6b4c3ca3af9fd776941ed8eedfa`  
		Last Modified: Fri, 20 Nov 2026 03:32:26 GMT  
		Size: 1.2 MB (1215079 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a8d0f616b49ac6f82978d7209b58950a45e03beb96cfbd0a448cc2976113e4c`  
		Last Modified: Fri, 20 Nov 2026 03:32:26 GMT  
		Size: 5.9 MB (5910769 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd9a096eeef2a70209e51a15f84f3c5c20fdcc6e2fbe45780b785890d0702bf5`  
		Last Modified: Fri, 20 Nov 2026 03:32:26 GMT  
		Size: 98.1 KB (98075 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8526d9ed09a9d90ff6777d272583eabb030092ea3e6e08f06b67705ced0032b7`  
		Last Modified: Fri, 20 Nov 2026 03:32:29 GMT  
		Size: 103.1 MB (103070782 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a529bb895ff9f8fe1bc760e644fb3cc339e3aab7b8648b9f97f3af271aa057d8`  
		Last Modified: Fri, 20 Nov 2026 03:32:27 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c987541f301a4fccd4118557c226fb3e7a0afac3e38cfa3293a2fdd0e3546b5`  
		Last Modified: Fri, 20 Nov 2026 04:28:40 GMT  
		Size: 95.8 MB (95836274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56854e61de360c6311d10f4cff9766872461e320e8d3826f0d0c7509ea97226c`  
		Last Modified: Fri, 20 Nov 2026 04:28:37 GMT  
		Size: 376.2 KB (376178 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68402d72855c9c5e5b830a2e4a3c355cdec5e4eced5d9c0302868b0b269efb88`  
		Last Modified: Fri, 20 Nov 2026 04:28:37 GMT  
		Size: 2.7 KB (2703 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6eed580638228b36f38eefe2ae8b7eb637743e16553e3e0266ff22d801ef7d2`  
		Last Modified: Fri, 20 Nov 2026 04:28:39 GMT  
		Size: 22.8 MB (22754820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a20c3a6ee3f28e018dc62deffc03b374524baf6e859cb1ec32aebcb01c2ae018`  
		Last Modified: Fri, 20 Nov 2026 05:25:00 GMT  
		Size: 660.2 MB (660216510 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:humble-perception-jammy` - unknown; unknown

```console
$ docker pull ros@sha256:d37a26d620d344132197e3b24c41406836218395e7ece608d932cc26c3a7df0c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.1 MB (59057201 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f6c9f748c25543a7209ead9447c6d5b01942bb8788c280f0c762d35220ffefd`

```dockerfile
```

-	Layers:
	-	`sha256:4e4a625e7ba8e2e3c7fe680a4a0c636a74dce1709f713b498d90dd70a6c4560c`  
		Last Modified: Fri, 20 Nov 2026 05:24:51 GMT  
		Size: 59.0 MB (59047770 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c2fadfc4bb5f2674b946490338aca5542f4124b6aa6a6078f7a56a2531b87061`  
		Last Modified: Fri, 20 Nov 2026 05:24:48 GMT  
		Size: 9.4 KB (9431 bytes)  
		MIME: application/vnd.in-toto+json
