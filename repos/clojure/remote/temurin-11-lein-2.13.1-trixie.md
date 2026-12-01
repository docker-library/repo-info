## `clojure:temurin-11-lein-2.13.1-trixie`

```console
$ docker pull clojure@sha256:f7290ee6030d68c9eedc15aef8ff35afcefea65921a472abad3a34447871601b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-lein-2.13.1-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:8016ba9e2e0dd245c24ace38d424695b2d3e9b361176d2f41b7d64e3b954bc6f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **218.8 MB (218775833 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd12004c83075b11ccb00b89e03a9453d8bdfdafab68fa226bd082b033c86871`
-	Default Command: `["lein","repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:10:52 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:10:52 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:10:52 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:10:52 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:10:52 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:10:52 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:12:15 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:12:15 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:12:15 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:12:17 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:12:17 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2f5ce92e0752d0d94e2b59c892997a34beb254b2ae92511281087a443813ad0`  
		Last Modified: Mon, 30 Nov 2026 20:12:37 GMT  
		Size: 145.9 MB (145945551 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f61c79cee14410b35cf1dfc4873cf6192dc2ed01167b72d87011a97631395a4`  
		Last Modified: Mon, 30 Nov 2026 20:12:34 GMT  
		Size: 18.9 MB (18905741 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa4e332d5a2bba5061276c426b9a79a489ee0431908c0b6db163c588c2624754`  
		Last Modified: Mon, 30 Nov 2026 20:12:34 GMT  
		Size: 4.5 MB (4515221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:5e6c3e9f0620b425d822e6b7d4f7ef650af0205301405029362d4877a14329d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3861543 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b74924181858c8a7785b72af78255d2fbd8378cac29e1261a2823cd8019971a0`

```dockerfile
```

-	Layers:
	-	`sha256:8859619f44216231b3917935e7cd2fa99efbb37a99aa09c7b6a7508affc8b2c5`  
		Last Modified: Mon, 30 Nov 2026 20:12:34 GMT  
		Size: 3.8 MB (3845214 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9ac4ee633ba56d35c28cf13fcbbb55980576ff2c93da50cf11344a64990f8cab`  
		Last Modified: Mon, 30 Nov 2026 20:12:33 GMT  
		Size: 16.3 KB (16329 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-lein-2.13.1-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:089eb07a3b589c4cfb448d13f5d25d7b4840e979d34a94fa90d070754a88ee15
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **215.8 MB (215815189 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:797eff3bef6b63352c8926c5a19bcec84af21dc3b89b82dd7d4ad19a9c2bb4c1`
-	Default Command: `["lein","repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:05:04 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:05:04 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:05:04 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:05:04 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:05:04 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:05:04 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:06:24 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:06:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:06:24 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:06:26 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:06:26 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dad448971d7237476a6e5ea025878e2832a9c0c1b5e99eee67ad402e89011620`  
		Last Modified: Mon, 30 Nov 2026 20:06:46 GMT  
		Size: 142.7 MB (142663866 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05f02de53c0c5ac9720d6c41a49268c63d6571b482b8ec48a59e33d2bbd52cab`  
		Last Modified: Mon, 30 Nov 2026 20:06:44 GMT  
		Size: 18.9 MB (18865985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c2e0f4d1508d933bee792e320f36c46b1e44dd4ec971c7c1af0944bae802b84`  
		Last Modified: Mon, 30 Nov 2026 20:06:43 GMT  
		Size: 4.5 MB (4515220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:cb210996e6e170147530dc8f3369400311a8aa1ecf2269c993a295465e27e65f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3862523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b70630abde0d66ab2a444cdcb4b7d12d89d8b4af400cf961a1da863976fe85a`

```dockerfile
```

-	Layers:
	-	`sha256:25d7c183229be4f47f174c8223fce56b5600b0b41387d07623ca6fc6cf914e70`  
		Last Modified: Mon, 30 Nov 2026 20:06:43 GMT  
		Size: 3.8 MB (3846072 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e009fdcdb8b132199742d0d841dc6671b1a2801482bec88767fecb8575253dea`  
		Last Modified: Mon, 30 Nov 2026 20:06:43 GMT  
		Size: 16.5 KB (16451 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-lein-2.13.1-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:806f1d715cce7905057835ac292300e961795273ee3542422dd0632e2bb27a6e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **209.0 MB (209011699 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3c40f3b8d8bebe0e9ee5b724ce5c6fc25771ac63d0666d5433f76f70eb01a7d`
-	Default Command: `["lein","repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:52:08 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:52:08 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:52:08 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:52:08 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:52:08 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:52:09 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:55:30 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:55:30 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:55:30 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:55:34 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:55:34 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e69f27bfafc8c2281be41d4778580394020ed5f59030b8a5707da47729d05089`  
		Last Modified: Mon, 30 Nov 2026 20:56:13 GMT  
		Size: 132.3 MB (132316290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5bf28a672c8e7ce8bc3ba2223a82311f7be90d8cbd89a2dfd5bda596c59602b9`  
		Last Modified: Mon, 30 Nov 2026 20:56:10 GMT  
		Size: 19.0 MB (18950330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4215e5334bf64889b82f28695a3a4ca52530549a738fabab7ffa129a42a88595`  
		Last Modified: Mon, 30 Nov 2026 20:56:10 GMT  
		Size: 4.5 MB (4515202 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:4d210b8922e6e0060e19900d6128c5d01e0855320f9a96facf17014789e51961
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3860723 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d863d03a51839a985f44526fe0b2df6c5170efa5316563e0bb1966dcbe55548a`

```dockerfile
```

-	Layers:
	-	`sha256:d45d0e73d8407a6fbdc2feb55f3ddee543ba41b817d21b40132677160990d2a2`  
		Last Modified: Mon, 30 Nov 2026 20:56:10 GMT  
		Size: 3.8 MB (3844349 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ac6c1ab3335ffea2106413bc64c816bb0febc8923bab408aa5f3757f4249a50c`  
		Last Modified: Mon, 30 Nov 2026 20:56:09 GMT  
		Size: 16.4 KB (16374 bytes)  
		MIME: application/vnd.in-toto+json
