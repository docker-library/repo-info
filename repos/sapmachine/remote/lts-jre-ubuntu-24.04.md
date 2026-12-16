## `sapmachine:lts-jre-ubuntu-24.04`

```console
$ docker pull sapmachine@sha256:1b79fe59ca3ba9bdcdb56967b17b3e593742312378cc0d84c045a0f4e08b5fdd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:lts-jre-ubuntu-24.04` - linux; amd64

```console
$ docker pull sapmachine@sha256:4163a47f41c4e5be27f5ab1cd5284ea9fad4c905078f09d38f35dccd183458e4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **90.8 MB (90796759 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4677b8c0cd863a0140c15ee1985f7393aef5d28b70c24658ebd7850630d28bee`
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
# Wed, 16 Dec 2026 02:59:30 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jre=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:59:30 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 02:59:30 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:095fad1701433b9b80f984fe1c4881907cea3c28da3114f62e22db62d47f5dd2`  
		Last Modified: Wed, 16 Dec 2026 03:00:14 GMT  
		Size: 61.0 MB (61000934 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jre-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:0c5bc00787f777c0bfa2cefbc1a202db697b92aee0370fa563782853c032411b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2553228 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8031177fa231796eb264fe39f341d7dd92f23fd267dd95a7d8ad73b5db248a2`

```dockerfile
```

-	Layers:
	-	`sha256:6a63fc6fc54a108715993f131ca6351b1af618f394c7e585bbfd13140798cb1c`  
		Last Modified: Wed, 16 Dec 2026 03:00:11 GMT  
		Size: 2.5 MB (2541446 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fa5256d8ffc8b950713ba29ee0898e6886039870ccb0d41d7476bbcee7ee181c`  
		Last Modified: Wed, 16 Dec 2026 03:00:10 GMT  
		Size: 11.8 KB (11782 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jre-ubuntu-24.04` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:f3d29a07cfa0dc8843cdcc40ff15bcb2421fc4282f38831ff53e446ddf473f31
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **88.9 MB (88916381 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:896a0d1dca92f3f6a2627f007b5b35d96c29970514f99eecffff8a50a7adbe73`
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
# Wed, 16 Dec 2026 03:12:02 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jre=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:12:02 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 03:12:02 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97d1f5964fa976364a3edf2a215e5dde19f0a54bd6278af5a3fb32bbdc6d089f`  
		Last Modified: Wed, 16 Dec 2026 03:12:42 GMT  
		Size: 59.9 MB (59948665 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jre-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:5d09d0e4e8bae5bb4ed0d16cce5c82118fbbf44e4530bd6d71e13b2c0cc48796
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2553966 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6bd8a80db314483e46830bd207de0e1a3b28a9498f8e4abd598eb23cc2a9486f`

```dockerfile
```

-	Layers:
	-	`sha256:854c4fdaaf4c7bfb3e207d42e2ae4507d4853eba694ffe5e64add7ff58246eb6`  
		Last Modified: Wed, 16 Dec 2026 03:12:41 GMT  
		Size: 2.5 MB (2541995 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b09d7f644a3dc4d8c02b71080110aff1d8edcf83bbcaeca21bc3c1fc01ff01ed`  
		Last Modified: Wed, 16 Dec 2026 03:12:41 GMT  
		Size: 12.0 KB (11971 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jre-ubuntu-24.04` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:14c6bb84d2929973a40e4b61973288467021646e24c55da1a73e7ba75749f7e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **93.8 MB (93763843 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50f9750f90b0547fd5ba43248257f934eae8f4ad418b398f63781af52c61cf4f`
-	Default Command: `["bash"]`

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
# Wed, 16 Dec 2026 06:44:43 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jre=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:44:43 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 06:44:43 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05f8b9274cedb88baa655a45c61993f97393ce9b59544f19ddd6b15ff8959038`  
		Last Modified: Wed, 16 Dec 2026 06:45:48 GMT  
		Size: 59.4 MB (59353070 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jre-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:ed7e788c2a30cc148251c3899b618c6cfed03b9b504765396a80f54b638ce732
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2551787 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ffe2517396f8f12b32646aea21341610a1115c1f561f10219c767cab644df2d`

```dockerfile
```

-	Layers:
	-	`sha256:137c8fc3801e78d9a365ccf7d1fe85e2442645bd3650aded4497e88db00f832d`  
		Last Modified: Wed, 16 Dec 2026 06:45:47 GMT  
		Size: 2.5 MB (2539918 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e72e9924b8d7b9e4f59e6608d75a9a680536cbbd580bc722ab427db7d811d573`  
		Last Modified: Wed, 16 Dec 2026 06:45:46 GMT  
		Size: 11.9 KB (11869 bytes)  
		MIME: application/vnd.in-toto+json
