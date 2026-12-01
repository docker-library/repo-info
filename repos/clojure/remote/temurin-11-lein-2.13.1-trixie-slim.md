## `clojure:temurin-11-lein-2.13.1-trixie-slim`

```console
$ docker pull clojure@sha256:5dc2c54205672490ffb0c82d481a904ef6b0be5753f61ecf2f3deb94b37a39b2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-lein-2.13.1-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:b58be3d3ac0609a1c4b0e92980ef504ef5a91546907ebb29b851b4998de1d9e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **197.1 MB (197055977 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:905c9c11ac8ba9e0157724c9b6429a64401e7dc3af6cc79bc704440003c7ef8f`
-	Default Command: `["lein","repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:00:24 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:00:24 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:00:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:00:24 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:00:24 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:10:42 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:12:04 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:12:04 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:12:04 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:12:07 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:12:07 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcb80fa6e987cd7604d60da9708e7dde9d8531f293514408bdd914744159960a`  
		Last Modified: Mon, 30 Nov 2026 20:01:12 GMT  
		Size: 145.9 MB (145945531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21398a4daecd74bf4de3874ab22bc0637d56e4b0cec8af74ef67849c2ab0ca70`  
		Last Modified: Mon, 30 Nov 2026 20:12:17 GMT  
		Size: 16.8 MB (16753007 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8dea6bdc336f308085238434316fcc9996cbb3cf62904d3ae079ec04ae4de348`  
		Last Modified: Mon, 30 Nov 2026 20:12:17 GMT  
		Size: 4.5 MB (4515225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:cb580cfb281c97ee4506162d0c1a8fe47b2f32fede792c24fcad2f4773208e37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2406703 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a4b8c3a557bbd323b8e352c902ecc2c08dc48ad30db90107976646fd462ae7e`

```dockerfile
```

-	Layers:
	-	`sha256:1ddae4a4bcea849726d865fddbbf8143149fc1dc59f61bc53fdb854b2882b4b6`  
		Last Modified: Mon, 30 Nov 2026 20:12:17 GMT  
		Size: 2.4 MB (2391298 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:da42988d32ec1ab2341b83e32e85b6b90b8d393d13921e47f66edf86430c79cf`  
		Last Modified: Mon, 30 Nov 2026 20:12:17 GMT  
		Size: 15.4 KB (15405 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-lein-2.13.1-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:85cd4dc8d2f63697c07a599bf7f5fe1c0a2443c4fbd83f2813df31becf61c89f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.1 MB (194095149 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cdd72e7c886e2556a8ce92e83aa1e44735449b5c498fca98cef00c97b5a76072`
-	Default Command: `["lein","repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 19:55:57 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:55:57 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 19:55:57 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:55:57 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 19:55:57 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:04:50 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:06:14 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:06:14 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:06:14 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:06:15 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:06:15 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2e1c211d342c8044aaa89239dc8542de99593fc00f30fa72001a7fbd0e41039`  
		Last Modified: Mon, 30 Nov 2026 19:56:58 GMT  
		Size: 142.7 MB (142663881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c5bc48f4bf06ef9049c5f70d7b068fd4640b65931e3c264e8d811956033bc40`  
		Last Modified: Mon, 30 Nov 2026 20:06:27 GMT  
		Size: 16.7 MB (16718020 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c830bc7f8901fe2e6f0ba7ad9a82d82cf7c8e27d7337b7fa4909a22a41d952de`  
		Last Modified: Mon, 30 Nov 2026 20:06:26 GMT  
		Size: 4.5 MB (4515182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:b3725f4fb3bb6469d79285780159eba04b27ada525e77c7480f378e3551baead
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2407050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a426f167475945a182e55f980630f47a8aa0969bc64345e5a6494d47b56b17bf`

```dockerfile
```

-	Layers:
	-	`sha256:ce6754981ab37a8b90d243f788ee2bb1f3ec68a6ad5f0fab07c09db16187ae39`  
		Last Modified: Mon, 30 Nov 2026 20:06:26 GMT  
		Size: 2.4 MB (2391526 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a90c9da0eeb4b492af8b53577b95101a16f22eb70c4c6c34b079e8cee1b1ea0d`  
		Last Modified: Mon, 30 Nov 2026 20:06:26 GMT  
		Size: 15.5 KB (15524 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-lein-2.13.1-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:e040e87d3650fb36b8470a5a38a897b1bfebbcf28a241c494fc89bfad7a361b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **187.3 MB (187262744 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd07d8cbec8862aa1b77f7c15d21f6970cc1513fc55354877d8b18d7a5b32b77`
-	Default Command: `["lein","repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:52:15 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:52:15 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:52:15 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:52:15 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:52:15 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:52:15 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:55:28 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:55:28 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:55:28 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:55:32 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:55:32 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:813df1bd343e278854f00bb36085daf167a513f19ca3ce523a67ebdc0b90b27b`  
		Last Modified: Mon, 30 Nov 2026 20:56:08 GMT  
		Size: 132.3 MB (132316290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9745646ee89394ed6ba6f40ad99507d9123232ce81162f9514d54bb160b5abe`  
		Last Modified: Mon, 30 Nov 2026 20:56:05 GMT  
		Size: 16.8 MB (16778592 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac7fc257a785a468372b4c8edc52f38948a21521dce76c044e2b4b8c5e670932`  
		Last Modified: Mon, 30 Nov 2026 20:56:05 GMT  
		Size: 4.5 MB (4515191 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:933f090c34b3573c543d7110b409c12d046286c5a791a54f5febf05043cc2055
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2406821 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee013ffa49387f41a6615587add2ce4611bb8e8ca74c5fb984dcc4a87afdda69`

```dockerfile
```

-	Layers:
	-	`sha256:d1bc8c28b81a2aabfd41c96bbd13dea40d716d916a9b8a74a2469e8246ba54ad`  
		Last Modified: Mon, 30 Nov 2026 20:56:04 GMT  
		Size: 2.4 MB (2390417 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7ca091a462b04bbf3db56c105e31581c70ac218d67c7e0c91f809463b6fda822`  
		Last Modified: Mon, 30 Nov 2026 20:56:04 GMT  
		Size: 16.4 KB (16404 bytes)  
		MIME: application/vnd.in-toto+json
