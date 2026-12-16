## `neurodebian:noble`

```console
$ docker pull neurodebian@sha256:86e546ef57513b232687ba7446f24f3bd8ce0b11fb3d296eef278547cf790b97
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neurodebian:noble` - linux; amd64

```console
$ docker pull neurodebian@sha256:6c615e709ae3b1661e2879333b3ecae261ac034c5194eacf5de39bb0077e2c59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.5 MB (33471783 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b80d5f38cb42612466e6111ab4c671d1a9e4cf19212cd5ebe1dfcf525e51f0a5`
-	Default Command: `["\/bin\/bash"]`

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
# Wed, 16 Dec 2026 02:45:58 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:45:59 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 02:45:59 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian noble main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel noble main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 16 Dec 2026 02:46:03 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9dcac1c7be8d90cb9d80032a1ef23f4fc6cdbbf8fa197c2eb315adc5d059bead`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 3.6 MB (3568250 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1cc818093a6c129ab5de407bb6a90d1a6a4a17dc11510fc5876f6dd47741711f`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 2.6 KB (2637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:219758dfb6a15218761510b103245ed7dc72dc02e50108f53615006fbc5d14d6`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 272.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46a9685ad1ae889d1d1a8c2d251f6d0183c03989975cf19dd53ff2e2ed59f7ce`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 104.8 KB (104799 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:noble` - unknown; unknown

```console
$ docker pull neurodebian@sha256:a0d386f062e8e75096a8ce9760a78e01f03bb2f744046270585206ef1a78121c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2157975 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8216de0c99c3f63bb5377048988bb704e898b7f9e3941738440344d35ea0866`

```dockerfile
```

-	Layers:
	-	`sha256:f42924f149cda48bed272c4f8ce3b179513aeea59dff6e2149f2cfcded071d1f`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 2.1 MB (2144043 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:703899dd8c0db478c3636cfcf16664820814474f30487eb8b97bd05cb5c08d37`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 13.9 KB (13932 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:noble` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:29a2bb7533f6aa3ba72898c572f4c3121ad4f49ac31b9372e38dcaf7bfbbc0d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.6 MB (32642964 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b40f85033f2e5ae5e62c5bf9cc8e36add67f6396cc5a6edb47600a60cf104870`
-	Default Command: `["\/bin\/bash"]`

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
# Wed, 16 Dec 2026 02:47:17 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:47:18 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 02:47:18 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian noble main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel noble main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 16 Dec 2026 02:47:23 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9868ecf4b941fbd29fad0a6ea079703201717f68a50cf07cf4c82dbddf16a322`  
		Last Modified: Wed, 16 Dec 2026 02:47:29 GMT  
		Size: 3.6 MB (3566496 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca3f3acaa1206ce616def9924cc1c62e054faf150ff7a2be945d99b2292aad5c`  
		Last Modified: Wed, 16 Dec 2026 02:47:29 GMT  
		Size: 2.6 KB (2636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6c4dc1002d2426e46b2a8487bb7d218086510824f9d75cce0d382dc49b3abe`  
		Last Modified: Wed, 16 Dec 2026 02:47:29 GMT  
		Size: 274.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7a3723f43dafa89b2da68e64d51f843d4c73d68ecaa39faf63a39166ccac4f2`  
		Last Modified: Wed, 16 Dec 2026 02:47:29 GMT  
		Size: 105.8 KB (105842 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:noble` - unknown; unknown

```console
$ docker pull neurodebian@sha256:0e57611d0b464392e4a22c7e5c856a030eafa3660172c1f441da728d375c2f18
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2159146 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:229d31108ee187a83fb91e63a020cac694f77f04560ea1bc3c9fb9c4d3f08da9`

```dockerfile
```

-	Layers:
	-	`sha256:af5370c10341f305c479642a93dc1e4fbe2e2d296a2b6041fd727ac19c36d3ac`  
		Last Modified: Wed, 16 Dec 2026 02:47:29 GMT  
		Size: 2.1 MB (2145088 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9cd300edd7039169226b9a7e2b47c94fbfb9dc0d4f02fe4746de79beb5995612`  
		Last Modified: Wed, 16 Dec 2026 02:47:29 GMT  
		Size: 14.1 KB (14058 bytes)  
		MIME: application/vnd.in-toto+json
