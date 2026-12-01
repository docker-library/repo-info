## `clojure:temurin-27-tools-deps-1.12.7.1681-trixie`

```console
$ docker pull clojure@sha256:2f9f823454fba5c502be4123bcaaad7414717ac47dcad11e1c3fc955737de7f5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:ab8905de4b6b0505679179c894e6ca1eaa59764cade5f14686952defc8523fd6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.6 MB (225643080 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7724c650974563602f3f95be2c634a48a5b3f7ee94f2fe892197ecf273e41fdb`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:16:09 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:16:09 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:16:09 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:16:09 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:16:09 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:16:26 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:16:26 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:16:26 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:16:26 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:16:26 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d74228be38b72434bf32e2c401515eae74ea0f2a83ffc834db30387e69a6916`  
		Last Modified: Mon, 30 Nov 2026 20:16:50 GMT  
		Size: 93.6 MB (93649609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8785bc2d1e8e41e96c3e310c75737f9f73287b96471913c23f307f706b04c67b`  
		Last Modified: Mon, 30 Nov 2026 20:16:50 GMT  
		Size: 82.6 MB (82582645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:335333707689f9b9022b99cd75145f3956a902ff724d11cc5dc6d8b75c60e108`  
		Last Modified: Mon, 30 Nov 2026 20:16:46 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06711d76a4af8f5844c712914874790172b4c8983b1571f2c65fbb59d790ac77`  
		Last Modified: Mon, 30 Nov 2026 20:16:46 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:2806ce017dfa8d2bfe5d2887155554c8441ecfc6554b925c9b86a944cbb8ad70
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7455562 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6811f4435109c7c0cc796b4820a88258773aac1407347c9df5834ec645ff467f`

```dockerfile
```

-	Layers:
	-	`sha256:d609c31703abc8029269c2f85fb641c68cce37d83ca682f97c2e255bf05f2515`  
		Last Modified: Mon, 30 Nov 2026 20:16:47 GMT  
		Size: 7.4 MB (7439661 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:23b07f5650bd1defe55e22976a121842fc5408ea7c153e8d18a587911f800f88`  
		Last Modified: Mon, 30 Nov 2026 20:16:46 GMT  
		Size: 15.9 KB (15901 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:451ebff267f06b6ccf2a365b3c08fac420aad5223b86136a60fa10ba9605429e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **224.8 MB (224846328 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6ccc674d9608e1acc19a80fde152365003c78cc01162c8fd099bbf048230fb75`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:22:08 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:22:08 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:22:08 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:22:08 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:22:08 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:22:30 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:22:30 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:22:30 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:22:30 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:22:30 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9aadc36f2eeeadb3f8a0f0c499e4d8c41daaaa158e4463b3f83131f2c60db925`  
		Last Modified: Mon, 30 Nov 2026 20:22:53 GMT  
		Size: 92.7 MB (92662935 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6eadb62ac49ed7bcfe8cdef47e5d433d9518f945ac66c40b52ac57066ebd441a`  
		Last Modified: Mon, 30 Nov 2026 20:22:53 GMT  
		Size: 82.4 MB (82411768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68666d704d676a309e88e91082961482549f40aee4ad62328d81d6795cccb4f4`  
		Last Modified: Mon, 30 Nov 2026 20:22:50 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f013372bf3e23e86cc2462b7bd21afd6ff18a0c1771a24846506d4bb301e2ad`  
		Last Modified: Mon, 30 Nov 2026 20:22:50 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:8531855c5b1f371b0f13dc0bce8ac06aabea1da0c45f8503c6f815fb9e080604
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7462070 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2376634107845278156132befc7609815792f46bb6dba6893e0f52b9ef7d39c7`

```dockerfile
```

-	Layers:
	-	`sha256:99db9be4cac3fbec2b56b26f93f339d32d9258bbf2ea3976cabfe8040290bc61`  
		Last Modified: Mon, 30 Nov 2026 20:22:50 GMT  
		Size: 7.4 MB (7446051 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e50f951aae8d2397dc425db8ab8e2191b4202cc86d5d1ab4a457b9f82503e83a`  
		Last Modified: Mon, 30 Nov 2026 20:22:50 GMT  
		Size: 16.0 KB (16019 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:87e966fa652b862957f2def0b53378529aadf61f68669575ecd19ff12071a8fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **233.2 MB (233168687 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:274426c8b92bfff974ecedadf96eb304ec9959d90bf6d9965848102e764000cf`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 23:31:25 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:31:25 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:31:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:31:25 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 23:31:25 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:44:01 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 23:44:02 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 23:44:02 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:44:02 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:44:02 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3dfaab97c45e6b54ea8a6415a22441f6782f5797f8416668d929d413ec35c16`  
		Last Modified: Mon, 30 Nov 2026 23:34:51 GMT  
		Size: 91.9 MB (91933321 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4617c3c7f1f1d61ba9ba53efae51debbace4b78582397fca51a2d056a4835c8`  
		Last Modified: Mon, 30 Nov 2026 23:44:42 GMT  
		Size: 88.0 MB (88003984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdda06e61342d298bd3925a82572f692f945298aae3fe55bd35d325804bd2a8b`  
		Last Modified: Mon, 30 Nov 2026 23:44:40 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f44759b5208e6d4d4196ce22db8a09694b8d55dde50532459c98a0a660e2bc0`  
		Last Modified: Mon, 30 Nov 2026 23:44:40 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:a000e6e2967327b59aa6cb1d902fff1c3882ae9d4c185a1440f1b5e69fa990b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7442098 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0099e97c393d44c2fdd88df4b5aaacb532a1f1fe90c3f8480947666a4df44b27`

```dockerfile
```

-	Layers:
	-	`sha256:9ca86d1f25501d43f60fdf0e0b9d0ce7b1658604b80f086d6e62b73a6e1c7261`  
		Last Modified: Mon, 30 Nov 2026 23:44:40 GMT  
		Size: 7.4 MB (7426151 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ad47f86aa517f34e71f092c163d69bc8288642e194e7240f8b58533d09aad7a`  
		Last Modified: Mon, 30 Nov 2026 23:44:40 GMT  
		Size: 15.9 KB (15947 bytes)  
		MIME: application/vnd.in-toto+json
