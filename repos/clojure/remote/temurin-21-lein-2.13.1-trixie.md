## `clojure:temurin-21-lein-2.13.1-trixie`

```console
$ docker pull clojure@sha256:5be38ebe1dcd58d4fdbfbb5a99b8692ec55912cbf8fb587c939623ca38247614
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-lein-2.13.1-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:3285dad898b04e9e3ab1d55eabde3498e77452318b1dbf2ecf75062455a0c7aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.4 MB (231364261 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc845c749631c84673dedda0aadda7b774946a6b79bc9803ebacac90f6ee28b7`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:16:01 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:16:01 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:16:01 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:16:01 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:16:01 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:16:01 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:17:12 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:17:12 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:17:12 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:17:13 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:17:14 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:17:14 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:17:14 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d187d7ad3eaca44c03013b01ac56ab112fdd5b8e6737f00a2123f1fd1b38820b`  
		Last Modified: Sat, 19 Dec 2026 03:18:17 GMT  
		Size: 158.4 MB (158440937 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3635371fb5bd604f753197a43f84c56a69a9945bc2d84f9476f3d2c69981a00f`  
		Last Modified: Sat, 19 Dec 2026 03:18:14 GMT  
		Size: 18.9 MB (18903235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12051c98dfdadc35cb09511bf8a6ea56f4644acb608d171adb31e1783a7b5de3`  
		Last Modified: Sat, 19 Dec 2026 03:18:13 GMT  
		Size: 4.5 MB (4515168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c56b0c09ba26d15c4be8eee982669d137bfb22b78ec2ee5b03bcfd7a12d576f5`  
		Last Modified: Sat, 19 Dec 2026 03:18:13 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:bd7b48b8318d08f1bce809a39811a8d904a318e6fa7710f3380b1aa0ff6ce829
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3878124 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:335c37bfd4ec5a29b67645dd29e89a55fc24a80abe553caba54b5d1f294d0274`

```dockerfile
```

-	Layers:
	-	`sha256:6470f716347647071718a6c6639fbf8983c568426265f761b314c7493a33ded8`  
		Last Modified: Sat, 19 Dec 2026 03:18:13 GMT  
		Size: 3.9 MB (3859810 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e5c16b77c2a433d60872dc3b5f2b43187b5d1daa0373b644fc9404f6f05b9e24`  
		Last Modified: Sat, 19 Dec 2026 03:18:13 GMT  
		Size: 18.3 KB (18314 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-lein-2.13.1-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:ba03e4aaa25c5edf7920cf1434a5ae1a48af7cbaeb33a11c4d00a0a15befe9c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **230.0 MB (229966692 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:010f635478be5258831f81fc9891dc9f4a03dd163a75a4a2b49b72972a622541`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:24:43 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:24:43 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:24:43 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:24:43 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:24:43 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:24:43 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:25:57 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:25:57 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:25:57 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:25:59 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:25:59 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:25:59 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:25:59 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7a54e24d2a647d90e1e7abd561caa3c08b6e50779eabb9505335582fd2849a0`  
		Last Modified: Sat, 19 Dec 2026 03:26:54 GMT  
		Size: 156.7 MB (156720625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b49038e2255b1bd7f67377a057a7e33f0bc31e20933b2a04606b65092d404d45`  
		Last Modified: Sat, 19 Dec 2026 03:26:52 GMT  
		Size: 18.9 MB (18861850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02d4663ff112b809d28067bdd8d40f9c5537b8ed6f23c85ba9e8598f14e3642f`  
		Last Modified: Sat, 19 Dec 2026 03:26:51 GMT  
		Size: 4.5 MB (4515223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:889b7eb5826ee36747834a4d26e62612d55076e649c034c3224fb346b1035434`  
		Last Modified: Sat, 19 Dec 2026 03:26:51 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:ec3d050665e58ab02ea4e42e134c8fa06cc2c4ef96a73a2b5befb7d4281eebca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3878513 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3f6ebc909cb2c84af2ea077c449b6ebeff127c06f8c8cf1a452be10bfa76a86`

```dockerfile
```

-	Layers:
	-	`sha256:b905c0b304c1519cbe4ef787841a1964f8fe61943e0057c19ef714703dfebb08`  
		Last Modified: Sat, 19 Dec 2026 03:26:51 GMT  
		Size: 3.9 MB (3860078 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a9b9bead170c3c797ce304234680fcefe37f37589c926d79533e46b458a47492`  
		Last Modified: Sat, 19 Dec 2026 03:26:51 GMT  
		Size: 18.4 KB (18435 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-lein-2.13.1-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:8fbf29f7e04d2cce09ff3814889ce3b9a13ebf4eda655f8a70756dc163649bca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **234.3 MB (234293661 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6887aaca468364efc28d82e64c1f45c17a08263102ea4d4301833f90346008b2`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 22:56:24 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 22:56:24 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 22:56:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:56:24 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 22:56:24 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 22:56:24 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:00:19 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 23:00:19 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 23:00:19 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 23:00:25 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 23:00:26 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:00:26 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:00:26 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7c30c8a12e652b50d08af9eadbbea1f1ecd112ba256a36170c94241906fa6e1`  
		Last Modified: Mon, 30 Nov 2026 23:01:26 GMT  
		Size: 157.6 MB (157596457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70e6c82141df2f9b7d704116c6f65ee57b270f83b5203e0bbc15557beb7130fd`  
		Last Modified: Mon, 30 Nov 2026 23:01:22 GMT  
		Size: 19.0 MB (18951200 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8df6bba2835400cae1d7caea678b9a65b6cee5c70b580e40a93b6d27cc1dcab4`  
		Last Modified: Mon, 30 Nov 2026 23:01:22 GMT  
		Size: 4.5 MB (4515229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f99b66052ce6ae8e7e80924cf5846f55686e224255a3bcebd0599664d35af940`  
		Last Modified: Mon, 30 Nov 2026 23:01:21 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:da7d4a12bccc5c061e71beb764c816f8571a80f9d844b10296829b8e9835b77d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3845657 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:482269f38c9775b2213c8839ac9417c441fc282410df30b4589d49d7149888b1`

```dockerfile
```

-	Layers:
	-	`sha256:f7483073e9918d12d5be96229566864951e567d6e706cd45fdb24bcae8ccd687`  
		Last Modified: Wed, 02 Dec 2026 08:18:58 GMT  
		Size: 3.8 MB (3827300 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ccbff42e4d4a3a35f754e47b04553aeafa411dbfe358bad7327e4739513e64d4`  
		Last Modified: Wed, 02 Dec 2026 08:18:58 GMT  
		Size: 18.4 KB (18357 bytes)  
		MIME: application/vnd.in-toto+json
