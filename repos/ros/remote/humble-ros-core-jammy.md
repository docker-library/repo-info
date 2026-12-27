## `ros:humble-ros-core-jammy`

```console
$ docker pull ros@sha256:355ffb40f8b55177c8c2018171ff5d5ad07b3b6e6390888739d7c3acf0746f31
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ros:humble-ros-core-jammy` - linux; amd64

```console
$ docker pull ros@sha256:574c711a65610cad0a3f6d4b224cbc18f3f6c157e7de026d6ce1633cb34287e4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.0 MB (148019164 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f131daf07c69c1094de312318eb436cd3be3d9987e2d3f754370a2addd634530`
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
# Sat, 26 Dec 2026 22:41:30 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:41:58 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:42:03 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.jammy_all.deb     && echo "110b9a462d55252decb8b7c816f61c2ba0d9890ce5fb93ac504e97cae5860d76 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:53 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:43:53 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:43:53 GMT
ENV ROS_DISTRO=humble
# Sat, 26 Dec 2026 22:43:53 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-ros-core=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:43:53 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:43:53 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:43:53 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06140c8050d35f1cd00b1c044dd99ce4a5bbd61d4f5e1f6e609c583d6676eef6`  
		Last Modified: Sat, 26 Dec 2026 22:44:26 GMT  
		Size: 1.2 MB (1212167 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:624b265b77ad186258f8478a24e5ca0b57d44ff093dc97a62b147ea4afaca983`  
		Last Modified: Sat, 26 Dec 2026 22:44:26 GMT  
		Size: 5.9 MB (5937414 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:961903fce16f4473cfa44f3be44fb015744abe8127cfb5be86bfb492fa30b162`  
		Last Modified: Sat, 26 Dec 2026 22:44:26 GMT  
		Size: 98.1 KB (98137 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24c34d03cf69bac9fd64f1e654b1fd4918d31e93835bfc1364a902c3b92cc319`  
		Last Modified: Sat, 26 Dec 2026 22:44:29 GMT  
		Size: 110.9 MB (110894042 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8b6257e3f3f366c80c03cbe9ea3259896856b6792b0e7dae5c71238396f47c0`  
		Last Modified: Sat, 26 Dec 2026 22:44:27 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:humble-ros-core-jammy` - unknown; unknown

```console
$ docker pull ros@sha256:9e40ee38690a875cb54027edcff0ad75e999e0c5bb6d8e8446dc92ff9b9566a4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.0 MB (18037534 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8b76eb5386d79aec8068bbb7292f25dd7fcbb2cf0351d1f25e8935fbba7ab725`

```dockerfile
```

-	Layers:
	-	`sha256:77687c396b59898aea66b4b72e4426d4c1a740cf91a49187ccfcafd5ee81a481`  
		Last Modified: Sat, 26 Dec 2026 22:44:27 GMT  
		Size: 18.0 MB (18022908 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5a50d0000ccb0d2ff2cbb4b6eed630bf84ead45b265c4c00be0c16ec8e5274a2`  
		Last Modified: Sat, 26 Dec 2026 22:44:26 GMT  
		Size: 14.6 KB (14626 bytes)  
		MIME: application/vnd.in-toto+json

### `ros:humble-ros-core-jammy` - linux; arm64 variant v8

```console
$ docker pull ros@sha256:336866183aed7122f1d9108f48dead780fac17ae676c28f47c38922057c1e0bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.7 MB (142661091 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc371a130243f5ec5c5770fa55f94115cf38e11a1ad81339636e168a47435ecb`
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
# Sat, 26 Dec 2026 22:42:10 GMT
RUN echo 'Etc/UTC' > /etc/timezone &&     ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime &&     apt-get update &&     apt-get install -q -y --no-install-recommends tzdata &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:42:38 GMT
RUN apt-get update && apt-get install -q -y --no-install-recommends     ca-certificates     curl     dirmngr     gnupg2     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:42:43 GMT
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.3.0/ros2-apt-source_1.3.0.jammy_all.deb     && echo "110b9a462d55252decb8b7c816f61c2ba0d9890ce5fb93ac504e97cae5860d76 */tmp/ros2-apt-source.deb" | sha256sum --strict --check     && apt-get update     && apt-get install /tmp/ros2-apt-source.deb     && rm -f /tmp/ros2-apt-source.deb     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:44:20 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 22:44:20 GMT
ENV LC_ALL=C.UTF-8
# Sat, 26 Dec 2026 22:44:20 GMT
ENV ROS_DISTRO=humble
# Sat, 26 Dec 2026 22:44:20 GMT
RUN apt-get update && apt-get install -y --no-install-recommends     ros-humble-ros-core=0.10.0-1*     && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:44:21 GMT
COPY ./ros_entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 22:44:21 GMT
ENTRYPOINT ["/ros_entrypoint.sh"]
# Sat, 26 Dec 2026 22:44:21 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa44ecf9dc3d8344bcc375d8b67d003290c6a1c122d0b88f92213a4d6729824d`  
		Last Modified: Sat, 26 Dec 2026 22:44:58 GMT  
		Size: 1.2 MB (1212258 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b9a9bc758ee4275f60ad8c87b0d5f1ca45facbe98040fecafbfddafc124683a`  
		Last Modified: Sat, 26 Dec 2026 22:44:58 GMT  
		Size: 5.9 MB (5898845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b9b91c6a7a57926593a07212033743db2c6412c370946052a8b4b903e1f0f81`  
		Last Modified: Sat, 26 Dec 2026 22:44:58 GMT  
		Size: 98.2 KB (98166 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5d9e59951344edf73b42e917065a2a2689a26e7614942801a303a53bc8c6c10`  
		Last Modified: Sat, 26 Dec 2026 22:45:00 GMT  
		Size: 107.6 MB (107641260 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd457cde8b4b94fc6cb5d9d4296ac52e05eb4900a51dbe40dad4111c41a18e7e`  
		Last Modified: Sat, 26 Dec 2026 22:44:59 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ros:humble-ros-core-jammy` - unknown; unknown

```console
$ docker pull ros@sha256:b3138cb1e82ab8329cc3c33deaa0e5fc539ec5035d4e43c05eb484f2c7228895
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.0 MB (18022546 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf04b40b8a15c3b63fd09e1f1812bdc919c72e160180c9f993a35eecaff8acfb`

```dockerfile
```

-	Layers:
	-	`sha256:39e846954a7e55831307ed45b3dbc3b5c29e61d4997cc2933722b97da4c0af55`  
		Last Modified: Sat, 26 Dec 2026 22:44:59 GMT  
		Size: 18.0 MB (18007795 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:665234d4c012dd42828868fd5fbc99f2ef54f6dc4b46bcadd6cfb2ccafffafb4`  
		Last Modified: Sat, 26 Dec 2026 22:44:58 GMT  
		Size: 14.8 KB (14751 bytes)  
		MIME: application/vnd.in-toto+json
