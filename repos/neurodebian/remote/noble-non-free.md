## `neurodebian:noble-non-free`

```console
$ docker pull neurodebian@sha256:8cb3eb337f8861d511b96c60f2f0e7adfd9aa7f03678ed1e3a778f74ed5f22c8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neurodebian:noble-non-free` - linux; amd64

```console
$ docker pull neurodebian@sha256:93b315c25ca2590fed187d560b13d990c319701b52121c304f4cf486d502c765
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.5 MB (33468301 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:26856dfd53ece87593337c6b2260fd1df40f28bca42bf40263ac7e0d6e0ead37`
-	Default Command: `["\/bin\/bash"]`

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
# Wed, 02 Dec 2026 05:17:33 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:17:34 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 05:17:34 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian noble main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel noble main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 02 Dec 2026 05:17:37 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:17:37 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list; grep -q 'deb .* multiverse$' $srcs || sed -i -e 's,universe *$,universe multiverse,g' $srcs # buildkit
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb193959050afa76fe74c5ccb02c8c590d1727f12f9f59d6f100dc6ebd613ee4`  
		Last Modified: Wed, 02 Dec 2026 05:17:44 GMT  
		Size: 3.6 MB (3566130 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:936d80531bd4a99329496ece8a3ee7081a3f0e85322edaa57e6e85fdca89c0d6`  
		Last Modified: Wed, 02 Dec 2026 05:17:43 GMT  
		Size: 2.6 KB (2638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f962a37267728a9b676df9d74cf3173a5ec583a5a360a32671d8529c96286892`  
		Last Modified: Wed, 02 Dec 2026 05:17:43 GMT  
		Size: 273.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b2a7444109dfdf0d7dfc41917f345628df6b89efbcb23edbfa520751998b2da`  
		Last Modified: Wed, 02 Dec 2026 05:17:44 GMT  
		Size: 105.0 KB (105009 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0b8d1e5ed16a92acfb8119c9472189f1f9c6f7456dfa44eb4792b1c2ddf00fa`  
		Last Modified: Wed, 02 Dec 2026 05:17:44 GMT  
		Size: 430.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:noble-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:14697233dc7c243954caea7594d1ed3dff43e40d8bd93c48dbd77dc283f8b277
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2137776 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:396b86fb617844c697c982bc9a12b56ff9b2a9f6946d4aa7bcf3b06e32c0564e`

```dockerfile
```

-	Layers:
	-	`sha256:a5c70f66e156f9845e9db233315ef8ba60f7dbe301c74c3d4b8f1a2c42e93f45`  
		Last Modified: Wed, 02 Dec 2026 05:17:44 GMT  
		Size: 2.1 MB (2121613 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:53877d47681511ba2f48d866652b07623c91901de7a15ae0d386fe0fc207c129`  
		Last Modified: Wed, 02 Dec 2026 05:17:44 GMT  
		Size: 16.2 KB (16163 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:noble-non-free` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:640045e914d05a157b98821495e50a9fa696fe8d92dc50befe225ff46d1ead3e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.6 MB (32637325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1faf469fccf3b9c1cb734d64483219fcc0e983698c204e36b468b3bdadc13752`
-	Default Command: `["\/bin\/bash"]`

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
# Wed, 02 Dec 2026 05:17:23 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:17:23 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 05:17:24 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian noble main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel noble main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 02 Dec 2026 05:17:28 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:17:28 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list; grep -q 'deb .* multiverse$' $srcs || sed -i -e 's,universe *$,universe multiverse,g' $srcs # buildkit
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c31ca15a27ef33f0ac59840a63311a03f14cf0a66f935d069bf351c2f9e84e33`  
		Last Modified: Wed, 02 Dec 2026 05:17:34 GMT  
		Size: 3.6 MB (3563696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3390b8382ce2664d819fa73bc54bf8e13f6f548d73334896d56ecbb212a3b5fe`  
		Last Modified: Wed, 02 Dec 2026 05:17:34 GMT  
		Size: 2.6 KB (2638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84af9141010df27e8fdc2dcf9ae1aac854ba92c7db2dbd926db0481ba201361e`  
		Last Modified: Wed, 02 Dec 2026 05:17:34 GMT  
		Size: 274.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148af32b0c747e34ffb469597b9042c1be1e8175406cfad5e718f6344551479b`  
		Last Modified: Wed, 02 Dec 2026 05:17:34 GMT  
		Size: 105.9 KB (105909 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64a4e97ddd420bf0e7b595d6e0208207e39a935825db867f8c973f62295679d3`  
		Last Modified: Wed, 02 Dec 2026 05:17:35 GMT  
		Size: 429.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:noble-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:83b2c1fa7359b7d63f047bfcd1171f03bdd7c77ed6b293bf52145f146038353f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2138961 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dde7bb08dbfe6bc96abd5b72d99a194013f3adcdcd127ce342055fa97d325f60`

```dockerfile
```

-	Layers:
	-	`sha256:ee51eebb20a68849e2d4e66231d05b2d59d715e914105fddbaadc343e0010cfb`  
		Last Modified: Wed, 02 Dec 2026 05:17:34 GMT  
		Size: 2.1 MB (2122658 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:48ed55d6b8bc409a8507ef296d218b3571c11f73dcee6aef496e6e26426782a0`  
		Last Modified: Wed, 02 Dec 2026 05:17:34 GMT  
		Size: 16.3 KB (16303 bytes)  
		MIME: application/vnd.in-toto+json
