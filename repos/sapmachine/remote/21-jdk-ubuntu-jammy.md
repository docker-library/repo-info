## `sapmachine:21-jdk-ubuntu-jammy`

```console
$ docker pull sapmachine@sha256:57aa879807be172165fd8470a99ceb983bc2598e3846e1711d7db71e71936f90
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
$ docker pull sapmachine@sha256:415aab513ae038205c742bcf69aa4efa6270047edad3ee250e00d5cc3578faf3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **254.7 MB (254744443 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5f000867e6c875a8a458dd9e6d97160c9e9001591677413afc716a7f9c941ca`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:39 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:39 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:39 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:43 GMT
ADD file:87562c41e387d4c355f17dfe8b0ac1ddb9b377157df8e07aec931860a6295db8 in / 
# Mon, 14 Dec 2026 20:15:43 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 06:58:19 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jdk=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:58:19 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 16 Dec 2026 06:58:19 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:d77e526f27167d6b060b29323c6428cc8d64c206d5b9b1c9b84be8492cc8c3f8`  
		Last Modified: Mon, 14 Dec 2026 21:35:52 GMT  
		Size: 34.8 MB (34830993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfb87d2ef60fde4496af6add47ec2c85e0fe1b2f0e5ad3d7ff84544b3d4238c2`  
		Last Modified: Wed, 16 Dec 2026 06:59:40 GMT  
		Size: 219.9 MB (219913450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jdk-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:054ecf145dfd2e9b186898fa721903813ff164ffe2c3a33981a5c4aba5199d19
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2657532 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:429318aebc689adaec1600c6990f9dd507b6c32a6a74bccb0ee0a64a29def25d`

```dockerfile
```

-	Layers:
	-	`sha256:5371b1502cfc85e1b701157345d867ac0c19f21e455b76ac932aaf340ebaf648`  
		Last Modified: Wed, 16 Dec 2026 06:59:35 GMT  
		Size: 2.6 MB (2646615 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:430cf72e292608694f4e8cd76c211fea043518c48a4bf0a1456975d90023f3e0`  
		Last Modified: Wed, 16 Dec 2026 06:59:35 GMT  
		Size: 10.9 KB (10917 bytes)  
		MIME: application/vnd.in-toto+json
