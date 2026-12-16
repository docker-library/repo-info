## `sapmachine:21-jdk-ubuntu-jammy`

```console
$ docker pull sapmachine@sha256:de704eed3e9c2963128e215fa707f90d49e582a870bb9994f4e04621f572b55a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:21-jdk-ubuntu-jammy` - linux; amd64

```console
$ docker pull sapmachine@sha256:a90b76be423508390df06d179d0c8132a568b4b12aa59afc6f70be1764f8b8eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **250.0 MB (249962531 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7bc4589395397802a3f6c0f2cbf074f2cecb87de576a44b29f030f90a8e2fb8f`
-	Default Command: `["jshell"]`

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
# Wed, 16 Dec 2026 03:01:50 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jdk=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:01:50 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 16 Dec 2026 03:01:50 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d26447fceead420d3c6cb2b432bc37657b10f557e1a4f751343ff662ab7fef3e`  
		Last Modified: Wed, 16 Dec 2026 03:02:40 GMT  
		Size: 220.1 MB (220085323 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jdk-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:03883b84f08bdcdbe69ec2ef9c1d5fe6ec4eac6519df06b5ed5e809efc609e52
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2660270 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:28a78dc0e698e81f02ccd8d43bd23e44f4433befdf3f23fc16b367866abd3195`

```dockerfile
```

-	Layers:
	-	`sha256:f7679924814b7fcc25dd02c817ac12f477bdcb90d625a3804065274bc89a1b2f`  
		Last Modified: Wed, 16 Dec 2026 03:02:35 GMT  
		Size: 2.6 MB (2649419 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:120e0901bfa56630d830b90ad7541661ac4944274540f22997edc43ba7719a32`  
		Last Modified: Wed, 16 Dec 2026 03:02:35 GMT  
		Size: 10.9 KB (10851 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jdk-ubuntu-jammy` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:ac015e2df0bfad3f98dfc15549d3c37d57dd55643c640afed713b852a8b09325
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **246.1 MB (246065094 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c35b9984bbe9f20f0fe332343e12e16bae2db460f7dee694c6394671a6176d6c`
-	Default Command: `["jshell"]`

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
# Wed, 16 Dec 2026 04:44:50 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jdk=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:44:50 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 16 Dec 2026 04:44:50 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12311813b1df72399cfb84106fd3af745af2c52736761e11db3f791567b07fb5`  
		Last Modified: Wed, 16 Dec 2026 04:45:42 GMT  
		Size: 218.3 MB (218254727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jdk-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:21a9b842fae33dd6759b204979f9e1bc5f7902b765814fc348973c3107ec1056
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2660152 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86cbbd9c114eb4bb8f65491c2332016984e7578590d307f7eecdbefa22399439`

```dockerfile
```

-	Layers:
	-	`sha256:328ceda04b15b07adfd615e3185d3c0a34fd0112ce9b97586ad2dc97c12596fb`  
		Last Modified: Wed, 16 Dec 2026 04:45:38 GMT  
		Size: 2.6 MB (2649149 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:237062c5ea5ba6244299625324edd5dabb82cc510a74a7dd0034d4e573dfe621`  
		Last Modified: Wed, 16 Dec 2026 04:45:38 GMT  
		Size: 11.0 KB (11003 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jdk-ubuntu-jammy` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:8359ef6db225655d1f8f91031e9f2964b73750222cc798b1caeda7af0b59b7e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **254.9 MB (254924747 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d9da7f7e764f2936947b69aed5fade7e7a771c19008f182be4cccf4e8fb3ea2`
-	Default Command: `["jshell"]`

```dockerfile
# Tue, 17 Nov 2026 09:20:22 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:20:22 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:20:22 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:25 GMT
ADD file:864e29ad8b1d92dce321e0401fe4ef4bbac836267e9967e73cb6394dc831cccb in / 
# Tue, 17 Nov 2026 09:20:26 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 05:21:04 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jdk=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 05:21:04 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Fri, 20 Nov 2026 05:21:04 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:a7ab357fd9dc2ccd4042230501ebce1346ff82314b13a35f8a4382786359aba5`  
		Last Modified: Tue, 17 Nov 2026 10:29:26 GMT  
		Size: 35.0 MB (35021662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea8bb7a5f736bb561e2644790c0392a90ea347c51c0c6774b078c00e6b435e4e`  
		Last Modified: Fri, 20 Nov 2026 05:21:51 GMT  
		Size: 219.9 MB (219903085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jdk-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:1ef47e154bf433847069d16d6b631f6b422cc1a310e16cea3ac4c1563e1e06b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2642689 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ef3becc76ab3082fb52464c9b03906a4269bd8fbfcc5ae6160d4bbb924ebbd9`

```dockerfile
```

-	Layers:
	-	`sha256:d2ae23f84ffb8fa3023d725c5caba65d1e067d862beb178b5dd6e733f724a02d`  
		Last Modified: Fri, 20 Nov 2026 05:21:46 GMT  
		Size: 2.6 MB (2631770 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eba4de297b39effdc9fa4a55c41d609cb5a1f205ff70b641d58150bfb15820b6`  
		Last Modified: Fri, 20 Nov 2026 05:21:46 GMT  
		Size: 10.9 KB (10919 bytes)  
		MIME: application/vnd.in-toto+json
