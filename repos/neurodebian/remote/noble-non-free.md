## `neurodebian:noble-non-free`

```console
$ docker pull neurodebian@sha256:633cbfda366839fea261fcaa7d3a42288da7b69650e9aa48d02c741265bacced
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neurodebian:noble-non-free` - linux; amd64

```console
$ docker pull neurodebian@sha256:4c4ea98e9fe9dffca23b87509e7fedc93969d4558d878e6b3e3ab9870f340daf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.5 MB (33472269 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b93639963cf81510fe8f4e134c0f2eb6dd6f785ebe2e02056cf58eb7c68a435`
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
# Wed, 16 Dec 2026 02:45:59 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:45:59 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 02:46:00 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian noble main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel noble main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 16 Dec 2026 02:46:03 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:46:04 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list; grep -q 'deb .* multiverse$' $srcs || sed -i -e 's,universe *$,universe multiverse,g' $srcs # buildkit
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45f725dc282bd765fa6604575fb500537e5002a7c02ea8b21af914c8b5c6be0b`  
		Last Modified: Wed, 16 Dec 2026 02:46:10 GMT  
		Size: 3.6 MB (3568305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b7c244c707843b4a245c01dd0aabaab3ce541ac32bbac7a85cdb30f430d9bac`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 2.6 KB (2637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f034c9ef88c9e0ff64d6ba81655344e7053a2c1aabf42ca454fb9fdd0ec1e80f`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 272.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93a8c13cd5b30d91821b064f0a40a3144c55fabff501fed4e764e3ecc30af172`  
		Last Modified: Wed, 16 Dec 2026 02:46:10 GMT  
		Size: 104.8 KB (104798 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25641e64868f602864dc83791a0900f1d0665702bec7a5bd3b6e8c36618c6037`  
		Last Modified: Wed, 16 Dec 2026 02:46:10 GMT  
		Size: 432.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:noble-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:d785b3908f57e26f4c3c5a0e7695174f1fd3daf0c1beb6439e383ee0471118d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2160240 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a0bd6eec8895d0bd5ba49676d23efa8bccdb6a19eafb5f6d241ad99ba78928a3`

```dockerfile
```

-	Layers:
	-	`sha256:9e118870f6b3e2c5c1d914f0626d389855a7e6f591c067c23a2a3bdb63fd7f63`  
		Last Modified: Wed, 16 Dec 2026 02:46:10 GMT  
		Size: 2.1 MB (2144079 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:757573f87a2ff7b8ca6b66136f61e6a33cc7a6de7e6ba212cfbce9509432e9a7`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 16.2 KB (16161 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:noble-non-free` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:dec66a9a4043cd9191f9a1121dcb7c57bffb2a27c3cdb8fb98a22748f6c16c24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.6 MB (32643234 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44500a5c8e1b3c19c8d3a423c7b80064565fe706ae5f4710f4a6220d682a54bf`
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
# Wed, 16 Dec 2026 02:47:19 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:47:20 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 02:47:20 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian noble main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel noble main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 16 Dec 2026 02:47:24 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:47:24 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list; grep -q 'deb .* multiverse$' $srcs || sed -i -e 's,universe *$,universe multiverse,g' $srcs # buildkit
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef2d11275b25b713a44257aaaed42b0ae469c8b1202e5f7c80575b35c5cc4679`  
		Last Modified: Wed, 16 Dec 2026 02:47:30 GMT  
		Size: 3.6 MB (3566412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7c849f01f6f857dbf379a471ddcbf55444b382a28cfe274723b768581589d56`  
		Last Modified: Wed, 16 Dec 2026 02:47:30 GMT  
		Size: 2.6 KB (2638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb898ac954e84bb532aaf2ca454179941b0ec716303ba91143ac02cd3fbe55a0`  
		Last Modified: Wed, 16 Dec 2026 02:47:30 GMT  
		Size: 274.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23e4efb4aab7ae6dadeca960fe6417bc2faa6323470a61311bc5aaf89c160ad8`  
		Last Modified: Wed, 16 Dec 2026 02:47:30 GMT  
		Size: 105.8 KB (105765 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf39a4e89728f9c97602b56671bd29a004842223a616010f4f5ccabfbb54fe17`  
		Last Modified: Wed, 16 Dec 2026 02:47:31 GMT  
		Size: 429.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:noble-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:ce43e34e2c0b22bc1da46fbbc7b23c57365ac8a43d08921119f18920ba32c453
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2161426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c743adb58dbd2aaadad3d58ada1021802dfdeb26c60d9738e61f0476daf37ecc`

```dockerfile
```

-	Layers:
	-	`sha256:3fc172f67d87930982eb0339a60fa468a62d322485499cbb87bdf7fa3340ddcf`  
		Last Modified: Wed, 16 Dec 2026 02:47:30 GMT  
		Size: 2.1 MB (2145124 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01a111ba6aa4c3616454641a3ce2e27cf9900b1e63abc8f29315c69ae1de9e26`  
		Last Modified: Wed, 16 Dec 2026 02:47:30 GMT  
		Size: 16.3 KB (16302 bytes)  
		MIME: application/vnd.in-toto+json
