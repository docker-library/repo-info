## `chronograf:latest`

```console
$ docker pull chronograf@sha256:4392c52304c40ea5256fb81a26292be0caee8d91439b93bcae935c03a18daa8a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `chronograf:latest` - linux; amd64

```console
$ docker pull chronograf@sha256:d6616b0087e9dc6beed389fd83d2140bc33684145a4d81b93d2d0875911dd8aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **97.1 MB (97082756 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3abc5d53abdee6398ab992ebe511a975c34d02111c8868746b567482ef97e8a`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 19:44:26 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Wed, 09 Dec 2026 19:44:32 GMT
ENV CHRONOGRAF_VERSION=1.11.9
# Wed, 09 Dec 2026 19:44:32 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Wed, 09 Dec 2026 19:44:32 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Wed, 09 Dec 2026 19:44:32 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Wed, 09 Dec 2026 19:44:32 GMT
EXPOSE map[8888/tcp:{}]
# Wed, 09 Dec 2026 19:44:32 GMT
VOLUME [/var/lib/chronograf]
# Wed, 09 Dec 2026 19:44:33 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 19:44:33 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 19:44:33 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b594760736f87d1f31c69a95a6e716cb55c7a964cb8cb5652b7840e08c33026`  
		Last Modified: Wed, 09 Dec 2026 19:44:47 GMT  
		Size: 7.7 MB (7704323 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0986a50c355cd744a5fc8bece0d6a9eb7c24ed27dd7dd0c0b3d816fbc84eff81`  
		Last Modified: Wed, 09 Dec 2026 19:44:48 GMT  
		Size: 61.1 MB (61106016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dff9fc5017d7cba554cd393353bf3075ac7f5eb4ef23b6862f53b70283217e8c`  
		Last Modified: Wed, 09 Dec 2026 19:44:46 GMT  
		Size: 12.2 KB (12241 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5bb49f50f064de0a4e3ee97701da5d1e59c25722d3cb47cc3c6ecab86ec80343`  
		Last Modified: Wed, 09 Dec 2026 19:44:46 GMT  
		Size: 11.9 KB (11901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8fd7e69e79f8eed31047f278829681640dcc1360516e0e139c16c5841ca13e0`  
		Last Modified: Wed, 09 Dec 2026 19:44:47 GMT  
		Size: 315.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:latest` - unknown; unknown

```console
$ docker pull chronograf@sha256:0fc9249d77db5def13944d901618e762b636afcbd545a905d2ef07a73e0fa792
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2894972 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:531da62b234a9ee7e651fe5878dcc6073e80d6276c0410c502235b7c6b3de9e7`

```dockerfile
```

-	Layers:
	-	`sha256:8fc7a063afb19e32b28df68e0badbc2d6cbdf8109449c71d069be3e87b6d5cd3`  
		Last Modified: Wed, 09 Dec 2026 19:44:46 GMT  
		Size: 2.9 MB (2878887 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:af458c062a8808b167b5777c539cd9483eafc06298b7254ec1fd63e720c23b34`  
		Last Modified: Wed, 09 Dec 2026 19:44:46 GMT  
		Size: 16.1 KB (16085 bytes)  
		MIME: application/vnd.in-toto+json

### `chronograf:latest` - linux; arm64 variant v8

```console
$ docker pull chronograf@sha256:b83946779a52cd450cac8d916afeab1fb9d27f5f1e46fc22ac993a936f85afc5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **93.7 MB (93721838 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62528c519911582f08181a57568854522187271b07d686498bc1ce59b1fe78e5`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 19:45:15 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Wed, 09 Dec 2026 19:45:22 GMT
ENV CHRONOGRAF_VERSION=1.11.9
# Wed, 09 Dec 2026 19:45:22 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Wed, 09 Dec 2026 19:45:22 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Wed, 09 Dec 2026 19:45:22 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Wed, 09 Dec 2026 19:45:22 GMT
EXPOSE map[8888/tcp:{}]
# Wed, 09 Dec 2026 19:45:22 GMT
VOLUME [/var/lib/chronograf]
# Wed, 09 Dec 2026 19:45:22 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 19:45:22 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 19:45:22 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3336747c10f5ddc7f3898b1a21320218110ac52db8663e449d21dd515ba300f6`  
		Last Modified: Wed, 09 Dec 2026 19:45:37 GMT  
		Size: 7.5 MB (7515194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8f262c7cdc7fbaad133a36bf51ebbe83e663b33edca9de2695dcf852ac80ebd`  
		Last Modified: Wed, 09 Dec 2026 19:45:38 GMT  
		Size: 58.0 MB (58037867 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c93f441c0aa3a4d2422dcd23bc1e8f250ef0f671dd3582f2233e9b34436adb3`  
		Last Modified: Wed, 09 Dec 2026 19:45:36 GMT  
		Size: 12.2 KB (12248 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c13996b74cc5b96a13c35770c0a968bff04e93e0ac3301b8469a4b3dc8c6fa9`  
		Last Modified: Wed, 09 Dec 2026 19:45:36 GMT  
		Size: 11.9 KB (11908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d08e9442b1d0da9c49c9d82ef7a1f3af56508a77d4cbf1ee414ffac601f34238`  
		Last Modified: Wed, 09 Dec 2026 19:45:37 GMT  
		Size: 316.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:latest` - unknown; unknown

```console
$ docker pull chronograf@sha256:9d572e7781ca291379b7aebfec5f4a05059dbc668ee67584ff606f7948e0c509
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2894293 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c5124a0bf36f374519741744e48853687d2e8fbb64841a18dde1b9b2a2709a2e`

```dockerfile
```

-	Layers:
	-	`sha256:c6900b2c0c4c088f01b24cf42fe5f037a5a3882345e052e083de6d8ccf02fd20`  
		Last Modified: Wed, 09 Dec 2026 19:45:36 GMT  
		Size: 2.9 MB (2878101 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:077b60f1166c010740a694682522e525e133a90c4f502598f27843b9c2b1ab33`  
		Last Modified: Wed, 09 Dec 2026 19:45:36 GMT  
		Size: 16.2 KB (16192 bytes)  
		MIME: application/vnd.in-toto+json
