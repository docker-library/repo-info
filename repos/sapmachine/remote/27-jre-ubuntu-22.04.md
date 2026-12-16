## `sapmachine:27-jre-ubuntu-22.04`

```console
$ docker pull sapmachine@sha256:16bb9af40b16d8f4c9778e609171c36b0c5645f2226d45e58c97158cbd3dd46b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:27-jre-ubuntu-22.04` - linux; amd64

```console
$ docker pull sapmachine@sha256:e028cc40ff51e4e8072759ff7b6f3a54d7f53f1370ea7fad1de01f7ba83b1e19
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **90.4 MB (90394655 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45391608a3b668c8deb4865faacfe2cd8ac64149f32c3bade310a6af22685582`
-	Default Command: `["bash"]`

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
# Wed, 16 Dec 2026 02:58:53 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:58:53 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 02:58:53 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:143721ca6c42281e0b14649065a6052ad8d3890ee59fba14caee7fb9a715f4be`  
		Last Modified: Wed, 16 Dec 2026 02:59:34 GMT  
		Size: 60.5 MB (60517447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-ubuntu-22.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:d2ca62fd8a82e4bb992af42af1dcbcbd5926eda99f7ac31e32a04a64f77d778b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2577992 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91c7ca3cf8ffbe2fda7798bfb3a3d75f3dcf58c5f54fdee3d6d8d898e10e01ce`

```dockerfile
```

-	Layers:
	-	`sha256:6dd38df5eaa4b1192969f9b78e8509c7b9d55ff9ac94f33e2db7a61761bb9c60`  
		Last Modified: Wed, 16 Dec 2026 02:59:32 GMT  
		Size: 2.6 MB (2567823 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:324bb308ae7f8aa68b6730a54ab21657d50de2c911c5962c3749b5b60553e54b`  
		Last Modified: Wed, 16 Dec 2026 02:59:32 GMT  
		Size: 10.2 KB (10169 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jre-ubuntu-22.04` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:8ba613ba8e8e36e99d1a9119e02d902f3a83a57ecbe15a6e3a815e5534809765
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **87.3 MB (87328728 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:004ac08b607373e284b188792fddf97ad22a3c2b14bcf0f5947917c6edcb9922`
-	Default Command: `["bash"]`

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
# Wed, 16 Dec 2026 03:11:32 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:11:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 03:11:32 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b35f6419ce4e7674232b99633169941d444f53b197b30918758bc156d8520d32`  
		Last Modified: Wed, 16 Dec 2026 03:12:10 GMT  
		Size: 59.5 MB (59518361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-ubuntu-22.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:fb9f6294e60316f481b3aa2fcbb1ecd524cd33223723a10148608e8aae656519
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2577821 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e7bb28eb6dbfc78126bfcfba5d6932f9792dae64e76896f6a7fc99036e957be`

```dockerfile
```

-	Layers:
	-	`sha256:423d0946633ef4c96574682f02e557778e5936f915dafc537b8f6d1563362a70`  
		Last Modified: Wed, 16 Dec 2026 03:12:08 GMT  
		Size: 2.6 MB (2567526 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b4025d25c741dfe7548bf5b01a7af868969a56b5ccccd6e8e3accb5c0f88ed96`  
		Last Modified: Wed, 16 Dec 2026 03:12:08 GMT  
		Size: 10.3 KB (10295 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jre-ubuntu-22.04` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:356d85d3142c0f3ba919ff6182e36208e6379b98b3e79833b34dba9f4849dbdf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.6 MB (94605745 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6389ec8cf2a9fc30e01bdb8b7f265c3958556a265362ee0ae1edd153faf24f7a`
-	Default Command: `["bash"]`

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
# Wed, 16 Dec 2026 06:40:23 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:40:23 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 06:40:23 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:d77e526f27167d6b060b29323c6428cc8d64c206d5b9b1c9b84be8492cc8c3f8`  
		Last Modified: Mon, 14 Dec 2026 21:35:52 GMT  
		Size: 34.8 MB (34830993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:902e638bf94830d2a662f33108ace5f84f9eac7e44e15ad1f56d70df4b9cba8e`  
		Last Modified: Wed, 16 Dec 2026 06:41:45 GMT  
		Size: 59.8 MB (59774752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-ubuntu-22.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:67aa40542f9548f072895ab6c9e8a3c875bab6080124e3b0ad2825002fdbfb3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2576548 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5fc90017fb3e490287c339b492710a51374ccb5eda267b290ca3faa6cb96632`

```dockerfile
```

-	Layers:
	-	`sha256:ed4c5ed5fec1527fb6037b2d4e85604d75ec1c6ac8c3b2c1699fa5c397282094`  
		Last Modified: Wed, 16 Dec 2026 06:41:44 GMT  
		Size: 2.6 MB (2566323 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:65ee1c0e1bbf0e9cf406d145b68710d25c3189fb9cf67c6ee3c3a46f2913374f`  
		Last Modified: Wed, 16 Dec 2026 06:41:44 GMT  
		Size: 10.2 KB (10225 bytes)  
		MIME: application/vnd.in-toto+json
