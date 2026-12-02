## `clojure:temurin-25-tools-deps-1.12.7.1681-bookworm-slim`

```console
$ docker pull clojure@sha256:99355e75c84ec204f1f925f481608730207607b8a947b4d92342b64f03f78a11
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-25-tools-deps-1.12.7.1681-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:3c28844e8c48982675fa8cbe12609d7984dddcfbf0343f8c601aea7b3834030a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **187.4 MB (187372514 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:290f8a374b1aed76c1568aac4342b8e25a6844de92e77265c9fcfd5f352f1194`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:34:58 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:34:58 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:34:58 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:34:58 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:34:58 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:35:12 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:35:12 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:35:12 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:35:12 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:35:12 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b03d325323671e9bfdcfb75da11162b5e52f75818dc4c73181531994a569730`  
		Last Modified: Wed, 02 Dec 2026 06:35:32 GMT  
		Size: 92.6 MB (92613942 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79447f4bf5c8770e8d2e5d9c82c641b1cd118ea2ced0fd0e667380fc2ce75f23`  
		Last Modified: Wed, 02 Dec 2026 06:35:31 GMT  
		Size: 66.5 MB (66509075 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:040d0ee2fb073d789c6cd705e0b6358467add81c83de470f1072c93f94269e39`  
		Last Modified: Wed, 02 Dec 2026 06:35:29 GMT  
		Size: 609.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29d7a03d429c8fe43ab9edb6ad7862557e741cd45af44dcea97749b3a244250b`  
		Last Modified: Wed, 02 Dec 2026 06:35:29 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:74c62a1bded0e91ff2a789f93c45d9f8c121e8335cb2345e80b013b1c882677e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5102904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59fc847aca3120776a0ce6bfa72fa7f282c9d3408dfef3ad6f96c9766669f339`

```dockerfile
```

-	Layers:
	-	`sha256:066c5601fc62fe09366a8ef4d8881819e883b80fba496ad6eb1c716ca7ce8496`  
		Last Modified: Wed, 02 Dec 2026 06:35:29 GMT  
		Size: 5.1 MB (5086225 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d36dec0b76d0df10db9df032cbb01fb7204c8424128fbd1fa69bd79e021d278b`  
		Last Modified: Wed, 02 Dec 2026 06:35:29 GMT  
		Size: 16.7 KB (16679 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.7.1681-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:f7d6dbff4217ad910c0ebc7369e591a5cf79cba1ee3b1bd552cef9a668ddbc55
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **186.2 MB (186196711 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd7ccf499e642b8b11d1a72e1f5b9fb571bec4c3dec194042b265bc763e04277`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:35:31 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:35:31 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:35:31 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:35:31 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:35:31 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:35:46 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:35:46 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:35:46 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:35:46 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:35:46 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a10587a01e60713d588d3fbf0f0334a6ddef9921a8ee3e2a8f17a7e9fe42f43`  
		Last Modified: Wed, 02 Dec 2026 06:36:08 GMT  
		Size: 91.6 MB (91553916 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56d38a1399fa2f42d89e140f2d7bb3013df77915e40679ca2adba60ddc6fa403`  
		Last Modified: Wed, 02 Dec 2026 06:36:08 GMT  
		Size: 66.5 MB (66496954 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e5980c3e3e922927b26987b1130651e356274853059ff2aa35a388bb5c3ee2f`  
		Last Modified: Wed, 02 Dec 2026 06:36:05 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6db6567909861f933660e88b430d29444ba9bbc636c5d8e54b7af1015f60a24`  
		Last Modified: Wed, 02 Dec 2026 06:36:05 GMT  
		Size: 894.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:0d574e689031a8074f13ad1b490cda0935190f1dcd2b321645e40ae902e1fb8f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5108828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a666b0e4bad10dfa1155b74200e47e0495bece82f7253657edaab7680083994`

```dockerfile
```

-	Layers:
	-	`sha256:249c727d997cc49de9259cf6f7d2b33f742f195142ae183ea66f10ceecc474d0`  
		Last Modified: Wed, 02 Dec 2026 06:36:05 GMT  
		Size: 5.1 MB (5092007 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:36fe845a3f3b38f581b4437ee89949924b7e14fc5cd0c6edeb4ed12de6bae599`  
		Last Modified: Wed, 02 Dec 2026 06:36:05 GMT  
		Size: 16.8 KB (16821 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.7.1681-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:01728db1cec6221538a5964513d4120f63945ae12dff59a122501a271fc7715a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.5 MB (194549294 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f4eec3fac314ce33f4dd14ce9f4f953c7d281c671c39296791360f79b15c5fac`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 12:57:21 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 24 Nov 2026 12:57:21 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Tue, 24 Nov 2026 12:57:21 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 12:57:21 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Tue, 24 Nov 2026 12:57:21 GMT
WORKDIR /tmp
# Tue, 24 Nov 2026 13:05:29 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Tue, 24 Nov 2026 13:05:29 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Tue, 24 Nov 2026 13:05:30 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Tue, 24 Nov 2026 13:05:30 GMT
ENTRYPOINT ["entrypoint"]
# Tue, 24 Nov 2026 13:05:30 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:984d9cbb2e1d809e642c26a30837c4932c0e2057cf3d170def7eceddec63f45f`  
		Last Modified: Tue, 24 Nov 2026 13:01:59 GMT  
		Size: 90.1 MB (90119634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2ee097128779d68f4ca8ab81b4963e13c66547da308325ad4d928ffc38825bc`  
		Last Modified: Tue, 24 Nov 2026 13:06:13 GMT  
		Size: 72.3 MB (72334621 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27e5331932c121dbafae28913b470ebc4907e465704f90ce251de36dd314f4f6`  
		Last Modified: Tue, 24 Nov 2026 13:06:11 GMT  
		Size: 608.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e0756e7cfe814973c43773574b55a405e5c51266d5ae5b14d32f187c5702dd2`  
		Last Modified: Tue, 24 Nov 2026 13:06:11 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:197d1dee54dc37cc0b4943340cb4f7eb561a7ea991e22640ca9c4543ce3bd0ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5089566 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c09b1893aa9fe9485490ef60a19ca5eac07adabe70bed588bfc4c33af3f38807`

```dockerfile
```

-	Layers:
	-	`sha256:90eaf5f1467f3e22b97b02daeaed0892f925a56e75416fbfc23ea9d91bf65455`  
		Last Modified: Tue, 24 Nov 2026 13:06:11 GMT  
		Size: 5.1 MB (5072828 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:65ab9d459f391ed3dc9c71e66a2768f9cf8e02e88ea82335fd6d48ec7af233ca`  
		Last Modified: Tue, 24 Nov 2026 13:06:10 GMT  
		Size: 16.7 KB (16738 bytes)  
		MIME: application/vnd.in-toto+json
