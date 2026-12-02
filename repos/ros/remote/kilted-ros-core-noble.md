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
