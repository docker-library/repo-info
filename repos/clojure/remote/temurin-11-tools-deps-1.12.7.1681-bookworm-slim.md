## `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm-slim`

```console
$ docker pull clojure@sha256:8539c81f7e12459dcb9de144648d9eded83dfbf38bdb5c6895163b5b4c30f4c9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:52438836121f7c7d02f40f8976d4676a766a58c5972e9e6d32b6fa368404fe93
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.7 MB (240703092 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:60b524a2da2102570412cd39412f742d0d8602c4288f891ddeee4b1df2c641a3`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:11:18 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:11:18 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:11:18 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:11:18 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:11:18 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:11:31 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:11:31 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:11:31 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9ba8de0ac1fbb9008f6205a9c07e40ec43998410ebbcbd40d4bc469185de070`  
		Last Modified: Mon, 30 Nov 2026 20:11:51 GMT  
		Size: 145.9 MB (145945532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f035ff17507e2af09be742f43770443255dbb3dba1d29442b3f1742e24c92d1`  
		Last Modified: Mon, 30 Nov 2026 20:11:50 GMT  
		Size: 66.5 MB (66508956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a798e3238e7e732267cf2ee2d235eb23509dc3f64599f750260d974c6b4b0c9d`  
		Last Modified: Mon, 30 Nov 2026 20:11:47 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:309406017b107dadc9fb8283ee246584f5729501a66acd6f196022c0726256d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5152070 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8404e4f632673923e2d6875b6dc01e5cd9c34107727e1579febe01f25b5bab2`

```dockerfile
```

-	Layers:
	-	`sha256:577209be6187df249222b60642973ef94864a1238df6c81c739f797ff87918cf`  
		Last Modified: Mon, 30 Nov 2026 20:11:48 GMT  
		Size: 5.1 MB (5137649 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9de5830e6a479b7bddd59aa276d538e51dc4488909d234c306055ef63654e476`  
		Last Modified: Mon, 30 Nov 2026 20:11:47 GMT  
		Size: 14.4 KB (14421 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:6cc0e53a305036e9b7318458ffc7494cff5c2d824486641628db5bf63c35d7e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **237.3 MB (237305749 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddd2c11a199c8200ee6d5a523508e53d413bba916aec58620bcb729e977ac02c`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:05:14 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:05:14 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:05:14 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:05:14 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:05:14 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:05:30 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:05:30 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:05:30 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86ae26d1965b9d167c5096020a4f6afd6abe2618dbd1d19db6d20b53bcd6758d`  
		Last Modified: Mon, 30 Nov 2026 20:05:56 GMT  
		Size: 142.7 MB (142663880 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:294ccc1940d893353c5a4451a94a247427c118698b19b310c210817d406498b1`  
		Last Modified: Mon, 30 Nov 2026 20:05:55 GMT  
		Size: 66.5 MB (66496920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:845c511bd838ca80d036dc2070bb668631caec7caf1ac156637e676e82fc9533`  
		Last Modified: Mon, 30 Nov 2026 20:05:52 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:177d329030ba2417b52ef94f58177dc40bf6512676225da33f26c8051539004a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5158566 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2ad289798aaffff7edb086b58e94cdbf26dc777fd0b631677b05bfce661ca0f`

```dockerfile
```

-	Layers:
	-	`sha256:8e1239c4ee12bb3503c9b7dd60bcc929f4c4db8f1377aa07ee7f3586c907e398`  
		Last Modified: Mon, 30 Nov 2026 20:05:52 GMT  
		Size: 5.1 MB (5144028 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0bc1ede5539c212d3fe8f1e9a22e50e79644cc097e73a710a934c5e49bad91c8`  
		Last Modified: Mon, 30 Nov 2026 20:05:51 GMT  
		Size: 14.5 KB (14538 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:3b1ce6df3d3fdff0c57872a33b7a6627e79d01e200c80ad8048962d88b96e422
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **236.8 MB (236752184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a09153f376579013d6b7773ac44c55bf64671cc34c92be19ac071e882f9eac48`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:44:32 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:44:32 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:44:32 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:44:32 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:44:33 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:56:58 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:56:58 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:56:58 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:373d6d1be4260724c5f9511298bbf41a0d5f4852cf7c316f71605eb2709fc7bb`  
		Last Modified: Mon, 30 Nov 2026 20:48:30 GMT  
		Size: 132.3 MB (132316316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa383fd926ba7627088fcb70a842f519d627efdaa4a83a8b0d16e9184d2aad94`  
		Last Modified: Mon, 30 Nov 2026 20:57:34 GMT  
		Size: 72.3 MB (72341721 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:304aaaa9c96911e466fb58a03a4ed3ab9f738d220fa7882af1515ce7e05fedf9`  
		Last Modified: Mon, 30 Nov 2026 20:57:32 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:ea3556b27dc549363ad45aab84eaa6b382596b5c0dfd8d87f8436f2622e0066c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5155415 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:620b05006b45d595c5e1b8e83044cb4045df991bd836fcb88209b8442cfaabed`

```dockerfile
```

-	Layers:
	-	`sha256:0c49c29d6323ea2f10f06ff0074df5a7d3751223f8e2b3a9e84e6a376b906e41`  
		Last Modified: Mon, 30 Nov 2026 20:57:32 GMT  
		Size: 5.1 MB (5140946 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3908a5cb7cdf58756fd43d4ecea935724804cd9d564ce0a548f7c7b56640c767`  
		Last Modified: Mon, 30 Nov 2026 20:57:32 GMT  
		Size: 14.5 KB (14469 bytes)  
		MIME: application/vnd.in-toto+json
