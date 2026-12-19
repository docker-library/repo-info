## `clojure:temurin-27-lein-2.13.1-trixie`

```console
$ docker pull clojure@sha256:3ba65208cb7f7c978cb70059a838b5f4dc06e00d9fff2cc72741f490bbbb548e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-lein-2.13.1-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:53d89e994a480039ac3474b699cd3cee7578db89677cf7f0969f8fc23cf785d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.6 MB (166573441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4c2fdd8e9abe36e9967ab6eeb3f2d6973230aaa6d8b9ab68bfcf27573b25656`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:06 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:19:06 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:19:06 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:19:06 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:19:06 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:19:06 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:20:14 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:20:14 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:20:14 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:20:15 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:20:15 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:20:15 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:20:15 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff2cf1cf8ed78d6fea16d30a7d4c2fc9832ceb619871998cb25241888994f38c`  
		Last Modified: Sat, 19 Dec 2026 03:20:15 GMT  
		Size: 93.6 MB (93649683 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92412cd838ef5d1075a6a4d613e88f33e51f1be8e544549ff3af7431e8b9b8b7`  
		Last Modified: Sat, 19 Dec 2026 03:21:07 GMT  
		Size: 18.9 MB (18903674 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8aa478affc91cfd2f64ce7ad269a5ffe144bac8670c234a718659858518b8b3d`  
		Last Modified: Sat, 19 Dec 2026 03:21:06 GMT  
		Size: 4.5 MB (4515164 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8023a2e342419d253353747cfa01a5539b6e657583785ff7b064b21535c288af`  
		Last Modified: Sat, 19 Dec 2026 03:21:06 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:b56361157c02b6c733c2fb337d528a00bd14dc9bd8b7813bd85c1a9dc9264e62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3839911 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cac280dd4f913fbd35781468131a52e384f9eb0a4d5137941630c0cf204e0671`

```dockerfile
```

-	Layers:
	-	`sha256:e879d05bcac84dc2aea9788290f284403a3871bd62e103cb26bb33b06bc8080e`  
		Last Modified: Sat, 19 Dec 2026 03:21:06 GMT  
		Size: 3.8 MB (3821604 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5d82f988c8efa097d3eae6290beeed2a9938aad807eb1e87bb381718e53bbbf7`  
		Last Modified: Sat, 19 Dec 2026 03:21:06 GMT  
		Size: 18.3 KB (18307 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-lein-2.13.1-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:2989d9477b176051c07f9989db143f8faadcf8d019ff78b25316f15635184f78
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.9 MB (165909323 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:205c69af9209edf371e22b1aa93ddb83a00e9cca4e89ddc2d95d645a05c005b6`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:28:14 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:28:14 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:28:14 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:28:14 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:28:14 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:28:14 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:29:31 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:29:31 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:29:31 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:29:33 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:29:33 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:29:33 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:29:33 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95671dc698d7876c0b3c97ac3f96e92ed06f5e3ce722edd4dc2fab8593ceafc7`  
		Last Modified: Sat, 19 Dec 2026 03:30:32 GMT  
		Size: 92.7 MB (92662943 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d32453179a236c49c1fc0cb938359cffd400af78d56c0d8a4859e5d463f99a4`  
		Last Modified: Sat, 19 Dec 2026 03:30:30 GMT  
		Size: 18.9 MB (18862193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:410ad3f05c3e50679c1dda5eb58d97a3b5f4274a5b165ea8e1e407822c2a12db`  
		Last Modified: Sat, 19 Dec 2026 03:30:29 GMT  
		Size: 4.5 MB (4515194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86749d2be5b075758add1d227a1e31ce3034d76ebacfe0058343c636c9914811`  
		Last Modified: Sat, 19 Dec 2026 03:30:29 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:158c24fc49b549d514fce5103dab6e9a8bcf8b0a8bc5501ee28b6827bb9f4d32
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3840297 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55a82f5540e5840d6ff5c00e6ff8f86dfb3abff65c10d2a14446509499437c6c`

```dockerfile
```

-	Layers:
	-	`sha256:7017962b0073d2ee2f2eaf6da45de61123e266a8fa02fbbed6aa68c751a4e70e`  
		Last Modified: Sat, 19 Dec 2026 03:30:29 GMT  
		Size: 3.8 MB (3821869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8745c71250dcb919bf5a1e68699308d4723745f5dc72c8301b58e2ad07bbe3f3`  
		Last Modified: Sat, 19 Dec 2026 03:30:29 GMT  
		Size: 18.4 KB (18428 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-lein-2.13.1-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:4a1deb1238636465e2b50cff6820e3d3fd37ec2a94ced4282acdc3a5ac3a2a77
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **168.6 MB (168629748 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ea21e466670824f523da0d88fad8fc90f977c18944aa27566ecdf9bfdce158f`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 23:31:25 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:31:25 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:31:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:31:25 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 23:31:25 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 23:31:25 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:34:08 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 23:34:08 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 23:34:08 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 23:34:13 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 23:34:13 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:34:13 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:34:13 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3dfaab97c45e6b54ea8a6415a22441f6782f5797f8416668d929d413ec35c16`  
		Last Modified: Mon, 30 Nov 2026 23:34:51 GMT  
		Size: 91.9 MB (91933321 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d04e70ee9dc147405f1565d2942ccf5f71ba3055090f0c1751fd9cd86143ad2`  
		Last Modified: Mon, 30 Nov 2026 23:34:49 GMT  
		Size: 19.0 MB (18950441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffd9fd0ae940bbf1b27bb69e68214f4c93a234eb4a2da64a840b28fab6150779`  
		Last Modified: Mon, 30 Nov 2026 23:34:48 GMT  
		Size: 4.5 MB (4515213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:043d8a2ddec5d0123cab2bb0f2c006c019a1e55d17fe4fcc0e28a9018cf0ceba`  
		Last Modified: Mon, 30 Nov 2026 23:34:48 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:42a2974b1a999619a667d5fa3656f6bb02389115149e08e796e09bf07cb39b92
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3790765 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c5a659628d9028e8718948dc8c26b5a7a5dd9b7af7427bfda1e4f87ca94f9ebb`

```dockerfile
```

-	Layers:
	-	`sha256:3dbdc468d8328f9c6486f0d65d70fa6fed16c4d4d3bc3b7350bb7088eadcb6b9`  
		Last Modified: Wed, 02 Dec 2026 08:35:00 GMT  
		Size: 3.8 MB (3772415 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ab77b64677b9db5607ec9e3a4a5b0ef51c31400ac88ff845f05afe925b9023b`  
		Last Modified: Wed, 02 Dec 2026 08:35:00 GMT  
		Size: 18.4 KB (18350 bytes)  
		MIME: application/vnd.in-toto+json
