## `ros:kilted-ros-core-noble`

```console
$ docker pull ros@sha256:b9e3835fda61ac7601028d7a5a15c22d9f32bb0902a718f09f9d711f78f72180
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:kilted-ros-core-noble` - linux; amd64

```console
$ docker pull ros@sha256:c1be38a4c16c2b49558ef17aa3e61b8202b857669f69bc1003b90c8365cf76fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.7 MB (158667762 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:269a2f5da5e7ac485844681358e885bb3bb1d2ba480e2d7335474741e492af19`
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

### `ros:kilted-ros-core-noble` - unknown; unknown

```console
$ docker pull ros@sha256:0aa36cce0944af9bc53c992a516e955326203674e053a54b45fed4fe80ceb012
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.7 MB (18741560 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8324de8560b74f51615630704afabfab23927749e575c922af197095b3228340`

```dockerfile
```

-	Layers:
	-	`sha256:74a5841781349a430ba494953b69f5662571df2a67ed7a39f27ab7253360a1b2`  
		Last Modified: Wed, 16 Dec 2026 02:56:19 GMT  
		Size: 18.7 MB (18726939 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:35f2b0896cc523c5cc15292640ed229a7bde5a10bfd444bccbc2cafe675dbe55`  
		Last Modified: Wed, 16 Dec 2026 02:56:18 GMT  
		Size: 14.6 KB (14621 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:kilted-ros-core-noble` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:ab31d57a4dc5f92b423be89bcab0023253890b412682fcc779a00c3a223b8930
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **152.7 MB (152657127 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68b35f20c13da2b07e8c822b020307df08587ae813858fcbde6d645935684021`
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

### `ros:kilted-ros-core-noble` - unknown; unknown

```console
$ docker pull ros@sha256:1734c8dfe6d8e7203d7a122970c091c75d6178ef06ddf858e565809b05e4e39b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.7 MB (18715696 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6ec32c44e64d4ff5b5c3fa3da28077d6e347d8d6b4691d874e5f8f4d63257a74`

```dockerfile
```

-	Layers:
	-	`sha256:f88281671d3cbc233dee6e5c834e70293bb16e7a3ed5a0c9a09254bcd96d8962`  
		Last Modified: Wed, 16 Dec 2026 03:06:32 GMT  
		Size: 18.7 MB (18700950 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d788c8bcf8d4645fca485bb40dc6f71d42288df5f73d04b7116a7383f9dd4b4e`  
		Last Modified: Wed, 16 Dec 2026 03:06:31 GMT  
		Size: 14.7 KB (14746 bytes)  
		MIME: application/vnd.in-toto+json
