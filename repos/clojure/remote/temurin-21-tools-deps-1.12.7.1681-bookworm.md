## `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm`

```console
$ docker pull clojure@sha256:b28dce9e2856b9f3a778f0aa3f8ef55cdc6d19fb61ee32acd733e7de36473e63
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:af7c455f5a5da74b032523f48f0f0803ec95972f88bcde496265e12d9f8fa42b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **285.0 MB (284972926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55a0e3328883a68baf9564e508c16896c451aa165d3d53c37a6bd99df4b59678`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:14:11 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:14:11 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:14:11 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:14:11 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:14:11 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:14:25 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:14:25 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:14:25 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:14:25 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:14:25 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37a174d161dcf95c1f3efcede5addb3f81453660d088f698ae0d66f52b334418`  
		Last Modified: Mon, 30 Nov 2026 20:14:53 GMT  
		Size: 158.4 MB (158440950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1373072dd96c9703d95c729845c5b2d79cb50294b35ac6d59af6182b66a7845`  
		Last Modified: Mon, 30 Nov 2026 20:14:47 GMT  
		Size: 78.0 MB (78004061 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d69dfcb51450db6fbaf5d2f9874e09111025b4d4699a2fd118d59ca9ad0fca38`  
		Last Modified: Mon, 30 Nov 2026 20:14:43 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2963a0d6390705b300030a9bd72f1052758640241b71b122c3b01c70b9eee839`  
		Last Modified: Mon, 30 Nov 2026 20:14:43 GMT  
		Size: 894.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:8ed704103e428f7124a7b3f53a99c7f2ee0610f5e7c88f474e69c7ba8a205df7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7397812 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7807049e55e0202f5ff455db7c82d1bffaadac6e9de1b18226a35f043060686e`

```dockerfile
```

-	Layers:
	-	`sha256:adc6b57146e95aeae3720c4f13d2bb6c57524172641f53943c0c7cc388f62592`  
		Last Modified: Mon, 30 Nov 2026 20:14:44 GMT  
		Size: 7.4 MB (7381197 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:24775b39c656d9f124cf0f8b5fbe3500335be3672cfb2de5ed317e276f8ad0b8`  
		Last Modified: Mon, 30 Nov 2026 20:14:43 GMT  
		Size: 16.6 KB (16615 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:8f144df51b0fe8018a397aba3995e7383dfb9f4e483a57850c3b915bfbec43b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.1 MB (283120691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b88e6b5d1cec63390072bdd22ba1c5e826b54f9c1aa96bede5f71aa6b761ea91`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:08:23 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:08:23 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:08:23 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:08:23 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:08:23 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:08:39 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:08:39 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:08:39 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:08:39 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:08:39 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99d67bebf171701c557e57f1f5484ad2e5b55827ba4f4d1cf118c19cf3c1da04`  
		Last Modified: Mon, 30 Nov 2026 20:09:04 GMT  
		Size: 156.7 MB (156720664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49bc7b48039b2860c4c1aeef7133aeebd8b722af15d57b5aaf7f7caac64b22d5`  
		Last Modified: Mon, 30 Nov 2026 20:09:03 GMT  
		Size: 78.0 MB (77986225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69a695358a0d186d63ecad5fb75af2e95fd0d3a9fbb70ade45dfec49376bab91`  
		Last Modified: Mon, 30 Nov 2026 20:09:00 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93a0d72b5bd9dfb3b04fae01c6790ff31cd42a85fadc2b0a86f46fbe6df8b730`  
		Last Modified: Mon, 30 Nov 2026 20:09:00 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:c6d0db80ac3d4bab72ba7e43edd42298e864dec68f3492408000ec2d74531c74
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7403742 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86f06c228316c192daff079190abc5eb5ab1490d51abdb4ecc47476faa75ad57`

```dockerfile
```

-	Layers:
	-	`sha256:ec4872ba20c3baac7ed8341e601f3a4d5dd7dc97503a90f55d77e50c47a20c75`  
		Last Modified: Mon, 30 Nov 2026 20:09:00 GMT  
		Size: 7.4 MB (7386984 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:61bad5026bb68cdfddd6344c7f94c07dc53c01f0be338ddd2956ab6f8f60909a`  
		Last Modified: Mon, 30 Nov 2026 20:08:59 GMT  
		Size: 16.8 KB (16758 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:3edb5b216fd7a82e60dac35f317fc5cace590dc51f6e28fe52e74a97dc4c6458
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **293.8 MB (293798625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df11ac93e2ec7e0e69368729ca9b030cb18ace2cff3148fb9af9e65b91acac11`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 22:43:22 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 22:43:22 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 22:43:22 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:43:22 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 22:43:22 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:07:47 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 23:07:48 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 23:07:48 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:07:48 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:07:48 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2dfb866d755750e4603d96918584f5fcac84a3930f242c018d7a12c390f9866`  
		Last Modified: Mon, 30 Nov 2026 22:46:47 GMT  
		Size: 157.6 MB (157596499 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60c9632a0993a59f23cc01ae8beecf26d9cd4d7ca1698ca4de156b40858ec40a`  
		Last Modified: Mon, 30 Nov 2026 23:08:28 GMT  
		Size: 83.8 MB (83832083 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99bd4b1e213ba71c1cd31bb92e0c7bacb324dcfc40d737e7f6dce0be6e2b2506`  
		Last Modified: Mon, 30 Nov 2026 23:08:26 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a98747be7b62e5773e10956c00e531f28a3302424cb9b360a9eef5105b873ff`  
		Last Modified: Mon, 30 Nov 2026 23:08:26 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:cc204afa36c7db85272872ec55624c810cf8012e7a95401b4da33b7008f2e82a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7401851 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f5116c518cd1aa0996852e3785038726cbab22cc253ce0a314b9a9572a84e72a`

```dockerfile
```

-	Layers:
	-	`sha256:2a21a9a75f64b687429462e149950174079d7c494f6593c778c062468a813e44`  
		Last Modified: Mon, 30 Nov 2026 23:08:26 GMT  
		Size: 7.4 MB (7385175 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71f35e65f09852a3902a70fb221cca61d3346ebe54ab491bf6c6c2075d36dcd1`  
		Last Modified: Mon, 30 Nov 2026 23:08:26 GMT  
		Size: 16.7 KB (16676 bytes)  
		MIME: application/vnd.in-toto+json
