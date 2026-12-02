## `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm`

```console
$ docker pull clojure@sha256:b8576a21b2f6205dcdc750d28d21234ebc5891938410f95ed8ebc0a330904b74
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:409c56912039085629ca050d08063232cf99e984724c19fedeef8a56845c5521
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **272.6 MB (272646173 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe271d4dc51d9c12a74a4d31010907d37669b8753caa9c592b584f1459f1cc5e`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:32:25 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:32:25 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:32:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:32:25 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:32:25 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:32:40 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:32:40 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:32:40 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:32:40 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:32:40 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c81e3c799fe85eac02430e554ea6954c273234d1594bc9ec0b50be9f8d4196ce`  
		Last Modified: Wed, 02 Dec 2026 06:33:05 GMT  
		Size: 146.1 MB (146114283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18ea6ad08a4353208df65411b1046a76d4db8c118c099d45ce332e151f7ed283`  
		Last Modified: Wed, 02 Dec 2026 06:33:04 GMT  
		Size: 78.0 MB (78003970 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcd5ecc29979423c2637fd838d7c3ba4312665bec185c2d7c99a93819d5af598`  
		Last Modified: Wed, 02 Dec 2026 06:33:00 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f795a0a59fcf706f398e40b940b561e308e667274dac453eb315932f285dcf21`  
		Last Modified: Wed, 02 Dec 2026 06:33:00 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:feaeb4f0d7ea8e8e2ac12178b2eec1db128eab3f4ae1fe762bd70a2af4bb5926
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7394593 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bac192de018eba6805a95397c13a68e30b943eafb1f041da40ba8432e469b660`

```dockerfile
```

-	Layers:
	-	`sha256:b0010929f96e7a50b4da0b2aa473b7d5016fc4fb4a0696a513314adc0ae8a77f`  
		Last Modified: Wed, 02 Dec 2026 06:33:01 GMT  
		Size: 7.4 MB (7378661 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c73cc88f479963a8fcc45e4c04d7b72378b58011d185b4a26a8ed0c6e7dcf72d`  
		Last Modified: Wed, 02 Dec 2026 06:33:00 GMT  
		Size: 15.9 KB (15932 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:c9c87611f66b194f53a1ab273939826a8e81f1a2f52e4a65a28192a4b8f57aed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **271.4 MB (271394360 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7180d7b97002ca7f09126fd95f59010823a81ddbd5468a104b0d6a8d488cc13d`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:32:34 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:32:34 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:32:34 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:32:34 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:32:34 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:32:50 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:32:50 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:32:50 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:32:50 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:32:50 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b4dafb8eecdb3db9717e5517a58599df70b00e9d97e45c9dc5781f9a988e24c`  
		Last Modified: Wed, 02 Dec 2026 06:33:14 GMT  
		Size: 145.0 MB (144994536 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba64a17dfe72a7c3c47801a250a809c6f200d503b21f0a8da1230be31288b8f7`  
		Last Modified: Wed, 02 Dec 2026 06:33:13 GMT  
		Size: 78.0 MB (77986023 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1358ab06b361ad96133efd2ece5ffe550266b3893ca4758b6f6a76a4623602f4`  
		Last Modified: Wed, 02 Dec 2026 06:33:10 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db597f7b736b54a6fa6b012d9c7b92c06e208669c9206413132b4c766d6ade6e`  
		Last Modified: Wed, 02 Dec 2026 06:33:10 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:2fafb3510bc3d159f2c693eec3d7cbbf10e4a39a6ea3bd9b7d9061adf056d322
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7400474 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98ade5e486f90fd7c0eacd6987ea1faeb4207e5c8cfda277d137df054b16cb16`

```dockerfile
```

-	Layers:
	-	`sha256:1d25fe904b5d709f0edc78a6b9922a0498c6b927a52b56f5b10467bd5efff0e5`  
		Last Modified: Wed, 02 Dec 2026 06:33:10 GMT  
		Size: 7.4 MB (7384424 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:03a2dd65ff10b639c6ec7f62f828b2222291b624a30196d0bc8414b77b2079fa`  
		Last Modified: Wed, 02 Dec 2026 06:33:10 GMT  
		Size: 16.1 KB (16050 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:b1d3ae9b2d01a83f52eaa6d5b0370a01845567b6fc1fc29027cb84c1641542cf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **281.1 MB (281094905 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ce55b38535d9f4cb386c9f5c03f9a2a90cceda7735a2a883287bcb6fce7b991`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 21:00:48 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 21:00:48 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 21:00:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 21:00:48 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 21:00:48 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 21:08:51 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 21:08:52 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 21:08:52 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 21:08:52 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 21:08:52 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e46fdfa3abf194aa15e06d5abf4b601838797e30b5fb674ff0fcc6de6484911a`  
		Last Modified: Mon, 30 Nov 2026 21:04:10 GMT  
		Size: 144.9 MB (144893055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77ccc0bbb6500f82b02b33d2fbfb72d98699551b11c908e2c7dede5f47d29dec`  
		Last Modified: Mon, 30 Nov 2026 21:09:33 GMT  
		Size: 83.8 MB (83831804 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db2cb2e248ae44782de211b2e2a086f5895df0d4f4e5ea1711b8aebeb31523ff`  
		Last Modified: Mon, 30 Nov 2026 21:09:30 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7715dbb6fa979e845e783530d4a525ef7ab34583ec57fd6f0605362522c1a92`  
		Last Modified: Mon, 30 Nov 2026 21:09:30 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:0b344f0f4d9b03a9f9b97d4c6d58af1d7e48d8fb0fef725898bd022680e7c8c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7398607 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6c352ec500474b33f750a9216448ec8b0b418bf0e7e2b20028f35301bc185a0a`

```dockerfile
```

-	Layers:
	-	`sha256:6b106d1cf96a8d45c67dfd9814cee406612ab422faf14d347f8a00dc71be4888`  
		Last Modified: Mon, 30 Nov 2026 21:09:31 GMT  
		Size: 7.4 MB (7382627 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca95a260015834920d71a657fbc05f158cd287830f7466677dc1e9e81cf9c963`  
		Last Modified: Mon, 30 Nov 2026 21:09:30 GMT  
		Size: 16.0 KB (15980 bytes)  
		MIME: application/vnd.in-toto+json
