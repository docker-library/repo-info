## `sapmachine:lts-jdk-ubuntu-jammy`

```console
$ docker pull sapmachine@sha256:d85ac959b39fdcb202ab7503b09f2ebdcfed8c93751277c3534e6bb9c59c8e8d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:lts-jdk-ubuntu-jammy` - linux; amd64

```console
$ docker pull sapmachine@sha256:6af7c499fbaf6b61f984af0555f89076c123992e7aefb51b27876c33f05b36ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **168.3 MB (168318348 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:438fad805c4038bade2b360cd13ca67c21e58013dcf8dc5397c97c39c54bc9c9`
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
# Wed, 16 Dec 2026 03:00:23 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:00:23 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 03:00:23 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5da71c6ab6aa3fa9fc0d1e92e21ad68feb0202caccbdb365c578223e61b884c`  
		Last Modified: Wed, 16 Dec 2026 03:01:16 GMT  
		Size: 138.4 MB (138441140 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jdk-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:0c11ebe25a761f702a9c5e362a3ad34f5ba041ad0614790baf6be5cbeab03c26
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2607135 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:12abfdf395fa403d4c1de6fd7082f56f2970275d43fba66c656fbbf3a26ff0dd`

```dockerfile
```

-	Layers:
	-	`sha256:b313886e20e237f50783361cc1022d0919f13bd492cdfccb8a7b779e877b7288`  
		Last Modified: Wed, 16 Dec 2026 03:01:13 GMT  
		Size: 2.6 MB (2594978 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:43b2c403b1cf66bf66103d45b7b7c45cba3fe8367e7a7128aa45567abc92ff08`  
		Last Modified: Wed, 16 Dec 2026 03:01:12 GMT  
		Size: 12.2 KB (12157 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jdk-ubuntu-jammy` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:10c74f932244b49d8076fd7db1d254f7033bfcfe1410f65180491c7d0abf58e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.2 MB (165188425 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:483f2fe477add8456411faad131c70531399665f87a0e4d56668c23f308b7e89`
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
# Wed, 16 Dec 2026 03:13:55 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:13:55 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 03:13:55 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4cdf5e8105fef5e0ba9b92c231fc2211a1b3f1f4658180861f1682bcd7e5919`  
		Last Modified: Wed, 16 Dec 2026 03:14:42 GMT  
		Size: 137.4 MB (137378058 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jdk-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:f12465f415779949343d74b37400132487039cdc6080afd830210bf15cc2ac88
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2607111 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2af88b4f4099bbaa3eb8d17e5fa6a72773081d2ccca0a7eb6971c4548f529903`

```dockerfile
```

-	Layers:
	-	`sha256:462b044d6c7b21ff5195d968d31931dbc8f1c76a12587dade7e49810cb566d82`  
		Last Modified: Wed, 16 Dec 2026 03:14:39 GMT  
		Size: 2.6 MB (2594753 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d2f76a9e4863b267bf973288aef992e52879be2dab8bdde64eb60606b083676e`  
		Last Modified: Wed, 16 Dec 2026 03:14:39 GMT  
		Size: 12.4 KB (12358 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jdk-ubuntu-jammy` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:1739da23205ac48ea3361027bcc81535a582a76d73a2eba2be55bd8c9dea6c31
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **171.1 MB (171064847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a19e15b9ec354fb16f3dc6fa241ef7a55b4d7cb15eb5322ee739409a2b248c44`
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
# Wed, 16 Dec 2026 06:49:12 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:49:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 06:49:12 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:d77e526f27167d6b060b29323c6428cc8d64c206d5b9b1c9b84be8492cc8c3f8`  
		Last Modified: Mon, 14 Dec 2026 21:35:52 GMT  
		Size: 34.8 MB (34830993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8c74a846cc1f21258344b11295e20368370e9a45a7f1607add1d2a60259ac89`  
		Last Modified: Wed, 16 Dec 2026 06:50:14 GMT  
		Size: 136.2 MB (136233854 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jdk-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:6eb10c41b7cc3c41b5506a5f46cb548c0ed62929e44352af761a5862d8010373
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2605764 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be3576ff429b30fce151a42e7c81de074d780e39ca3eeef8831f8f72d487be27`

```dockerfile
```

-	Layers:
	-	`sha256:6a4acbdf6849fd3e04a9eab4841bdc605cf7e64356086a5eab5cc84858cb209d`  
		Last Modified: Wed, 16 Dec 2026 06:50:11 GMT  
		Size: 2.6 MB (2593514 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e23d0b3c30e85b353b56b9497c464102706be15d680a5753edf7891e2ab16b3a`  
		Last Modified: Wed, 16 Dec 2026 06:50:10 GMT  
		Size: 12.2 KB (12250 bytes)  
		MIME: application/vnd.in-toto+json
