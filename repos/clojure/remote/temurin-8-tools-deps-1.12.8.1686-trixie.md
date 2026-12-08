## `clojure:temurin-8-tools-deps-1.12.8.1686-trixie`

```console
$ docker pull clojure@sha256:b98af7b67527623a03daebf6bf5043652bf02425262cc36b17788740f96ca7e3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-8-tools-deps-1.12.8.1686-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:432c92eb923b9e9677b393646dc237d6468c4aebd70f241f247736a61e19ceeb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **190.8 MB (190770378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:05289dd651bcbef74b44286e5643a5140af70e013e80a718aaa7ae82abc2053f`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 07 Dec 2026 21:28:45 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:28:45 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:28:45 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:28:45 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:28:45 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:29:03 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:29:03 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:29:03 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f590db6cfbdee48a7ebf53cb576d688dfe666f1897eb52e15da58b07def2d8a5`  
		Last Modified: Mon, 07 Dec 2026 21:29:23 GMT  
		Size: 55.2 MB (55210252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a74d0fa0fd60a4037f41c096c964284b12789219f2818552c5e94c6aa18535d`  
		Last Modified: Mon, 07 Dec 2026 21:29:23 GMT  
		Size: 86.2 MB (86150193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41ec5397354dd9c1ecd1fe4a3999b1089a7efbfb238f554e359d79b61894665d`  
		Last Modified: Mon, 07 Dec 2026 21:29:20 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:0db6ab5bb5138b71d115d7777ce195c8f7be9f4a70ce8e3c8b88260b82be6b0d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7610699 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:76eb2447fb19a1603aeedd515df51667905c53570496458084e0722321e112c3`

```dockerfile
```

-	Layers:
	-	`sha256:ef6f12c91e8b03f478564b24ec69364caa6253e1b6122b952f370090ea7b2ca8`  
		Last Modified: Mon, 07 Dec 2026 21:29:21 GMT  
		Size: 7.6 MB (7596375 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de821904533a1aff83e676ba721119abb92234101727e03734fa5e3d941dec89`  
		Last Modified: Mon, 07 Dec 2026 21:29:20 GMT  
		Size: 14.3 KB (14324 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1686-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:f18c56b4117b1be88e78d984f4acdb1cb62277846dc2afbacdadf64667fb0bdb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **190.4 MB (190403847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:980705d93fe38504feb696192eebb4aad89f61dca786713ffb51b53606b7143c`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 07 Dec 2026 21:28:24 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:28:24 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:28:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:28:24 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:28:24 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:28:44 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:28:44 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:28:44 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c61683306f890f78db4e17c9598ef05e7679385e4b7afa78c677f3ba88dd56c`  
		Last Modified: Mon, 07 Dec 2026 21:29:04 GMT  
		Size: 54.3 MB (54306550 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04f7ae8fec9593fbb6a4647114a1d32ccb46160fbbae71e1589aee27a8e3a44c`  
		Last Modified: Mon, 07 Dec 2026 21:29:05 GMT  
		Size: 86.3 MB (86326567 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b194a96658547b67746b70ade2e246ec6d2cfe81bde29ecbf4195dc18b7a6889`  
		Last Modified: Mon, 07 Dec 2026 21:29:02 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:d0380b6218a11e136218cc6024e72adc19c6e72b6e12a399b5e93973a0cfd885
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7617910 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:674ecc4a87067f6fec683bac2e49efff43f69abea25f962ade21bd0afd4c35b7`

```dockerfile
```

-	Layers:
	-	`sha256:c1980aa80ed4911a721a547672c5c5bb67cca734722b754d8aae8642515e8d05`  
		Last Modified: Mon, 07 Dec 2026 21:29:02 GMT  
		Size: 7.6 MB (7603468 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0dc85610231ce994e68e4bcc8051b8dc4901eeb6c62794a9f549ea63ce371077`  
		Last Modified: Mon, 07 Dec 2026 21:29:02 GMT  
		Size: 14.4 KB (14442 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1686-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:9bc407a540fbed522e362e33e856128a40da986c089e7f68942405631288df3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **197.7 MB (197745932 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:002d3ec5a4e1b538e4c2df57fd9de2607c1e3123b7f2a6cae48ec563ea9b687f`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:42:18 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:42:18 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:42:18 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:42:18 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 30 Nov 2026 20:42:19 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:31:26 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:31:27 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:31:27 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fab7fc39017fba5491163604143f6da49ecf28c513bcdf5dd5aa99676de3f75`  
		Last Modified: Mon, 30 Nov 2026 20:44:18 GMT  
		Size: 52.7 MB (52706494 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9341d7b2e3f9d123c85033d6dece01b0fc48ccd7c7aadddf9da0be1755405a5b`  
		Last Modified: Mon, 07 Dec 2026 21:32:07 GMT  
		Size: 91.8 MB (91808951 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45c9c4e8b4c8405bd0f52a7002a2bfd625b86dafdea1eb76ee97b6f22bdfd5d5`  
		Last Modified: Mon, 07 Dec 2026 21:32:05 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:aa193cea74434f52891b8eb047bc2f00816e1b56747b4538c34c408075abb156
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7615757 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eb4ddcd74a088f906f78de5eee75a8e13ed53a67e24440168bcc444153a184e9`

```dockerfile
```

-	Layers:
	-	`sha256:1cb47cb70157e4d71a634154bdd628c76a32e5c19591bb030796ae168f9f8ff4`  
		Last Modified: Mon, 07 Dec 2026 21:32:05 GMT  
		Size: 7.6 MB (7601385 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:009b92779709c8b11bc130a828cbfe13b5dd0d3c497011be45b6f618d2294813`  
		Last Modified: Mon, 07 Dec 2026 21:32:04 GMT  
		Size: 14.4 KB (14372 bytes)  
		MIME: application/vnd.in-toto+json
