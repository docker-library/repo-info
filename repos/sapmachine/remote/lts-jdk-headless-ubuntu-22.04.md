## `sapmachine:lts-jdk-headless-ubuntu-22.04`

```console
$ docker pull sapmachine@sha256:5d3e3bb2dea02db72ebe4375d9d7fe2e04c6583236ff28a66094f33c9477a003
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:lts-jdk-headless-ubuntu-22.04` - linux; amd64

```console
$ docker pull sapmachine@sha256:219905331c498b6929324cfbf7bc54c74b95d50eeb95f8bd76a5e4448f308080
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.7 MB (166732499 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08eacdf02f8fc9969ee67662197c2b70c5616a68cbe31828fe57685c93f87e74`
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
# Wed, 16 Dec 2026 03:00:21 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk-headless=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:00:21 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 03:00:21 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57748eaac9475669030aedb78bcf67a190429f266540dbdd80515589b92be2ff`  
		Last Modified: Wed, 16 Dec 2026 03:01:14 GMT  
		Size: 136.9 MB (136855291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jdk-headless-ubuntu-22.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:bbb6afd02f3810bcb67763507b977bba1adb9a7aee35f51c32ea62c54078fac7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2350487 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54e81282516de8154614bf2e3fcc40a56bcd0bca32d8817693b5faeac80c380c`

```dockerfile
```

-	Layers:
	-	`sha256:81b2e304b40561b8dc38ac400c9393a87e85588d4bf0145bc28942e45e0a706f`  
		Last Modified: Wed, 16 Dec 2026 03:01:11 GMT  
		Size: 2.3 MB (2340155 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3d28473290565d3f203b6c040190eb86e15e508ef1aac338c6653744439c5063`  
		Last Modified: Wed, 16 Dec 2026 03:01:10 GMT  
		Size: 10.3 KB (10332 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jdk-headless-ubuntu-22.04` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:b27e3cd6726c7f9f9577fed42020887152ebb76cdd4d300c52535ca5e2cdd968
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **163.6 MB (163610947 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:460f7af76feeef53e84c673c77e53a8ed60ba694ee680617d2d8eee195975963`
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
# Wed, 16 Dec 2026 03:13:13 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk-headless=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:13:13 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 03:13:13 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf9b6b188018494a0370e2882f0c679c7085f6eb82480cc7aea4106c91883bac`  
		Last Modified: Wed, 16 Dec 2026 03:13:59 GMT  
		Size: 135.8 MB (135800580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jdk-headless-ubuntu-22.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:a1a044f1617b8bf5f8ff4a8f23a0f47eec7e57fdca19f8b9a86e5f4825fc8d5e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2350309 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:566f65870f1ba32afdd0c4e533378853bbb6595a2561c592f1f623e3b44f5364`

```dockerfile
```

-	Layers:
	-	`sha256:48132c5de87fae669986b5fefd4cbda470abcadd18252adc93f202face4eb033`  
		Last Modified: Wed, 16 Dec 2026 03:13:56 GMT  
		Size: 2.3 MB (2339848 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:05a44525dcdc66e78e2c5316bf9f7f073b3fc77b4c0327b8d7b4ea84af2256a9`  
		Last Modified: Wed, 16 Dec 2026 03:13:56 GMT  
		Size: 10.5 KB (10461 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jdk-headless-ubuntu-22.04` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:a16f25bddbe3a1abac3720c2d71944331b2792ec4562bed351184884febecf2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **169.3 MB (169287283 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa0138bd4fe7f88470c7019ae43c13218f484657b235b14a81ef458c14e5aaaf`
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
# Wed, 16 Dec 2026 04:40:32 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk-headless=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:40:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 04:40:32 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:d77e526f27167d6b060b29323c6428cc8d64c206d5b9b1c9b84be8492cc8c3f8`  
		Last Modified: Mon, 14 Dec 2026 21:35:52 GMT  
		Size: 34.8 MB (34830993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5e1312c4d7da275704c9a753121c3840cdc23316723207eb3e9e6d48b6909f5`  
		Last Modified: Wed, 16 Dec 2026 04:41:53 GMT  
		Size: 134.5 MB (134456290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jdk-headless-ubuntu-22.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:40786c19812d9a280503a5c200133bb3ed21a225c415bdb8b42f8b98817b3bbd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2348954 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ab65453062c1a3483a1a86b202205411b9a042d7f6743aa328d1271b53e55e6`

```dockerfile
```

-	Layers:
	-	`sha256:ea413893135009f9de77e3054048445bcbe038cc5ab3d01ba05efc1562cdbcac`  
		Last Modified: Wed, 16 Dec 2026 04:41:50 GMT  
		Size: 2.3 MB (2338565 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8446071426fd40cf17b57d9dc3c789ae97b45b28ffc7a58fab323f17ce500292`  
		Last Modified: Wed, 16 Dec 2026 04:41:49 GMT  
		Size: 10.4 KB (10389 bytes)  
		MIME: application/vnd.in-toto+json
