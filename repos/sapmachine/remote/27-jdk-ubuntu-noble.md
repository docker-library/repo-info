## `sapmachine:27-jdk-ubuntu-noble`

```console
$ docker pull sapmachine@sha256:f868967a84cd07654c74d7c1b6c0b2bae29675baa6d57b91d91368ee5b7ed5c1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:27-jdk-ubuntu-noble` - linux; amd64

```console
$ docker pull sapmachine@sha256:c4d9ccd54bb1ffd45411ea8029cf066fb656163b966022933706b776810d22e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **169.5 MB (169493739 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d98ed84409cc4548337db39dfdd276d644552d321ee0c16e9dbb1dc6319d230`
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
# Wed, 16 Dec 2026 02:58:25 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:58:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 02:58:25 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03b7b4a81f0a202761cb73be5d277f59685f8ee14c96c47c77f90837776fad17`  
		Last Modified: Wed, 16 Dec 2026 02:59:07 GMT  
		Size: 139.7 MB (139697914 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jdk-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:083fe978a32de79d6d3c9f68496d1d30918e73d5ee48a788afea0b60bed74890
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2581511 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14b49c9814649b55a34d7e9e13d4ed28348e3ceb46eade9bcc8c8a64a2b87317`

```dockerfile
```

-	Layers:
	-	`sha256:d8bfb62df2cc12b46d8cf312940c1aa6c04d90ed644255f49191d9b049059950`  
		Last Modified: Wed, 16 Dec 2026 02:59:04 GMT  
		Size: 2.6 MB (2565639 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:97f306d7758fddeafe081008d1b4edf0e62288119461164ceb3a0b9cbaaaef4a`  
		Last Modified: Wed, 16 Dec 2026 02:59:04 GMT  
		Size: 15.9 KB (15872 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jdk-ubuntu-noble` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:262124d541ed33fbb51a968343cf01c957dce909a0a986df029bdd2de35043ed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **167.8 MB (167755841 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c97cae157b3fcd11edc8d4a1db93c9c0940e39167d53cc726ac2f3c673567609`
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
# Wed, 16 Dec 2026 03:10:25 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:10:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 03:10:25 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00d4dcda055fd4dc03932ec7a846fc1d0828c41a8d432cffeefafec7f142e392`  
		Last Modified: Wed, 16 Dec 2026 03:11:13 GMT  
		Size: 138.8 MB (138788125 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jdk-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:f1e15ee382cbd2712fdb3aba574afd5925abd638bf6a6efe9a873645d11e17f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2582559 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a119c5fffe77f61674e2ce4dbcb730bd3a8a94740d8270a608966d858ad84ca`

```dockerfile
```

-	Layers:
	-	`sha256:72248d1878aefae4f3daeb70a5b552a2d90cde13adaf72b96f8b95eb24ecc349`  
		Last Modified: Wed, 16 Dec 2026 03:11:10 GMT  
		Size: 2.6 MB (2566344 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3c6532e97861ca30e6e7ff6728db7154c66186fa6f3f69f5bc415744899dd7dc`  
		Last Modified: Wed, 16 Dec 2026 03:11:10 GMT  
		Size: 16.2 KB (16215 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jdk-ubuntu-noble` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:f018dba585d085aa8d4fd3542302ada17a1e058c77115b722d7e68c5c0ab0ba4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **173.4 MB (173361469 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99a5c70db0f35245d19d6707a81e643f9bf0f2b0e27770eefac1ccc1b84265c6`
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
# Wed, 16 Dec 2026 06:38:12 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:38:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 06:38:12 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71b652b7eb3f506a574d7fff3ce18c49af17af74243b2cf1f2852fc57858cff8`  
		Last Modified: Wed, 16 Dec 2026 06:39:28 GMT  
		Size: 139.0 MB (138950696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jdk-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:7e64ba566b7aee3a9ad8c30a9d28708a87ac72b8fd3afe61499111cfcd5775cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2580224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c8243dca6dc18024a325d19f6c1c9f1b983c1d04b93e8500fa45b36bd9fc7a4`

```dockerfile
```

-	Layers:
	-	`sha256:2b9f0e257927d9166494f7a64d842714107de5cb93b71f6b09243feacc716ec7`  
		Last Modified: Wed, 16 Dec 2026 06:39:24 GMT  
		Size: 2.6 MB (2564189 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cecde1195f053b819d91577093cfe42e6daff77cb180d6b7b9e608b132b44684`  
		Last Modified: Wed, 16 Dec 2026 06:39:24 GMT  
		Size: 16.0 KB (16035 bytes)  
		MIME: application/vnd.in-toto+json
