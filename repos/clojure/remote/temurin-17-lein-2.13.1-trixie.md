## `clojure:temurin-17-lein-2.13.1-trixie`

```console
$ docker pull clojure@sha256:8f0d65870e3f80dbb70e6df7fd15df76b6222f3ca0d524797bb48c5f0bcf3666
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
$ docker pull clojure@sha256:8682dd336c84b712eba556815e56cbeabf5d1b546bf00495ae1717b22604fc6d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **221.7 MB (221680134 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3048df17a39bcd60fabdf50fb4e76b02b9b4eae56e0e22cfb490129272577eb7`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:22:05 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:22:05 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:22:05 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:22:05 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 10:22:05 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 10:22:06 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 10:24:45 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 10:24:45 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 10:24:45 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 10:24:48 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 10:24:48 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 10:24:48 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 10:24:48 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3088b4d739964053a820eb3703c25b621edb06782c5084d70c8c0aa02edbafb4`  
		Last Modified: Sat, 19 Dec 2026 10:26:06 GMT  
		Size: 144.9 MB (144893052 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9288fd546097b431b3402f65c653e3ec7197d13d03eb3d981ebe138f309d7cf`  
		Last Modified: Sat, 19 Dec 2026 10:26:02 GMT  
		Size: 19.0 MB (18957933 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e80b0ae3bfffd95e4c836c0dce16f5d2e771a6e8eea62277f11592c52f2fa867`  
		Last Modified: Sat, 19 Dec 2026 10:26:01 GMT  
		Size: 4.5 MB (4515221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e878a525a073fd4055003b4170726c1863e15fd6893f304cef6aaf8b8e9cc64`  
		Last Modified: Sat, 19 Dec 2026 10:26:01 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:ca84d89793c89922790d5f66bede32da65d7d4378b80a0f596d556143cec3ea2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3876234 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fea49c7a1132ebbf80b47e23c3caf87af76e1f4e59a8a784a9bd9c1e3b7044cb`

```dockerfile
```

-	Layers:
	-	`sha256:71cee7c0d5d6791b3fa97ddfe221199bc7c93f10878cdd95e2c90a31444c5e16`  
		Last Modified: Sat, 19 Dec 2026 10:26:01 GMT  
		Size: 3.9 MB (3857876 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0df5bfd34b96e6dfa01e930dd61117c02f30dc531573cc5f1511f50fc382397c`  
		Last Modified: Sat, 19 Dec 2026 10:26:01 GMT  
		Size: 18.4 KB (18358 bytes)  
		MIME: application/vnd.in-toto+json
