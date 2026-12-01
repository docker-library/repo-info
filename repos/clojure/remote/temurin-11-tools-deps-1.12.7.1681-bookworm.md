## `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm`

```console
$ docker pull clojure@sha256:d304b7d7305b335427f1674039ffc4b136ba71612e45a6616b1fd7f132204db6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:3ccd24129348a5f47d57925bf3564cb948ab17b588d9e8e7f8409aa9f4d2bc07
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **272.5 MB (272477198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e85c925e21d8ef08e3dc06ff61bf8cc9735a10573db205e636eeac172bd24d44`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:11:20 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:11:20 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:11:20 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:11:20 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:11:20 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:11:34 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:11:34 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:11:34 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6bfa3fb4b7fea841a5b18eb9d42c087eb6e60037cc629475974b34c558378cc`  
		Last Modified: Mon, 30 Nov 2026 20:11:56 GMT  
		Size: 145.9 MB (145945531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2cf10f403d7ba9647f106027862eed1793aa640ce8b9d2f498f47835859be42`  
		Last Modified: Mon, 30 Nov 2026 20:11:55 GMT  
		Size: 78.0 MB (78004644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de53be3c1775da037e5f98cab73d08ab10dc3ef6fbfc67798afc7e06be0403ff`  
		Last Modified: Mon, 30 Nov 2026 20:11:51 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:1cd7335597f06e8d5f287dc6fde6619199a49b28602522e634df4a584392eb84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7412540 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8faa965df82917ffcc966ff75237a46ff5f4df76bf025ba4ddc255256e44a3d7`

```dockerfile
```

-	Layers:
	-	`sha256:4177a96f1dbb0f3676621dfd41cbab471726ccc011d3f83edab702940a17795d`  
		Last Modified: Mon, 30 Nov 2026 20:11:52 GMT  
		Size: 7.4 MB (7398177 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:51bd31bcd7224dae539772c2c668653848fb7074950f9fe1139a9cf627916a9c`  
		Last Modified: Mon, 30 Nov 2026 20:11:51 GMT  
		Size: 14.4 KB (14363 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:dbd5d2ab8b88eb6dd9e34d7e8a1c1579750401216dbba9ef68fbeab6115e0ebd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.1 MB (269062813 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7bacc9aaae6ebade87a96c879e66796614ea8495c503001eea79c8b88475e675`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:05:00 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:05:00 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:05:00 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:05:00 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:05:00 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:05:15 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:05:15 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:05:15 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d5dad2587e5988ac2d90a5d99698a80c697d10a7a2f01f13db87335dfbc3722`  
		Last Modified: Mon, 30 Nov 2026 20:05:38 GMT  
		Size: 142.7 MB (142663880 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3a87b1646cb3f41531659e386222210869164703d635eaea978a0cef8dffbef`  
		Last Modified: Mon, 30 Nov 2026 20:05:37 GMT  
		Size: 78.0 MB (77986030 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5afe57774b772a0fb5d6b508f1684ec803d0225cdd0ac8bb3b5e7ba6f9af400`  
		Last Modified: Mon, 30 Nov 2026 20:05:34 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:1433a67ed1b81c1bdca532936fa3aaa257dea6b9538798124a53e41cf3be03d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7419038 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8687bac4ba2d2c1d4c71a9ef0f360d1d19932fd4f80b0b2a15c33168a1b06d6`

```dockerfile
```

-	Layers:
	-	`sha256:dd3ee0874d977049916acd20bad04bfcb732c7c9e03bd81d5d5b7aab9f7e4b10`  
		Last Modified: Mon, 30 Nov 2026 20:05:34 GMT  
		Size: 7.4 MB (7404558 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2e59d48394cb64f456a3852c6e878c37c848e023392e0c71eba33e63e9d0aca7`  
		Last Modified: Mon, 30 Nov 2026 20:05:34 GMT  
		Size: 14.5 KB (14480 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:d2cf2238dbe0a12fbeda846cb2ee3534cfd39a9965a29f1efcbd43c7502fe0ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **268.5 MB (268517187 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2210bec33b6c4edd2f20d689f98b20516a2fcaaaf5ca3e7c349592cf4c8e03a7`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:44:27 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:44:27 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:44:27 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:44:27 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:44:27 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:56:55 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:56:56 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:56:56 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15c8bb25b73191121aa18b59159e6d1b8fa9f79539e8c2ccaca49d3f31070a15`  
		Last Modified: Mon, 30 Nov 2026 20:48:34 GMT  
		Size: 132.3 MB (132316316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba7f2e5d137f5a797062ea9bd573494ad57464e6e41e2375f496c90080d28a91`  
		Last Modified: Mon, 30 Nov 2026 20:57:36 GMT  
		Size: 83.8 MB (83831722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:809886c3b43812f53a44d940dfda9ccd4eb0de0f987a52afc304ac7f16388836`  
		Last Modified: Mon, 30 Nov 2026 20:57:34 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:124a2fb611de69011a165b98eb897edb43346df78506c8654584ee2d3833457f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7415939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bddc35feae4891bef4b7a67e1664f3648b38e7517099b7f59b2dc33b1f262ec2`

```dockerfile
```

-	Layers:
	-	`sha256:07589f3851f713678ea0a381bb749aef206e46e6403726f8e654004c16d5fe44`  
		Last Modified: Mon, 30 Nov 2026 20:57:34 GMT  
		Size: 7.4 MB (7401528 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:521b13acd534802549f7efcdb44c68abfa4f4da98079aaa94ee5040c969b49bf`  
		Last Modified: Mon, 30 Nov 2026 20:57:33 GMT  
		Size: 14.4 KB (14411 bytes)  
		MIME: application/vnd.in-toto+json
