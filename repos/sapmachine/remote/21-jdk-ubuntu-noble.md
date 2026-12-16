## `sapmachine:21-jdk-ubuntu-noble`

```console
$ docker pull sapmachine@sha256:3f18677a448395a0b34dd923380c0580c8431000e2ee88d550e184dc9d3d2662
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:21-jdk-ubuntu-noble` - linux; amd64

```console
$ docker pull sapmachine@sha256:6e527cbc0f1f93353ea567de95f51200ecfc4aa79d0d8fe798359f513c7701fa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **250.3 MB (250279221 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2dc32b3c47c169268b595ca4d915c7b15b9467f1c1b97167d8fb1c3e6707550d`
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
# Wed, 16 Dec 2026 03:01:04 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jdk=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:01:04 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 16 Dec 2026 03:01:04 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ebf7f9d5c57fe17f09dd9ef4f1269cffdc348439a1b06b9ac0944bb2c864c4b`  
		Last Modified: Wed, 16 Dec 2026 03:01:53 GMT  
		Size: 220.5 MB (220483396 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jdk-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:1eb0b37bb191bbafdda307ab96bde51a2ad6698847c27c8ae964a2812b46309f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2635443 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc8f004d5c7f823bcdc8e8d5c0cd6317e2717bb9cb18aefd18e275a8bc34fdd9`

```dockerfile
```

-	Layers:
	-	`sha256:3eddb36a893759314b76ee418dc20f789ff015f3f058f7458667b88718465fcf`  
		Last Modified: Wed, 16 Dec 2026 03:01:48 GMT  
		Size: 2.6 MB (2622065 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4302675205d56913e589329aa2e91d16c22d42214656bbab8ab491bff7493067`  
		Last Modified: Wed, 16 Dec 2026 03:01:48 GMT  
		Size: 13.4 KB (13378 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jdk-ubuntu-noble` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:4234c1c63f95c31a7ceeeb02ad56476b53f9cb455036b8b38cbcfdfb80cec62a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **247.7 MB (247661269 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cbd4cbe58d64db203335f55d2a29acf1bd2a5f40b2016be365bb658e90583c84`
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
# Wed, 16 Dec 2026 03:14:30 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jdk=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:14:30 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 16 Dec 2026 03:14:30 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2fe2b1bc79932d5f86822a26f5918dd201e8c746d8c2099315ec0caec1a0ecc5`  
		Last Modified: Wed, 16 Dec 2026 03:15:24 GMT  
		Size: 218.7 MB (218693553 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jdk-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:5f1348c022a5c2312917bcd0577311ddfcb2cfdcb51ef0d41787ac15dc16fde0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2636302 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:714fc9586c9398ee8706cbc17e717f917a1788bae96f86d404134de827fe1c04`

```dockerfile
```

-	Layers:
	-	`sha256:8311a02a3978d752e4a3ca44883b915bb67be5fa19c7e1714e6b2bfff6dafdfd`  
		Last Modified: Wed, 16 Dec 2026 03:15:20 GMT  
		Size: 2.6 MB (2622677 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:29699cfa145709e98588b2041fb95957a564f90cd0ac2af8f24ed84819ec299a`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 13.6 KB (13625 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jdk-ubuntu-noble` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:d00682b9ecbd9ae9d6dfb14331dd3d4f7fccf5f5eebaf3b024c5c31f96cfd295
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **257.5 MB (257474966 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3457c3673945a9f401fe4ec14e6ad027d8cdee70c7f700610a4b507d2cce0e6e`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 10:51:47 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:51:47 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:51:47 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:51:50 GMT
ADD file:919222065eeb9f17fc6f294aa5c8def031d5da8933592cf8349e405ab619f174 in / 
# Mon, 23 Nov 2026 10:51:51 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 06:34:32 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jdk=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:34:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 02 Dec 2026 06:34:32 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2689c5fe79526cfe24d9054cf3e7d8417c31b383d29403a31c6e92a97501912`  
		Last Modified: Wed, 02 Dec 2026 06:35:20 GMT  
		Size: 223.1 MB (223065181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jdk-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:93c4558b68839a40fe09d0c6f91915733b085a6b6e62c3173e49d2b6a4353403
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2620300 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a3c2af7d59a513950ae048e79c654a2f01aae0b3b5d04da18263ab3cb0eee55`

```dockerfile
```

-	Layers:
	-	`sha256:f30d928a4db5f2e4c799d627420f345fd09cdc2755bc15f8a57a0f6dd052590d`  
		Last Modified: Wed, 02 Dec 2026 06:35:15 GMT  
		Size: 2.6 MB (2606805 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:96d1e8044333c7fe0a551ac918027735f2f31c09b30e280b900d010e7abc4c8a`  
		Last Modified: Wed, 02 Dec 2026 06:35:15 GMT  
		Size: 13.5 KB (13495 bytes)  
		MIME: application/vnd.in-toto+json
