## `clojure:temurin-17-lein-2.13.1-bookworm-slim`

```console
$ docker pull clojure@sha256:3ab15f785512b977c805bc7a52598a81e7d6ef1473a7f71d3e75253e15aefa7c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-lein-2.13.1-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:48ae0cc450dd6e78a175d5ef24434f2d197613e694f2bd810d1ddba387b6ef99
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **197.0 MB (196963140 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:623722d4e42adc72b3c4db1291d7908defd0e7c1bf375884a8a8dcd0533ce6c2`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:12:11 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:12:11 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:12:11 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:12:11 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:12:11 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:12:11 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:13:26 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:13:26 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:13:26 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:13:27 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:13:27 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:13:27 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:13:27 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c45ac111a2683921fa1344a0ac5dc19a6178bc1e5fe3101d004d5e356c898134`  
		Last Modified: Mon, 30 Nov 2026 20:13:46 GMT  
		Size: 146.1 MB (146113424 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f67893416269c765dae1fd18aad73680add6e03bc918fc18eb2095a22b7cd979`  
		Last Modified: Mon, 30 Nov 2026 20:13:44 GMT  
		Size: 18.1 MB (18085652 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc9950937b8b7490cb36bc601f6b13048d11665050a89237400cc5f0e3750106`  
		Last Modified: Mon, 30 Nov 2026 20:13:43 GMT  
		Size: 4.5 MB (4515175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d55ba7725d311713911ddfc912ba18845823e63ad7369ab93745f1183580da6`  
		Last Modified: Mon, 30 Nov 2026 20:13:43 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:b9dcd24c8a1ad631024ecef42424c741167d9261e948fe3ade532e5d37498d45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2754692 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dbf2e9743c9d8e9ada0518c2a2a5270a29d7c97aecdfd53d17b86628af72a15a`

```dockerfile
```

-	Layers:
	-	`sha256:00e3e473dd2463cf64e59b5c659abc11a95de1588c2f630cd8dd46a38f958db1`  
		Last Modified: Mon, 30 Nov 2026 20:13:43 GMT  
		Size: 2.7 MB (2736323 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3476bee2354fa9cc98fff1baa1eb86ebf2abf45a21532aa095b3835861180c49`  
		Last Modified: Mon, 30 Nov 2026 20:13:43 GMT  
		Size: 18.4 KB (18369 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-lein-2.13.1-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:4b313c383337f25e421066d512118ca2c12303976cefb27e5cb74d69fbb14c0e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **195.6 MB (195570511 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ff801c0b17af8e8067a28dc75558ceb668bd4a85faef6560cba1e9e4a11f8c7`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:06:10 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:06:10 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:06:10 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:06:10 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:06:10 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:06:10 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:07:24 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:07:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:07:24 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:07:26 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:07:26 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:07:26 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:07:26 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3b5c302013b7cbeee4488d16e1dd8bc8d7c85916ab2b041368e3e0edb0716da`  
		Last Modified: Mon, 30 Nov 2026 20:07:46 GMT  
		Size: 145.0 MB (144994537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad37fd0e86dabfe299efda6409611b8b7b3783e6959d541051b4dd8ba9c6a908`  
		Last Modified: Mon, 30 Nov 2026 20:07:44 GMT  
		Size: 17.9 MB (17915560 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9733c42e9070d97412e264695703495f9444da5fd05cadacbf3388e3e82d26a`  
		Last Modified: Mon, 30 Nov 2026 20:07:43 GMT  
		Size: 4.5 MB (4515181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3ad1c4ea4ce9546a9a1dff0ad89a1b9207c885c723d5fe80a69c92c0503f4b1`  
		Last Modified: Mon, 30 Nov 2026 20:07:43 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:ca19e5f23eb17f01fa0a8ae898fd65a5d8a4c1a7ae2afa6e09acd723f374b449
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2754428 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a48df65afaeaeb43ed1d021a646112fdd3327cdaa8d1eadeb9833886f2860066`

```dockerfile
```

-	Layers:
	-	`sha256:b0b15b0b26fe846f09649933125f00045ac8ab5d86a2816b82dd17a4c16bac6a`  
		Last Modified: Mon, 30 Nov 2026 20:07:43 GMT  
		Size: 2.7 MB (2735938 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:093d860b17212437466ce4efa66f63bae018373769b7b2aaee3b05421c126446`  
		Last Modified: Mon, 30 Nov 2026 20:07:42 GMT  
		Size: 18.5 KB (18490 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-lein-2.13.1-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:e37666f3bdfdb20ef98379400bf3daaac2c08e52f7eb19d4502db35bdae80b4c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **199.8 MB (199781663 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3b02d1493cf4f9d524e789db9d7337e8f373f7ce5b86f2f221414ff4b277a483`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 21:00:55 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 21:00:55 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 21:00:55 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 21:00:55 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 21:00:55 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 21:00:56 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 21:03:37 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 21:03:37 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 21:03:37 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 21:03:40 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 21:03:41 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 21:03:41 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 21:03:41 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:083f5d31bb2094b241934e4916b5d3f3df3796ebdf9926bd4f04727bb608154c`  
		Last Modified: Mon, 30 Nov 2026 21:04:20 GMT  
		Size: 144.9 MB (144893067 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:138d8654e7c4841255d44e886e72fe38a1d3663af4a5a2b49f475200e9628ba9`  
		Last Modified: Mon, 30 Nov 2026 21:04:18 GMT  
		Size: 18.3 MB (18278947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6a8026e37ada5165556cf8c4ec3b862ef40924b35d41e21f7624e0a9516e71f`  
		Last Modified: Mon, 30 Nov 2026 21:04:17 GMT  
		Size: 4.5 MB (4515218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8179500855ecf3d431b291f81b5bda732353a3224eea245fff316bce3c0d967f`  
		Last Modified: Mon, 30 Nov 2026 21:04:17 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:4b865e88d059566845346948d800df14c80e49818c330ad15e933954f6f3eeff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2755322 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f1136462d9d253044a2e87c77777a1bac87db701641a22b8b227359c9ea947d2`

```dockerfile
```

-	Layers:
	-	`sha256:8feab0acc90690cc3a5e907100637679fe94b3ce0d93d5db997f20b1897b54da`  
		Last Modified: Mon, 30 Nov 2026 21:04:17 GMT  
		Size: 2.7 MB (2736910 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ad0ceef00ebcea4bd5595da52a5cf88a37f27010bf0bf59ca9e0981f7c127d8f`  
		Last Modified: Mon, 30 Nov 2026 21:04:17 GMT  
		Size: 18.4 KB (18412 bytes)  
		MIME: application/vnd.in-toto+json
