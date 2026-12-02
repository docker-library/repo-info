## `sapmachine:lts-jdk-headless-ubuntu-noble`

```console
$ docker pull sapmachine@sha256:1c1b059c21dddcf10a4f31883122e9062d17fd6afc7b81dc819c59b3323202af
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:lts-jdk-headless-ubuntu-noble` - linux; amd64

```console
$ docker pull sapmachine@sha256:71ccdfd54cedfe4833cbf54c24a972937e3625d441cf9d1a090d96e63eb595fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **169.5 MB (169480211 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eeb9c0974b67c5503af4e0e3dd13f0bc5c930552a2d9f7d64bb1cc3efff36a26`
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
# Wed, 02 Dec 2026 05:23:12 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk-headless=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 02 Dec 2026 05:23:12 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ea022153f9b08a5ca02d7a8a61c39432dff9a9e899c67449e26188e68d1c783`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 139.7 MB (139686390 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jdk-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:44b6295ec19db3dbb1523ce579a807e736600da2ecd491cc82aad9e1dd0f8c23
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2316191 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa40079b95f9df3593fe96462d4516e661ebdb6ae4aa9a4e7e3ce75dc3b3a0f9`

```dockerfile
```

-	Layers:
	-	`sha256:8151d0e2af3af2f8afac1532e5e7d9af3d59b45c91425b5b437def2489d1e0fa`  
		Last Modified: Wed, 02 Dec 2026 05:23:27 GMT  
		Size: 2.3 MB (2304170 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0524ddb6f5488cf903afb12a197dff98e15990248f8ab89b014d69ae0dfd69f9`  
		Last Modified: Wed, 02 Dec 2026 05:23:27 GMT  
		Size: 12.0 KB (12021 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jdk-headless-ubuntu-noble` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:57bf9c2f59ca04cb93d3ea9284159655dffd302387a06bf60d2d4cc43fa5325e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **167.5 MB (167472117 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:644f97a183ddcfd2db3ae93448aa3ce487ec505b845314155f056ae6244e878a`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:23:07 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk-headless=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:07 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 02 Dec 2026 05:23:07 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c7505fc573c450393750b8ba80a0eb667a4557c26b933b1f93dd489a1c0dc1`  
		Last Modified: Wed, 02 Dec 2026 05:23:26 GMT  
		Size: 138.5 MB (138507738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jdk-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:f601e2065961aa122245fea451dfd0f5b1f75b70135f8030116df2d8cbda027b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2316919 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0ec108c88940c992d2b3ecc8cf2a0d5e7eae79b1963c9345b325c7520f8ee47`

```dockerfile
```

-	Layers:
	-	`sha256:e1f4f7f70f496b60b30e47a4f2f75bf0ec4a86b1a6e32a273b68f3119592f323`  
		Last Modified: Wed, 02 Dec 2026 05:23:23 GMT  
		Size: 2.3 MB (2304710 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c08b42d14280b932bd5c8a671a45ecce27aa99b54809c08c8be30f0fd4b3fbff`  
		Last Modified: Wed, 02 Dec 2026 05:23:23 GMT  
		Size: 12.2 KB (12209 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jdk-headless-ubuntu-noble` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:352db6da913183c548fe208c7cab3ce2b4bfe28f24ab286d928cc3adb906f9a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **172.1 MB (172051066 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c1ea7112d768221eaf8839f946a1d37a04d6f21bdbc6670f3afe3d6f35027766`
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
# Wed, 02 Dec 2026 06:31:03 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk-headless=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:31:03 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 02 Dec 2026 06:31:03 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39c79580f0b9177359bf8b1bb1c4a1cd8fe168031505b7051982270aade4660f`  
		Last Modified: Wed, 02 Dec 2026 06:31:45 GMT  
		Size: 137.6 MB (137641281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jdk-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:2cf63e2e0e534fac544c6e514927a6b8ccc01712ceac333386fe8ceba1380bde
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2315082 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d23df2994eef03436cd6a7892e031090ea1dce01079cd64f0c55e62690fc07db`

```dockerfile
```

-	Layers:
	-	`sha256:00a2e9d1312fae02eb1f54346f38ed02b51a5efdb91018aca3141e2c93475b76`  
		Last Modified: Wed, 02 Dec 2026 06:31:42 GMT  
		Size: 2.3 MB (2302975 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ada18c81f8d956c45d3f696b04f4689e21e3572f5900fc1da19478c0e0c45a98`  
		Last Modified: Wed, 02 Dec 2026 06:31:41 GMT  
		Size: 12.1 KB (12107 bytes)  
		MIME: application/vnd.in-toto+json
