<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `ros`

-	[`ros:humble`](#roshumble)
-	[`ros:humble-perception`](#roshumble-perception)
-	[`ros:humble-perception-jammy`](#roshumble-perception-jammy)
-	[`ros:humble-ros-base`](#roshumble-ros-base)
-	[`ros:humble-ros-base-jammy`](#roshumble-ros-base-jammy)
-	[`ros:humble-ros-core`](#roshumble-ros-core)
-	[`ros:humble-ros-core-jammy`](#roshumble-ros-core-jammy)
-	[`ros:jazzy`](#rosjazzy)
-	[`ros:jazzy-perception`](#rosjazzy-perception)
-	[`ros:jazzy-perception-noble`](#rosjazzy-perception-noble)
-	[`ros:jazzy-ros-base`](#rosjazzy-ros-base)
-	[`ros:jazzy-ros-base-noble`](#rosjazzy-ros-base-noble)
-	[`ros:jazzy-ros-core`](#rosjazzy-ros-core)
-	[`ros:jazzy-ros-core-noble`](#rosjazzy-ros-core-noble)
-	[`ros:kilted`](#roskilted)
-	[`ros:kilted-perception`](#roskilted-perception)
-	[`ros:kilted-perception-noble`](#roskilted-perception-noble)
-	[`ros:kilted-ros-base`](#roskilted-ros-base)
-	[`ros:kilted-ros-base-noble`](#roskilted-ros-base-noble)
-	[`ros:kilted-ros-core`](#roskilted-ros-core)
-	[`ros:kilted-ros-core-noble`](#roskilted-ros-core-noble)
-	[`ros:latest`](#roslatest)
-	[`ros:lyrical`](#roslyrical)
-	[`ros:lyrical-perception`](#roslyrical-perception)
-	[`ros:lyrical-perception-resolute`](#roslyrical-perception-resolute)
-	[`ros:lyrical-ros-base`](#roslyrical-ros-base)
-	[`ros:lyrical-ros-base-resolute`](#roslyrical-ros-base-resolute)
-	[`ros:lyrical-ros-core`](#roslyrical-ros-core)
-	[`ros:lyrical-ros-core-resolute`](#roslyrical-ros-core-resolute)
-	[`ros:rolling`](#rosrolling)
-	[`ros:rolling-perception`](#rosrolling-perception)
-	[`ros:rolling-perception-resolute`](#rosrolling-perception-resolute)
-	[`ros:rolling-ros-base`](#rosrolling-ros-base)
-	[`ros:rolling-ros-base-resolute`](#rosrolling-ros-base-resolute)
-	[`ros:rolling-ros-core`](#rosrolling-ros-core)
-	[`ros:rolling-ros-core-resolute`](#rosrolling-ros-core-resolute)

## `ros:humble`

```console
$ docker pull ros@sha256:a18afd4a42ad603579d03b9012385dfeaf2e848423f0a6c41699766e7849c86c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:humble` - linux; amd64

```console
$ docker pull ros@sha256:82a392264742a757c697c11b2ec9967dc856f60c87bd14fe2e889b0b767bf1c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **264.5 MB (264530282 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4d9cac9ed967fbd5501f93c2e52b595be2cd85e4a54a0d1f0058bf7648d6da19`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:29:41 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:29:48 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:29:52 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.jammy_all.deb     && echo "767884cf4ed03116b9d64438930a832ed854147ae435279a7924dfdf60f94433 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:30:27 GMT
ENV LANG=C.UTF-8
# Fri, 20 Nov 2026 03:30:27 GMT
ENV LC_ALL=C.UTF-8
# Fri, 20 Nov 2026 03:30:27 GMT
ENV ROS_DISTRO=humble
# Fri, 20 Nov 2026 03:30:27 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-ros-core=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:30:27 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Fri, 20 Nov 2026 03:30:27 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Fri, 20 Nov 2026 03:30:27 GMT
CMD ["bash"]
# Fri, 20 Nov 2026 04:25:45 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 04:25:49 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Fri, 20 Nov 2026 04:25:52 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Fri, 20 Nov 2026 04:26:10 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-ros-base=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd66fcdd35c1c0e7c55370dda64e2ce38a9dd0555069440c43e706fba574dabe`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 1.2 MB (1214950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5509c707d84c2229a1d03ce0161c933e7337442c72533d24c3fcae135ad20197`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 6.0 MB (5952919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06ee1fac6c7b4715632f9d7feb6e2ec4efe428db8dcf84625883db08411ef65a`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 98.0 KB (97953 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:656e27b69d437c8ea329aa7e87afbe0586b5abe963f62dfb5d9016dbec2319d8`  
		Last Modified: Fri, 20 Nov 2026 03:30:54 GMT  
		Size: 105.3 MB (105260026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16776ebecf23414a919177c423aa3c12f2dc2a2b196bdb718d92894eac61e796`  
		Last Modified: Fri, 20 Nov 2026 03:30:52 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3257cabf06cf30d395b4a38e05128ad640a008a99fdfed4e68fa6f0923a3afb`  
		Last Modified: Fri, 20 Nov 2026 04:26:44 GMT  
		Size: 98.2 MB (98203761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fac52be0be6cf37cc0544d25164d9870d7d13636b0d4d70933c2432a88db141`  
		Last Modified: Fri, 20 Nov 2026 04:26:41 GMT  
		Size: 376.2 KB (376178 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09d99732c3880ef3ea76acf0a6dce879efbe26c711f0ded6136cfa948b970341`  
		Last Modified: Fri, 20 Nov 2026 04:26:41 GMT  
		Size: 2.7 KB (2690 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:952b68e3c377a9c17e47d38599fbc87e34b2eb45eefb8a610853f2cac29dfbd9`  
		Last Modified: Fri, 20 Nov 2026 04:26:42 GMT  
		Size: 23.4 MB (23351795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:humble` - unknown; unknown

```console
$ docker pull ros@sha256:5da75b28d3696604347a713be9bfa7f747643840011c97481209e6b13dba2f2f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.0 MB (23974880 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:26a14889b53f8098ffd0faf34952a15cc10f04a44821ebcf57f5625b43b6047b`

```dockerfile
```

-	Layers:
	-	`sha256:dc5422c6d624b8d37be6790a406dd245a5f31b3b300d3d0f9a45bd527714bf76`  
		Last Modified: Fri, 20 Nov 2026 04:26:42 GMT  
		Size: 24.0 MB (23958532 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dd7c49e2bd6255472c5852a3a6afe977a92b025e9571b256499b9142906998a9`  
		Last Modified: Fri, 20 Nov 2026 04:26:41 GMT  
		Size: 16.3 KB (16348 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:humble` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:fe235b3680bd63d264d3ddb3db1b23f7022b42a9039859d95c56ec52ed79c822
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **257.3 MB (257266277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fad7f405e3f4c000eb5de1d453e03d6e3e2f05b60c03d2a0afa5f25a7ba9b9c4`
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

### `ros:humble` - unknown; unknown

```console
$ docker pull ros@sha256:6ea61d2ba0fe1b77218e97de3fd634660dcc695fcb66dbf2f0597a5c4c2dd977
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.0 MB (23988034 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ad4c051e1767720bb0bce2738ddc01258bf63ee29adc4d044badc2c71a6e94d`

```dockerfile
```

-	Layers:
	-	`sha256:91dec6c74be795e375612a92b5ac04547cfbfa4d57ca049a8a56f68259c8423f`  
		Last Modified: Fri, 20 Nov 2026 04:28:38 GMT  
		Size: 24.0 MB (23971549 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ecdd7e316c99b9a406e9d17fcc0a0102ffb99699f45984745c159d2008218547`  
		Last Modified: Fri, 20 Nov 2026 04:28:37 GMT  
		Size: 16.5 KB (16485 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:humble-perception`

```console
$ docker pull ros@sha256:cbeab056679233ed17b26f3d3cdd61bef289cd161dce02c5ed43d82eef27da85
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:humble-perception` - linux; amd64

```console
$ docker pull ros@sha256:987d7fb655e40173748583ccc043cf49df184dc44d61539cd849cd211ccbda55
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **956.8 MB (956756636 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba7440fe3bfbd04c833e4623d9aaf05cdbfe69743a991817b0293287d4ea787f`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:29:41 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:29:48 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:29:52 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.jammy_all.deb     && echo "767884cf4ed03116b9d64438930a832ed854147ae435279a7924dfdf60f94433 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:30:27 GMT
ENV LANG=C.UTF-8
# Fri, 20 Nov 2026 03:30:27 GMT
ENV LC_ALL=C.UTF-8
# Fri, 20 Nov 2026 03:30:27 GMT
ENV ROS_DISTRO=humble
# Fri, 20 Nov 2026 03:30:27 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-ros-core=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:30:27 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Fri, 20 Nov 2026 03:30:27 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Fri, 20 Nov 2026 03:30:27 GMT
CMD ["bash"]
# Fri, 20 Nov 2026 04:25:45 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 04:25:49 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Fri, 20 Nov 2026 04:25:52 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Fri, 20 Nov 2026 04:26:10 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-ros-base=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 05:16:11 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-perception=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd66fcdd35c1c0e7c55370dda64e2ce38a9dd0555069440c43e706fba574dabe`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 1.2 MB (1214950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5509c707d84c2229a1d03ce0161c933e7337442c72533d24c3fcae135ad20197`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 6.0 MB (5952919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06ee1fac6c7b4715632f9d7feb6e2ec4efe428db8dcf84625883db08411ef65a`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 98.0 KB (97953 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:656e27b69d437c8ea329aa7e87afbe0586b5abe963f62dfb5d9016dbec2319d8`  
		Last Modified: Fri, 20 Nov 2026 03:30:54 GMT  
		Size: 105.3 MB (105260026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16776ebecf23414a919177c423aa3c12f2dc2a2b196bdb718d92894eac61e796`  
		Last Modified: Fri, 20 Nov 2026 03:30:52 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3257cabf06cf30d395b4a38e05128ad640a008a99fdfed4e68fa6f0923a3afb`  
		Last Modified: Fri, 20 Nov 2026 04:26:44 GMT  
		Size: 98.2 MB (98203761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fac52be0be6cf37cc0544d25164d9870d7d13636b0d4d70933c2432a88db141`  
		Last Modified: Fri, 20 Nov 2026 04:26:41 GMT  
		Size: 376.2 KB (376178 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09d99732c3880ef3ea76acf0a6dce879efbe26c711f0ded6136cfa948b970341`  
		Last Modified: Fri, 20 Nov 2026 04:26:41 GMT  
		Size: 2.7 KB (2690 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:952b68e3c377a9c17e47d38599fbc87e34b2eb45eefb8a610853f2cac29dfbd9`  
		Last Modified: Fri, 20 Nov 2026 04:26:42 GMT  
		Size: 23.4 MB (23351795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd0483c9691549ff96592aabbf8a0e9874b34eeacac18472ff4cc0246b016e0c`  
		Last Modified: Fri, 20 Nov 2026 05:18:56 GMT  
		Size: 692.2 MB (692226354 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:humble-perception` - unknown; unknown

```console
$ docker pull ros@sha256:2f3cf1421f44e35d64d5177a59c28d9112dbf78190146f28fa0d984ad4edb2d3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.1 MB (59072797 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:94db52644573cacb5993e9fd097b77aef6633219798537960b6ba4282e0e4800`

```dockerfile
```

-	Layers:
	-	`sha256:f51c4a77c717122ac0b459cd9369d1af486e44d29a99ebab0d0b9ac7afd3619e`  
		Last Modified: Fri, 20 Nov 2026 05:18:44 GMT  
		Size: 59.1 MB (59063445 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e687fb851e4e4f783a3b1b601ce2d63d36480f3ae2b5f7a9d93894c264edc2e4`  
		Last Modified: Fri, 20 Nov 2026 05:18:42 GMT  
		Size: 9.4 KB (9352 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:humble-perception` - linux; arm64 variant v8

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

### `ros:humble-perception` - unknown; unknown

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

## `ros:humble-perception-jammy`

```console
$ docker pull ros@sha256:cbeab056679233ed17b26f3d3cdd61bef289cd161dce02c5ed43d82eef27da85
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:humble-perception-jammy` - linux; amd64

```console
$ docker pull ros@sha256:987d7fb655e40173748583ccc043cf49df184dc44d61539cd849cd211ccbda55
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **956.8 MB (956756636 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba7440fe3bfbd04c833e4623d9aaf05cdbfe69743a991817b0293287d4ea787f`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:29:41 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:29:48 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:29:52 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.jammy_all.deb     && echo "767884cf4ed03116b9d64438930a832ed854147ae435279a7924dfdf60f94433 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:30:27 GMT
ENV LANG=C.UTF-8
# Fri, 20 Nov 2026 03:30:27 GMT
ENV LC_ALL=C.UTF-8
# Fri, 20 Nov 2026 03:30:27 GMT
ENV ROS_DISTRO=humble
# Fri, 20 Nov 2026 03:30:27 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-ros-core=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:30:27 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Fri, 20 Nov 2026 03:30:27 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Fri, 20 Nov 2026 03:30:27 GMT
CMD ["bash"]
# Fri, 20 Nov 2026 04:25:45 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 04:25:49 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Fri, 20 Nov 2026 04:25:52 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Fri, 20 Nov 2026 04:26:10 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-ros-base=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 05:16:11 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-perception=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd66fcdd35c1c0e7c55370dda64e2ce38a9dd0555069440c43e706fba574dabe`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 1.2 MB (1214950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5509c707d84c2229a1d03ce0161c933e7337442c72533d24c3fcae135ad20197`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 6.0 MB (5952919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06ee1fac6c7b4715632f9d7feb6e2ec4efe428db8dcf84625883db08411ef65a`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 98.0 KB (97953 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:656e27b69d437c8ea329aa7e87afbe0586b5abe963f62dfb5d9016dbec2319d8`  
		Last Modified: Fri, 20 Nov 2026 03:30:54 GMT  
		Size: 105.3 MB (105260026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16776ebecf23414a919177c423aa3c12f2dc2a2b196bdb718d92894eac61e796`  
		Last Modified: Fri, 20 Nov 2026 03:30:52 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3257cabf06cf30d395b4a38e05128ad640a008a99fdfed4e68fa6f0923a3afb`  
		Last Modified: Fri, 20 Nov 2026 04:26:44 GMT  
		Size: 98.2 MB (98203761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fac52be0be6cf37cc0544d25164d9870d7d13636b0d4d70933c2432a88db141`  
		Last Modified: Fri, 20 Nov 2026 04:26:41 GMT  
		Size: 376.2 KB (376178 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09d99732c3880ef3ea76acf0a6dce879efbe26c711f0ded6136cfa948b970341`  
		Last Modified: Fri, 20 Nov 2026 04:26:41 GMT  
		Size: 2.7 KB (2690 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:952b68e3c377a9c17e47d38599fbc87e34b2eb45eefb8a610853f2cac29dfbd9`  
		Last Modified: Fri, 20 Nov 2026 04:26:42 GMT  
		Size: 23.4 MB (23351795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd0483c9691549ff96592aabbf8a0e9874b34eeacac18472ff4cc0246b016e0c`  
		Last Modified: Fri, 20 Nov 2026 05:18:56 GMT  
		Size: 692.2 MB (692226354 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:humble-perception-jammy` - unknown; unknown

```console
$ docker pull ros@sha256:2f3cf1421f44e35d64d5177a59c28d9112dbf78190146f28fa0d984ad4edb2d3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.1 MB (59072797 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:94db52644573cacb5993e9fd097b77aef6633219798537960b6ba4282e0e4800`

```dockerfile
```

-	Layers:
	-	`sha256:f51c4a77c717122ac0b459cd9369d1af486e44d29a99ebab0d0b9ac7afd3619e`  
		Last Modified: Fri, 20 Nov 2026 05:18:44 GMT  
		Size: 59.1 MB (59063445 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e687fb851e4e4f783a3b1b601ce2d63d36480f3ae2b5f7a9d93894c264edc2e4`  
		Last Modified: Fri, 20 Nov 2026 05:18:42 GMT  
		Size: 9.4 KB (9352 bytes)  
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

## `ros:humble-ros-base`

```console
$ docker pull ros@sha256:a18afd4a42ad603579d03b9012385dfeaf2e848423f0a6c41699766e7849c86c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:humble-ros-base` - linux; amd64

```console
$ docker pull ros@sha256:82a392264742a757c697c11b2ec9967dc856f60c87bd14fe2e889b0b767bf1c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **264.5 MB (264530282 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4d9cac9ed967fbd5501f93c2e52b595be2cd85e4a54a0d1f0058bf7648d6da19`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:29:41 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:29:48 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:29:52 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.jammy_all.deb     && echo "767884cf4ed03116b9d64438930a832ed854147ae435279a7924dfdf60f94433 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:30:27 GMT
ENV LANG=C.UTF-8
# Fri, 20 Nov 2026 03:30:27 GMT
ENV LC_ALL=C.UTF-8
# Fri, 20 Nov 2026 03:30:27 GMT
ENV ROS_DISTRO=humble
# Fri, 20 Nov 2026 03:30:27 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-ros-core=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:30:27 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Fri, 20 Nov 2026 03:30:27 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Fri, 20 Nov 2026 03:30:27 GMT
CMD ["bash"]
# Fri, 20 Nov 2026 04:25:45 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 04:25:49 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Fri, 20 Nov 2026 04:25:52 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Fri, 20 Nov 2026 04:26:10 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-ros-base=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd66fcdd35c1c0e7c55370dda64e2ce38a9dd0555069440c43e706fba574dabe`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 1.2 MB (1214950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5509c707d84c2229a1d03ce0161c933e7337442c72533d24c3fcae135ad20197`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 6.0 MB (5952919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06ee1fac6c7b4715632f9d7feb6e2ec4efe428db8dcf84625883db08411ef65a`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 98.0 KB (97953 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:656e27b69d437c8ea329aa7e87afbe0586b5abe963f62dfb5d9016dbec2319d8`  
		Last Modified: Fri, 20 Nov 2026 03:30:54 GMT  
		Size: 105.3 MB (105260026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16776ebecf23414a919177c423aa3c12f2dc2a2b196bdb718d92894eac61e796`  
		Last Modified: Fri, 20 Nov 2026 03:30:52 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3257cabf06cf30d395b4a38e05128ad640a008a99fdfed4e68fa6f0923a3afb`  
		Last Modified: Fri, 20 Nov 2026 04:26:44 GMT  
		Size: 98.2 MB (98203761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fac52be0be6cf37cc0544d25164d9870d7d13636b0d4d70933c2432a88db141`  
		Last Modified: Fri, 20 Nov 2026 04:26:41 GMT  
		Size: 376.2 KB (376178 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09d99732c3880ef3ea76acf0a6dce879efbe26c711f0ded6136cfa948b970341`  
		Last Modified: Fri, 20 Nov 2026 04:26:41 GMT  
		Size: 2.7 KB (2690 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:952b68e3c377a9c17e47d38599fbc87e34b2eb45eefb8a610853f2cac29dfbd9`  
		Last Modified: Fri, 20 Nov 2026 04:26:42 GMT  
		Size: 23.4 MB (23351795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:humble-ros-base` - unknown; unknown

```console
$ docker pull ros@sha256:5da75b28d3696604347a713be9bfa7f747643840011c97481209e6b13dba2f2f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.0 MB (23974880 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:26a14889b53f8098ffd0faf34952a15cc10f04a44821ebcf57f5625b43b6047b`

```dockerfile
```

-	Layers:
	-	`sha256:dc5422c6d624b8d37be6790a406dd245a5f31b3b300d3d0f9a45bd527714bf76`  
		Last Modified: Fri, 20 Nov 2026 04:26:42 GMT  
		Size: 24.0 MB (23958532 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dd7c49e2bd6255472c5852a3a6afe977a92b025e9571b256499b9142906998a9`  
		Last Modified: Fri, 20 Nov 2026 04:26:41 GMT  
		Size: 16.3 KB (16348 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:humble-ros-base` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:fe235b3680bd63d264d3ddb3db1b23f7022b42a9039859d95c56ec52ed79c822
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **257.3 MB (257266277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fad7f405e3f4c000eb5de1d453e03d6e3e2f05b60c03d2a0afa5f25a7ba9b9c4`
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

### `ros:humble-ros-base` - unknown; unknown

```console
$ docker pull ros@sha256:6ea61d2ba0fe1b77218e97de3fd634660dcc695fcb66dbf2f0597a5c4c2dd977
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.0 MB (23988034 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ad4c051e1767720bb0bce2738ddc01258bf63ee29adc4d044badc2c71a6e94d`

```dockerfile
```

-	Layers:
	-	`sha256:91dec6c74be795e375612a92b5ac04547cfbfa4d57ca049a8a56f68259c8423f`  
		Last Modified: Fri, 20 Nov 2026 04:28:38 GMT  
		Size: 24.0 MB (23971549 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ecdd7e316c99b9a406e9d17fcc0a0102ffb99699f45984745c159d2008218547`  
		Last Modified: Fri, 20 Nov 2026 04:28:37 GMT  
		Size: 16.5 KB (16485 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:humble-ros-base-jammy`

```console
$ docker pull ros@sha256:a18afd4a42ad603579d03b9012385dfeaf2e848423f0a6c41699766e7849c86c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:humble-ros-base-jammy` - linux; amd64

```console
$ docker pull ros@sha256:82a392264742a757c697c11b2ec9967dc856f60c87bd14fe2e889b0b767bf1c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **264.5 MB (264530282 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4d9cac9ed967fbd5501f93c2e52b595be2cd85e4a54a0d1f0058bf7648d6da19`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:29:41 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:29:48 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:29:52 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.jammy_all.deb     && echo "767884cf4ed03116b9d64438930a832ed854147ae435279a7924dfdf60f94433 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:30:27 GMT
ENV LANG=C.UTF-8
# Fri, 20 Nov 2026 03:30:27 GMT
ENV LC_ALL=C.UTF-8
# Fri, 20 Nov 2026 03:30:27 GMT
ENV ROS_DISTRO=humble
# Fri, 20 Nov 2026 03:30:27 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-ros-core=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:30:27 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Fri, 20 Nov 2026 03:30:27 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Fri, 20 Nov 2026 03:30:27 GMT
CMD ["bash"]
# Fri, 20 Nov 2026 04:25:45 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 04:25:49 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Fri, 20 Nov 2026 04:25:52 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Fri, 20 Nov 2026 04:26:10 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-ros-base=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd66fcdd35c1c0e7c55370dda64e2ce38a9dd0555069440c43e706fba574dabe`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 1.2 MB (1214950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5509c707d84c2229a1d03ce0161c933e7337442c72533d24c3fcae135ad20197`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 6.0 MB (5952919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06ee1fac6c7b4715632f9d7feb6e2ec4efe428db8dcf84625883db08411ef65a`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 98.0 KB (97953 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:656e27b69d437c8ea329aa7e87afbe0586b5abe963f62dfb5d9016dbec2319d8`  
		Last Modified: Fri, 20 Nov 2026 03:30:54 GMT  
		Size: 105.3 MB (105260026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16776ebecf23414a919177c423aa3c12f2dc2a2b196bdb718d92894eac61e796`  
		Last Modified: Fri, 20 Nov 2026 03:30:52 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3257cabf06cf30d395b4a38e05128ad640a008a99fdfed4e68fa6f0923a3afb`  
		Last Modified: Fri, 20 Nov 2026 04:26:44 GMT  
		Size: 98.2 MB (98203761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fac52be0be6cf37cc0544d25164d9870d7d13636b0d4d70933c2432a88db141`  
		Last Modified: Fri, 20 Nov 2026 04:26:41 GMT  
		Size: 376.2 KB (376178 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09d99732c3880ef3ea76acf0a6dce879efbe26c711f0ded6136cfa948b970341`  
		Last Modified: Fri, 20 Nov 2026 04:26:41 GMT  
		Size: 2.7 KB (2690 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:952b68e3c377a9c17e47d38599fbc87e34b2eb45eefb8a610853f2cac29dfbd9`  
		Last Modified: Fri, 20 Nov 2026 04:26:42 GMT  
		Size: 23.4 MB (23351795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:humble-ros-base-jammy` - unknown; unknown

```console
$ docker pull ros@sha256:5da75b28d3696604347a713be9bfa7f747643840011c97481209e6b13dba2f2f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.0 MB (23974880 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:26a14889b53f8098ffd0faf34952a15cc10f04a44821ebcf57f5625b43b6047b`

```dockerfile
```

-	Layers:
	-	`sha256:dc5422c6d624b8d37be6790a406dd245a5f31b3b300d3d0f9a45bd527714bf76`  
		Last Modified: Fri, 20 Nov 2026 04:26:42 GMT  
		Size: 24.0 MB (23958532 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dd7c49e2bd6255472c5852a3a6afe977a92b025e9571b256499b9142906998a9`  
		Last Modified: Fri, 20 Nov 2026 04:26:41 GMT  
		Size: 16.3 KB (16348 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:humble-ros-base-jammy` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:fe235b3680bd63d264d3ddb3db1b23f7022b42a9039859d95c56ec52ed79c822
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **257.3 MB (257266277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fad7f405e3f4c000eb5de1d453e03d6e3e2f05b60c03d2a0afa5f25a7ba9b9c4`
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

### `ros:humble-ros-base-jammy` - unknown; unknown

```console
$ docker pull ros@sha256:6ea61d2ba0fe1b77218e97de3fd634660dcc695fcb66dbf2f0597a5c4c2dd977
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.0 MB (23988034 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ad4c051e1767720bb0bce2738ddc01258bf63ee29adc4d044badc2c71a6e94d`

```dockerfile
```

-	Layers:
	-	`sha256:91dec6c74be795e375612a92b5ac04547cfbfa4d57ca049a8a56f68259c8423f`  
		Last Modified: Fri, 20 Nov 2026 04:28:38 GMT  
		Size: 24.0 MB (23971549 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ecdd7e316c99b9a406e9d17fcc0a0102ffb99699f45984745c159d2008218547`  
		Last Modified: Fri, 20 Nov 2026 04:28:37 GMT  
		Size: 16.5 KB (16485 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:humble-ros-core`

```console
$ docker pull ros@sha256:1f9ff77348bbd0a2c06c1ee222b71e2e6dbf54b73cff63387a7bd4467a23a354
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:humble-ros-core` - linux; amd64

```console
$ docker pull ros@sha256:2c97330437da2e891473c1035e82d3ff706c2d9771c375902cb913265113d2aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.6 MB (142595858 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:397b1e507a26abf3de49461efa657ed5342c92bf9eea6a95f73c13539ec7fe15`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:29:41 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:29:48 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:29:52 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.jammy_all.deb     && echo "767884cf4ed03116b9d64438930a832ed854147ae435279a7924dfdf60f94433 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:30:27 GMT
ENV LANG=C.UTF-8
# Fri, 20 Nov 2026 03:30:27 GMT
ENV LC_ALL=C.UTF-8
# Fri, 20 Nov 2026 03:30:27 GMT
ENV ROS_DISTRO=humble
# Fri, 20 Nov 2026 03:30:27 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-ros-core=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:30:27 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Fri, 20 Nov 2026 03:30:27 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Fri, 20 Nov 2026 03:30:27 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd66fcdd35c1c0e7c55370dda64e2ce38a9dd0555069440c43e706fba574dabe`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 1.2 MB (1214950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5509c707d84c2229a1d03ce0161c933e7337442c72533d24c3fcae135ad20197`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 6.0 MB (5952919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06ee1fac6c7b4715632f9d7feb6e2ec4efe428db8dcf84625883db08411ef65a`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 98.0 KB (97953 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:656e27b69d437c8ea329aa7e87afbe0586b5abe963f62dfb5d9016dbec2319d8`  
		Last Modified: Fri, 20 Nov 2026 03:30:54 GMT  
		Size: 105.3 MB (105260026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16776ebecf23414a919177c423aa3c12f2dc2a2b196bdb718d92894eac61e796`  
		Last Modified: Fri, 20 Nov 2026 03:30:52 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:humble-ros-core` - unknown; unknown

```console
$ docker pull ros@sha256:49195f861e4dd17cebfd22e697d639c71809847c55537f6505dd2eb45714f37f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.9 MB (17931977 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1a9698b56307144e21390179cfcbfa4b2bb8612134d38f0a598519a2aaed5f3d`

```dockerfile
```

-	Layers:
	-	`sha256:af38c6aa78cf3d4d80076637d7a1c82fb590f08744b92f92b8b4ec0940adb518`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 17.9 MB (17917351 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f2c4af24e09176ad9c1d116f4cf85144d3251cbf9f71d4380992552d4b6a6a2`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 14.6 KB (14626 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:humble-ros-core` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:073132917fed1c3fda298eb0fe2d2b6c4114a455884a01af623cabbd45ef4733
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **138.3 MB (138296302 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1408a6e0dc050e9fbf4e298c915a7e0df40726db018005f9b36577466aaa7bc2`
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

### `ros:humble-ros-core` - unknown; unknown

```console
$ docker pull ros@sha256:f3ca1a9723208c4881f6c313419a5c2addabedda09d667450005d2b5400aeec9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.9 MB (17918447 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c1febceeaf9628ab37ec1c0e446460812d64c4a2379ccb89a3bb47577b9bcb18`

```dockerfile
```

-	Layers:
	-	`sha256:1918ce35bf690fe94f07d4956ecd3f6f67f2fbfbf71dfe74c8fba944ef8b0d61`  
		Last Modified: Fri, 20 Nov 2026 03:32:27 GMT  
		Size: 17.9 MB (17903696 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c4833499f26e40cf117a1bf7b40828a5a3ab68bdc58a964cf0222e78c775282f`  
		Last Modified: Fri, 20 Nov 2026 03:32:26 GMT  
		Size: 14.8 KB (14751 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:humble-ros-core-jammy`

```console
$ docker pull ros@sha256:1f9ff77348bbd0a2c06c1ee222b71e2e6dbf54b73cff63387a7bd4467a23a354
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:humble-ros-core-jammy` - linux; amd64

```console
$ docker pull ros@sha256:2c97330437da2e891473c1035e82d3ff706c2d9771c375902cb913265113d2aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.6 MB (142595858 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:397b1e507a26abf3de49461efa657ed5342c92bf9eea6a95f73c13539ec7fe15`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:29:41 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:29:48 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:29:52 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.jammy_all.deb     && echo "767884cf4ed03116b9d64438930a832ed854147ae435279a7924dfdf60f94433 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:30:27 GMT
ENV LANG=C.UTF-8
# Fri, 20 Nov 2026 03:30:27 GMT
ENV LC_ALL=C.UTF-8
# Fri, 20 Nov 2026 03:30:27 GMT
ENV ROS_DISTRO=humble
# Fri, 20 Nov 2026 03:30:27 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-ros-core=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:30:27 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Fri, 20 Nov 2026 03:30:27 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Fri, 20 Nov 2026 03:30:27 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd66fcdd35c1c0e7c55370dda64e2ce38a9dd0555069440c43e706fba574dabe`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 1.2 MB (1214950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5509c707d84c2229a1d03ce0161c933e7337442c72533d24c3fcae135ad20197`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 6.0 MB (5952919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06ee1fac6c7b4715632f9d7feb6e2ec4efe428db8dcf84625883db08411ef65a`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 98.0 KB (97953 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:656e27b69d437c8ea329aa7e87afbe0586b5abe963f62dfb5d9016dbec2319d8`  
		Last Modified: Fri, 20 Nov 2026 03:30:54 GMT  
		Size: 105.3 MB (105260026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16776ebecf23414a919177c423aa3c12f2dc2a2b196bdb718d92894eac61e796`  
		Last Modified: Fri, 20 Nov 2026 03:30:52 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:humble-ros-core-jammy` - unknown; unknown

```console
$ docker pull ros@sha256:49195f861e4dd17cebfd22e697d639c71809847c55537f6505dd2eb45714f37f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.9 MB (17931977 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1a9698b56307144e21390179cfcbfa4b2bb8612134d38f0a598519a2aaed5f3d`

```dockerfile
```

-	Layers:
	-	`sha256:af38c6aa78cf3d4d80076637d7a1c82fb590f08744b92f92b8b4ec0940adb518`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 17.9 MB (17917351 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f2c4af24e09176ad9c1d116f4cf85144d3251cbf9f71d4380992552d4b6a6a2`  
		Last Modified: Fri, 20 Nov 2026 03:30:51 GMT  
		Size: 14.6 KB (14626 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:humble-ros-core-jammy` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:073132917fed1c3fda298eb0fe2d2b6c4114a455884a01af623cabbd45ef4733
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **138.3 MB (138296302 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1408a6e0dc050e9fbf4e298c915a7e0df40726db018005f9b36577466aaa7bc2`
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

### `ros:humble-ros-core-jammy` - unknown; unknown

```console
$ docker pull ros@sha256:f3ca1a9723208c4881f6c313419a5c2addabedda09d667450005d2b5400aeec9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.9 MB (17918447 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c1febceeaf9628ab37ec1c0e446460812d64c4a2379ccb89a3bb47577b9bcb18`

```dockerfile
```

-	Layers:
	-	`sha256:1918ce35bf690fe94f07d4956ecd3f6f67f2fbfbf71dfe74c8fba944ef8b0d61`  
		Last Modified: Fri, 20 Nov 2026 03:32:27 GMT  
		Size: 17.9 MB (17903696 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c4833499f26e40cf117a1bf7b40828a5a3ab68bdc58a964cf0222e78c775282f`  
		Last Modified: Fri, 20 Nov 2026 03:32:26 GMT  
		Size: 14.8 KB (14751 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:jazzy`

```console
$ docker pull ros@sha256:c7f97b40c5f31c00622bad14535a1fda6cc4d650f3c4c1b21e898cb68e68f75c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:jazzy` - linux; amd64

```console
$ docker pull ros@sha256:313e3181d9a2c5251c0dc5fa1abef400c40fd61321302b1b3b649ef3e2f77dcb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **299.2 MB (299232550 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59c0d0d0d99cd63ca9d50dded5f496e011f682ad7c65d0d0f9192b1e1ef4b8b2`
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

### `ros:jazzy` - unknown; unknown

```console
$ docker pull ros@sha256:a4ffc1de49638e1bfbb659c61aad34505abe3e9fdcc638be21c619b571991fdb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.9 MB (24933620 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41f537104ed0afc61d9171b302156167d94eb7d135222f919c65117396524825`

```dockerfile
```

-	Layers:
	-	`sha256:8dc15465d3b4bff3aec446cbb4c72025b4bd75da5e39437be754b4bca0f49104`  
		Last Modified: Wed, 02 Dec 2026 06:22:54 GMT  
		Size: 24.9 MB (24917292 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e6f0cda715c87d19518eb33e45f5261b3a3de7e8ed4444b0b599a86846a08473`  
		Last Modified: Wed, 02 Dec 2026 06:22:53 GMT  
		Size: 16.3 KB (16328 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:jazzy` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:4e87b8d41933cc8a93ab3a4f5dced9b787d66121d1faebc01c0781974d86441f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **287.6 MB (287635130 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a37f25011e01224653cb4338a146d2bc1dda7be84f767ca6311753e88bcf98e1`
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

### `ros:jazzy` - unknown; unknown

```console
$ docker pull ros@sha256:19019d3808927d02a974ddd57c86629a15f766812eba920e5dcff1016ac15052
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.0 MB (24956013 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c3ef7a11b3a5dc3d2200ae904c71bfcbb3dd5fe8663601bd6b236fbad0f6cff`

```dockerfile
```

-	Layers:
	-	`sha256:8cb286ea60c61ff7eebd2f67f417b817c0e1d9711511d20c5b9848b8d702ab8b`  
		Last Modified: Wed, 02 Dec 2026 06:23:00 GMT  
		Size: 24.9 MB (24939547 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e78c61c8df6717560b9f9839addfac3943d8373e97b0bfbaf9853c9ac1e5c0e5`  
		Last Modified: Wed, 02 Dec 2026 06:22:58 GMT  
		Size: 16.5 KB (16466 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:jazzy-perception`

```console
$ docker pull ros@sha256:ae4459365724d699a1199001e6b678a4b7f116b15193988801e3324f006aec3a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:jazzy-perception` - linux; amd64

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

### `ros:jazzy-perception` - unknown; unknown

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

### `ros:jazzy-perception` - linux; arm64 variant v8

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

### `ros:jazzy-perception` - unknown; unknown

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

## `ros:jazzy-ros-base`

```console
$ docker pull ros@sha256:c7f97b40c5f31c00622bad14535a1fda6cc4d650f3c4c1b21e898cb68e68f75c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:jazzy-ros-base` - linux; amd64

```console
$ docker pull ros@sha256:313e3181d9a2c5251c0dc5fa1abef400c40fd61321302b1b3b649ef3e2f77dcb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **299.2 MB (299232550 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59c0d0d0d99cd63ca9d50dded5f496e011f682ad7c65d0d0f9192b1e1ef4b8b2`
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

### `ros:jazzy-ros-base` - unknown; unknown

```console
$ docker pull ros@sha256:a4ffc1de49638e1bfbb659c61aad34505abe3e9fdcc638be21c619b571991fdb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.9 MB (24933620 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41f537104ed0afc61d9171b302156167d94eb7d135222f919c65117396524825`

```dockerfile
```

-	Layers:
	-	`sha256:8dc15465d3b4bff3aec446cbb4c72025b4bd75da5e39437be754b4bca0f49104`  
		Last Modified: Wed, 02 Dec 2026 06:22:54 GMT  
		Size: 24.9 MB (24917292 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e6f0cda715c87d19518eb33e45f5261b3a3de7e8ed4444b0b599a86846a08473`  
		Last Modified: Wed, 02 Dec 2026 06:22:53 GMT  
		Size: 16.3 KB (16328 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:jazzy-ros-base` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:4e87b8d41933cc8a93ab3a4f5dced9b787d66121d1faebc01c0781974d86441f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **287.6 MB (287635130 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a37f25011e01224653cb4338a146d2bc1dda7be84f767ca6311753e88bcf98e1`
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

### `ros:jazzy-ros-base` - unknown; unknown

```console
$ docker pull ros@sha256:19019d3808927d02a974ddd57c86629a15f766812eba920e5dcff1016ac15052
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.0 MB (24956013 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c3ef7a11b3a5dc3d2200ae904c71bfcbb3dd5fe8663601bd6b236fbad0f6cff`

```dockerfile
```

-	Layers:
	-	`sha256:8cb286ea60c61ff7eebd2f67f417b817c0e1d9711511d20c5b9848b8d702ab8b`  
		Last Modified: Wed, 02 Dec 2026 06:23:00 GMT  
		Size: 24.9 MB (24939547 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e78c61c8df6717560b9f9839addfac3943d8373e97b0bfbaf9853c9ac1e5c0e5`  
		Last Modified: Wed, 02 Dec 2026 06:22:58 GMT  
		Size: 16.5 KB (16466 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:jazzy-ros-base-noble`

```console
$ docker pull ros@sha256:c7f97b40c5f31c00622bad14535a1fda6cc4d650f3c4c1b21e898cb68e68f75c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:jazzy-ros-base-noble` - linux; amd64

```console
$ docker pull ros@sha256:313e3181d9a2c5251c0dc5fa1abef400c40fd61321302b1b3b649ef3e2f77dcb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **299.2 MB (299232550 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59c0d0d0d99cd63ca9d50dded5f496e011f682ad7c65d0d0f9192b1e1ef4b8b2`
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

### `ros:jazzy-ros-base-noble` - unknown; unknown

```console
$ docker pull ros@sha256:a4ffc1de49638e1bfbb659c61aad34505abe3e9fdcc638be21c619b571991fdb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.9 MB (24933620 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41f537104ed0afc61d9171b302156167d94eb7d135222f919c65117396524825`

```dockerfile
```

-	Layers:
	-	`sha256:8dc15465d3b4bff3aec446cbb4c72025b4bd75da5e39437be754b4bca0f49104`  
		Last Modified: Wed, 02 Dec 2026 06:22:54 GMT  
		Size: 24.9 MB (24917292 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e6f0cda715c87d19518eb33e45f5261b3a3de7e8ed4444b0b599a86846a08473`  
		Last Modified: Wed, 02 Dec 2026 06:22:53 GMT  
		Size: 16.3 KB (16328 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:jazzy-ros-base-noble` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:4e87b8d41933cc8a93ab3a4f5dced9b787d66121d1faebc01c0781974d86441f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **287.6 MB (287635130 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a37f25011e01224653cb4338a146d2bc1dda7be84f767ca6311753e88bcf98e1`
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

### `ros:jazzy-ros-base-noble` - unknown; unknown

```console
$ docker pull ros@sha256:19019d3808927d02a974ddd57c86629a15f766812eba920e5dcff1016ac15052
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.0 MB (24956013 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c3ef7a11b3a5dc3d2200ae904c71bfcbb3dd5fe8663601bd6b236fbad0f6cff`

```dockerfile
```

-	Layers:
	-	`sha256:8cb286ea60c61ff7eebd2f67f417b817c0e1d9711511d20c5b9848b8d702ab8b`  
		Last Modified: Wed, 02 Dec 2026 06:23:00 GMT  
		Size: 24.9 MB (24939547 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e78c61c8df6717560b9f9839addfac3943d8373e97b0bfbaf9853c9ac1e5c0e5`  
		Last Modified: Wed, 02 Dec 2026 06:22:58 GMT  
		Size: 16.5 KB (16466 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:jazzy-ros-core`

```console
$ docker pull ros@sha256:7b9ccba83ab1c6128fb4c168b6ec4a46f805b509f3169fc1bc3d3b3087be7d77
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:jazzy-ros-core` - linux; amd64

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

### `ros:jazzy-ros-core` - unknown; unknown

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

### `ros:jazzy-ros-core` - linux; arm64 variant v8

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

### `ros:jazzy-ros-core` - unknown; unknown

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

## `ros:kilted`

```console
$ docker pull ros@sha256:25f70fee3c39a09385cdd25d9007ec14445609f943a73cf72b95000fbb7325f1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:kilted` - linux; amd64

```console
$ docker pull ros@sha256:ed99fc45d0547277df0bf8c227588660346daaf2249598d8ca628125c36d7275
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **299.7 MB (299711014 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ebcc8093f21c41a1df89b8acdb8c4e694df56b6412a319d677bda838f2de8d6`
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

### `ros:kilted` - unknown; unknown

```console
$ docker pull ros@sha256:c236b33eb30ceb6f5ce635efbf5dfd75e0e8f3335f355ff2eeaf9fd9f0e7a752
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.9 MB (24887895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7af75a8857e9ed655eb4aa1817df8c49e8447872dcfdaf4b688a46c2854e8f6`

```dockerfile
```

-	Layers:
	-	`sha256:8edaf075ca08029b7bf424318d8d01294c5def335ec9998bbdf3840b7197f9b7`  
		Last Modified: Wed, 02 Dec 2026 06:23:01 GMT  
		Size: 24.9 MB (24871548 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d7452bc9d5c958a7e2e000d73729cfe2bb4b462fa6ebcb5940b9a30339607ccd`  
		Last Modified: Wed, 02 Dec 2026 06:23:00 GMT  
		Size: 16.3 KB (16347 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:kilted` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:7f34e2e4189e19adfb08044682e31c5b2ebcae0b186b97b5ed2e003cf2985a94
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.1 MB (288071474 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dae43d316bef9fac83998e3370f3f5325194aa2ff1df0ef80fc9352e2f5de8b7`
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

### `ros:kilted` - unknown; unknown

```console
$ docker pull ros@sha256:074321885e18dcacab2a5dad4246c3772af39529494c53e4c3bae35c9c7a3926
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.9 MB (24910292 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ad95e706513216af8653398f2bbcd63fc23bea1776547c52cbcde265873a8f5`

```dockerfile
```

-	Layers:
	-	`sha256:34c0f5b5842545a15c8603aa20a18dc322ce261d8d171d74cfd43ce86668a8f8`  
		Last Modified: Wed, 02 Dec 2026 06:23:11 GMT  
		Size: 24.9 MB (24893808 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ea92deb33a1453fb09827863f63e2956ae066aa06f7200047601389158db376f`  
		Last Modified: Wed, 02 Dec 2026 06:23:10 GMT  
		Size: 16.5 KB (16484 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:kilted-perception`

```console
$ docker pull ros@sha256:58ca9ddffab370a36cf979b8e4debea8d0f09a83428ceee2cd79dc4f5a243ea5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:kilted-perception` - linux; amd64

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

### `ros:kilted-perception` - unknown; unknown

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

### `ros:kilted-perception` - linux; arm64 variant v8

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

### `ros:kilted-perception` - unknown; unknown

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

## `ros:kilted-ros-base`

```console
$ docker pull ros@sha256:25f70fee3c39a09385cdd25d9007ec14445609f943a73cf72b95000fbb7325f1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:kilted-ros-base` - linux; amd64

```console
$ docker pull ros@sha256:ed99fc45d0547277df0bf8c227588660346daaf2249598d8ca628125c36d7275
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **299.7 MB (299711014 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ebcc8093f21c41a1df89b8acdb8c4e694df56b6412a319d677bda838f2de8d6`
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

### `ros:kilted-ros-base` - unknown; unknown

```console
$ docker pull ros@sha256:c236b33eb30ceb6f5ce635efbf5dfd75e0e8f3335f355ff2eeaf9fd9f0e7a752
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.9 MB (24887895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7af75a8857e9ed655eb4aa1817df8c49e8447872dcfdaf4b688a46c2854e8f6`

```dockerfile
```

-	Layers:
	-	`sha256:8edaf075ca08029b7bf424318d8d01294c5def335ec9998bbdf3840b7197f9b7`  
		Last Modified: Wed, 02 Dec 2026 06:23:01 GMT  
		Size: 24.9 MB (24871548 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d7452bc9d5c958a7e2e000d73729cfe2bb4b462fa6ebcb5940b9a30339607ccd`  
		Last Modified: Wed, 02 Dec 2026 06:23:00 GMT  
		Size: 16.3 KB (16347 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:kilted-ros-base` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:7f34e2e4189e19adfb08044682e31c5b2ebcae0b186b97b5ed2e003cf2985a94
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.1 MB (288071474 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dae43d316bef9fac83998e3370f3f5325194aa2ff1df0ef80fc9352e2f5de8b7`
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

### `ros:kilted-ros-base` - unknown; unknown

```console
$ docker pull ros@sha256:074321885e18dcacab2a5dad4246c3772af39529494c53e4c3bae35c9c7a3926
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.9 MB (24910292 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ad95e706513216af8653398f2bbcd63fc23bea1776547c52cbcde265873a8f5`

```dockerfile
```

-	Layers:
	-	`sha256:34c0f5b5842545a15c8603aa20a18dc322ce261d8d171d74cfd43ce86668a8f8`  
		Last Modified: Wed, 02 Dec 2026 06:23:11 GMT  
		Size: 24.9 MB (24893808 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ea92deb33a1453fb09827863f63e2956ae066aa06f7200047601389158db376f`  
		Last Modified: Wed, 02 Dec 2026 06:23:10 GMT  
		Size: 16.5 KB (16484 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:kilted-ros-base-noble`

```console
$ docker pull ros@sha256:25f70fee3c39a09385cdd25d9007ec14445609f943a73cf72b95000fbb7325f1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:kilted-ros-base-noble` - linux; amd64

```console
$ docker pull ros@sha256:ed99fc45d0547277df0bf8c227588660346daaf2249598d8ca628125c36d7275
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **299.7 MB (299711014 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ebcc8093f21c41a1df89b8acdb8c4e694df56b6412a319d677bda838f2de8d6`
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

### `ros:kilted-ros-base-noble` - unknown; unknown

```console
$ docker pull ros@sha256:c236b33eb30ceb6f5ce635efbf5dfd75e0e8f3335f355ff2eeaf9fd9f0e7a752
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.9 MB (24887895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7af75a8857e9ed655eb4aa1817df8c49e8447872dcfdaf4b688a46c2854e8f6`

```dockerfile
```

-	Layers:
	-	`sha256:8edaf075ca08029b7bf424318d8d01294c5def335ec9998bbdf3840b7197f9b7`  
		Last Modified: Wed, 02 Dec 2026 06:23:01 GMT  
		Size: 24.9 MB (24871548 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d7452bc9d5c958a7e2e000d73729cfe2bb4b462fa6ebcb5940b9a30339607ccd`  
		Last Modified: Wed, 02 Dec 2026 06:23:00 GMT  
		Size: 16.3 KB (16347 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:kilted-ros-base-noble` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:7f34e2e4189e19adfb08044682e31c5b2ebcae0b186b97b5ed2e003cf2985a94
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.1 MB (288071474 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dae43d316bef9fac83998e3370f3f5325194aa2ff1df0ef80fc9352e2f5de8b7`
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

### `ros:kilted-ros-base-noble` - unknown; unknown

```console
$ docker pull ros@sha256:074321885e18dcacab2a5dad4246c3772af39529494c53e4c3bae35c9c7a3926
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.9 MB (24910292 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ad95e706513216af8653398f2bbcd63fc23bea1776547c52cbcde265873a8f5`

```dockerfile
```

-	Layers:
	-	`sha256:34c0f5b5842545a15c8603aa20a18dc322ce261d8d171d74cfd43ce86668a8f8`  
		Last Modified: Wed, 02 Dec 2026 06:23:11 GMT  
		Size: 24.9 MB (24893808 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ea92deb33a1453fb09827863f63e2956ae066aa06f7200047601389158db376f`  
		Last Modified: Wed, 02 Dec 2026 06:23:10 GMT  
		Size: 16.5 KB (16484 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:kilted-ros-core`

```console
$ docker pull ros@sha256:6ef2a4bec7051cb592cec166d003585d649e5dbbbd664774764d243e48033fbb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:kilted-ros-core` - linux; amd64

```console
$ docker pull ros@sha256:de173cde3506a374525b5eb3212c32ed0dceb4421e7934ec5ea33e5dbb4172dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **161.2 MB (161154955 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:76ee2aa2707c47251d56002f210c003b4462156fd38d17190304385bad98b8af`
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

### `ros:kilted-ros-core` - unknown; unknown

```console
$ docker pull ros@sha256:df0ddffc358a36ec409a9b23f14fe2ce26b773ef4f3932b1678d36293de33368
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.6 MB (18626388 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c66eb2f744086c3337ee28a8384549045e99bcd214a5d50e667d212fc248940`

```dockerfile
```

-	Layers:
	-	`sha256:3af4cd4fb7e947c546f5f742b3436f6b5b9236b2df8087b5efe2fc11eb41d6ba`  
		Last Modified: Wed, 02 Dec 2026 05:21:22 GMT  
		Size: 18.6 MB (18611767 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f7223e6bbb53939cb88a57bbbd13071f301ac644f5af4dbec7b259bcf66147cc`  
		Last Modified: Wed, 02 Dec 2026 05:21:21 GMT  
		Size: 14.6 KB (14621 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:kilted-ros-core` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:eeeea709b6031feda3f0796a0be27e15ae9f657c1017e540a0963a7f4dbadf20
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **155.0 MB (154987883 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c3edc6a622d57396f9d6418d73342c35ed98e9472ebc4e41d5fd8f260b5e38b`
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

### `ros:kilted-ros-core` - unknown; unknown

```console
$ docker pull ros@sha256:8aefbcfd03f9ecf246b1aa0b669f82d2481d2baabf9ec672f5354a730b62a22f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.6 MB (18600524 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae49944f859a2bd129aaffde7345553684523f9b18b1c0aa4d203c561d346d0b`

```dockerfile
```

-	Layers:
	-	`sha256:fb86198c4917e1c9a2dc94d29bd7e61357b9d8682fdf02b2e4aadef6ed4360a2`  
		Last Modified: Wed, 02 Dec 2026 05:21:09 GMT  
		Size: 18.6 MB (18585778 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:16377a57250b386254cfb2329e9ebd03ee7f093355b30450a791546d706468f8`  
		Last Modified: Wed, 02 Dec 2026 05:21:08 GMT  
		Size: 14.7 KB (14746 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:kilted-ros-core-noble`

```console
$ docker pull ros@sha256:6ef2a4bec7051cb592cec166d003585d649e5dbbbd664774764d243e48033fbb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:kilted-ros-core-noble` - linux; amd64

```console
$ docker pull ros@sha256:de173cde3506a374525b5eb3212c32ed0dceb4421e7934ec5ea33e5dbb4172dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **161.2 MB (161154955 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:76ee2aa2707c47251d56002f210c003b4462156fd38d17190304385bad98b8af`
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

### `ros:kilted-ros-core-noble` - unknown; unknown

```console
$ docker pull ros@sha256:df0ddffc358a36ec409a9b23f14fe2ce26b773ef4f3932b1678d36293de33368
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.6 MB (18626388 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c66eb2f744086c3337ee28a8384549045e99bcd214a5d50e667d212fc248940`

```dockerfile
```

-	Layers:
	-	`sha256:3af4cd4fb7e947c546f5f742b3436f6b5b9236b2df8087b5efe2fc11eb41d6ba`  
		Last Modified: Wed, 02 Dec 2026 05:21:22 GMT  
		Size: 18.6 MB (18611767 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f7223e6bbb53939cb88a57bbbd13071f301ac644f5af4dbec7b259bcf66147cc`  
		Last Modified: Wed, 02 Dec 2026 05:21:21 GMT  
		Size: 14.6 KB (14621 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:kilted-ros-core-noble` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:eeeea709b6031feda3f0796a0be27e15ae9f657c1017e540a0963a7f4dbadf20
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **155.0 MB (154987883 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c3edc6a622d57396f9d6418d73342c35ed98e9472ebc4e41d5fd8f260b5e38b`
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

### `ros:kilted-ros-core-noble` - unknown; unknown

```console
$ docker pull ros@sha256:8aefbcfd03f9ecf246b1aa0b669f82d2481d2baabf9ec672f5354a730b62a22f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.6 MB (18600524 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae49944f859a2bd129aaffde7345553684523f9b18b1c0aa4d203c561d346d0b`

```dockerfile
```

-	Layers:
	-	`sha256:fb86198c4917e1c9a2dc94d29bd7e61357b9d8682fdf02b2e4aadef6ed4360a2`  
		Last Modified: Wed, 02 Dec 2026 05:21:09 GMT  
		Size: 18.6 MB (18585778 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:16377a57250b386254cfb2329e9ebd03ee7f093355b30450a791546d706468f8`  
		Last Modified: Wed, 02 Dec 2026 05:21:08 GMT  
		Size: 14.7 KB (14746 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:latest`

```console
$ docker pull ros@sha256:2c189bf7c3778598c7e3146caaad8a5bef6c68a35994656ba1374248e8bab65f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:latest` - linux; amd64

```console
$ docker pull ros@sha256:d7df6116dc7a1e64723c8e5e1b8c2a2eb0bfdd3750a49a924564308ec8a85b7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **341.3 MB (341276720 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7e6978f7e9d0c14ee4a8ee9d9bed257f7b69141efd4ebb63436cd67fd334657`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Wed, 02 Dec 2026 05:21:34 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:43 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:47 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.resolute_all.deb     && echo "a275b9b819874e745a928e83e39c429fa4d607159285c4ef3ebcf75afa732ee3 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:35 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:35 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:35 GMT
ENV ROS_DISTRO=lyrical
# Wed, 02 Dec 2026 05:22:35 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:36 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:36 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:36 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:01 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:03 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:04 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:21 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4885699acff7a1d2a18a8a0f904622597165dc94c978eb9dc7e488cd625d5325`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 741.9 KB (741850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:334c31db49112e37808db1c2bc988226efcc949b39cf1968af5ee78327ddd900`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 9.8 MB (9764545 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:771abf86a2e3454c1c9e06b64815a4682778f80b19c4632b9ed5c4febd123ca2`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 91.8 KB (91845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb13c11753a737d4e184b2bb81c59db2e92eefd5984a343691bc3dcbd1082b99`  
		Last Modified: Wed, 02 Dec 2026 05:23:19 GMT  
		Size: 137.3 MB (137272350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8f3ba53b22c98784287146a4793ee45b98098689d56da3b6ca8a7509712a731`  
		Last Modified: Wed, 02 Dec 2026 05:23:17 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7020cee7e29cadff791b30c08b693b290f1818c8cb5c1508329d8f30503a01e`  
		Last Modified: Wed, 02 Dec 2026 06:23:13 GMT  
		Size: 124.9 MB (124908818 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:217929b44bc805f017eb50ec0e1c5e20772a46edcc36b2d02faf4729b6ac65ce`  
		Last Modified: Wed, 02 Dec 2026 06:23:09 GMT  
		Size: 393.6 KB (393552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a705dff9c0180024263edb1432c2803fbefc72169fdb559fdbaf1e4dcb7b7fe`  
		Last Modified: Wed, 02 Dec 2026 06:23:09 GMT  
		Size: 130.9 KB (130887 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d6c2c8ee900d5fed4ab243e5a26a676101992038cd5b63a0ad57707e0f72526`  
		Last Modified: Wed, 02 Dec 2026 06:23:11 GMT  
		Size: 25.8 MB (25804865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:latest` - unknown; unknown

```console
$ docker pull ros@sha256:128056d5dbe652202904c2a49fb858556d26e6a01d2560043d9dba74cb75cf44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.2 MB (29188036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e86ba729306b333aff8d61fe1b104f9c4d08523f87c568c895e1f0d40371eaf2`

```dockerfile
```

-	Layers:
	-	`sha256:d983ca71548ffe2ca0e52811cd8a4effe9b0106611e710be4583b627141c10a8`  
		Last Modified: Wed, 02 Dec 2026 06:23:11 GMT  
		Size: 29.2 MB (29170586 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:30b1ef402428a98e9f2696fba7b6997dcf97e5c731cd3472aa53d48b8ab9727c`  
		Last Modified: Wed, 02 Dec 2026 06:23:09 GMT  
		Size: 17.4 KB (17450 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:latest` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:89d43402cd463f9fcbcac38412e502dcd65a3e77d77c693cd52a9a9020c07c9d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **325.8 MB (325786763 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b86ea18437014673f1007b5e3a9c00188410b1b8db3deb287c4f4334c75b03d`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Wed, 02 Dec 2026 05:21:21 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:31 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:35 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.resolute_all.deb     && echo "a275b9b819874e745a928e83e39c429fa4d607159285c4ef3ebcf75afa732ee3 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:24 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:24 GMT
ENV ROS_DISTRO=lyrical
# Wed, 02 Dec 2026 05:22:24 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:24 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:27 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:30 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:31 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:50 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c06c4850f095089e6921bca10b72011b0bf5171904661a051f4e80c48e058242`  
		Last Modified: Wed, 02 Dec 2026 05:23:02 GMT  
		Size: 742.3 KB (742273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:637f1149846e4ba26f8314c069c83377589bfbf3707014b03bab74a0cc2441b1`  
		Last Modified: Wed, 02 Dec 2026 05:23:03 GMT  
		Size: 9.6 MB (9586461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cb3f23a8f0090818d5e14a0aa101dad70cb5461f391789a916f1a16a7aacfc7`  
		Last Modified: Wed, 02 Dec 2026 05:23:02 GMT  
		Size: 92.3 KB (92317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6bc84015e84251d8253057831bc21610ed45813dc333e214ecb59fd98eff2c8`  
		Last Modified: Wed, 02 Dec 2026 05:23:05 GMT  
		Size: 130.6 MB (130620348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fca31629a871883464f79a9fb579f630bf8ed80321ed6f846f3abe5fb01d514c`  
		Last Modified: Wed, 02 Dec 2026 05:23:03 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0caf6f6fbde553b2d1b791f42c4ee49635b1bec096ff733972472a1177a1b573`  
		Last Modified: Wed, 02 Dec 2026 06:23:42 GMT  
		Size: 118.3 MB (118329710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa961df495b9960b8b78ee6c1da38c5047a9fcff1d6ccad7880eaf81adec1b5c`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 393.6 KB (393569 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01d1ed63f6bbe2bfe54e6a5bcea926a4273f438fbcccd15a6ec6fc795857caa1`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 130.9 KB (130893 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a7adabcf4fb8eaa9fc10f5526e451d9599442774970c94c88dbc2e3634fa298`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 24.7 MB (24743433 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:latest` - unknown; unknown

```console
$ docker pull ros@sha256:3b80451d7187f1a07d35251ad5d2ee18ba7916d0edf8c03bc771dfdeb16c2840
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 MB (29252817 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd0d8138438d978695994e8fbda912ee916be6b37acbb1ae84a4c02a5aa2a299`

```dockerfile
```

-	Layers:
	-	`sha256:49ba4b5d88edf13411829bb57d03721cbca03bd1e2db622cbe9845c24556e053`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 29.2 MB (29235218 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5912df05973e81b954bb8d0f01e90e5b183c68ee198287324d98d878b3435c2`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 17.6 KB (17599 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:lyrical`

```console
$ docker pull ros@sha256:2c189bf7c3778598c7e3146caaad8a5bef6c68a35994656ba1374248e8bab65f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:lyrical` - linux; amd64

```console
$ docker pull ros@sha256:d7df6116dc7a1e64723c8e5e1b8c2a2eb0bfdd3750a49a924564308ec8a85b7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **341.3 MB (341276720 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7e6978f7e9d0c14ee4a8ee9d9bed257f7b69141efd4ebb63436cd67fd334657`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Wed, 02 Dec 2026 05:21:34 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:43 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:47 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.resolute_all.deb     && echo "a275b9b819874e745a928e83e39c429fa4d607159285c4ef3ebcf75afa732ee3 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:35 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:35 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:35 GMT
ENV ROS_DISTRO=lyrical
# Wed, 02 Dec 2026 05:22:35 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:36 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:36 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:36 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:01 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:03 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:04 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:21 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4885699acff7a1d2a18a8a0f904622597165dc94c978eb9dc7e488cd625d5325`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 741.9 KB (741850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:334c31db49112e37808db1c2bc988226efcc949b39cf1968af5ee78327ddd900`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 9.8 MB (9764545 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:771abf86a2e3454c1c9e06b64815a4682778f80b19c4632b9ed5c4febd123ca2`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 91.8 KB (91845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb13c11753a737d4e184b2bb81c59db2e92eefd5984a343691bc3dcbd1082b99`  
		Last Modified: Wed, 02 Dec 2026 05:23:19 GMT  
		Size: 137.3 MB (137272350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8f3ba53b22c98784287146a4793ee45b98098689d56da3b6ca8a7509712a731`  
		Last Modified: Wed, 02 Dec 2026 05:23:17 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7020cee7e29cadff791b30c08b693b290f1818c8cb5c1508329d8f30503a01e`  
		Last Modified: Wed, 02 Dec 2026 06:23:13 GMT  
		Size: 124.9 MB (124908818 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:217929b44bc805f017eb50ec0e1c5e20772a46edcc36b2d02faf4729b6ac65ce`  
		Last Modified: Wed, 02 Dec 2026 06:23:09 GMT  
		Size: 393.6 KB (393552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a705dff9c0180024263edb1432c2803fbefc72169fdb559fdbaf1e4dcb7b7fe`  
		Last Modified: Wed, 02 Dec 2026 06:23:09 GMT  
		Size: 130.9 KB (130887 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d6c2c8ee900d5fed4ab243e5a26a676101992038cd5b63a0ad57707e0f72526`  
		Last Modified: Wed, 02 Dec 2026 06:23:11 GMT  
		Size: 25.8 MB (25804865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical` - unknown; unknown

```console
$ docker pull ros@sha256:128056d5dbe652202904c2a49fb858556d26e6a01d2560043d9dba74cb75cf44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.2 MB (29188036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e86ba729306b333aff8d61fe1b104f9c4d08523f87c568c895e1f0d40371eaf2`

```dockerfile
```

-	Layers:
	-	`sha256:d983ca71548ffe2ca0e52811cd8a4effe9b0106611e710be4583b627141c10a8`  
		Last Modified: Wed, 02 Dec 2026 06:23:11 GMT  
		Size: 29.2 MB (29170586 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:30b1ef402428a98e9f2696fba7b6997dcf97e5c731cd3472aa53d48b8ab9727c`  
		Last Modified: Wed, 02 Dec 2026 06:23:09 GMT  
		Size: 17.4 KB (17450 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:lyrical` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:89d43402cd463f9fcbcac38412e502dcd65a3e77d77c693cd52a9a9020c07c9d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **325.8 MB (325786763 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b86ea18437014673f1007b5e3a9c00188410b1b8db3deb287c4f4334c75b03d`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Wed, 02 Dec 2026 05:21:21 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:31 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:35 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.resolute_all.deb     && echo "a275b9b819874e745a928e83e39c429fa4d607159285c4ef3ebcf75afa732ee3 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:24 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:24 GMT
ENV ROS_DISTRO=lyrical
# Wed, 02 Dec 2026 05:22:24 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:24 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:27 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:30 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:31 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:50 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c06c4850f095089e6921bca10b72011b0bf5171904661a051f4e80c48e058242`  
		Last Modified: Wed, 02 Dec 2026 05:23:02 GMT  
		Size: 742.3 KB (742273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:637f1149846e4ba26f8314c069c83377589bfbf3707014b03bab74a0cc2441b1`  
		Last Modified: Wed, 02 Dec 2026 05:23:03 GMT  
		Size: 9.6 MB (9586461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cb3f23a8f0090818d5e14a0aa101dad70cb5461f391789a916f1a16a7aacfc7`  
		Last Modified: Wed, 02 Dec 2026 05:23:02 GMT  
		Size: 92.3 KB (92317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6bc84015e84251d8253057831bc21610ed45813dc333e214ecb59fd98eff2c8`  
		Last Modified: Wed, 02 Dec 2026 05:23:05 GMT  
		Size: 130.6 MB (130620348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fca31629a871883464f79a9fb579f630bf8ed80321ed6f846f3abe5fb01d514c`  
		Last Modified: Wed, 02 Dec 2026 05:23:03 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0caf6f6fbde553b2d1b791f42c4ee49635b1bec096ff733972472a1177a1b573`  
		Last Modified: Wed, 02 Dec 2026 06:23:42 GMT  
		Size: 118.3 MB (118329710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa961df495b9960b8b78ee6c1da38c5047a9fcff1d6ccad7880eaf81adec1b5c`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 393.6 KB (393569 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01d1ed63f6bbe2bfe54e6a5bcea926a4273f438fbcccd15a6ec6fc795857caa1`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 130.9 KB (130893 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a7adabcf4fb8eaa9fc10f5526e451d9599442774970c94c88dbc2e3634fa298`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 24.7 MB (24743433 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical` - unknown; unknown

```console
$ docker pull ros@sha256:3b80451d7187f1a07d35251ad5d2ee18ba7916d0edf8c03bc771dfdeb16c2840
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 MB (29252817 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd0d8138438d978695994e8fbda912ee916be6b37acbb1ae84a4c02a5aa2a299`

```dockerfile
```

-	Layers:
	-	`sha256:49ba4b5d88edf13411829bb57d03721cbca03bd1e2db622cbe9845c24556e053`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 29.2 MB (29235218 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5912df05973e81b954bb8d0f01e90e5b183c68ee198287324d98d878b3435c2`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 17.6 KB (17599 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:lyrical-perception`

```console
$ docker pull ros@sha256:11384c8c4d55d5ebd6abde7a1f7cc83a5896d3db6fe192adecb235763bd63ebc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:lyrical-perception` - linux; amd64

```console
$ docker pull ros@sha256:2ad146cab395b1e816e21238ab45281be146870eced76ebb02d8daf3573f70ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.5 GB (1530017837 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0f56f5ee28dbee054b4237a7ccc9b07438e9468816a3a0f2fcc37235c72d068`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Wed, 02 Dec 2026 05:21:34 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:43 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:47 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.resolute_all.deb     && echo "a275b9b819874e745a928e83e39c429fa4d607159285c4ef3ebcf75afa732ee3 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:35 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:35 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:35 GMT
ENV ROS_DISTRO=lyrical
# Wed, 02 Dec 2026 05:22:35 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:36 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:36 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:36 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:01 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:03 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:04 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:21 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 07:15:50 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-perception=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4885699acff7a1d2a18a8a0f904622597165dc94c978eb9dc7e488cd625d5325`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 741.9 KB (741850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:334c31db49112e37808db1c2bc988226efcc949b39cf1968af5ee78327ddd900`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 9.8 MB (9764545 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:771abf86a2e3454c1c9e06b64815a4682778f80b19c4632b9ed5c4febd123ca2`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 91.8 KB (91845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb13c11753a737d4e184b2bb81c59db2e92eefd5984a343691bc3dcbd1082b99`  
		Last Modified: Wed, 02 Dec 2026 05:23:19 GMT  
		Size: 137.3 MB (137272350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8f3ba53b22c98784287146a4793ee45b98098689d56da3b6ca8a7509712a731`  
		Last Modified: Wed, 02 Dec 2026 05:23:17 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7020cee7e29cadff791b30c08b693b290f1818c8cb5c1508329d8f30503a01e`  
		Last Modified: Wed, 02 Dec 2026 06:23:13 GMT  
		Size: 124.9 MB (124908818 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:217929b44bc805f017eb50ec0e1c5e20772a46edcc36b2d02faf4729b6ac65ce`  
		Last Modified: Wed, 02 Dec 2026 06:23:09 GMT  
		Size: 393.6 KB (393552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a705dff9c0180024263edb1432c2803fbefc72169fdb559fdbaf1e4dcb7b7fe`  
		Last Modified: Wed, 02 Dec 2026 06:23:09 GMT  
		Size: 130.9 KB (130887 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d6c2c8ee900d5fed4ab243e5a26a676101992038cd5b63a0ad57707e0f72526`  
		Last Modified: Wed, 02 Dec 2026 06:23:11 GMT  
		Size: 25.8 MB (25804865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8b6697ea7dd77f4bbb3404c417ce015fa659a762dd125de89f4ce456c2df73d`  
		Last Modified: Wed, 02 Dec 2026 07:20:37 GMT  
		Size: 1.2 GB (1188741117 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-perception` - unknown; unknown

```console
$ docker pull ros@sha256:7a0f9c9be3358c5d7044e49352b564fd5ea8438a228d86f058779d14e9246b43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.4 MB (64390739 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:afb82b930fe8e8917f81c9b41682e8ebb4ba8f3d516b8efde5c6a7b617c23878`

```dockerfile
```

-	Layers:
	-	`sha256:5412bc3853d514b375b81fda990c956a106032e626d90ca93b2dd41693feba60`  
		Last Modified: Wed, 02 Dec 2026 07:20:20 GMT  
		Size: 64.4 MB (64381046 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1cb748fe0a0222949a54655e4e9ef9397f46cd9045e976b9a8c9c2615ac4cb7c`  
		Last Modified: Wed, 02 Dec 2026 07:20:17 GMT  
		Size: 9.7 KB (9693 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:lyrical-perception` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:ec492af6a1f789d7fa77bfa36bc6506e3479058bcac6efa4583cd05ad6e6b584
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.5 GB (1473114473 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c9c8d1755bf08291780574a6bf6d53ae31af795b8f24a448d6b7f444d87ca3d`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Wed, 02 Dec 2026 05:21:21 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:31 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:35 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.resolute_all.deb     && echo "a275b9b819874e745a928e83e39c429fa4d607159285c4ef3ebcf75afa732ee3 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:24 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:24 GMT
ENV ROS_DISTRO=lyrical
# Wed, 02 Dec 2026 05:22:24 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:24 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:27 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:30 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:31 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:50 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 07:15:43 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-perception=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c06c4850f095089e6921bca10b72011b0bf5171904661a051f4e80c48e058242`  
		Last Modified: Wed, 02 Dec 2026 05:23:02 GMT  
		Size: 742.3 KB (742273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:637f1149846e4ba26f8314c069c83377589bfbf3707014b03bab74a0cc2441b1`  
		Last Modified: Wed, 02 Dec 2026 05:23:03 GMT  
		Size: 9.6 MB (9586461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cb3f23a8f0090818d5e14a0aa101dad70cb5461f391789a916f1a16a7aacfc7`  
		Last Modified: Wed, 02 Dec 2026 05:23:02 GMT  
		Size: 92.3 KB (92317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6bc84015e84251d8253057831bc21610ed45813dc333e214ecb59fd98eff2c8`  
		Last Modified: Wed, 02 Dec 2026 05:23:05 GMT  
		Size: 130.6 MB (130620348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fca31629a871883464f79a9fb579f630bf8ed80321ed6f846f3abe5fb01d514c`  
		Last Modified: Wed, 02 Dec 2026 05:23:03 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0caf6f6fbde553b2d1b791f42c4ee49635b1bec096ff733972472a1177a1b573`  
		Last Modified: Wed, 02 Dec 2026 06:23:42 GMT  
		Size: 118.3 MB (118329710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa961df495b9960b8b78ee6c1da38c5047a9fcff1d6ccad7880eaf81adec1b5c`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 393.6 KB (393569 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01d1ed63f6bbe2bfe54e6a5bcea926a4273f438fbcccd15a6ec6fc795857caa1`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 130.9 KB (130893 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a7adabcf4fb8eaa9fc10f5526e451d9599442774970c94c88dbc2e3634fa298`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 24.7 MB (24743433 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7aab9a70e405bc3ce9f5ea3cec0428460b64c32ae66cb744ecd1f7e448d3721a`  
		Last Modified: Wed, 02 Dec 2026 07:20:31 GMT  
		Size: 1.1 GB (1147327710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-perception` - unknown; unknown

```console
$ docker pull ros@sha256:ffae2a84199fdd494fcbbb2edecde672329be994b54bf67576c53c01140b7add
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.3 MB (64305037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea609f3b802e19625482c338eb13ba57fe1270aeb1a238f43ee4b0ad6f36e036`

```dockerfile
```

-	Layers:
	-	`sha256:bc7aec393c97137a26489b795d9b70d1b0fcbf1c2bf076638e00984a4cf8a523`  
		Last Modified: Wed, 02 Dec 2026 07:20:09 GMT  
		Size: 64.3 MB (64295264 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a2c074f22db313ba68647f7c0eef4c475de57bd5df979c8563fe4c35221e9f3f`  
		Last Modified: Wed, 02 Dec 2026 07:20:06 GMT  
		Size: 9.8 KB (9773 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:lyrical-perception-resolute`

```console
$ docker pull ros@sha256:11384c8c4d55d5ebd6abde7a1f7cc83a5896d3db6fe192adecb235763bd63ebc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:lyrical-perception-resolute` - linux; amd64

```console
$ docker pull ros@sha256:2ad146cab395b1e816e21238ab45281be146870eced76ebb02d8daf3573f70ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.5 GB (1530017837 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0f56f5ee28dbee054b4237a7ccc9b07438e9468816a3a0f2fcc37235c72d068`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Wed, 02 Dec 2026 05:21:34 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:43 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:47 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.resolute_all.deb     && echo "a275b9b819874e745a928e83e39c429fa4d607159285c4ef3ebcf75afa732ee3 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:35 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:35 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:35 GMT
ENV ROS_DISTRO=lyrical
# Wed, 02 Dec 2026 05:22:35 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:36 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:36 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:36 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:01 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:03 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:04 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:21 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 07:15:50 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-perception=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4885699acff7a1d2a18a8a0f904622597165dc94c978eb9dc7e488cd625d5325`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 741.9 KB (741850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:334c31db49112e37808db1c2bc988226efcc949b39cf1968af5ee78327ddd900`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 9.8 MB (9764545 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:771abf86a2e3454c1c9e06b64815a4682778f80b19c4632b9ed5c4febd123ca2`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 91.8 KB (91845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb13c11753a737d4e184b2bb81c59db2e92eefd5984a343691bc3dcbd1082b99`  
		Last Modified: Wed, 02 Dec 2026 05:23:19 GMT  
		Size: 137.3 MB (137272350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8f3ba53b22c98784287146a4793ee45b98098689d56da3b6ca8a7509712a731`  
		Last Modified: Wed, 02 Dec 2026 05:23:17 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7020cee7e29cadff791b30c08b693b290f1818c8cb5c1508329d8f30503a01e`  
		Last Modified: Wed, 02 Dec 2026 06:23:13 GMT  
		Size: 124.9 MB (124908818 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:217929b44bc805f017eb50ec0e1c5e20772a46edcc36b2d02faf4729b6ac65ce`  
		Last Modified: Wed, 02 Dec 2026 06:23:09 GMT  
		Size: 393.6 KB (393552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a705dff9c0180024263edb1432c2803fbefc72169fdb559fdbaf1e4dcb7b7fe`  
		Last Modified: Wed, 02 Dec 2026 06:23:09 GMT  
		Size: 130.9 KB (130887 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d6c2c8ee900d5fed4ab243e5a26a676101992038cd5b63a0ad57707e0f72526`  
		Last Modified: Wed, 02 Dec 2026 06:23:11 GMT  
		Size: 25.8 MB (25804865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8b6697ea7dd77f4bbb3404c417ce015fa659a762dd125de89f4ce456c2df73d`  
		Last Modified: Wed, 02 Dec 2026 07:20:37 GMT  
		Size: 1.2 GB (1188741117 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-perception-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:7a0f9c9be3358c5d7044e49352b564fd5ea8438a228d86f058779d14e9246b43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.4 MB (64390739 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:afb82b930fe8e8917f81c9b41682e8ebb4ba8f3d516b8efde5c6a7b617c23878`

```dockerfile
```

-	Layers:
	-	`sha256:5412bc3853d514b375b81fda990c956a106032e626d90ca93b2dd41693feba60`  
		Last Modified: Wed, 02 Dec 2026 07:20:20 GMT  
		Size: 64.4 MB (64381046 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1cb748fe0a0222949a54655e4e9ef9397f46cd9045e976b9a8c9c2615ac4cb7c`  
		Last Modified: Wed, 02 Dec 2026 07:20:17 GMT  
		Size: 9.7 KB (9693 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:lyrical-perception-resolute` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:ec492af6a1f789d7fa77bfa36bc6506e3479058bcac6efa4583cd05ad6e6b584
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.5 GB (1473114473 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c9c8d1755bf08291780574a6bf6d53ae31af795b8f24a448d6b7f444d87ca3d`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Wed, 02 Dec 2026 05:21:21 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:31 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:35 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.resolute_all.deb     && echo "a275b9b819874e745a928e83e39c429fa4d607159285c4ef3ebcf75afa732ee3 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:24 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:24 GMT
ENV ROS_DISTRO=lyrical
# Wed, 02 Dec 2026 05:22:24 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:24 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:27 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:30 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:31 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:50 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 07:15:43 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-perception=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c06c4850f095089e6921bca10b72011b0bf5171904661a051f4e80c48e058242`  
		Last Modified: Wed, 02 Dec 2026 05:23:02 GMT  
		Size: 742.3 KB (742273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:637f1149846e4ba26f8314c069c83377589bfbf3707014b03bab74a0cc2441b1`  
		Last Modified: Wed, 02 Dec 2026 05:23:03 GMT  
		Size: 9.6 MB (9586461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cb3f23a8f0090818d5e14a0aa101dad70cb5461f391789a916f1a16a7aacfc7`  
		Last Modified: Wed, 02 Dec 2026 05:23:02 GMT  
		Size: 92.3 KB (92317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6bc84015e84251d8253057831bc21610ed45813dc333e214ecb59fd98eff2c8`  
		Last Modified: Wed, 02 Dec 2026 05:23:05 GMT  
		Size: 130.6 MB (130620348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fca31629a871883464f79a9fb579f630bf8ed80321ed6f846f3abe5fb01d514c`  
		Last Modified: Wed, 02 Dec 2026 05:23:03 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0caf6f6fbde553b2d1b791f42c4ee49635b1bec096ff733972472a1177a1b573`  
		Last Modified: Wed, 02 Dec 2026 06:23:42 GMT  
		Size: 118.3 MB (118329710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa961df495b9960b8b78ee6c1da38c5047a9fcff1d6ccad7880eaf81adec1b5c`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 393.6 KB (393569 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01d1ed63f6bbe2bfe54e6a5bcea926a4273f438fbcccd15a6ec6fc795857caa1`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 130.9 KB (130893 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a7adabcf4fb8eaa9fc10f5526e451d9599442774970c94c88dbc2e3634fa298`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 24.7 MB (24743433 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7aab9a70e405bc3ce9f5ea3cec0428460b64c32ae66cb744ecd1f7e448d3721a`  
		Last Modified: Wed, 02 Dec 2026 07:20:31 GMT  
		Size: 1.1 GB (1147327710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-perception-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:ffae2a84199fdd494fcbbb2edecde672329be994b54bf67576c53c01140b7add
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.3 MB (64305037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea609f3b802e19625482c338eb13ba57fe1270aeb1a238f43ee4b0ad6f36e036`

```dockerfile
```

-	Layers:
	-	`sha256:bc7aec393c97137a26489b795d9b70d1b0fcbf1c2bf076638e00984a4cf8a523`  
		Last Modified: Wed, 02 Dec 2026 07:20:09 GMT  
		Size: 64.3 MB (64295264 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a2c074f22db313ba68647f7c0eef4c475de57bd5df979c8563fe4c35221e9f3f`  
		Last Modified: Wed, 02 Dec 2026 07:20:06 GMT  
		Size: 9.8 KB (9773 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:lyrical-ros-base`

```console
$ docker pull ros@sha256:2c189bf7c3778598c7e3146caaad8a5bef6c68a35994656ba1374248e8bab65f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:lyrical-ros-base` - linux; amd64

```console
$ docker pull ros@sha256:d7df6116dc7a1e64723c8e5e1b8c2a2eb0bfdd3750a49a924564308ec8a85b7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **341.3 MB (341276720 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7e6978f7e9d0c14ee4a8ee9d9bed257f7b69141efd4ebb63436cd67fd334657`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Wed, 02 Dec 2026 05:21:34 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:43 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:47 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.resolute_all.deb     && echo "a275b9b819874e745a928e83e39c429fa4d607159285c4ef3ebcf75afa732ee3 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:35 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:35 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:35 GMT
ENV ROS_DISTRO=lyrical
# Wed, 02 Dec 2026 05:22:35 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:36 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:36 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:36 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:01 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:03 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:04 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:21 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4885699acff7a1d2a18a8a0f904622597165dc94c978eb9dc7e488cd625d5325`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 741.9 KB (741850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:334c31db49112e37808db1c2bc988226efcc949b39cf1968af5ee78327ddd900`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 9.8 MB (9764545 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:771abf86a2e3454c1c9e06b64815a4682778f80b19c4632b9ed5c4febd123ca2`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 91.8 KB (91845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb13c11753a737d4e184b2bb81c59db2e92eefd5984a343691bc3dcbd1082b99`  
		Last Modified: Wed, 02 Dec 2026 05:23:19 GMT  
		Size: 137.3 MB (137272350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8f3ba53b22c98784287146a4793ee45b98098689d56da3b6ca8a7509712a731`  
		Last Modified: Wed, 02 Dec 2026 05:23:17 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7020cee7e29cadff791b30c08b693b290f1818c8cb5c1508329d8f30503a01e`  
		Last Modified: Wed, 02 Dec 2026 06:23:13 GMT  
		Size: 124.9 MB (124908818 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:217929b44bc805f017eb50ec0e1c5e20772a46edcc36b2d02faf4729b6ac65ce`  
		Last Modified: Wed, 02 Dec 2026 06:23:09 GMT  
		Size: 393.6 KB (393552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a705dff9c0180024263edb1432c2803fbefc72169fdb559fdbaf1e4dcb7b7fe`  
		Last Modified: Wed, 02 Dec 2026 06:23:09 GMT  
		Size: 130.9 KB (130887 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d6c2c8ee900d5fed4ab243e5a26a676101992038cd5b63a0ad57707e0f72526`  
		Last Modified: Wed, 02 Dec 2026 06:23:11 GMT  
		Size: 25.8 MB (25804865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-ros-base` - unknown; unknown

```console
$ docker pull ros@sha256:128056d5dbe652202904c2a49fb858556d26e6a01d2560043d9dba74cb75cf44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.2 MB (29188036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e86ba729306b333aff8d61fe1b104f9c4d08523f87c568c895e1f0d40371eaf2`

```dockerfile
```

-	Layers:
	-	`sha256:d983ca71548ffe2ca0e52811cd8a4effe9b0106611e710be4583b627141c10a8`  
		Last Modified: Wed, 02 Dec 2026 06:23:11 GMT  
		Size: 29.2 MB (29170586 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:30b1ef402428a98e9f2696fba7b6997dcf97e5c731cd3472aa53d48b8ab9727c`  
		Last Modified: Wed, 02 Dec 2026 06:23:09 GMT  
		Size: 17.4 KB (17450 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:lyrical-ros-base` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:89d43402cd463f9fcbcac38412e502dcd65a3e77d77c693cd52a9a9020c07c9d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **325.8 MB (325786763 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b86ea18437014673f1007b5e3a9c00188410b1b8db3deb287c4f4334c75b03d`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Wed, 02 Dec 2026 05:21:21 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:31 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:35 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.resolute_all.deb     && echo "a275b9b819874e745a928e83e39c429fa4d607159285c4ef3ebcf75afa732ee3 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:24 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:24 GMT
ENV ROS_DISTRO=lyrical
# Wed, 02 Dec 2026 05:22:24 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:24 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:27 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:30 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:31 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:50 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c06c4850f095089e6921bca10b72011b0bf5171904661a051f4e80c48e058242`  
		Last Modified: Wed, 02 Dec 2026 05:23:02 GMT  
		Size: 742.3 KB (742273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:637f1149846e4ba26f8314c069c83377589bfbf3707014b03bab74a0cc2441b1`  
		Last Modified: Wed, 02 Dec 2026 05:23:03 GMT  
		Size: 9.6 MB (9586461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cb3f23a8f0090818d5e14a0aa101dad70cb5461f391789a916f1a16a7aacfc7`  
		Last Modified: Wed, 02 Dec 2026 05:23:02 GMT  
		Size: 92.3 KB (92317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6bc84015e84251d8253057831bc21610ed45813dc333e214ecb59fd98eff2c8`  
		Last Modified: Wed, 02 Dec 2026 05:23:05 GMT  
		Size: 130.6 MB (130620348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fca31629a871883464f79a9fb579f630bf8ed80321ed6f846f3abe5fb01d514c`  
		Last Modified: Wed, 02 Dec 2026 05:23:03 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0caf6f6fbde553b2d1b791f42c4ee49635b1bec096ff733972472a1177a1b573`  
		Last Modified: Wed, 02 Dec 2026 06:23:42 GMT  
		Size: 118.3 MB (118329710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa961df495b9960b8b78ee6c1da38c5047a9fcff1d6ccad7880eaf81adec1b5c`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 393.6 KB (393569 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01d1ed63f6bbe2bfe54e6a5bcea926a4273f438fbcccd15a6ec6fc795857caa1`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 130.9 KB (130893 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a7adabcf4fb8eaa9fc10f5526e451d9599442774970c94c88dbc2e3634fa298`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 24.7 MB (24743433 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-ros-base` - unknown; unknown

```console
$ docker pull ros@sha256:3b80451d7187f1a07d35251ad5d2ee18ba7916d0edf8c03bc771dfdeb16c2840
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 MB (29252817 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd0d8138438d978695994e8fbda912ee916be6b37acbb1ae84a4c02a5aa2a299`

```dockerfile
```

-	Layers:
	-	`sha256:49ba4b5d88edf13411829bb57d03721cbca03bd1e2db622cbe9845c24556e053`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 29.2 MB (29235218 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5912df05973e81b954bb8d0f01e90e5b183c68ee198287324d98d878b3435c2`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 17.6 KB (17599 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:lyrical-ros-base-resolute`

```console
$ docker pull ros@sha256:2c189bf7c3778598c7e3146caaad8a5bef6c68a35994656ba1374248e8bab65f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:lyrical-ros-base-resolute` - linux; amd64

```console
$ docker pull ros@sha256:d7df6116dc7a1e64723c8e5e1b8c2a2eb0bfdd3750a49a924564308ec8a85b7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **341.3 MB (341276720 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7e6978f7e9d0c14ee4a8ee9d9bed257f7b69141efd4ebb63436cd67fd334657`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Wed, 02 Dec 2026 05:21:34 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:43 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:47 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.resolute_all.deb     && echo "a275b9b819874e745a928e83e39c429fa4d607159285c4ef3ebcf75afa732ee3 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:35 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:35 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:35 GMT
ENV ROS_DISTRO=lyrical
# Wed, 02 Dec 2026 05:22:35 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:36 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:36 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:36 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:01 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:03 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:04 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:21 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4885699acff7a1d2a18a8a0f904622597165dc94c978eb9dc7e488cd625d5325`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 741.9 KB (741850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:334c31db49112e37808db1c2bc988226efcc949b39cf1968af5ee78327ddd900`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 9.8 MB (9764545 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:771abf86a2e3454c1c9e06b64815a4682778f80b19c4632b9ed5c4febd123ca2`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 91.8 KB (91845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb13c11753a737d4e184b2bb81c59db2e92eefd5984a343691bc3dcbd1082b99`  
		Last Modified: Wed, 02 Dec 2026 05:23:19 GMT  
		Size: 137.3 MB (137272350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8f3ba53b22c98784287146a4793ee45b98098689d56da3b6ca8a7509712a731`  
		Last Modified: Wed, 02 Dec 2026 05:23:17 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7020cee7e29cadff791b30c08b693b290f1818c8cb5c1508329d8f30503a01e`  
		Last Modified: Wed, 02 Dec 2026 06:23:13 GMT  
		Size: 124.9 MB (124908818 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:217929b44bc805f017eb50ec0e1c5e20772a46edcc36b2d02faf4729b6ac65ce`  
		Last Modified: Wed, 02 Dec 2026 06:23:09 GMT  
		Size: 393.6 KB (393552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a705dff9c0180024263edb1432c2803fbefc72169fdb559fdbaf1e4dcb7b7fe`  
		Last Modified: Wed, 02 Dec 2026 06:23:09 GMT  
		Size: 130.9 KB (130887 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d6c2c8ee900d5fed4ab243e5a26a676101992038cd5b63a0ad57707e0f72526`  
		Last Modified: Wed, 02 Dec 2026 06:23:11 GMT  
		Size: 25.8 MB (25804865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-ros-base-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:128056d5dbe652202904c2a49fb858556d26e6a01d2560043d9dba74cb75cf44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.2 MB (29188036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e86ba729306b333aff8d61fe1b104f9c4d08523f87c568c895e1f0d40371eaf2`

```dockerfile
```

-	Layers:
	-	`sha256:d983ca71548ffe2ca0e52811cd8a4effe9b0106611e710be4583b627141c10a8`  
		Last Modified: Wed, 02 Dec 2026 06:23:11 GMT  
		Size: 29.2 MB (29170586 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:30b1ef402428a98e9f2696fba7b6997dcf97e5c731cd3472aa53d48b8ab9727c`  
		Last Modified: Wed, 02 Dec 2026 06:23:09 GMT  
		Size: 17.4 KB (17450 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:lyrical-ros-base-resolute` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:89d43402cd463f9fcbcac38412e502dcd65a3e77d77c693cd52a9a9020c07c9d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **325.8 MB (325786763 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b86ea18437014673f1007b5e3a9c00188410b1b8db3deb287c4f4334c75b03d`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Wed, 02 Dec 2026 05:21:21 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:31 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:35 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.resolute_all.deb     && echo "a275b9b819874e745a928e83e39c429fa4d607159285c4ef3ebcf75afa732ee3 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:24 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:24 GMT
ENV ROS_DISTRO=lyrical
# Wed, 02 Dec 2026 05:22:24 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:24 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:27 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:30 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:31 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:50 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-base=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c06c4850f095089e6921bca10b72011b0bf5171904661a051f4e80c48e058242`  
		Last Modified: Wed, 02 Dec 2026 05:23:02 GMT  
		Size: 742.3 KB (742273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:637f1149846e4ba26f8314c069c83377589bfbf3707014b03bab74a0cc2441b1`  
		Last Modified: Wed, 02 Dec 2026 05:23:03 GMT  
		Size: 9.6 MB (9586461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cb3f23a8f0090818d5e14a0aa101dad70cb5461f391789a916f1a16a7aacfc7`  
		Last Modified: Wed, 02 Dec 2026 05:23:02 GMT  
		Size: 92.3 KB (92317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6bc84015e84251d8253057831bc21610ed45813dc333e214ecb59fd98eff2c8`  
		Last Modified: Wed, 02 Dec 2026 05:23:05 GMT  
		Size: 130.6 MB (130620348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fca31629a871883464f79a9fb579f630bf8ed80321ed6f846f3abe5fb01d514c`  
		Last Modified: Wed, 02 Dec 2026 05:23:03 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0caf6f6fbde553b2d1b791f42c4ee49635b1bec096ff733972472a1177a1b573`  
		Last Modified: Wed, 02 Dec 2026 06:23:42 GMT  
		Size: 118.3 MB (118329710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa961df495b9960b8b78ee6c1da38c5047a9fcff1d6ccad7880eaf81adec1b5c`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 393.6 KB (393569 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01d1ed63f6bbe2bfe54e6a5bcea926a4273f438fbcccd15a6ec6fc795857caa1`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 130.9 KB (130893 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a7adabcf4fb8eaa9fc10f5526e451d9599442774970c94c88dbc2e3634fa298`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 24.7 MB (24743433 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-ros-base-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:3b80451d7187f1a07d35251ad5d2ee18ba7916d0edf8c03bc771dfdeb16c2840
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 MB (29252817 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd0d8138438d978695994e8fbda912ee916be6b37acbb1ae84a4c02a5aa2a299`

```dockerfile
```

-	Layers:
	-	`sha256:49ba4b5d88edf13411829bb57d03721cbca03bd1e2db622cbe9845c24556e053`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 29.2 MB (29235218 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5912df05973e81b954bb8d0f01e90e5b183c68ee198287324d98d878b3435c2`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 17.6 KB (17599 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:lyrical-ros-core`

```console
$ docker pull ros@sha256:db1376a2739e7a7b40434c38e57398842c10f7a4d88b3098ea5ac879d592b436
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:lyrical-ros-core` - linux; amd64

```console
$ docker pull ros@sha256:774b9fde6ffcc7a4c6a9c3e1f2e85a671364e04a55855ea3a8a3dd9d64a43398
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **190.0 MB (190038598 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff121e80e8e13d8813a0a7f3cd4b0a96cf358c98ab81f8654591af9c8785c11f`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Wed, 02 Dec 2026 05:21:34 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:43 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:47 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.resolute_all.deb     && echo "a275b9b819874e745a928e83e39c429fa4d607159285c4ef3ebcf75afa732ee3 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:35 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:35 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:35 GMT
ENV ROS_DISTRO=lyrical
# Wed, 02 Dec 2026 05:22:35 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:36 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:36 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:36 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4885699acff7a1d2a18a8a0f904622597165dc94c978eb9dc7e488cd625d5325`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 741.9 KB (741850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:334c31db49112e37808db1c2bc988226efcc949b39cf1968af5ee78327ddd900`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 9.8 MB (9764545 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:771abf86a2e3454c1c9e06b64815a4682778f80b19c4632b9ed5c4febd123ca2`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 91.8 KB (91845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb13c11753a737d4e184b2bb81c59db2e92eefd5984a343691bc3dcbd1082b99`  
		Last Modified: Wed, 02 Dec 2026 05:23:19 GMT  
		Size: 137.3 MB (137272350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8f3ba53b22c98784287146a4793ee45b98098689d56da3b6ca8a7509712a731`  
		Last Modified: Wed, 02 Dec 2026 05:23:17 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-ros-core` - unknown; unknown

```console
$ docker pull ros@sha256:ea744c38cced16d50794f074039161a02c100b38ad35a0b079498651e4d23d5b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.8 MB (22784599 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:58627629ecb223733d5ef40e0e781b76f4442e5e1ce71e019975ba72bfb93222`

```dockerfile
```

-	Layers:
	-	`sha256:6e1ad9fd5e645ea160a63d0b4fb93d74bc79cbd3149d7909384be998c521f175`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 22.8 MB (22769016 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fafdc9a4b66e6e0886f20c95b4fdb6d93f96754bf897472e34ae18b5409269e2`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 15.6 KB (15583 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:lyrical-ros-core` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:ba40db6a1701e7db1a2b5596b9fe921362e15e3c079aa3bc0c52991d2daf81e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **182.2 MB (182189158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f49826319cb504e11c60bc84ed801363a9334e3a3fe4f7931e4e92683739a7f`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Wed, 02 Dec 2026 05:21:21 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:31 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:35 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.resolute_all.deb     && echo "a275b9b819874e745a928e83e39c429fa4d607159285c4ef3ebcf75afa732ee3 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:24 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:24 GMT
ENV ROS_DISTRO=lyrical
# Wed, 02 Dec 2026 05:22:24 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:24 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c06c4850f095089e6921bca10b72011b0bf5171904661a051f4e80c48e058242`  
		Last Modified: Wed, 02 Dec 2026 05:23:02 GMT  
		Size: 742.3 KB (742273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:637f1149846e4ba26f8314c069c83377589bfbf3707014b03bab74a0cc2441b1`  
		Last Modified: Wed, 02 Dec 2026 05:23:03 GMT  
		Size: 9.6 MB (9586461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cb3f23a8f0090818d5e14a0aa101dad70cb5461f391789a916f1a16a7aacfc7`  
		Last Modified: Wed, 02 Dec 2026 05:23:02 GMT  
		Size: 92.3 KB (92317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6bc84015e84251d8253057831bc21610ed45813dc333e214ecb59fd98eff2c8`  
		Last Modified: Wed, 02 Dec 2026 05:23:05 GMT  
		Size: 130.6 MB (130620348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fca31629a871883464f79a9fb579f630bf8ed80321ed6f846f3abe5fb01d514c`  
		Last Modified: Wed, 02 Dec 2026 05:23:03 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-ros-core` - unknown; unknown

```console
$ docker pull ros@sha256:75955a58c601b69fbf6640d23fac88e12d28280a7503df52412ae1f7a806f0a4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.8 MB (22757416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a0f7fbbc65667fb3f609dec9c3524d0d2361a3fde3fcdba130ea8f2edcdc5bb`

```dockerfile
```

-	Layers:
	-	`sha256:296d180ced5bfc6ca1f89761fbdae7fc958867f0d8a07f85b6a78b96220996d4`  
		Last Modified: Wed, 02 Dec 2026 05:23:03 GMT  
		Size: 22.7 MB (22741708 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7145a6e7e1d400d97b63ac0052540d5d31ce568416ec8f4ad9456be9c2f9e77f`  
		Last Modified: Wed, 02 Dec 2026 05:23:02 GMT  
		Size: 15.7 KB (15708 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:lyrical-ros-core-resolute`

```console
$ docker pull ros@sha256:db1376a2739e7a7b40434c38e57398842c10f7a4d88b3098ea5ac879d592b436
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:lyrical-ros-core-resolute` - linux; amd64

```console
$ docker pull ros@sha256:774b9fde6ffcc7a4c6a9c3e1f2e85a671364e04a55855ea3a8a3dd9d64a43398
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **190.0 MB (190038598 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff121e80e8e13d8813a0a7f3cd4b0a96cf358c98ab81f8654591af9c8785c11f`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Wed, 02 Dec 2026 05:21:34 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:43 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:47 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.resolute_all.deb     && echo "a275b9b819874e745a928e83e39c429fa4d607159285c4ef3ebcf75afa732ee3 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:35 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:35 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:35 GMT
ENV ROS_DISTRO=lyrical
# Wed, 02 Dec 2026 05:22:35 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:36 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:36 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:36 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4885699acff7a1d2a18a8a0f904622597165dc94c978eb9dc7e488cd625d5325`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 741.9 KB (741850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:334c31db49112e37808db1c2bc988226efcc949b39cf1968af5ee78327ddd900`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 9.8 MB (9764545 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:771abf86a2e3454c1c9e06b64815a4682778f80b19c4632b9ed5c4febd123ca2`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 91.8 KB (91845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb13c11753a737d4e184b2bb81c59db2e92eefd5984a343691bc3dcbd1082b99`  
		Last Modified: Wed, 02 Dec 2026 05:23:19 GMT  
		Size: 137.3 MB (137272350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8f3ba53b22c98784287146a4793ee45b98098689d56da3b6ca8a7509712a731`  
		Last Modified: Wed, 02 Dec 2026 05:23:17 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-ros-core-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:ea744c38cced16d50794f074039161a02c100b38ad35a0b079498651e4d23d5b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.8 MB (22784599 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:58627629ecb223733d5ef40e0e781b76f4442e5e1ce71e019975ba72bfb93222`

```dockerfile
```

-	Layers:
	-	`sha256:6e1ad9fd5e645ea160a63d0b4fb93d74bc79cbd3149d7909384be998c521f175`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 22.8 MB (22769016 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fafdc9a4b66e6e0886f20c95b4fdb6d93f96754bf897472e34ae18b5409269e2`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 15.6 KB (15583 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:lyrical-ros-core-resolute` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:ba40db6a1701e7db1a2b5596b9fe921362e15e3c079aa3bc0c52991d2daf81e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **182.2 MB (182189158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f49826319cb504e11c60bc84ed801363a9334e3a3fe4f7931e4e92683739a7f`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Wed, 02 Dec 2026 05:21:21 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:31 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:21:35 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.resolute_all.deb     && echo "a275b9b819874e745a928e83e39c429fa4d607159285c4ef3ebcf75afa732ee3 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:24 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:24 GMT
ENV ROS_DISTRO=lyrical
# Wed, 02 Dec 2026 05:22:24 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-lyrical-ros-core=0.13.0-3*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:24 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:24 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c06c4850f095089e6921bca10b72011b0bf5171904661a051f4e80c48e058242`  
		Last Modified: Wed, 02 Dec 2026 05:23:02 GMT  
		Size: 742.3 KB (742273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:637f1149846e4ba26f8314c069c83377589bfbf3707014b03bab74a0cc2441b1`  
		Last Modified: Wed, 02 Dec 2026 05:23:03 GMT  
		Size: 9.6 MB (9586461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cb3f23a8f0090818d5e14a0aa101dad70cb5461f391789a916f1a16a7aacfc7`  
		Last Modified: Wed, 02 Dec 2026 05:23:02 GMT  
		Size: 92.3 KB (92317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6bc84015e84251d8253057831bc21610ed45813dc333e214ecb59fd98eff2c8`  
		Last Modified: Wed, 02 Dec 2026 05:23:05 GMT  
		Size: 130.6 MB (130620348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fca31629a871883464f79a9fb579f630bf8ed80321ed6f846f3abe5fb01d514c`  
		Last Modified: Wed, 02 Dec 2026 05:23:03 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:lyrical-ros-core-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:75955a58c601b69fbf6640d23fac88e12d28280a7503df52412ae1f7a806f0a4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.8 MB (22757416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a0f7fbbc65667fb3f609dec9c3524d0d2361a3fde3fcdba130ea8f2edcdc5bb`

```dockerfile
```

-	Layers:
	-	`sha256:296d180ced5bfc6ca1f89761fbdae7fc958867f0d8a07f85b6a78b96220996d4`  
		Last Modified: Wed, 02 Dec 2026 05:23:03 GMT  
		Size: 22.7 MB (22741708 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7145a6e7e1d400d97b63ac0052540d5d31ce568416ec8f4ad9456be9c2f9e77f`  
		Last Modified: Wed, 02 Dec 2026 05:23:02 GMT  
		Size: 15.7 KB (15708 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:rolling`

```console
$ docker pull ros@sha256:302c8389cf66783fd1d00e66ee0a32b69d45a04efcfe25663c6b5f2845b3a7d4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:rolling` - linux; amd64

```console
$ docker pull ros@sha256:055b49c2b461054b64423276a4b76f7c5de334ebc27fd4e16c20b17ef1380622
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **342.3 MB (342257750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e42c0cfcdd5cbab5a66f7843905e138c3fb213c170670b4265202aee82be51da`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Wed, 02 Dec 2026 05:21:56 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:04 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:52 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:52 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:05 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:07 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:08 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:26 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-base=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f7905f2bb78366a9fcd3f2441ae27b647150dbd2a039c1f98604f731324e706`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 741.8 KB (741843 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6439eb80d0c47e049519f35c3984e0e953cd45486c60bfa4fbe2695e1d22b9a2`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 9.8 MB (9764637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef472a27a1a78319638a9ee77c69f13b4e137186b1afa17b51084612541ac536`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 91.9 KB (91869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:571db4aa318a3cdf7a320bda1bc45cb97697ea046aa6a0d54c947ba9b3182b74`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 138.1 MB (138118318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c80c4a24503caef34ddc9d6c5b65dd6b5ff7f62a2fca519ec0bd765c37e36272`  
		Last Modified: Wed, 02 Dec 2026 05:23:31 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:402c4e96f0e9effa696a2ba65147be0d97d690d23bb19a0a1607ef8fe15ab821`  
		Last Modified: Wed, 02 Dec 2026 06:23:25 GMT  
		Size: 124.9 MB (124908335 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fdf89793035d07bb9aeabb4bf48eddcb8ad4ddc02e29020b390242ee2690c48`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 371.1 KB (371104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1a28c4f6296299b4b52a79d101fc2cc2d342b3d48070ad6b97286292e186ee7`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 130.9 KB (130892 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e04fb53c539892b73b6b19c90766f1bb1089696669d41634142e36f50bd2973c`  
		Last Modified: Wed, 02 Dec 2026 06:23:23 GMT  
		Size: 26.0 MB (25962743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling` - unknown; unknown

```console
$ docker pull ros@sha256:176d5bc3c00d39e6493e4cf5f56fa4b48a96ed9e0be7419e9344f3311ea7f215
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.4 MB (29358133 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba7456781d08968e41cb7c3d11f1bebbc9023ab811394b73dc1f0557acddc29f`

```dockerfile
```

-	Layers:
	-	`sha256:9a89a44633cb4f26b52c51d3459cafedb28d862736600a709b4476b2893efa01`  
		Last Modified: Wed, 02 Dec 2026 06:23:23 GMT  
		Size: 29.3 MB (29340975 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:15e7fcde47e6e510255c5a541ea79762870357f1132382ebb7c0df3a7d4192ed`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 17.2 KB (17158 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:rolling` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:815f80b709f13c9829e72c57769f397af3593864690fbee4acba1b9bef43c0dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **326.8 MB (326760280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6347d8ba40d310ef1ebe70793de21139744560ab25bba1acc9519c3fdf74b04`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Wed, 02 Dec 2026 05:21:55 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:03 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:54 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:54 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:28 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:31 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:32 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:50 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-base=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd39e5c88360bdf8032148769471431df02d6b77cbd9183f12c3bf249a0dccfa`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 742.3 KB (742300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d4e2b96c46932bb36b117dd256d8c8ecb69957474108cf214a0a2b70c1f12ee`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 9.6 MB (9586290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dacfd6781f98cac1ec17a75a39ca04b1af1f67959124017db369a83726e36d7`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 92.4 KB (92359 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa4ca07c89df4f1e5e7b930ba77416aa5cea5e999cb4edf799dc3eb1b065fef5`  
		Last Modified: Wed, 02 Dec 2026 05:23:36 GMT  
		Size: 131.5 MB (131450790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59dfd4794c8480439f96ee9f96c10679d37f1e0fd649c5513614b8e30e8c1817`  
		Last Modified: Wed, 02 Dec 2026 05:23:34 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a766d20271d808449105d3d842bf858e589cb0b6fc26ce0fbe2eafd36f2ffd2`  
		Last Modified: Wed, 02 Dec 2026 06:23:42 GMT  
		Size: 118.3 MB (118328926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7becafe80960dd5c1706b1a408bcf8fe08295dd7a898ac5f3843833d9a355bfe`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 371.1 KB (371108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ec7d72fe2d0badca860e85a64c91947f568b79662649a5729973fc3a5792af1`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 130.9 KB (130889 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c1c14043f3f04ed547e06467fdb842b1b0f66da2e149a36437f56e373854140`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 24.9 MB (24909859 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling` - unknown; unknown

```console
$ docker pull ros@sha256:e63075ca40dea71d34c8dc7ad29f6f4b55fa588b77ca170060e25136201cf646
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.4 MB (29422890 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:613180b98c750f7a1080245ba179110216a1958d69478f323bbc0ccce2bf1add`

```dockerfile
```

-	Layers:
	-	`sha256:6b7a5d820281dd298d04b95851931fbde75d7d4fbb3ff47aaab8144579f7cfa9`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 29.4 MB (29405595 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a12943281adb507c5f179f97771c277270505d4749fdd8fa951af872960a64c`  
		Last Modified: Wed, 02 Dec 2026 06:23:38 GMT  
		Size: 17.3 KB (17295 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:rolling-perception`

```console
$ docker pull ros@sha256:fecec76505ec249b35c79f050161c634b28101ad4312788fd87cf2a60f3a6071
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:rolling-perception` - linux; amd64

```console
$ docker pull ros@sha256:ef2ca88931faed8667bd87a1854161bb9082237acda9db7bd386802c9d784eea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.5 GB (1530447905 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f8b72e2ea8e46b8fe7392dbd650e792861e4a53946abe6fccb34b278cb55b68`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Wed, 02 Dec 2026 05:21:56 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:04 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:52 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:52 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:05 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:07 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:08 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:26 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-base=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 07:15:47 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-perception=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f7905f2bb78366a9fcd3f2441ae27b647150dbd2a039c1f98604f731324e706`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 741.8 KB (741843 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6439eb80d0c47e049519f35c3984e0e953cd45486c60bfa4fbe2695e1d22b9a2`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 9.8 MB (9764637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef472a27a1a78319638a9ee77c69f13b4e137186b1afa17b51084612541ac536`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 91.9 KB (91869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:571db4aa318a3cdf7a320bda1bc45cb97697ea046aa6a0d54c947ba9b3182b74`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 138.1 MB (138118318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c80c4a24503caef34ddc9d6c5b65dd6b5ff7f62a2fca519ec0bd765c37e36272`  
		Last Modified: Wed, 02 Dec 2026 05:23:31 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:402c4e96f0e9effa696a2ba65147be0d97d690d23bb19a0a1607ef8fe15ab821`  
		Last Modified: Wed, 02 Dec 2026 06:23:25 GMT  
		Size: 124.9 MB (124908335 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fdf89793035d07bb9aeabb4bf48eddcb8ad4ddc02e29020b390242ee2690c48`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 371.1 KB (371104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1a28c4f6296299b4b52a79d101fc2cc2d342b3d48070ad6b97286292e186ee7`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 130.9 KB (130892 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e04fb53c539892b73b6b19c90766f1bb1089696669d41634142e36f50bd2973c`  
		Last Modified: Wed, 02 Dec 2026 06:23:23 GMT  
		Size: 26.0 MB (25962743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce82e4f557e96b392568e3cdacbf4e13ea1812ead404a37bfae87be267a402bc`  
		Last Modified: Wed, 02 Dec 2026 07:20:40 GMT  
		Size: 1.2 GB (1188190155 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling-perception` - unknown; unknown

```console
$ docker pull ros@sha256:87abc7ed0371f72e33c2518d4ce91af854462b96c027d56596bb17d81ab5603b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.6 MB (64571137 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7fa46fb3a799fdf68546a5444d8468c6c7b475fbdf0b8711db9f4a9b6a2c442`

```dockerfile
```

-	Layers:
	-	`sha256:89f8762ea9ae2b008b7fcd53b56e64973bc2ce43e466fbee538a68f2928acb94`  
		Last Modified: Wed, 02 Dec 2026 07:20:21 GMT  
		Size: 64.6 MB (64561444 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5ed93eed57fb1d0907fe1baf30815d310916536827f996fcb91276686f39753d`  
		Last Modified: Wed, 02 Dec 2026 07:20:18 GMT  
		Size: 9.7 KB (9693 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:rolling-perception` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:ed001d67db2dc56082fb3fbc6d5bcad336cc18cddc926a5de27e44595b90608e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.5 GB (1473554813 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3e6785c2534aa1fa4ccb593c53cc8065b2e1b737ee327330bbde33123bb5011`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Wed, 02 Dec 2026 05:21:55 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:03 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:54 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:54 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:28 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:31 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:32 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:50 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-base=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 07:15:47 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-perception=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd39e5c88360bdf8032148769471431df02d6b77cbd9183f12c3bf249a0dccfa`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 742.3 KB (742300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d4e2b96c46932bb36b117dd256d8c8ecb69957474108cf214a0a2b70c1f12ee`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 9.6 MB (9586290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dacfd6781f98cac1ec17a75a39ca04b1af1f67959124017db369a83726e36d7`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 92.4 KB (92359 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa4ca07c89df4f1e5e7b930ba77416aa5cea5e999cb4edf799dc3eb1b065fef5`  
		Last Modified: Wed, 02 Dec 2026 05:23:36 GMT  
		Size: 131.5 MB (131450790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59dfd4794c8480439f96ee9f96c10679d37f1e0fd649c5513614b8e30e8c1817`  
		Last Modified: Wed, 02 Dec 2026 05:23:34 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a766d20271d808449105d3d842bf858e589cb0b6fc26ce0fbe2eafd36f2ffd2`  
		Last Modified: Wed, 02 Dec 2026 06:23:42 GMT  
		Size: 118.3 MB (118328926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7becafe80960dd5c1706b1a408bcf8fe08295dd7a898ac5f3843833d9a355bfe`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 371.1 KB (371108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ec7d72fe2d0badca860e85a64c91947f568b79662649a5729973fc3a5792af1`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 130.9 KB (130889 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c1c14043f3f04ed547e06467fdb842b1b0f66da2e149a36437f56e373854140`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 24.9 MB (24909859 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fec111127e82a390b47d2a9fa45b88ddfbe8cbdde7ff9cac8b17e1fb7b477673`  
		Last Modified: Wed, 02 Dec 2026 07:20:40 GMT  
		Size: 1.1 GB (1146794533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling-perception` - unknown; unknown

```console
$ docker pull ros@sha256:c7858b94b1400bbb06ac13f0d1b0275a0a872bc754376e07d7d7dd2cd9bfe089
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.5 MB (64485435 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f62b30e2bec9ee22502631164b2b927d43b3d5da66592bcc324d6881c89fdf48`

```dockerfile
```

-	Layers:
	-	`sha256:8ec0dba96ce131d90a2e765a9f8e66a3a3bf05d3091389cf26ba03a0f2cc2637`  
		Last Modified: Wed, 02 Dec 2026 07:20:21 GMT  
		Size: 64.5 MB (64475662 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d936b95062bb7d4f349eec708ec097f7029da7bebd4ffc8be24d1b0f23adcec1`  
		Last Modified: Wed, 02 Dec 2026 07:20:18 GMT  
		Size: 9.8 KB (9773 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:rolling-perception-resolute`

```console
$ docker pull ros@sha256:fecec76505ec249b35c79f050161c634b28101ad4312788fd87cf2a60f3a6071
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:rolling-perception-resolute` - linux; amd64

```console
$ docker pull ros@sha256:ef2ca88931faed8667bd87a1854161bb9082237acda9db7bd386802c9d784eea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.5 GB (1530447905 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f8b72e2ea8e46b8fe7392dbd650e792861e4a53946abe6fccb34b278cb55b68`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Wed, 02 Dec 2026 05:21:56 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:04 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:52 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:52 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:05 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:07 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:08 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:26 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-base=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 07:15:47 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-perception=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f7905f2bb78366a9fcd3f2441ae27b647150dbd2a039c1f98604f731324e706`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 741.8 KB (741843 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6439eb80d0c47e049519f35c3984e0e953cd45486c60bfa4fbe2695e1d22b9a2`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 9.8 MB (9764637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef472a27a1a78319638a9ee77c69f13b4e137186b1afa17b51084612541ac536`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 91.9 KB (91869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:571db4aa318a3cdf7a320bda1bc45cb97697ea046aa6a0d54c947ba9b3182b74`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 138.1 MB (138118318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c80c4a24503caef34ddc9d6c5b65dd6b5ff7f62a2fca519ec0bd765c37e36272`  
		Last Modified: Wed, 02 Dec 2026 05:23:31 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:402c4e96f0e9effa696a2ba65147be0d97d690d23bb19a0a1607ef8fe15ab821`  
		Last Modified: Wed, 02 Dec 2026 06:23:25 GMT  
		Size: 124.9 MB (124908335 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fdf89793035d07bb9aeabb4bf48eddcb8ad4ddc02e29020b390242ee2690c48`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 371.1 KB (371104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1a28c4f6296299b4b52a79d101fc2cc2d342b3d48070ad6b97286292e186ee7`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 130.9 KB (130892 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e04fb53c539892b73b6b19c90766f1bb1089696669d41634142e36f50bd2973c`  
		Last Modified: Wed, 02 Dec 2026 06:23:23 GMT  
		Size: 26.0 MB (25962743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce82e4f557e96b392568e3cdacbf4e13ea1812ead404a37bfae87be267a402bc`  
		Last Modified: Wed, 02 Dec 2026 07:20:40 GMT  
		Size: 1.2 GB (1188190155 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling-perception-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:87abc7ed0371f72e33c2518d4ce91af854462b96c027d56596bb17d81ab5603b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.6 MB (64571137 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7fa46fb3a799fdf68546a5444d8468c6c7b475fbdf0b8711db9f4a9b6a2c442`

```dockerfile
```

-	Layers:
	-	`sha256:89f8762ea9ae2b008b7fcd53b56e64973bc2ce43e466fbee538a68f2928acb94`  
		Last Modified: Wed, 02 Dec 2026 07:20:21 GMT  
		Size: 64.6 MB (64561444 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5ed93eed57fb1d0907fe1baf30815d310916536827f996fcb91276686f39753d`  
		Last Modified: Wed, 02 Dec 2026 07:20:18 GMT  
		Size: 9.7 KB (9693 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:rolling-perception-resolute` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:ed001d67db2dc56082fb3fbc6d5bcad336cc18cddc926a5de27e44595b90608e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.5 GB (1473554813 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3e6785c2534aa1fa4ccb593c53cc8065b2e1b737ee327330bbde33123bb5011`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Wed, 02 Dec 2026 05:21:55 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:03 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:54 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:54 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:28 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:31 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:32 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:50 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-base=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 07:15:47 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-perception=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd39e5c88360bdf8032148769471431df02d6b77cbd9183f12c3bf249a0dccfa`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 742.3 KB (742300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d4e2b96c46932bb36b117dd256d8c8ecb69957474108cf214a0a2b70c1f12ee`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 9.6 MB (9586290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dacfd6781f98cac1ec17a75a39ca04b1af1f67959124017db369a83726e36d7`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 92.4 KB (92359 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa4ca07c89df4f1e5e7b930ba77416aa5cea5e999cb4edf799dc3eb1b065fef5`  
		Last Modified: Wed, 02 Dec 2026 05:23:36 GMT  
		Size: 131.5 MB (131450790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59dfd4794c8480439f96ee9f96c10679d37f1e0fd649c5513614b8e30e8c1817`  
		Last Modified: Wed, 02 Dec 2026 05:23:34 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a766d20271d808449105d3d842bf858e589cb0b6fc26ce0fbe2eafd36f2ffd2`  
		Last Modified: Wed, 02 Dec 2026 06:23:42 GMT  
		Size: 118.3 MB (118328926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7becafe80960dd5c1706b1a408bcf8fe08295dd7a898ac5f3843833d9a355bfe`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 371.1 KB (371108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ec7d72fe2d0badca860e85a64c91947f568b79662649a5729973fc3a5792af1`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 130.9 KB (130889 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c1c14043f3f04ed547e06467fdb842b1b0f66da2e149a36437f56e373854140`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 24.9 MB (24909859 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fec111127e82a390b47d2a9fa45b88ddfbe8cbdde7ff9cac8b17e1fb7b477673`  
		Last Modified: Wed, 02 Dec 2026 07:20:40 GMT  
		Size: 1.1 GB (1146794533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling-perception-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:c7858b94b1400bbb06ac13f0d1b0275a0a872bc754376e07d7d7dd2cd9bfe089
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.5 MB (64485435 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f62b30e2bec9ee22502631164b2b927d43b3d5da66592bcc324d6881c89fdf48`

```dockerfile
```

-	Layers:
	-	`sha256:8ec0dba96ce131d90a2e765a9f8e66a3a3bf05d3091389cf26ba03a0f2cc2637`  
		Last Modified: Wed, 02 Dec 2026 07:20:21 GMT  
		Size: 64.5 MB (64475662 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d936b95062bb7d4f349eec708ec097f7029da7bebd4ffc8be24d1b0f23adcec1`  
		Last Modified: Wed, 02 Dec 2026 07:20:18 GMT  
		Size: 9.8 KB (9773 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:rolling-ros-base`

```console
$ docker pull ros@sha256:302c8389cf66783fd1d00e66ee0a32b69d45a04efcfe25663c6b5f2845b3a7d4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:rolling-ros-base` - linux; amd64

```console
$ docker pull ros@sha256:055b49c2b461054b64423276a4b76f7c5de334ebc27fd4e16c20b17ef1380622
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **342.3 MB (342257750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e42c0cfcdd5cbab5a66f7843905e138c3fb213c170670b4265202aee82be51da`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Wed, 02 Dec 2026 05:21:56 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:04 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:52 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:52 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:05 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:07 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:08 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:26 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-base=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f7905f2bb78366a9fcd3f2441ae27b647150dbd2a039c1f98604f731324e706`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 741.8 KB (741843 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6439eb80d0c47e049519f35c3984e0e953cd45486c60bfa4fbe2695e1d22b9a2`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 9.8 MB (9764637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef472a27a1a78319638a9ee77c69f13b4e137186b1afa17b51084612541ac536`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 91.9 KB (91869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:571db4aa318a3cdf7a320bda1bc45cb97697ea046aa6a0d54c947ba9b3182b74`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 138.1 MB (138118318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c80c4a24503caef34ddc9d6c5b65dd6b5ff7f62a2fca519ec0bd765c37e36272`  
		Last Modified: Wed, 02 Dec 2026 05:23:31 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:402c4e96f0e9effa696a2ba65147be0d97d690d23bb19a0a1607ef8fe15ab821`  
		Last Modified: Wed, 02 Dec 2026 06:23:25 GMT  
		Size: 124.9 MB (124908335 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fdf89793035d07bb9aeabb4bf48eddcb8ad4ddc02e29020b390242ee2690c48`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 371.1 KB (371104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1a28c4f6296299b4b52a79d101fc2cc2d342b3d48070ad6b97286292e186ee7`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 130.9 KB (130892 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e04fb53c539892b73b6b19c90766f1bb1089696669d41634142e36f50bd2973c`  
		Last Modified: Wed, 02 Dec 2026 06:23:23 GMT  
		Size: 26.0 MB (25962743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling-ros-base` - unknown; unknown

```console
$ docker pull ros@sha256:176d5bc3c00d39e6493e4cf5f56fa4b48a96ed9e0be7419e9344f3311ea7f215
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.4 MB (29358133 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba7456781d08968e41cb7c3d11f1bebbc9023ab811394b73dc1f0557acddc29f`

```dockerfile
```

-	Layers:
	-	`sha256:9a89a44633cb4f26b52c51d3459cafedb28d862736600a709b4476b2893efa01`  
		Last Modified: Wed, 02 Dec 2026 06:23:23 GMT  
		Size: 29.3 MB (29340975 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:15e7fcde47e6e510255c5a541ea79762870357f1132382ebb7c0df3a7d4192ed`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 17.2 KB (17158 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:rolling-ros-base` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:815f80b709f13c9829e72c57769f397af3593864690fbee4acba1b9bef43c0dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **326.8 MB (326760280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6347d8ba40d310ef1ebe70793de21139744560ab25bba1acc9519c3fdf74b04`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Wed, 02 Dec 2026 05:21:55 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:03 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:54 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:54 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:28 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:31 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:32 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:50 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-base=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd39e5c88360bdf8032148769471431df02d6b77cbd9183f12c3bf249a0dccfa`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 742.3 KB (742300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d4e2b96c46932bb36b117dd256d8c8ecb69957474108cf214a0a2b70c1f12ee`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 9.6 MB (9586290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dacfd6781f98cac1ec17a75a39ca04b1af1f67959124017db369a83726e36d7`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 92.4 KB (92359 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa4ca07c89df4f1e5e7b930ba77416aa5cea5e999cb4edf799dc3eb1b065fef5`  
		Last Modified: Wed, 02 Dec 2026 05:23:36 GMT  
		Size: 131.5 MB (131450790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59dfd4794c8480439f96ee9f96c10679d37f1e0fd649c5513614b8e30e8c1817`  
		Last Modified: Wed, 02 Dec 2026 05:23:34 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a766d20271d808449105d3d842bf858e589cb0b6fc26ce0fbe2eafd36f2ffd2`  
		Last Modified: Wed, 02 Dec 2026 06:23:42 GMT  
		Size: 118.3 MB (118328926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7becafe80960dd5c1706b1a408bcf8fe08295dd7a898ac5f3843833d9a355bfe`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 371.1 KB (371108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ec7d72fe2d0badca860e85a64c91947f568b79662649a5729973fc3a5792af1`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 130.9 KB (130889 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c1c14043f3f04ed547e06467fdb842b1b0f66da2e149a36437f56e373854140`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 24.9 MB (24909859 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling-ros-base` - unknown; unknown

```console
$ docker pull ros@sha256:e63075ca40dea71d34c8dc7ad29f6f4b55fa588b77ca170060e25136201cf646
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.4 MB (29422890 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:613180b98c750f7a1080245ba179110216a1958d69478f323bbc0ccce2bf1add`

```dockerfile
```

-	Layers:
	-	`sha256:6b7a5d820281dd298d04b95851931fbde75d7d4fbb3ff47aaab8144579f7cfa9`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 29.4 MB (29405595 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a12943281adb507c5f179f97771c277270505d4749fdd8fa951af872960a64c`  
		Last Modified: Wed, 02 Dec 2026 06:23:38 GMT  
		Size: 17.3 KB (17295 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:rolling-ros-base-resolute`

```console
$ docker pull ros@sha256:302c8389cf66783fd1d00e66ee0a32b69d45a04efcfe25663c6b5f2845b3a7d4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:rolling-ros-base-resolute` - linux; amd64

```console
$ docker pull ros@sha256:055b49c2b461054b64423276a4b76f7c5de334ebc27fd4e16c20b17ef1380622
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **342.3 MB (342257750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e42c0cfcdd5cbab5a66f7843905e138c3fb213c170670b4265202aee82be51da`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Wed, 02 Dec 2026 05:21:56 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:04 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:52 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:52 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:05 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:07 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:08 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:26 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-base=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f7905f2bb78366a9fcd3f2441ae27b647150dbd2a039c1f98604f731324e706`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 741.8 KB (741843 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6439eb80d0c47e049519f35c3984e0e953cd45486c60bfa4fbe2695e1d22b9a2`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 9.8 MB (9764637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef472a27a1a78319638a9ee77c69f13b4e137186b1afa17b51084612541ac536`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 91.9 KB (91869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:571db4aa318a3cdf7a320bda1bc45cb97697ea046aa6a0d54c947ba9b3182b74`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 138.1 MB (138118318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c80c4a24503caef34ddc9d6c5b65dd6b5ff7f62a2fca519ec0bd765c37e36272`  
		Last Modified: Wed, 02 Dec 2026 05:23:31 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:402c4e96f0e9effa696a2ba65147be0d97d690d23bb19a0a1607ef8fe15ab821`  
		Last Modified: Wed, 02 Dec 2026 06:23:25 GMT  
		Size: 124.9 MB (124908335 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fdf89793035d07bb9aeabb4bf48eddcb8ad4ddc02e29020b390242ee2690c48`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 371.1 KB (371104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1a28c4f6296299b4b52a79d101fc2cc2d342b3d48070ad6b97286292e186ee7`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 130.9 KB (130892 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e04fb53c539892b73b6b19c90766f1bb1089696669d41634142e36f50bd2973c`  
		Last Modified: Wed, 02 Dec 2026 06:23:23 GMT  
		Size: 26.0 MB (25962743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling-ros-base-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:176d5bc3c00d39e6493e4cf5f56fa4b48a96ed9e0be7419e9344f3311ea7f215
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.4 MB (29358133 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba7456781d08968e41cb7c3d11f1bebbc9023ab811394b73dc1f0557acddc29f`

```dockerfile
```

-	Layers:
	-	`sha256:9a89a44633cb4f26b52c51d3459cafedb28d862736600a709b4476b2893efa01`  
		Last Modified: Wed, 02 Dec 2026 06:23:23 GMT  
		Size: 29.3 MB (29340975 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:15e7fcde47e6e510255c5a541ea79762870357f1132382ebb7c0df3a7d4192ed`  
		Last Modified: Wed, 02 Dec 2026 06:23:21 GMT  
		Size: 17.2 KB (17158 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:rolling-ros-base-resolute` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:815f80b709f13c9829e72c57769f397af3593864690fbee4acba1b9bef43c0dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **326.8 MB (326760280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6347d8ba40d310ef1ebe70793de21139744560ab25bba1acc9519c3fdf74b04`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Wed, 02 Dec 2026 05:21:55 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:03 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:54 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:54 GMT
CMD ["bash"]
# Wed, 02 Dec 2026 06:22:28 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:22:31 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 02 Dec 2026 06:22:32 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 02 Dec 2026 06:22:50 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-base=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd39e5c88360bdf8032148769471431df02d6b77cbd9183f12c3bf249a0dccfa`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 742.3 KB (742300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d4e2b96c46932bb36b117dd256d8c8ecb69957474108cf214a0a2b70c1f12ee`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 9.6 MB (9586290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dacfd6781f98cac1ec17a75a39ca04b1af1f67959124017db369a83726e36d7`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 92.4 KB (92359 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa4ca07c89df4f1e5e7b930ba77416aa5cea5e999cb4edf799dc3eb1b065fef5`  
		Last Modified: Wed, 02 Dec 2026 05:23:36 GMT  
		Size: 131.5 MB (131450790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59dfd4794c8480439f96ee9f96c10679d37f1e0fd649c5513614b8e30e8c1817`  
		Last Modified: Wed, 02 Dec 2026 05:23:34 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a766d20271d808449105d3d842bf858e589cb0b6fc26ce0fbe2eafd36f2ffd2`  
		Last Modified: Wed, 02 Dec 2026 06:23:42 GMT  
		Size: 118.3 MB (118328926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7becafe80960dd5c1706b1a408bcf8fe08295dd7a898ac5f3843833d9a355bfe`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 371.1 KB (371108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ec7d72fe2d0badca860e85a64c91947f568b79662649a5729973fc3a5792af1`  
		Last Modified: Wed, 02 Dec 2026 06:23:39 GMT  
		Size: 130.9 KB (130889 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c1c14043f3f04ed547e06467fdb842b1b0f66da2e149a36437f56e373854140`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 24.9 MB (24909859 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling-ros-base-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:e63075ca40dea71d34c8dc7ad29f6f4b55fa588b77ca170060e25136201cf646
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.4 MB (29422890 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:613180b98c750f7a1080245ba179110216a1958d69478f323bbc0ccce2bf1add`

```dockerfile
```

-	Layers:
	-	`sha256:6b7a5d820281dd298d04b95851931fbde75d7d4fbb3ff47aaab8144579f7cfa9`  
		Last Modified: Wed, 02 Dec 2026 06:23:40 GMT  
		Size: 29.4 MB (29405595 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a12943281adb507c5f179f97771c277270505d4749fdd8fa951af872960a64c`  
		Last Modified: Wed, 02 Dec 2026 06:23:38 GMT  
		Size: 17.3 KB (17295 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:rolling-ros-core`

```console
$ docker pull ros@sha256:85a86bf932d7ceff3e6540b5dc1a3635cc7bb369de5e2a614bb4c6971f38e34a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:rolling-ros-core` - linux; amd64

```console
$ docker pull ros@sha256:d55785f6e2b0afe8d4351c3571ed74c5cea400fa861898b984b57bf1835c25ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **190.9 MB (190884676 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d30f837e8230cc1eb54c4c1f6cdd5c13b31e9827252980d772618c63e40c9fc`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Wed, 02 Dec 2026 05:21:56 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:04 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:52 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:52 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f7905f2bb78366a9fcd3f2441ae27b647150dbd2a039c1f98604f731324e706`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 741.8 KB (741843 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6439eb80d0c47e049519f35c3984e0e953cd45486c60bfa4fbe2695e1d22b9a2`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 9.8 MB (9764637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef472a27a1a78319638a9ee77c69f13b4e137186b1afa17b51084612541ac536`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 91.9 KB (91869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:571db4aa318a3cdf7a320bda1bc45cb97697ea046aa6a0d54c947ba9b3182b74`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 138.1 MB (138118318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c80c4a24503caef34ddc9d6c5b65dd6b5ff7f62a2fca519ec0bd765c37e36272`  
		Last Modified: Wed, 02 Dec 2026 05:23:31 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling-ros-core` - unknown; unknown

```console
$ docker pull ros@sha256:d5ab2f85919567d93e908aad4ad6aef7b09bec6e98a3c17a50360499e1789c71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.9 MB (22879763 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b0fa4fa3887fb51ffa72590ffee0c2c4205bdee0b75b7b304df70677e064cfa`

```dockerfile
```

-	Layers:
	-	`sha256:c53308e602de13fc935b3f43fef77f58dfe10a4ebc5dd9066f287ce89a5301ee`  
		Last Modified: Wed, 02 Dec 2026 05:23:31 GMT  
		Size: 22.9 MB (22864084 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0d3a0f03a7b01538ea17d7a7aba48f1aa3b54e9998f9764800a0f142f7899c53`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 15.7 KB (15679 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:rolling-ros-core` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:7e36d284772d47c88b202499a351914ac42e5cae1ae25541ea817f118adf0ba4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **183.0 MB (183019498 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bde9f85fbfd12ca73187674cd752f11e87bc5fe81ea18dba025b7b0160ed82f9`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Wed, 02 Dec 2026 05:21:55 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:03 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:54 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:54 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd39e5c88360bdf8032148769471431df02d6b77cbd9183f12c3bf249a0dccfa`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 742.3 KB (742300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d4e2b96c46932bb36b117dd256d8c8ecb69957474108cf214a0a2b70c1f12ee`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 9.6 MB (9586290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dacfd6781f98cac1ec17a75a39ca04b1af1f67959124017db369a83726e36d7`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 92.4 KB (92359 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa4ca07c89df4f1e5e7b930ba77416aa5cea5e999cb4edf799dc3eb1b065fef5`  
		Last Modified: Wed, 02 Dec 2026 05:23:36 GMT  
		Size: 131.5 MB (131450790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59dfd4794c8480439f96ee9f96c10679d37f1e0fd649c5513614b8e30e8c1817`  
		Last Modified: Wed, 02 Dec 2026 05:23:34 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling-ros-core` - unknown; unknown

```console
$ docker pull ros@sha256:4144f3effcc0ff6ab1ee7e58b9e80cbb50bc73cf6e476282c31d26c507afeed8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.9 MB (22852580 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a87dd5b1723b239270eb12a5d7b0fe413eb43883f3d542bbf25f22fd8fcf4155`

```dockerfile
```

-	Layers:
	-	`sha256:2b5609683758027d77702bcfd22b8b33c323c542bcab646a8fac600529732a40`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 22.8 MB (22836776 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8daf26ae75050fee2dae8b07eb6ba6e8282efad6cb54b4446d1d3636dfd328b7`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 15.8 KB (15804 bytes)  
		MIME: application/vnd.in-toto+json

## `ros:rolling-ros-core-resolute`

```console
$ docker pull ros@sha256:85a86bf932d7ceff3e6540b5dc1a3635cc7bb369de5e2a614bb4c6971f38e34a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:rolling-ros-core-resolute` - linux; amd64

```console
$ docker pull ros@sha256:d55785f6e2b0afe8d4351c3571ed74c5cea400fa861898b984b57bf1835c25ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **190.9 MB (190884676 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d30f837e8230cc1eb54c4c1f6cdd5c13b31e9827252980d772618c63e40c9fc`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Wed, 02 Dec 2026 05:21:56 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:04 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:52 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:52 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:52 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:52 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f7905f2bb78366a9fcd3f2441ae27b647150dbd2a039c1f98604f731324e706`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 741.8 KB (741843 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6439eb80d0c47e049519f35c3984e0e953cd45486c60bfa4fbe2695e1d22b9a2`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 9.8 MB (9764637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef472a27a1a78319638a9ee77c69f13b4e137186b1afa17b51084612541ac536`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 91.9 KB (91869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:571db4aa318a3cdf7a320bda1bc45cb97697ea046aa6a0d54c947ba9b3182b74`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 138.1 MB (138118318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c80c4a24503caef34ddc9d6c5b65dd6b5ff7f62a2fca519ec0bd765c37e36272`  
		Last Modified: Wed, 02 Dec 2026 05:23:31 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling-ros-core-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:d5ab2f85919567d93e908aad4ad6aef7b09bec6e98a3c17a50360499e1789c71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.9 MB (22879763 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b0fa4fa3887fb51ffa72590ffee0c2c4205bdee0b75b7b304df70677e064cfa`

```dockerfile
```

-	Layers:
	-	`sha256:c53308e602de13fc935b3f43fef77f58dfe10a4ebc5dd9066f287ce89a5301ee`  
		Last Modified: Wed, 02 Dec 2026 05:23:31 GMT  
		Size: 22.9 MB (22864084 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0d3a0f03a7b01538ea17d7a7aba48f1aa3b54e9998f9764800a0f142f7899c53`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 15.7 KB (15679 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:rolling-ros-core-resolute` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:7e36d284772d47c88b202499a351914ac42e5cae1ae25541ea817f118adf0ba4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **183.0 MB (183019498 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bde9f85fbfd12ca73187674cd752f11e87bc5fe81ea18dba025b7b0160ed82f9`
-	Entrypoint: `["\/ros_entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Wed, 02 Dec 2026 05:21:55 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:03 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:07 GMT
RUN curl -L -s -f -o /tmp/ros2-testing-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-testing-apt-source_1.2.0.resolute_all.deb     && echo "da9261ca7c06244da1528e0ede44018f7bb2e24a8a077eb0202f70706b578546 */tmp/ros2-testing-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-testing-apt-source.deb     && rm -f /tmp/ros2-testing-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 05:22:54 GMT
ENV ROS_DISTRO=rolling
# Wed, 02 Dec 2026 05:22:54 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-rolling-ros-core=0.13.0-2*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 02 Dec 2026 05:22:54 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 02 Dec 2026 05:22:54 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd39e5c88360bdf8032148769471431df02d6b77cbd9183f12c3bf249a0dccfa`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 742.3 KB (742300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d4e2b96c46932bb36b117dd256d8c8ecb69957474108cf214a0a2b70c1f12ee`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 9.6 MB (9586290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dacfd6781f98cac1ec17a75a39ca04b1af1f67959124017db369a83726e36d7`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 92.4 KB (92359 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa4ca07c89df4f1e5e7b930ba77416aa5cea5e999cb4edf799dc3eb1b065fef5`  
		Last Modified: Wed, 02 Dec 2026 05:23:36 GMT  
		Size: 131.5 MB (131450790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59dfd4794c8480439f96ee9f96c10679d37f1e0fd649c5513614b8e30e8c1817`  
		Last Modified: Wed, 02 Dec 2026 05:23:34 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:rolling-ros-core-resolute` - unknown; unknown

```console
$ docker pull ros@sha256:4144f3effcc0ff6ab1ee7e58b9e80cbb50bc73cf6e476282c31d26c507afeed8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.9 MB (22852580 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a87dd5b1723b239270eb12a5d7b0fe413eb43883f3d542bbf25f22fd8fcf4155`

```dockerfile
```

-	Layers:
	-	`sha256:2b5609683758027d77702bcfd22b8b33c323c542bcab646a8fac600529732a40`  
		Last Modified: Wed, 02 Dec 2026 05:23:33 GMT  
		Size: 22.8 MB (22836776 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8daf26ae75050fee2dae8b07eb6ba6e8282efad6cb54b4446d1d3636dfd328b7`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 15.8 KB (15804 bytes)  
		MIME: application/vnd.in-toto+json
