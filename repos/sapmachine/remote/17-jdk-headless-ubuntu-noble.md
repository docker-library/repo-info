## `sapmachine:17-jdk-headless-ubuntu-noble`

```console
$ docker pull sapmachine@sha256:8b9b6d6fe8f93ee093d124db71fdbb09ae0fa8b2e3dcabaad3de49c11d086a04
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `sapmachine:17-jdk-headless-ubuntu-noble` - linux; amd64

```console
$ docker pull sapmachine@sha256:57de05db2b04e089b4d89146e1be6b6e923b4a5bc7076ecae82bb7ab6c6ed2b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **235.5 MB (235461164 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d42b40ee62a07d87adb05fbab0c142349310fedbac40ea9dbd94ca6afa40233`
-	Default Command: `["jshell"]`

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
# Wed, 02 Dec 2026 05:23:51 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-17-jdk-headless=17.0.21.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:51 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-17
# Wed, 02 Dec 2026 05:23:51 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ce184af14aad25e538de2a6af5fdeb6201a05f47b734538712ebc8d42230154`  
		Last Modified: Wed, 02 Dec 2026 05:24:12 GMT  
		Size: 205.7 MB (205667343 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:17-jdk-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:b178a4dbee7168852176a89d4a5cf56611261e5b2be3c137225aec7457775a4d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2368848 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bfd2e3281e6be57292ca80ccd3fb61dbdbde0223c723c36acfc1d4098b2707df`

```dockerfile
```

-	Layers:
	-	`sha256:bca4459c703771f5ad1b3c632f8634ea8f85f623c1d9093e84d0925fba3ff286`  
		Last Modified: Wed, 02 Dec 2026 05:24:08 GMT  
		Size: 2.4 MB (2357892 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b447b72a16b0a452c03c0cff53e428b25446dfd387b5bee751df1f8460acc728`  
		Last Modified: Wed, 02 Dec 2026 05:24:08 GMT  
		Size: 11.0 KB (10956 bytes)  
		MIME: application/vnd.in-toto+json
