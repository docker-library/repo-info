## `sapmachine:25-jdk-headless-ubuntu-noble`

```console
$ docker pull sapmachine@sha256:f7f65e1e38f8a31a103a6075dc80eba32ec08a16e0c5c40ec6798e5cd6b77874
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:25-jdk-headless-ubuntu-noble` - linux; amd64

```console
$ docker pull sapmachine@sha256:b889b742a119522385f091fdbc41956106359ed3436d69e54fe16efde06e32a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **167.1 MB (167075757 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab938878f7f2abf9e476ded53bf235b55245b993f4db63ef9584bf25c183edc8`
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
# Wed, 16 Dec 2026 02:59:37 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk-headless=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:59:37 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 02:59:37 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2d64526d7f91cf2fe93a0feb218152ba98c2b92ed927e6e87ec31c1cdce7afe`  
		Last Modified: Wed, 16 Dec 2026 03:00:25 GMT  
		Size: 137.3 MB (137279932 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:25-jdk-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:7078d8f8a6395a5a1d997a8f1ceb4134fe23a8f1a3592d8d3fcfaa10e4b14ac3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2328598 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a4a6ad93cd314f0e5a8cfd59b39f4878e7b2ba510ce9b674b17215bf3c0a119`

```dockerfile
```

-	Layers:
	-	`sha256:ff6a8ef190dc43d0027c51ffd2d8d43e1bf51151526758f5f523d2411271f694`  
		Last Modified: Wed, 16 Dec 2026 03:00:22 GMT  
		Size: 2.3 MB (2316577 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c947dd47421b0df1af7708744b5ffe7d1eea66eb25b3a6c70a64c1ee752db17d`  
		Last Modified: Wed, 16 Dec 2026 03:00:22 GMT  
		Size: 12.0 KB (12021 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:25-jdk-headless-ubuntu-noble` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:d276b7aa3540d4a55530b65e31f4c4111a9f8cf034209b4a70536ab56935ba39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.2 MB (165222586 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f62a2038822555dd8d14d375e879be05c69ba74ea59ae1590f9e3cfc97e095f`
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
# Wed, 16 Dec 2026 03:12:38 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk-headless=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:12:38 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 03:12:38 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbb6e7d92e7cde31f1b00dfb36a81a232e054930a5f2949408d0e7dc8d0df4aa`  
		Last Modified: Wed, 16 Dec 2026 03:13:28 GMT  
		Size: 136.3 MB (136254870 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:25-jdk-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:0df15d31fa296104e41db7e057203c4ab3daa4b4dfccc0430c7e5b884f811fba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2329325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:02d85f558424f6022e92e1b0fa8f2490f81e4c230059e96caa77f0a831a4e943`

```dockerfile
```

-	Layers:
	-	`sha256:5d38d4b222ab53380f6e46ddf0a4c2e9d89f27c34348a42c955343cd76533aca`  
		Last Modified: Wed, 16 Dec 2026 03:13:23 GMT  
		Size: 2.3 MB (2317117 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cbf7fd37710d60fad6e540cc7fdf8f1f5dbd0585b6e925e3f8c69e1aaa752386`  
		Last Modified: Wed, 16 Dec 2026 03:13:23 GMT  
		Size: 12.2 KB (12208 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:25-jdk-headless-ubuntu-noble` - linux; ppc64le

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

### `sapmachine:25-jdk-headless-ubuntu-noble` - unknown; unknown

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
