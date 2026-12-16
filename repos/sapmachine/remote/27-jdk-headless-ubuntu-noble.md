## `sapmachine:27-jdk-headless-ubuntu-noble`

```console
$ docker pull sapmachine@sha256:380941efd00efb114ae4ba765d495f7e715b4be9ce3415dc72e20a29c5708c55
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:27-jdk-headless-ubuntu-noble` - linux; amd64

```console
$ docker pull sapmachine@sha256:1f6c965d2ae8c1b4a7672452560732a63a452f20f1c5ba04a35b7d133c229575
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **168.0 MB (167997546 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3b0f8dbc0af208e2d24922cb503f4876095b6478ea6e0bf22676dce79547c3da`
-	Default Command: `["jshell"]`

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
# Wed, 16 Dec 2026 02:58:17 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:58:17 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 02:58:17 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fa5d4176487d47dad66eae4693a13f90b89e8c87a22ddcb17fdcd322b6bd4ea`  
		Last Modified: Wed, 16 Dec 2026 02:59:03 GMT  
		Size: 138.2 MB (138201721 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jdk-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:198ceb092edfc3d14f32bc7195673ceea6e0cb5a02b460249e536e89a77c5b44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2326015 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40e1831062cf546ff3a8d4cc651e0855d73ed446af85e86310f094b65b4249f0`

```dockerfile
```

-	Layers:
	-	`sha256:22e30cb4f2a7ebe1412a6196c192faabc9aec1415df69cef1eb8ddea7fce4dc6`  
		Last Modified: Wed, 16 Dec 2026 02:59:00 GMT  
		Size: 2.3 MB (2313700 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:00237998f9a2e81c0d53bf70c0d7bac3806a7a0f9695510a0714733df7dc4476`  
		Last Modified: Wed, 16 Dec 2026 02:59:00 GMT  
		Size: 12.3 KB (12315 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jdk-headless-ubuntu-noble` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:607534017662c76958579dec521d33490570bb54be157ae033f9dc706d068867
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.2 MB (166238354 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a53c43e10595c72a3d17a836385336012371c4dfdf999163ce30aedbc0b231d6`
-	Default Command: `["jshell"]`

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
# Wed, 16 Dec 2026 03:10:07 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:10:07 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 03:10:07 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7a38937ba10be5a32426862d1c629d617e104f671fd46b23817d3b376071161`  
		Last Modified: Wed, 16 Dec 2026 03:11:07 GMT  
		Size: 137.3 MB (137270638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jdk-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:17777c5c06053ddeb1ab711553443e067dab0ba7bfb217e9718f7ab72e016937
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2326767 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f13db6a36f77b3a3e130741de7d874bc5e251dc4c511f6ad9552e63c86fc0fb3`

```dockerfile
```

-	Layers:
	-	`sha256:220f99f682b6ba00eebc646646880135b0451fdc9be95a24f5d20ebf4c9c6797`  
		Last Modified: Wed, 16 Dec 2026 03:11:04 GMT  
		Size: 2.3 MB (2314252 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:00b9d72bc99b3fca2f27eba56ec8d47f527f9f23c57c6b1078026968ff2119f6`  
		Last Modified: Wed, 16 Dec 2026 03:11:04 GMT  
		Size: 12.5 KB (12515 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jdk-headless-ubuntu-noble` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:0b67054c247b5c64545953e8df175e6377684c1bf489d97ad7c233273b6de75c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **171.6 MB (171639226 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af72bc2d2f862518f247721528c605e9068f33ea8b3887060b1169d39985444b`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:58 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:58 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:58 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:30:02 GMT
ADD file:1a076e2544e1837892fbd5041fd01422247d88e9d21fdc317453fa0aa494c7b4 in / 
# Mon, 14 Dec 2026 21:30:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 06:36:47 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:36:47 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 06:36:47 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f01c9bd035655adf2bcce9ec10c684d39bea17ad6ad03f18a86d3e8fc5ce4517`  
		Last Modified: Wed, 16 Dec 2026 06:37:54 GMT  
		Size: 137.2 MB (137228453 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jdk-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:57f2ef5329381efa15e2ba2de968076bfed2b35ba02d9a037283a86e5b15b574
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2324504 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8cdc58f7b644717de61591f258f692c767ee287271ce7782425354a2161717e8`

```dockerfile
```

-	Layers:
	-	`sha256:fd10c1e8ff9e58030f5b94d81ca0a224dae415d8e49f6bb9afc3e17267c34efe`  
		Last Modified: Wed, 16 Dec 2026 06:37:51 GMT  
		Size: 2.3 MB (2312097 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:19fc294a56c04501f745640d95d06e0dbab11140fac521db504a35d5beb5273c`  
		Last Modified: Wed, 16 Dec 2026 06:37:50 GMT  
		Size: 12.4 KB (12407 bytes)  
		MIME: application/vnd.in-toto+json
