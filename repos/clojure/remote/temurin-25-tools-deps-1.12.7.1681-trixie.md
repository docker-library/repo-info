## `clojure:temurin-25-tools-deps-1.12.7.1681-trixie`

```console
$ docker pull clojure@sha256:99dafd781cf9e9ed51bd261487a6a3fc20249034188ef2897b572f763bb3ee7a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-25-tools-deps-1.12.7.1681-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:35d951b86f60a7a301ff131e2acf94388475ae8f9bbe38c47fb2efc1caec604f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **224.6 MB (224607599 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a44ce17b72ae3aaa1c9c9616eaa1826212eb34c28515225de101d6e4ccfd3eee`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:35:22 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:35:22 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:35:22 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:35:22 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:35:22 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:35:38 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:35:38 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:35:38 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:35:38 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:35:38 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51f2408bf0a1ce4031e07491a05b70eec07d8f401f405f21e87c16b53eee3eb2`  
		Last Modified: Wed, 02 Dec 2026 06:36:01 GMT  
		Size: 92.6 MB (92613955 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a205a12b332bf8c1abe73470d4d022ce669b151f3f30f858a630bbd98b967be6`  
		Last Modified: Wed, 02 Dec 2026 06:36:00 GMT  
		Size: 82.6 MB (82582817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cff71cb42abb2b3539c1db12ac06d854289ea400632c6b0aff92d48c7ae18fcd`  
		Last Modified: Wed, 02 Dec 2026 06:35:57 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa39dd7fd4a6b3297603b20c466451ab2800648d1e4c07c8b1df66187ae2ef29`  
		Last Modified: Wed, 02 Dec 2026 06:35:57 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:de350ff83080e73cfaee63d4cb8d75a094e5298ae3b58bde73e42304d179e8c3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7460648 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dbbb885b55c9d77a4ca3bc81ea748d875bd55dc14eb4a64b3323b8cdc3aeadbd`

```dockerfile
```

-	Layers:
	-	`sha256:83a217fc8ccca39af2aac99c93e6218032ca5a8b5f24285b038becfe42bf6db5`  
		Last Modified: Wed, 02 Dec 2026 06:35:57 GMT  
		Size: 7.4 MB (7444079 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7a316d8da520a894b7f7a9687f2a3c56df517f182254f34a6e722a49675768b8`  
		Last Modified: Wed, 02 Dec 2026 06:35:57 GMT  
		Size: 16.6 KB (16569 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.7.1681-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:488f51ce0ba917513822c8150c9f0f416d3c55a27769c2b1e9946f4e873c0c53
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **223.7 MB (223737348 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:410549f8495aaf6088c994c68b9361e0b604b5d52c03116f7ae3cee0fa4491f4`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:35:49 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:35:49 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:35:49 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:35:49 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:35:49 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:36:07 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:36:07 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:36:07 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:36:07 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:36:07 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3542b7f1c5cf2cf19f5f485430dc105858374bf665866cb5fdc4f87b976beacf`  
		Last Modified: Wed, 02 Dec 2026 06:36:30 GMT  
		Size: 91.6 MB (91553995 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:057d95420e6d6ca8d33309ac057f19604cc9bda8e6b16c008bc990df63ecf80b`  
		Last Modified: Wed, 02 Dec 2026 06:36:30 GMT  
		Size: 82.4 MB (82411725 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0630ef779d896ce685650f2c8f8d79728c5585d7014a6996f2e16ebb5ff6cf1`  
		Last Modified: Wed, 02 Dec 2026 06:36:27 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8be69d365e91a80a0abbbfea52ad490c045c8fdc4e5e38947b29fde0e462e4c4`  
		Last Modified: Wed, 02 Dec 2026 06:36:27 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:d14d319bcac690e4a78d326068d78406891bfa5ddb0e195693109f78bc5f099f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7467204 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:761dfcd4d9252d78079c802ed8f5602205bcb1b9a49c89d2055e4fff207afc23`

```dockerfile
```

-	Layers:
	-	`sha256:9774e0cdde9ba469ba3bee0f0160042e684248856a0c2c632cc41d057d14458a`  
		Last Modified: Wed, 02 Dec 2026 06:36:27 GMT  
		Size: 7.5 MB (7450493 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f6056af8dc86cf688e8867b4d40aceb0f6b9658da6e25c13418ad7a73cbb4108`  
		Last Modified: Wed, 02 Dec 2026 06:36:27 GMT  
		Size: 16.7 KB (16711 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.7.1681-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:d6a36441f0f5210942e7b2c1f1e38f81169ef48de9880a89d99111a441d916cb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.4 MB (231354750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:366d50b7ec6eba8fa98dc0443a523b05c9361aa1897a78508ec1e5dd1236f28f`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:25:42 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 08:25:42 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 08:25:42 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:25:42 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 08:25:42 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 08:32:34 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 08:32:35 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 08:32:36 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 08:32:36 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 08:32:36 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:039c5215aa7e341edd1ff6be450510d966477b32bbbd234e43e658cf751b5405`  
		Last Modified: Wed, 02 Dec 2026 08:29:44 GMT  
		Size: 90.1 MB (90119604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a24e9c54427c5fdf47e507db60cd3a3f274b788494ec1964bfc259505a04a23`  
		Last Modified: Wed, 02 Dec 2026 08:33:16 GMT  
		Size: 88.0 MB (88003759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e12a2fce6ba33ab1907696020843761ba3f5c9098b500bee033332f2cc1fe4e9`  
		Last Modified: Wed, 02 Dec 2026 08:33:14 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4eece1c8072f9de5d04a9380bba7dc5d7c5c1a8460a3fb0804028a0301ce3041`  
		Last Modified: Wed, 02 Dec 2026 08:33:14 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:a64181827ee243dd2b04726c171e66796294439506e67372d73e0b7c9a7a4c05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7446586 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0963bf8a48b6d1feaf7529e42dbbfde56cd589ba122b23da0eed87ea46a4c7d4`

```dockerfile
```

-	Layers:
	-	`sha256:4dc829d0d3fc413e76cd3cd9dc13fc88a39de7eb0d821ce985a22de155f39baa`  
		Last Modified: Wed, 02 Dec 2026 08:33:14 GMT  
		Size: 7.4 MB (7429957 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a46d8e407af3a4c5569cb7ac64d71328773c3018bdbcdf9905ebf86c11d41498`  
		Last Modified: Wed, 02 Dec 2026 08:33:14 GMT  
		Size: 16.6 KB (16629 bytes)  
		MIME: application/vnd.in-toto+json
