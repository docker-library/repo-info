## `ros:jazzy-ros-core-noble`

```console
$ docker pull ros@sha256:4fe69270d4363c634d1a327663c2e331c23caf13adcb90025cf8ab95e4cbeed4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:jazzy-ros-core-noble` - linux; amd64

```console
$ docker pull ros@sha256:214a73623ccd02131fda950aea12ea691a4486687fa5b745a96deed6f99ab40d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.0 MB (157979997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9250e942331575bf429846053b97e4a7c89a2cde499dd875b8e159c81eda72b5`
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

### `ros:jazzy-ros-core-noble` - unknown; unknown

```console
$ docker pull ros@sha256:b4c1f3dd196690ce40989b50e2b0088ffb3140c593df644be3ee944eb2c370cb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.7 MB (18731814 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d48dfab44aa9b1807660e4108e696784fb5b69e6e629890edecff0031980d22`

```dockerfile
```

-	Layers:
	-	`sha256:bccfb55e6ffbb2211f86ec704cc7cea01571a4ced2ec52b7a1525df683bef8ce`  
		Last Modified: Wed, 16 Dec 2026 02:56:17 GMT  
		Size: 18.7 MB (18717206 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f117176d0003af2eac939a8441fc01f5f875481f9de49cc81fe9ef65de73e60c`  
		Last Modified: Wed, 16 Dec 2026 02:56:16 GMT  
		Size: 14.6 KB (14608 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:jazzy-ros-core-noble` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:c71924a43647214cc3ed9ce65e5b7b94345e48de035d320cb9f526319d6bb397
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **152.0 MB (151989506 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f5a66093b4f631d9f4532ba425ffc91de3f368648cc83c9ebff6118c5cdf2688`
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

### `ros:jazzy-ros-core-noble` - unknown; unknown

```console
$ docker pull ros@sha256:7449575224436bf11309801f1f8ca43fe9aab2c4a52553a59ac33ff0f7806f07
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.7 MB (18705945 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6bc5edde650a2f5645061b6bd4e6a0eda9f73d6c75a33ee88317bb5f815f6204`

```dockerfile
```

-	Layers:
	-	`sha256:b32c9bff83ff23eff2d111e13847999083a14ba950000577ac5c375ecae7fa7e`  
		Last Modified: Wed, 16 Dec 2026 03:06:28 GMT  
		Size: 18.7 MB (18691212 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d864a4194f61bbd217a0491e2f42306386e93cb1247efc2631af753cfcc8a8a3`  
		Last Modified: Wed, 16 Dec 2026 03:06:27 GMT  
		Size: 14.7 KB (14733 bytes)  
		MIME: application/vnd.in-toto+json
