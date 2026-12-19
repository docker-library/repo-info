## `clojure:temurin-11-tools-deps-1.12.8.1686-trixie`

```console
$ docker pull clojure@sha256:69839ce56c62dc91ef361d64a92f55e5edf89bcfbab9d7ae29c22d26fc2e727c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:d8024d4166ed9959248d53d156c8ab56b3b3f0c3791291d9088aa0e04d93bc39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **278.0 MB (278045181 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f8e3c704f395776ae323d4b31384fd530a77867eca558b86549f975def59149`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:13:07 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:13:07 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:13:07 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:13:07 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:13:07 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:13:24 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:13:24 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:13:24 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73338f71b814a9d01635ac3a493b50985a0ee13c528d19d39c7bbba5533ba6b3`  
		Last Modified: Sat, 19 Dec 2026 03:14:21 GMT  
		Size: 145.9 MB (145945779 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f47ca63db20170ebb80295e4a0bf5b0fd27638d4197fbbb1c18df54bddfb39cc`  
		Last Modified: Sat, 19 Dec 2026 03:14:20 GMT  
		Size: 82.6 MB (82594767 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c960d257b14dee3eeaa2165c98fb369bd10deb9400ed700ba28105b46b824aa`  
		Last Modified: Sat, 19 Dec 2026 03:14:16 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:8a36fcc89147c9624d32a619481f4e96be60e8f19a488643176003082826dcbc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7553235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:065b1a8121073d718e76413dd33a99be4c847cf01c2e9f9fadf69d9b62a364b3`

```dockerfile
```

-	Layers:
	-	`sha256:70747cae6b358e1fa6f05f7b004c677893976832fa463dddb8aa33e31d2d7036`  
		Last Modified: Sat, 19 Dec 2026 03:14:17 GMT  
		Size: 7.5 MB (7538896 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:555f87034c3c18823f3cc709035de4a699931727992449c1416c768cd1ec67ca`  
		Last Modified: Sat, 19 Dec 2026 03:14:16 GMT  
		Size: 14.3 KB (14339 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:5aa94d20a46a2f568df70b32ff981e196f921b991e1ec8a2b20451735edf1978
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **274.9 MB (274947714 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9aad60031c3f4cc4fd2a4708e993af44bc097020f9d4d5789f4aa0e3e62d5304`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:22:21 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:22:21 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:22:21 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:22:21 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:22:21 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:22:39 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:22:39 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:22:39 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7af792f6303dacf20c94b6fbbf682772879f1268b3925cf80d9311be152b5515`  
		Last Modified: Sat, 19 Dec 2026 03:23:46 GMT  
		Size: 142.7 MB (142664205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09e3e49ca4785a9835a8efa25a9581563d8480f72fb194cd55cc7e915f2248df`  
		Last Modified: Sat, 19 Dec 2026 03:23:45 GMT  
		Size: 82.4 MB (82414801 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdfa91a64257a659f8ead239ffd93f9d1745d4ab2ea12b712df07ae092d2d94c`  
		Last Modified: Sat, 19 Dec 2026 03:23:41 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:2a51028f59da7b47e4aea41cf5f086bc226a31d16cc65bccf7cb42a1d63d7ced
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7560392 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:16e08677ae8c8b2e6579f92702b0250b65e6ed64c8eda9e278a24ea576b81e0d`

```dockerfile
```

-	Layers:
	-	`sha256:50c4d8e9d29d277291109c436dd150993fbf17b1bfaa02fd007aa6047feb38e5`  
		Last Modified: Sat, 19 Dec 2026 03:23:42 GMT  
		Size: 7.5 MB (7545935 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:90f6539ebf688c1076cc5d0b248eef29d707564e0c91d2f81a7424c8fbf5d22e`  
		Last Modified: Sat, 19 Dec 2026 03:23:41 GMT  
		Size: 14.5 KB (14457 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:8f8270890712ac1641c11df5063ba93ed01529dbf2820cdef72efc00a35cf6a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.7 MB (273652241 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:047f75b21efeaa2ff028a0bdbdf48b30ac34190984817ae0429f527149b1aec8`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:08:23 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:08:23 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:08:23 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:08:23 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 10:08:24 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 10:16:08 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 10:16:09 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 10:16:09 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f99a83c65270ca7d0fe31c76f4ebd05fc487bc5a2b2b30c64aef3c925ec44058`  
		Last Modified: Sat, 19 Dec 2026 10:12:56 GMT  
		Size: 132.3 MB (132316753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:837129d87e2c295f5b8af377becb6aa66bbe0a0af08ebd502cba886f48bf59fa`  
		Last Modified: Sat, 19 Dec 2026 10:17:27 GMT  
		Size: 88.0 MB (88021848 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:935680ef9608e59f2e32612e8b88de9bfd8d84a9d81f14c60d5fcceed8714046`  
		Last Modified: Sat, 19 Dec 2026 10:17:24 GMT  
		Size: 609.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:87b3865e98f09b3a6f4013709fb901e91b846d0c04050042a28f9dd405647aa9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7555170 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc103ac0a2300e523467047b1bc0cec4b944b2224caea351a24f3b6fa0a4e291`

```dockerfile
```

-	Layers:
	-	`sha256:47e65ef455686e4f329a431a05cd38cce9d8ec56ae8eb8fbf699263e5e73f87c`  
		Last Modified: Sat, 19 Dec 2026 10:17:25 GMT  
		Size: 7.5 MB (7541738 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:702819a6d1b789129ae701ec034a75b3f67862e45cea26fca3da6b129c30c06f`  
		Last Modified: Sat, 19 Dec 2026 10:17:24 GMT  
		Size: 13.4 KB (13432 bytes)  
		MIME: application/vnd.in-toto+json
