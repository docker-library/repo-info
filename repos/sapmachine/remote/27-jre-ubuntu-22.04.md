## `sapmachine:27-jre-ubuntu-22.04`

```console
$ docker pull sapmachine@sha256:86654bc06cf8443466e5a6ecfd2d8727ef1ff037d5501c54bbfaba8407aab016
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
$ docker pull sapmachine@sha256:1b32df810d99692bb13ccee1f27fd816278afbb28357d255b754c02f2964121a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.8 MB (94786291 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c149613314f76f394186685095e6b068bf2ed32b10e76997344466b5a01965a`
-	Default Command: `["bash"]`

```dockerfile
# Tue, 17 Nov 2026 09:20:22 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:20:22 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:20:22 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:25 GMT
ADD file:864e29ad8b1d92dce321e0401fe4ef4bbac836267e9967e73cb6394dc831cccb in / 
# Tue, 17 Nov 2026 09:20:26 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 05:13:40 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 05:13:40 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Fri, 20 Nov 2026 05:13:40 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:a7ab357fd9dc2ccd4042230501ebce1346ff82314b13a35f8a4382786359aba5`  
		Last Modified: Tue, 17 Nov 2026 10:29:26 GMT  
		Size: 35.0 MB (35021662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9804e375186303552a81eb396d737b0147d193d4c91b130b2d26bf6a7c67c33a`  
		Last Modified: Fri, 20 Nov 2026 05:14:08 GMT  
		Size: 59.8 MB (59764629 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-ubuntu-22.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:d07b16599f183f5ed6e15ab127b68dca0d068d7fc4ff58e1fcceba3ec7ec287b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2561702 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:302cbf92e7ac60c632be5eedaa4b598a3f6fe87feb33bfd10d4492c84307cedf`

```dockerfile
```

-	Layers:
	-	`sha256:a5a065d11ede3bdb3ac1b39047ed4b9a4edc5a590cc2466ed4ded8ab168f762a`  
		Last Modified: Fri, 20 Nov 2026 05:14:06 GMT  
		Size: 2.6 MB (2551478 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:53fdf5034ec8ee59d63f9d99206f67e7a02655b9acd97e31dcd628f2fda0ca71`  
		Last Modified: Fri, 20 Nov 2026 05:14:06 GMT  
		Size: 10.2 KB (10224 bytes)  
		MIME: application/vnd.in-toto+json
