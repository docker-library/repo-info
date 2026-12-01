## `clojure:temurin-21-lein-2.13.1-trixie-slim`

```console
$ docker pull clojure@sha256:2fead47b5e2a6f63fde19be688ef3978076a22251233fbab04d4b3633417a21c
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
$ docker pull clojure@sha256:ef5c8b317f99388b5479cd2961d65e98a7f6c7265cb61b4b0d96342f99a0888f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **209.6 MB (209551782 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35d1ff51bb23c45f1feb57351d759f80004e3dcac62f2cb466e6b662a82eb380`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:14:02 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:14:02 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:14:02 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:14:02 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:14:02 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:14:02 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:15:19 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:15:19 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:15:19 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:15:21 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:15:21 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:15:21 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:15:21 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e020e8be047350558d24c965885460d52e330cd5eb55b84af63d660adedf6b8`  
		Last Modified: Mon, 30 Nov 2026 20:15:40 GMT  
		Size: 158.4 MB (158440885 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2bedf54e302087f9ccdc983400cd807c36dc2163da61340ef7f1d215adca4de`  
		Last Modified: Mon, 30 Nov 2026 20:15:38 GMT  
		Size: 16.8 MB (16752572 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:352492824fc9bc235d370b8542c785b0a8e19e3f401bd6795ab08c6c7d1f1dac`  
		Last Modified: Mon, 30 Nov 2026 20:15:37 GMT  
		Size: 4.5 MB (4515215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a62bf75fece4281d225eb14cf90738e2023a87dba5cf995b3e1bffda9c11916e`  
		Last Modified: Mon, 30 Nov 2026 20:15:37 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:e84727f01e2b9df3dd26cf4a3bcb90901e23312bae8a69b22e1e11601783e03d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2391983 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0882a393a83febf688875c92e10982a4189b61bfdaa80de79e25beab299dddc`

```dockerfile
```

-	Layers:
	-	`sha256:376bb4c6c7e91b13fdbc22ee531dc8e8ecb606b10e6b76fa0a74c1cc3818aa50`  
		Last Modified: Mon, 30 Nov 2026 20:15:37 GMT  
		Size: 2.4 MB (2373634 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f4b653462a866ed37d171f10ed8f9c3b08786bd683e37bf57508a6fbd773c704`  
		Last Modified: Mon, 30 Nov 2026 20:15:37 GMT  
		Size: 18.3 KB (18349 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-lein-2.13.1-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:67b9c442dbdb1e884ccb85eb9d8709aacc60d7b751a2e239fe8ba7a68ff8135b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **208.2 MB (208152733 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:feba5a9fc43701972dd591459cb5c54853c1423018cf49164a07baa9ab807a8a`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:08:00 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:08:00 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:08:00 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:08:00 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:08:00 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:08:00 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:09:22 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:09:22 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:09:22 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:09:24 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:09:24 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:09:24 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:09:24 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40561b64d1b10d0ce770770fb10ab5679c8200b499df77eb7e177a3fb61fb376`  
		Last Modified: Mon, 30 Nov 2026 20:09:47 GMT  
		Size: 156.7 MB (156720678 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec8501087062fade83bd26770ca0f232d2338661ae89dc2cf612fecab06ed051`  
		Last Modified: Mon, 30 Nov 2026 20:09:43 GMT  
		Size: 16.7 MB (16717925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2512d9e8ea1d91dc428c9d252b416ca3227297bd1e1ef481fccc4bf4ac51878`  
		Last Modified: Mon, 30 Nov 2026 20:09:43 GMT  
		Size: 4.5 MB (4515168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5173274679c2b8aaa3424dd83dd2ea22b29998d6fbbf01ed678d564e9cf013db`  
		Last Modified: Mon, 30 Nov 2026 20:09:43 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:52a387f3308cb85999ab29bdfb8da9d41f97c0ed199f19beda4fecf6c53558c7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2391714 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:411ca1a3fa71405a9324999eb43273ef86eb7f2a0b923a8ac0d26a16819a709b`

```dockerfile
```

-	Layers:
	-	`sha256:11a37b9062f3e331ee8bfac277bff86bf43e968f20f95602be1fde7d585c36f3`  
		Last Modified: Mon, 30 Nov 2026 20:09:43 GMT  
		Size: 2.4 MB (2373244 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:57724eb50a335b114318210adfe22b3a4be035d6171a0d1f6b67228caa5b30bd`  
		Last Modified: Mon, 30 Nov 2026 20:09:43 GMT  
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
