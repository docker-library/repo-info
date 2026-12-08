## `clojure:latest`

```console
$ docker pull clojure@sha256:9e5c5e2afc65a5f2a896f8485797941361faceed2b4f1ba0cb08483dd2dc9932
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:latest` - linux; amd64

```console
$ docker pull clojure@sha256:f53ad61ba9a5a09f85ce4b80fbac80cec5ca28b2553da34ab50a099ad2f0a66d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **237.9 MB (237885898 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a997002a7b15c3ff9ff988c124641a4db057eb70b90ffeb8f25bc02425de9660`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:27:57 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:27:57 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:27:57 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:27:57 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 07 Dec 2026 21:27:57 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 07 Dec 2026 21:27:57 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:29:12 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 07 Dec 2026 21:29:12 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 07 Dec 2026 21:29:12 GMT
ENV LEIN_ROOT=1
# Mon, 07 Dec 2026 21:29:13 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 07 Dec 2026 21:29:13 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:29:13 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:29:26 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:29:26 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:29:26 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:29:26 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:29:26 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bb9f4e33f22415cbf6ab0978222c919308d1834961f436c3bf9902564f2c266`  
		Last Modified: Mon, 07 Dec 2026 21:29:49 GMT  
		Size: 92.6 MB (92613953 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59d0990c82f731cdc457d2c726a42910d0afd924079269a9c317e2a3c3ded112`  
		Last Modified: Mon, 07 Dec 2026 21:29:46 GMT  
		Size: 20.1 MB (20143302 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8ad4a8764065d763f8785d08a3091bc2808a0832d6ba5660ae3459cd650b89a`  
		Last Modified: Mon, 07 Dec 2026 21:29:46 GMT  
		Size: 4.5 MB (4515182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:909709cdabb38fd7d7da5caa27728919ed0c0537756e8564fa14321cc532a164`  
		Last Modified: Mon, 07 Dec 2026 21:29:48 GMT  
		Size: 72.1 MB (72085508 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0d70fd5bec99c09d86f928ca1acdc8855bef06bd9a88a6c2da83de79f3af15e`  
		Last Modified: Mon, 07 Dec 2026 21:29:47 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:202eadce6fc93541b528064b7bbf2c0823cd4ffae2ffbbc49b3587b452b78af0`  
		Last Modified: Mon, 07 Dec 2026 21:29:48 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:latest` - unknown; unknown

```console
$ docker pull clojure@sha256:89668dede0b0f74d88ea5410c0c3dc7e6dc1a94a7665b3d26f4bfb4111e46ff7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7465280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95315e953c52af5cdfc702fb8402bde6d78825305ad1ed23d60904262f090360`

```dockerfile
```

-	Layers:
	-	`sha256:d964f0da73b9b9f03f78469e3e342bcdf72312137c62df4c834e28a8050a1c11`  
		Last Modified: Mon, 07 Dec 2026 21:29:46 GMT  
		Size: 7.4 MB (7439709 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7a6489986cd85242ed36dea93a8b8b7d31d710ce08049c1e9166e20dc3572b37`  
		Last Modified: Mon, 07 Dec 2026 21:29:45 GMT  
		Size: 25.6 KB (25571 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:latest` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:b32746c8e84d30d2ae5c35458b8063bb966ea541c8a946fd611831adcf988ee6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **236.7 MB (236715586 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:19bccba2c1593cf5a9211edad4335a806fcac7b1c713cd85cff9ade980daa373`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:28:03 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:28:03 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:28:03 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:28:03 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 07 Dec 2026 21:28:03 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 07 Dec 2026 21:28:03 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:29:15 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 07 Dec 2026 21:29:15 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 07 Dec 2026 21:29:15 GMT
ENV LEIN_ROOT=1
# Mon, 07 Dec 2026 21:29:17 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 07 Dec 2026 21:29:17 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:29:17 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:29:31 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:29:31 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:29:31 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:29:31 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:29:31 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7f44a145191140693f2e96fd217dfe1370036428501bac0b1c4ca1a3f8b13d3`  
		Last Modified: Mon, 07 Dec 2026 21:29:54 GMT  
		Size: 91.6 MB (91553897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38224902d9b29fd1320a1669505dd6f0e6f2054406cf60e9329b1b157a5b1dc9`  
		Last Modified: Mon, 07 Dec 2026 21:29:52 GMT  
		Size: 20.0 MB (19976420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b48cb9e9237be736fccb8b8892d9280658d030a437862bfa000cc2db50a70d1`  
		Last Modified: Mon, 07 Dec 2026 21:29:50 GMT  
		Size: 4.5 MB (4515186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0220614f7971cf8c1b5e0adcb2a8e5a91cfec72c23b7f1b7c7f4badb67ed7ff6`  
		Last Modified: Mon, 07 Dec 2026 21:29:54 GMT  
		Size: 72.3 MB (72256249 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8555746f1e3144eb9cafef9f583173ca31c7673371c3e190037c28ef33b0413`  
		Last Modified: Mon, 07 Dec 2026 21:29:52 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:126a8b1da2c6c8833b5cfc763a46c2e88d0d91d0f16ab62c9d3eb708e49608a9`  
		Last Modified: Mon, 07 Dec 2026 21:29:53 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:latest` - unknown; unknown

```console
$ docker pull clojure@sha256:b9c7bd7196e441174508e2c5025acdc86ea0498f1b44b557da1dbd82d294466b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7471139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d89d178af76f8b960d28a314d0bac027b99a5a349df3fac492609f07094f14c`

```dockerfile
```

-	Layers:
	-	`sha256:eddfd30721d00617bb438ffc9142e3e458f269f2e760596428514afb44799347`  
		Last Modified: Mon, 07 Dec 2026 21:29:51 GMT  
		Size: 7.4 MB (7445445 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b1c5dad0decbd2d35ba176a85d43e5f6f58016c9d282b50142d44421da11355d`  
		Last Modified: Mon, 07 Dec 2026 21:29:50 GMT  
		Size: 25.7 KB (25694 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:latest` - linux; ppc64le

```console
$ docker pull clojure@sha256:b5d03022cb219df6dbb6cad6df2e72f1ca651099c0f5e7eafdddf726c7c8a0f1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **245.1 MB (245064115 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eea1c685b873e01b933f90b0b760b2945450cf3c6f441b7e6a2141af1184ecba`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 07:49:11 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 07:49:11 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 07:49:11 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 07:49:11 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 07:49:11 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 07:49:12 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 07:51:49 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 07:51:49 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 07:51:49 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 07:51:53 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 07:51:53 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Wed, 02 Dec 2026 07:51:54 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:27:23 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:27:23 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:27:23 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:27:23 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:27:23 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65fcef186f05af6a12f8c69b1521e471b61d476d340b99e46277ee57ebb1bc5f`  
		Last Modified: Wed, 02 Dec 2026 07:53:15 GMT  
		Size: 90.1 MB (90119634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:390e2bedd43f3f0f636ec48d5e49a27666918ad755fae68afe2940eb75e139c7`  
		Last Modified: Wed, 02 Dec 2026 07:53:12 GMT  
		Size: 20.4 MB (20356482 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da9fbec9f049d31ee144690aab15353b018dda7d6ff2fd53e8cfd67e1c4ec221`  
		Last Modified: Wed, 02 Dec 2026 07:53:11 GMT  
		Size: 4.5 MB (4515229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee7995501920403186dbdf8a21b6352882d7764c4752c712ed25ea72c9e2c3cc`  
		Last Modified: Mon, 07 Dec 2026 21:28:09 GMT  
		Size: 77.7 MB (77702695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91f86206b39eeba88d4d3b7df4f2d5dacfc4f6f49f5f90ff8be50e66b4236879`  
		Last Modified: Mon, 07 Dec 2026 21:28:07 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8726382bdd4a5a2317d5f68c719e18855a659b7623a5c4990534ba14c03308a5`  
		Last Modified: Mon, 07 Dec 2026 21:28:06 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:latest` - unknown; unknown

```console
$ docker pull clojure@sha256:1b55b7328d0385257831646f18fe463a1a094ad6f384ab8674101521e1171d86
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7451971 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d32d3b509a7b849fc80ffc6855a6252557bde475d4193f9997b9e6bc8ef4e544`

```dockerfile
```

-	Layers:
	-	`sha256:ef3f905f1d9b474bccf3323638a9b5564cfa771095f6bba395b74272803da2f5`  
		Last Modified: Mon, 07 Dec 2026 21:28:07 GMT  
		Size: 7.4 MB (7426360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4848bd5dde0332ec534eb2237b8b5416f5a2fe3d7cb54866606b5582d486d190`  
		Last Modified: Mon, 07 Dec 2026 21:28:06 GMT  
		Size: 25.6 KB (25611 bytes)  
		MIME: application/vnd.in-toto+json
