## `clojure:temurin-21-lein-2.13.1-trixie-slim`

```console
$ docker pull clojure@sha256:83502c25b061fe0be2df71b0fc7bde0934db0ef0cf239148bf725c834c2f4c62
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-lein-2.13.1-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:84221dc7d21e5b8f0722ba75c51beca19fd27585764a3e7335ff13a7f3af7903
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **209.6 MB (209552068 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7ddd682c005ae7a4751ceb5ec6748e2fe3c165aa3d922f711ee69a0829e0e9a`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:33:35 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:33:35 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:33:35 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:33:35 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:33:35 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:33:35 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:34:49 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:34:49 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:34:49 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:34:51 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:34:51 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:34:51 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:34:51 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e24b8ea5111b29b2d1897d644931873445055f8ccafe3fc0899e5dea17bc99e4`  
		Last Modified: Wed, 02 Dec 2026 06:35:15 GMT  
		Size: 158.4 MB (158440933 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9abcc4bda6906bf1a29ef9bc45f198aa1484ca9a82bf6ce73193fd6e032fc30`  
		Last Modified: Wed, 02 Dec 2026 06:35:12 GMT  
		Size: 16.8 MB (16752803 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c3cc8327a7b2fdf68ef614ea1fb9f15ba4e4feb4530cb5f77f26ed9de1b28a3`  
		Last Modified: Wed, 02 Dec 2026 06:35:11 GMT  
		Size: 4.5 MB (4515220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d622586d9f2ac8f1217ed6f973930abc7677e03c37760ea1e4f881d65684f767`  
		Last Modified: Wed, 02 Dec 2026 06:35:11 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:caaeb55d2a050bfe743a961e4950630053b6322ce07f745f422f6c1ab66a7e1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2391983 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:24daab88e40948fbaf485a211fec4ba65f5c86145643dd469896378b789f1fc3`

```dockerfile
```

-	Layers:
	-	`sha256:d343b1c3528c4d2851a45e738d8cd0c8873442093e93bc4b995addfa19744695`  
		Last Modified: Wed, 02 Dec 2026 06:35:11 GMT  
		Size: 2.4 MB (2373634 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:59aa5b41b09c3a075cef860a172cd69f110b5c1431dd0d19a8971bcb2a6c8148`  
		Last Modified: Wed, 02 Dec 2026 06:35:11 GMT  
		Size: 18.3 KB (18349 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-lein-2.13.1-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:2f37106309c8dea0d9abc5106eecfe88adaa5a8a20d3d82f89ff5104ed9c325a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **208.2 MB (208152743 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c3ecd08846ff0a03bee5bdd0b8a0a82d72abc0408353eccea38c68d82d30481`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:33:52 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:33:52 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:33:52 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:33:52 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:33:52 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:33:52 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:35:09 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:35:09 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:35:09 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:35:11 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:35:11 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:35:11 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:35:11 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4df41664faf251d9d471344c18e040fbbbeeaada84cc8fc7a73ee360f3d6e0b6`  
		Last Modified: Wed, 02 Dec 2026 06:35:33 GMT  
		Size: 156.7 MB (156720668 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bce4a127ecbb479db15df70b3837f97a25f3462e97877a7112ce8ee91002c37e`  
		Last Modified: Wed, 02 Dec 2026 06:35:30 GMT  
		Size: 16.7 MB (16717902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c81112340855526b93388d0bb372b08ff49784fc4efde6e925bd858e53600df3`  
		Last Modified: Wed, 02 Dec 2026 06:35:30 GMT  
		Size: 4.5 MB (4515208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5201b333e1eeb523cb34e829ddbb2b113c794ba1920cb701818422cb02613675`  
		Last Modified: Wed, 02 Dec 2026 06:35:29 GMT  
		Size: 899.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:9b4845018eb8cf785e5a47d1162734412a79ecfc2a00118462d43b66039ec757
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2391714 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bca68377710a209584d7f0e237bbe4481e5c54527cfe879069580db89f8e2a52`

```dockerfile
```

-	Layers:
	-	`sha256:68a26564849153a349c98ab869c80070492109642b446b83b7d3842929812b58`  
		Last Modified: Wed, 02 Dec 2026 06:35:30 GMT  
		Size: 2.4 MB (2373244 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:86f9fb5d6e8e62ed9008dc58111bff794eb765a10790d036ed52e83309b1d5d1`  
		Last Modified: Wed, 02 Dec 2026 06:35:29 GMT  
		Size: 18.5 KB (18470 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-lein-2.13.1-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:23ec379daf2fa706f581a6c40a6a571369a79800c526852a2b9b5b0b6a045a17
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **212.5 MB (212544714 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78ae8e1871bc16b824b17c7993c3d3fdbf04a7d338727f37633eb50c101f9956`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 23:01:43 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:01:43 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:01:43 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:01:43 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 23:01:43 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 23:01:43 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:05:45 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 23:05:45 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 23:05:45 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 23:05:50 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 23:05:51 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:05:51 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:05:51 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19ab13fd8982888e64be1861fdc42359a17784799782c6bbb677b856aab43cee`  
		Last Modified: Mon, 30 Nov 2026 23:06:44 GMT  
		Size: 157.6 MB (157596457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fefda4b61b905f49580dbbd03509061ed7f939e6849bbf0fd166840c8893394`  
		Last Modified: Mon, 30 Nov 2026 23:06:41 GMT  
		Size: 16.8 MB (16779461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dadca43bffa19b5058db491824c7d7ce06411eb4a1aecbb1323aa61e66ee31e4`  
		Last Modified: Mon, 30 Nov 2026 23:06:40 GMT  
		Size: 4.5 MB (4515227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f55b8f9166a0752c5e9b909546df318ca2e1e3417a5af0c679189dc72154fd7`  
		Last Modified: Mon, 30 Nov 2026 23:06:40 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:1e0514b657de86b8045906f525ac7f52b6235098d96431f18db3d6dab8f69e04
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2391761 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd425e405f295495ab9d963213e0e769da71672a60dc6a922d9d76d45da0ee9a`

```dockerfile
```

-	Layers:
	-	`sha256:8b66a635b27e8bd1c2eea5a1cea5947fa19da7fc47100837e777d35280d067bd`  
		Last Modified: Mon, 30 Nov 2026 23:06:40 GMT  
		Size: 2.4 MB (2373368 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2c4827d93fae9d31a2c00a1dbd00cef3411b8539626184c73628ede5f03d671a`  
		Last Modified: Mon, 30 Nov 2026 23:06:39 GMT  
		Size: 18.4 KB (18393 bytes)  
		MIME: application/vnd.in-toto+json
