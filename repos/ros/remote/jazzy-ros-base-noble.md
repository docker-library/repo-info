## `ros:jazzy-ros-base-noble`

```console
$ docker pull ros@sha256:72ddfbf080e5aa3f12270626523dbfd8f38a2becb494ef19d40850196bf33adb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:jazzy-ros-base-noble` - linux; amd64

```console
$ docker pull ros@sha256:05f6c5c063d2ad54082a1871d384fbbd6156b22bde6ee83782c29d112d5558cb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **297.2 MB (297225548 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca851fa4d9c0d6425823ecc3397e9464c865a94465b4bf8699040900b9c4add8`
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

### `ros:jazzy-ros-base-noble` - unknown; unknown

```console
$ docker pull ros@sha256:55083fd93fb929bf54244623c93af0d8f96aed637e3e32d33103cc2121a80e27
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.1 MB (25139622 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2dc56dedc5e470a8500659b56089751ff113bdf081cdb521fa67bb7ab810d946`

```dockerfile
```

-	Layers:
	-	`sha256:40bbf1f572af0cb97ae3dbbcc7e8f94c337fa8becd5ac27593d69df24c0af71a`  
		Last Modified: Wed, 16 Dec 2026 03:47:58 GMT  
		Size: 25.1 MB (25123293 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2d2700b53a1a7276d6e240f4296b55d0f7ee9ffb410f5dc0d5f6332cb2b25510`  
		Last Modified: Wed, 16 Dec 2026 03:47:56 GMT  
		Size: 16.3 KB (16329 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:jazzy-ros-base-noble` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:dcc07d620c52391c88fbfe13f21bf0b6965955a58a8cd504d4e5d56db87ea836
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.2 MB (288182678 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1bb25c18a648c76da636567c3f3bf730f220aaa39487d42e8577716b9bd651c1`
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
# Wed, 16 Dec 2026 03:03:39 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:03:59 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:04:03 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.noble_all.deb     && echo "0804d9b13db770eb87019be414cd78378835228ad5fa801fc88758596dd8f7e5 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:05:47 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:05:47 GMT
ENV LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 03:05:47 GMT
ENV ROS_DISTRO=jazzy
# Wed, 16 Dec 2026 03:05:47 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-core=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:05:47 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 03:05:47 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Wed, 16 Dec 2026 03:05:47 GMT
CMD ["bash"]
# Wed, 16 Dec 2026 04:16:51 GMT
RUN apt-get update && apt-get install --no-install-recommends -y     build-essential     git     python3-colcon-common-extensions     python3-colcon-mixin     python3-rosdep     python3-vcstool     && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:16:54 GMT
RUN rosdep init &&   rosdep update --rosdistro $ROS_DISTRO # buildkit
# Wed, 16 Dec 2026 04:16:55 GMT
RUN colcon mixin add default       https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml &&     colcon mixin update &&     colcon metadata add default       https://raw.githubusercontent.com/colcon/colcon-metadata-repository/master/index.yaml &&     colcon metadata update # buildkit
# Wed, 16 Dec 2026 04:17:53 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-jazzy-ros-base=0.11.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f70c8a0692279ba10300bba7afee09f28962ed9c90e2ca6857b0ae82552006f0`  
		Last Modified: Wed, 16 Dec 2026 03:06:27 GMT  
		Size: 683.6 KB (683561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b833bbfc9f6a5be001f816a02932848e85a94c97bba7daa2fcc4d75885a30f2`  
		Last Modified: Wed, 16 Dec 2026 03:06:28 GMT  
		Size: 6.7 MB (6716026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38b47a383408a9237f5ca8b167bdb17d95f95f385df3340358c1db443892df57`  
		Last Modified: Wed, 16 Dec 2026 03:06:27 GMT  
		Size: 94.9 KB (94862 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a51f89d87a83324dea6fcbe8267491bd02a8259b304fab4e7e08fc750f953e1b`  
		Last Modified: Wed, 16 Dec 2026 03:06:30 GMT  
		Size: 115.5 MB (115527146 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41521f4ef8cb0f609194fe96874c288017aae7c87414e6620a177c82642c516d`  
		Last Modified: Wed, 16 Dec 2026 03:06:28 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0f4c95af25db5d535d3efa219bffbea9c882b588a3ed052b9bceba54059b682`  
		Last Modified: Wed, 16 Dec 2026 04:18:49 GMT  
		Size: 108.6 MB (108553841 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2dd96dc24655d29dfd64b521a9211ce7297806842764172d33c39d653001d88`  
		Last Modified: Wed, 16 Dec 2026 04:18:46 GMT  
		Size: 420.3 KB (420253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c552561625b19f1e0f4417dc0e1d42535c8adbae721b8c2e393682b42c1d235`  
		Last Modified: Wed, 16 Dec 2026 04:18:46 GMT  
		Size: 2.6 KB (2643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:baf25b8fb0c43740a99318d37c9c0a156040b6be9c7dcef55adaa50978b3690d`  
		Last Modified: Wed, 16 Dec 2026 04:18:47 GMT  
		Size: 27.2 MB (27216435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:jazzy-ros-base-noble` - unknown; unknown

```console
$ docker pull ros@sha256:ed8aa2d7da2615cdbad2ec4e3dafcdf2c632a231700e8721480781b645094033
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.2 MB (25160539 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c2f6180a828fe7e8e5cdf4c930af55c8ae3aa20fdeb2801d44e33b4c8b49607`

```dockerfile
```

-	Layers:
	-	`sha256:bc12edca82bc12be6b09ec9420ee6ad388ec08e705dd278adbdb6b809c31d3d1`  
		Last Modified: Wed, 16 Dec 2026 04:18:47 GMT  
		Size: 25.1 MB (25144074 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:004eb4cc89a995178df8b11f7c1ae1f7746c48fb78b9012f70e3397b6c1fd76a`  
		Last Modified: Wed, 16 Dec 2026 04:18:45 GMT  
		Size: 16.5 KB (16465 bytes)  
		MIME: application/vnd.in-toto+json
