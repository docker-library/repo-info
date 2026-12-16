## `sapmachine:17-jre-ubuntu-24.04`

```console
$ docker pull sapmachine@sha256:fee45c84de942651e3e560be76765411a0a734fa37269b2d11d98ecec53ae84c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `sapmachine:17-jre-ubuntu-24.04` - linux; amd64

```console
$ docker pull sapmachine@sha256:54b3e6b58311fdfb0eaaeb29e3846fba9120c3e0dd905afe940e999210163087
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **87.8 MB (87802200 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2674ac3f51f5324e4e7a6a370d1827774a3ec7af6740fa930e58c5b53a800748`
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
# Wed, 16 Dec 2026 03:02:07 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-17-jre=17.0.21.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:02:07 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-17
# Wed, 16 Dec 2026 03:02:07 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b451c31c229efdfc4bd03e601449301983d295736205c787ce3cd00da1bf41c3`  
		Last Modified: Wed, 16 Dec 2026 03:02:47 GMT  
		Size: 58.0 MB (58006375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:17-jre-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:6960eaa32dca6ce7849d2d378bde1edffc7443b85ef4506b0252886f705d1fbe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2545702 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a29fa1e8879ec92a767f6f4752affb27375a01673ae3a1ccfc361a6dffde4aa`

```dockerfile
```

-	Layers:
	-	`sha256:a7c21cf0425007c7fcb41277fcb8ddd9b4cca21f83b42281aea0e2082e6ccd5e`  
		Last Modified: Wed, 16 Dec 2026 03:02:46 GMT  
		Size: 2.5 MB (2534934 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6876312988b416c6af8c0ae1330448034fc994116453c2d2fe7518189892a466`  
		Last Modified: Wed, 16 Dec 2026 03:02:46 GMT  
		Size: 10.8 KB (10768 bytes)  
		MIME: application/vnd.in-toto+json
