## `clojure:temurin-25-tools-deps-1.12.7.1681-trixie`

```console
$ docker pull clojure@sha256:620850836c8c0f436e033f4613710ffe0a6c365f5347205ea7017fd213f003be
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
$ docker pull clojure@sha256:ac75a80860b1e4de9b293d63aac5de4dc561c83dc1c44480deb6e5168761a904
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.4 MB (231354702 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e0a8826ff0a441b7ea374906cb5ce3c07855d39d6fab9ebdc616d8e67f3994e`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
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
# Tue, 24 Nov 2026 13:07:19 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Tue, 24 Nov 2026 13:07:19 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Tue, 24 Nov 2026 13:07:19 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Tue, 24 Nov 2026 13:07:19 GMT
ENTRYPOINT ["entrypoint"]
# Tue, 24 Nov 2026 13:07:19 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a98da685fae8d467fda6888b086c6968c2373e3a2988d4a7b74f2380290950f`  
		Last Modified: Tue, 24 Nov 2026 13:02:35 GMT  
		Size: 90.1 MB (90119602 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9454e21945093b2c7037bf2622a1dcdad5e9046f8b3dcfacec00020fad0adfb9`  
		Last Modified: Tue, 24 Nov 2026 13:08:16 GMT  
		Size: 88.0 MB (88003718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cae925250d13a96590d956605d82df839ba3996b516cde087b7ccbde57e9a08f`  
		Last Modified: Tue, 24 Nov 2026 13:08:13 GMT  
		Size: 609.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c18648f4eae7e2b9fa72b24ee6793956c318092c3a90cf7359389750847a57cb`  
		Last Modified: Tue, 24 Nov 2026 13:08:13 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:a672d30891786ec36941d06cb59fbbe13422adeb8c202139b3d001e0d5fa07f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7446586 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ebe76467779227eff2a34d9c499689351e7bd6f81c26e2064e552e3cb7c7945`

```dockerfile
```

-	Layers:
	-	`sha256:cb6eda9ce3cb88d2c58a4ec686f87248e086e91bf3d83de7234691230b60168c`  
		Last Modified: Tue, 24 Nov 2026 13:08:14 GMT  
		Size: 7.4 MB (7429957 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1d46f08360af105dfef35312774e5be45254e53d83c8fd83ab6d5b76b923fd34`  
		Last Modified: Tue, 24 Nov 2026 13:08:13 GMT  
		Size: 16.6 KB (16629 bytes)  
		MIME: application/vnd.in-toto+json
