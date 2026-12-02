## `clojure:temurin-25-lein-2.13.1-bookworm`

```console
$ docker pull clojure@sha256:51ae09f76be5814d54923f083dadac75e5a000d4708cb38c27fbdd356c952107
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-25-lein-2.13.1-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:4bb33d45eaceabf5b1e1e495967258b6812f76723bc8a05cdb0646796413fe44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.8 MB (165799224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87dc07ae1aeffb99fb9c09c4746d146fd268889c507419478139513288d60f10`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:34:08 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:34:08 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:34:08 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:34:08 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:34:08 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:34:08 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:35:16 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:35:16 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:35:16 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:35:17 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:35:17 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:35:17 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:35:17 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9536eb1d82c58ff430ebcd51584e9e276c20ca1b4a484f1c9bd7b0eb67bdf9d8`  
		Last Modified: Wed, 02 Dec 2026 06:35:42 GMT  
		Size: 92.6 MB (92613957 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d193ebf72e3a543d45433b9e8817182589204fe5d590d3e003324b25a4b417d`  
		Last Modified: Wed, 02 Dec 2026 06:35:40 GMT  
		Size: 20.1 MB (20142764 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e9f399739dbc453cb85960af5ad4fb60870d3d59ca997e4cce8cc2902da143a`  
		Last Modified: Wed, 02 Dec 2026 06:35:39 GMT  
		Size: 4.5 MB (4515193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b68e170be47c266d295d2445bbf4a51e89bd8d746e7a547db1d5ef3dfe9ef3e`  
		Last Modified: Wed, 02 Dec 2026 06:35:39 GMT  
		Size: 899.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:60c6f99b7f2fd6fe55635f0c95aad4048f9441923e54563ecea900de7cf019b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4277523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e422b011ed0c444fb176d0014da5ecdbdcd0ac90198961025da362e8ddc19439`

```dockerfile
```

-	Layers:
	-	`sha256:b0a371b9680de65a6f0591eefaaed7e3329b7cf4d2e049f267585b4247508030`  
		Last Modified: Wed, 02 Dec 2026 06:35:39 GMT  
		Size: 4.3 MB (4257298 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0e7868d6f97dcb169bbf575b1536f3de9623ea350c02e82715fdb282ef7bf351`  
		Last Modified: Wed, 02 Dec 2026 06:35:39 GMT  
		Size: 20.2 KB (20225 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-lein-2.13.1-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:eee7a89b65aeaf5d948fbc30d083efaa53586eb6b23f90d20daa05a3d0521dab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **164.5 MB (164459024 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aab503b685eed604a88a5deb98258e5f659cac6bf0922994b9522dc66df72981`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:34:46 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:34:46 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:34:46 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:34:46 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:34:46 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:34:46 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:35:55 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:35:55 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:35:55 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:35:57 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:35:57 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:35:57 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:35:57 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d0f987ff936ca1664009e705c2d4b7c5c0f79520769656d920bba6273a8a1f7`  
		Last Modified: Wed, 02 Dec 2026 06:36:17 GMT  
		Size: 91.6 MB (91553915 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12e44612775e39cfa8760ba093f22b5adc6e65dc6ca443e300b24e4e65a56e15`  
		Last Modified: Wed, 02 Dec 2026 06:36:16 GMT  
		Size: 20.0 MB (19976711 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bba2b308c6421c810b20eddbd1c577600e29d7c2343da878b6b5a9e9885e961a`  
		Last Modified: Wed, 02 Dec 2026 06:36:15 GMT  
		Size: 4.5 MB (4515208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27354d783c89d7a220f2896c95aff94c9054f2304fdf2d9a120b2b2c8d982201`  
		Last Modified: Wed, 02 Dec 2026 06:36:15 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:f27bbb5b64781e7087be68516bcebc04cfbeb7a3139b225d0d08854c9bf0e58e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4277400 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f13f6ca9b0c306816a9228aec8d1b21e2a21dc50b28399d41bd8694817bed75`

```dockerfile
```

-	Layers:
	-	`sha256:41f86b1595fb3e9ce679963efe8541a7eac1758946c890f60d053abbc9161262`  
		Last Modified: Wed, 02 Dec 2026 06:36:15 GMT  
		Size: 4.3 MB (4256982 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0efc3ca7bd35af62f73f38b3f948ecfac690658fb91953ff7b35af5e400cfb7e`  
		Last Modified: Wed, 02 Dec 2026 06:36:15 GMT  
		Size: 20.4 KB (20418 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-lein-2.13.1-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:4f6e8a11df202dc6e2172fd6b161525c2c9e98e989ef193afb2c31b2a52d6280
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **167.4 MB (167360660 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6779c12e8702b5c6b7cd79204d33ed62668eea9d17eb63c0000b27605ae6813b`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 12:17:51 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 24 Nov 2026 12:17:51 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Tue, 24 Nov 2026 12:17:51 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 12:17:51 GMT
ENV LEIN_VERSION=2.13.1
# Tue, 24 Nov 2026 12:17:51 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Tue, 24 Nov 2026 12:17:52 GMT
WORKDIR /tmp
# Tue, 24 Nov 2026 12:20:48 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Tue, 24 Nov 2026 12:20:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Tue, 24 Nov 2026 12:20:48 GMT
ENV LEIN_ROOT=1
# Tue, 24 Nov 2026 12:20:52 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Tue, 24 Nov 2026 12:56:37 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Tue, 24 Nov 2026 12:56:37 GMT
ENTRYPOINT ["entrypoint"]
# Tue, 24 Nov 2026 12:56:37 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a404324abe79bce4b7b38d202f674065fc61b05b33219ef7a7652a1aff6ae4c1`  
		Last Modified: Tue, 24 Nov 2026 12:22:14 GMT  
		Size: 90.1 MB (90119602 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4032a252c6f1537641e19606047b383beb174bfc5c95629cbc5d64a0282586b6`  
		Last Modified: Tue, 24 Nov 2026 12:22:11 GMT  
		Size: 20.4 MB (20356404 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16a79c920d6cfb82e3f5fa875a4430e6d28b2523a08e00866163762226f8ac01`  
		Last Modified: Tue, 24 Nov 2026 12:22:10 GMT  
		Size: 4.5 MB (4515223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b5c0aa2783d238afcf1c20692279781a0f41d0d323b15265e15f8ec309ef404`  
		Last Modified: Tue, 24 Nov 2026 12:57:04 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:d40820603007894b608ae77a097a7e1b8176e082026ad909045815e6fb823ccf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4260950 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:084d8cd86b80410033f1071ebc214cb151780678d41ce88b754ec1df419022a6`

```dockerfile
```

-	Layers:
	-	`sha256:1ff7c3e145d08b88c78709d94cd69abb272e12dcbfce4318c14e7716736aa1c9`  
		Last Modified: Tue, 24 Nov 2026 12:57:04 GMT  
		Size: 4.2 MB (4240646 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e8e3881659e95d454763d96d4656f99273f2b5b594025fd0268fbfbbca1b04a6`  
		Last Modified: Tue, 24 Nov 2026 12:57:04 GMT  
		Size: 20.3 KB (20304 bytes)  
		MIME: application/vnd.in-toto+json
