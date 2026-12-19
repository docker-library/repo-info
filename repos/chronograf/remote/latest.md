## `chronograf:latest`

```console
$ docker pull chronograf@sha256:4e7605fd446db1e3a3735dd204b45bc3f6a898de58478b1c80cbdbb5a83925c1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `chronograf:latest` - linux; amd64

```console
$ docker pull chronograf@sha256:62c799c9708fcbc8c99c21dbbd75c115e297cfd0921ee0441f844232ee4752e4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **97.1 MB (97088517 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85872dd20647dd32bda840430abedf8c9c1b618fbe1120b146f250562127bd7b`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:57 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 02:41:04 GMT
ENV CHRONOGRAF_VERSION=1.11.9
# Sat, 19 Dec 2026 02:41:04 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:41:04 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Sat, 19 Dec 2026 02:41:04 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Sat, 19 Dec 2026 02:41:04 GMT
EXPOSE map[8888/tcp:{}]
# Sat, 19 Dec 2026 02:41:04 GMT
VOLUME [/var/lib/chronograf]
# Sat, 19 Dec 2026 02:41:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:41:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:41:04 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f64722ce29cd35687e16cd3f10f75def8acbe158b4bbd0b23cf41c1cf283a88`  
		Last Modified: Sat, 19 Dec 2026 02:41:17 GMT  
		Size: 7.7 MB (7704268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b92ab664af920940cfdb20a46c9cdfac5833fd61e727129a00d7b3ac20d1eed7`  
		Last Modified: Sat, 19 Dec 2026 02:41:19 GMT  
		Size: 61.1 MB (61105994 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03c3785285a3cbb4d65a0a434a4555be6b49ad1d26290273cc3bccf293d327be`  
		Last Modified: Sat, 19 Dec 2026 02:41:16 GMT  
		Size: 12.2 KB (12248 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d437f10eb057685df8fd8f3d20ee30e6b4ecc81e53a544cdbc894d2e90653f6f`  
		Last Modified: Sat, 19 Dec 2026 02:41:16 GMT  
		Size: 11.9 KB (11908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dccae13c248f02a9848492ef359777ed06c619599fa379bb2246fff5faf49d1e`  
		Last Modified: Sat, 19 Dec 2026 02:41:17 GMT  
		Size: 316.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:latest` - unknown; unknown

```console
$ docker pull chronograf@sha256:af0a650843ec627f7daa1a390313e50ff8fc5851f1e4033c34fc49ede5db548b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3159096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b7dbaa547ab5a908d475a685bbc93b310152b20cae9451ac1bb0228bc8e7892`

```dockerfile
```

-	Layers:
	-	`sha256:ff05f9c9a425443677b8ac7a1649dbd30a21a8f6ee515f03a5ecf1d214de3881`  
		Last Modified: Sat, 19 Dec 2026 02:41:17 GMT  
		Size: 3.1 MB (3143011 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d642b8385a0fe63b14b1e9a7aa2fd3a91c42bce3d43acb6f5ae66c79990300c1`  
		Last Modified: Sat, 19 Dec 2026 02:41:16 GMT  
		Size: 16.1 KB (16085 bytes)  
		MIME: application/vnd.in-toto+json

### `chronograf:latest` - linux; arm64 variant v8

```console
$ docker pull chronograf@sha256:dd577c30e8f8c5bd269f5bbfd3e9df45c65564a6aebf1819abe9693b5ff23517
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **93.7 MB (93731726 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d90f0b1c5ce1b75ff079149ef386fc0e506858686e37d7d93ef6a2d74fc679ea`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:45:18 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 02:45:25 GMT
ENV CHRONOGRAF_VERSION=1.11.9
# Sat, 19 Dec 2026 02:45:25 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:45:25 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Sat, 19 Dec 2026 02:45:25 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Sat, 19 Dec 2026 02:45:25 GMT
EXPOSE map[8888/tcp:{}]
# Sat, 19 Dec 2026 02:45:25 GMT
VOLUME [/var/lib/chronograf]
# Sat, 19 Dec 2026 02:45:25 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:45:25 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:45:25 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df0c3b33c47c32db982ddeb29cbcbc5c883cca98482bb460e98e6ddce9f345be`  
		Last Modified: Sat, 19 Dec 2026 02:45:38 GMT  
		Size: 7.5 MB (7515225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab898572816d23ffe44e48b8516cfbeba2908a75baa67629fe0109e7d0640687`  
		Last Modified: Sat, 19 Dec 2026 02:45:40 GMT  
		Size: 58.0 MB (58037908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8867a5a2be94991489c092aaaae35c60fc2e00ed42f6224533fa1a1891a54eb`  
		Last Modified: Sat, 19 Dec 2026 02:45:38 GMT  
		Size: 12.3 KB (12251 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13a8f2dcfefa887b8697c29a32c36b84d46a85ba5a730570251ff9c68d195db0`  
		Last Modified: Sat, 19 Dec 2026 02:45:38 GMT  
		Size: 11.9 KB (11911 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:964f049a26aa79dc90e6f6f0682463eda3102f8f714ec5d6f7044776379a6261`  
		Last Modified: Sat, 19 Dec 2026 02:45:39 GMT  
		Size: 316.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:latest` - unknown; unknown

```console
$ docker pull chronograf@sha256:cf8fbcbe18f8972801b71d163e26c3dc8caf001fcb9b30f6cd804cae3e666bdf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3155434 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84044e622af847dbe8fa8154d6e5e2188368623c8b97d4d9470e897c23cd428b`

```dockerfile
```

-	Layers:
	-	`sha256:5825561ca9537e5ee9c98a8555a234de70a7a9c7fbcc68f8c578466c24984f7f`  
		Last Modified: Sat, 19 Dec 2026 02:45:38 GMT  
		Size: 3.1 MB (3139244 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:53bb36f7b379e7eb66e526517d7565a71d5b93867bc463b9ad4f5fba181ff1a7`  
		Last Modified: Sat, 19 Dec 2026 02:45:38 GMT  
		Size: 16.2 KB (16190 bytes)  
		MIME: application/vnd.in-toto+json
