## `sapmachine:17-jre-ubuntu-noble`

```console
$ docker pull sapmachine@sha256:1336fb79e9279c48a19898e5c2d582d0af93212fa02939ce8e8badef9747b64d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `sapmachine:17-jre-ubuntu-noble` - linux; amd64

```console
$ docker pull sapmachine@sha256:76457cf652222ccb7ed44e7661770689d4b351ba6d6ef046cba60d1a272be332
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **90.2 MB (90209473 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6c25648ca7a875df52c9d9bd083ea593eb84d9dc8e6ea6c37243e630d8bdba7`
-	Default Command: `["bash"]`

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
# Wed, 02 Dec 2026 05:23:42 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-17-jre=17.0.21.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:42 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-17
# Wed, 02 Dec 2026 05:23:42 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5524f8dea3af019fd7822845854f64d69130a78b3d2923249bae7034ff0b9908`  
		Last Modified: Wed, 02 Dec 2026 05:23:56 GMT  
		Size: 60.4 MB (60415652 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:17-jre-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:dd93764a285a18d1b368a71bfa7509f54bfdbeb03597a23964ae90f5576b8be6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2532873 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ac960b708674675bcf91f420b1f7feb9248f460c7f7502d9e6aefacd9d719a3`

```dockerfile
```

-	Layers:
	-	`sha256:0c5c579a807b558464627d9bf03785bf43968a5f03a9860a266dfb6f6c01becc`  
		Last Modified: Wed, 02 Dec 2026 05:23:54 GMT  
		Size: 2.5 MB (2522106 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:400aa38e0d502b7b788e5a3a421f9c1fc9cfd6dd973534194d6b510c2a49ddc2`  
		Last Modified: Wed, 02 Dec 2026 05:23:54 GMT  
		Size: 10.8 KB (10767 bytes)  
		MIME: application/vnd.in-toto+json
