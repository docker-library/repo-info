## `clojure:temurin-17-lein-2.13.1-trixie`

```console
$ docker pull clojure@sha256:88d89615e5b7d35424e6e4c8608d467212b82a76fb1ac238a5449e2d8664ceec
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-lein-2.13.1-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:316ad711c4c3cbc091d53f05dbbb0e74d68fe60a22180103a1d5df9d847df565
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.0 MB (219037857 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0bb482f78cf8a3bc4231649fc7ac970d710c059a300afcead7b5b59ee83bec90`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:14:23 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:14:23 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:14:23 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:14:23 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:14:23 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:14:23 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:15:36 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:15:36 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:15:36 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:15:37 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:15:37 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:15:37 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:15:37 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f2f7241b59fa072d01cdff74302060ef8dd0e439c3269eaf9bd6c31d0869969`  
		Last Modified: Sat, 19 Dec 2026 03:16:29 GMT  
		Size: 146.1 MB (146114256 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5de952eabeb6ee436468e1a8ad03244308642fa89abda554f4b4a43fa30e9019`  
		Last Modified: Sat, 19 Dec 2026 03:16:27 GMT  
		Size: 18.9 MB (18903483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31339895da519c1fc6c168a1aab5ca9ca3b35c233a1d76973443e614c5b0c13d`  
		Last Modified: Sat, 19 Dec 2026 03:16:26 GMT  
		Size: 4.5 MB (4515196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e1a6d9a67be591d0e87dba6f9e79eb655640e9cf9dbd60048e0a1c8433a9434`  
		Last Modified: Sat, 19 Dec 2026 03:16:26 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:6cd9c13c3e3d9a61bd2cb2540fdf4b1272a9009f07399a428d7d833e430133c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3876272 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68f53cb9464d8e0203bbaab0484c1b95ae9635b2795d1f6f62cbecde64ac23f2`

```dockerfile
```

-	Layers:
	-	`sha256:97e526335497bd26f9d9fc728989b7beaa672f2cce27a143a3d0854dfef7782d`  
		Last Modified: Sat, 19 Dec 2026 03:16:26 GMT  
		Size: 3.9 MB (3857958 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a45acb9c269aedc17a5cedbf6c609007eb1829286861b576a3c7888e3d407f9e`  
		Last Modified: Sat, 19 Dec 2026 03:16:26 GMT  
		Size: 18.3 KB (18314 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-lein-2.13.1-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:208d76b360194f23b5206cfd5543018ae41fa3aa95e2109c9435d8b8f5fff8eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **218.2 MB (218241271 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aca2911afbc38421d40ef44750e7f199130df497d70ba000e2054a97eeb809b1`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:26:20 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:26:20 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:26:20 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:26:20 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:26:20 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:26:20 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:27:34 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:27:34 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:27:34 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:27:36 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:27:36 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:27:36 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:27:36 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d9a0eb0d24735bfb232c97ea09ad3ce80485eb782ed56aee25d03704b9fe1a7`  
		Last Modified: Sat, 19 Dec 2026 03:29:15 GMT  
		Size: 145.0 MB (144994587 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03aa83e14bcf13675bd5ba734a2b672c9552f03784bc90db7c7f4b7898362ff1`  
		Last Modified: Sat, 19 Dec 2026 03:29:12 GMT  
		Size: 18.9 MB (18862455 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56b37f3d12d637af6ac0b2c371fc1d789dcc01669287500bda2a734dc20ea9ef`  
		Last Modified: Sat, 19 Dec 2026 03:29:12 GMT  
		Size: 4.5 MB (4515236 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8894e232d2cbe9cff570c2d7237c6af19f7fc689e1398c747e9120c97ab294d`  
		Last Modified: Sat, 19 Dec 2026 03:29:11 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:40d31399f12a615fd51b0c6b39bf377b6577c0ac76c0ddd053eb1474357d478f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3876661 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:96f62d15a8f5d7c4a52c3bb9c8e305ab7afa3867719353061607408de3db74ce`

```dockerfile
```

-	Layers:
	-	`sha256:31ce73a6f0d8f45f2ef96b382ca6c545bfec5cb1661bf24590a83d8ee769dc2b`  
		Last Modified: Sat, 19 Dec 2026 03:29:11 GMT  
		Size: 3.9 MB (3858226 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5b00b93a5d0c1c8674a238ce3701ec30be253664171282ad562091348d79f29e`  
		Last Modified: Sat, 19 Dec 2026 03:29:11 GMT  
		Size: 18.4 KB (18435 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-lein-2.13.1-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:9b1d0fe7a1bbfe21a244250424ba4d13eb4e6550a9e7f2c322abdb75112060ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **221.6 MB (221589441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c3f84a2e0867fa986acd0d71695638ec7865046d430c9a67234788636e86ab1`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:09:12 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 08:09:12 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 08:09:12 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:09:12 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 08:09:12 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 08:09:13 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 08:11:39 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 08:11:39 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 08:11:39 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 08:11:42 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 08:11:43 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 08:11:43 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 08:11:43 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3be4136c16389a999318e1e0c082c544bcd961db14cb25d03790a664a6a5e666`  
		Last Modified: Wed, 02 Dec 2026 08:12:23 GMT  
		Size: 144.9 MB (144893050 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797365ec362e1634d1a4bf2e0ce4c2b5c3b9f83e586fcdba41f620d5a6de0a81`  
		Last Modified: Wed, 02 Dec 2026 08:12:21 GMT  
		Size: 19.0 MB (18950408 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc2a7a8ed130899762c789f2f196dc779d0ae6191cef0d3eea22c9111d4a0281`  
		Last Modified: Wed, 02 Dec 2026 08:12:20 GMT  
		Size: 4.5 MB (4515212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:702f118e0a6f597a989fe046a90a2834b767742bcee46db693f558607380e80b`  
		Last Modified: Wed, 02 Dec 2026 08:12:19 GMT  
		Size: 894.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:8e69359e6d25ceaae90e85745ec3f3ca2f8148b5733ada0fd3cd0a6d35aeaac1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3843806 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e64c60ad76968e4f219dc1e035d82b37cbb957415c7e090b46408f45672a462`

```dockerfile
```

-	Layers:
	-	`sha256:a79304827a9eb1f1a1d89739c533d0d48ddabd457fc291ba50c101149c052034`  
		Last Modified: Wed, 02 Dec 2026 08:12:20 GMT  
		Size: 3.8 MB (3825448 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d750823992e6bb0acedbdc8ffbbe84504db6dac1361cc780f00bbb47929cfee7`  
		Last Modified: Wed, 02 Dec 2026 08:12:19 GMT  
		Size: 18.4 KB (18358 bytes)  
		MIME: application/vnd.in-toto+json
