## `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm-slim`

```console
$ docker pull clojure@sha256:b50ae24371195277f41d12ed37f82dbcc1530965dc6260c058751c0661179aa9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:227c05dcf89d2c0c9cc100b9ea526ba5cb318629117b19cbbaad1845d1fb65a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **150.0 MB (149967866 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b776f66c53466330368fad9d1ce0d7af8c337e98f12962b9dda6198c90b559e5`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:30:02 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:30:02 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:30:02 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:30:02 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:30:02 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:30:17 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:30:17 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:30:17 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e1b0ecc6f64feb43fd429e35832a17737498a082b103956519c9ebed98be674`  
		Last Modified: Wed, 02 Dec 2026 06:30:34 GMT  
		Size: 55.2 MB (55210255 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8837a9d319b7f776601871eae5a31eed8aeed98eb53714fdafdda728fe1660c`  
		Last Modified: Wed, 02 Dec 2026 06:30:34 GMT  
		Size: 66.5 MB (66509008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a48eb3c114eec6d2e1ad2a7d9f8a45d454bc1a2e1bd305f74a4a8976829007c9`  
		Last Modified: Wed, 02 Dec 2026 06:30:31 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:297d937adec7e9ba825938a6ba787a253282428576e22fe9b395d033b9dd9943
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5252889 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c17d186e9fb79480e0b2a73cf68e524d0161a1c82901bc8fd7e50d47f4f5c45b`

```dockerfile
```

-	Layers:
	-	`sha256:97f2d4464a7113993a3dacb9893f33b980fc8117f3e74d0c6d72cb1465b496cc`  
		Last Modified: Wed, 02 Dec 2026 06:30:31 GMT  
		Size: 5.2 MB (5238487 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dc3951e15764f50efeb6e69bf1d1942a6a588c75081f3c85ef1300ca6e8142d8`  
		Last Modified: Wed, 02 Dec 2026 06:30:31 GMT  
		Size: 14.4 KB (14402 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:ff6a995ff54481de9b094dbeeb3e3dd43b465b972f5584d2f1a80c887b73af38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.9 MB (148948463 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:05ec8aa6cec7977a9daa9f22e7a499456953d146b2437f073adc7cdcbc61c225`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:30:28 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:30:28 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:30:28 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:30:28 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:30:28 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:30:43 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:30:43 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:30:43 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32755ec933befe88891de78799b5354ffbcca1e5579b33dddcae66cfe1518d52`  
		Last Modified: Wed, 02 Dec 2026 06:31:01 GMT  
		Size: 54.3 MB (54306553 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c93867586b223705d4d5aef57021c7e3ab659eac407039cebee8df9bd94ba87e`  
		Last Modified: Wed, 02 Dec 2026 06:31:01 GMT  
		Size: 66.5 MB (66496960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61c03241c6f309718e01cbc22450529f6c6ad91404a482c1f98a405e5058b919`  
		Last Modified: Wed, 02 Dec 2026 06:30:58 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:8af7f98bc5ff2fd800d431f5964d0d316842fea71e31a6595bf407f6a8decf7f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5259468 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6534c5529b6cdffed9809a5bc43412f7def94b2582980499f695be243053e924`

```dockerfile
```

-	Layers:
	-	`sha256:0ec0bbd6a15ac1db6967ff71838faf0bc9d5442440ad9d9903c813b4bac35aa1`  
		Last Modified: Wed, 02 Dec 2026 06:30:59 GMT  
		Size: 5.2 MB (5244948 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de4d345bce514f9d1929826efd278bbbae285a5897a91ae2adf359dc2a7666ce`  
		Last Modified: Wed, 02 Dec 2026 06:30:58 GMT  
		Size: 14.5 KB (14520 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:db9c3fc9df1b12e3c5c56d785f2095329c618b451175a759d9aec39f1ca99b49
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **157.1 MB (157142767 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c1cac040b4e743cb6f2ae6f76ea900d7b0d6c5a954536ed50b746aae8775c0e`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:39:09 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:39:09 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:39:09 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:39:09 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:39:10 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:40:08 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:40:08 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:40:08 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f18f5fdf76cbe5a2657aa8a7a5840693cbf0cc1cf03669f8923a92c2768001e`  
		Last Modified: Mon, 30 Nov 2026 20:40:49 GMT  
		Size: 52.7 MB (52706472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d11e3dc9a5366c7945495af1a30f38dd6a8674bf187a7a32e02e1e974c97fa4c`  
		Last Modified: Mon, 30 Nov 2026 20:40:50 GMT  
		Size: 72.3 MB (72342146 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98d47ad4adda04ac205e05bf58d31b5c77cb846d91113042c97023cb304af099`  
		Last Modified: Mon, 30 Nov 2026 20:40:46 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:2b25b0a5a7ad5b64d78793b1c8aabb3fe9f224f32540365d9d1f64f5a39a5aae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5258689 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4d963d33755489077f3d72211b9c1077cbcf061ae0487553eb8248841dcb5e9f`

```dockerfile
```

-	Layers:
	-	`sha256:73ac7fe2c148d9c6595d7993be37b2f10fec16dcd08f47fd6137e79e909ce1a4`  
		Last Modified: Wed, 02 Dec 2026 07:50:54 GMT  
		Size: 5.2 MB (5244240 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cdc38f4d4fc8edaa58eb9311eac4267af171ca3b15c747e6bc026f33cb929623`  
		Last Modified: Wed, 02 Dec 2026 07:50:54 GMT  
		Size: 14.4 KB (14449 bytes)  
		MIME: application/vnd.in-toto+json
