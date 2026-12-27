## `clojure:temurin-25-tools-deps-1.12.8.1691-trixie`

```console
$ docker pull clojure@sha256:451e3851a80ec624a04df16972e000693179b5046c221193b3efb34678721d84
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-25-tools-deps-1.12.8.1691-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:3605672595152d0416f9db92c73f4a33225cc1303fcdb14b377daf328b995869
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.3 MB (225286137 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8b156aee8f97c9422c2f016d6009ec6c3491fde0a64a7f715bd6dec61897c3f7`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 23:14:17 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:14:17 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:14:17 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:14:17 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:14:17 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:14:34 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:14:34 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:14:34 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:14:34 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:14:34 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:373f3e56a1965dee689f43678f09a11d7bff57cd9b30df1b5609efaae7d2fb49`  
		Last Modified: Sat, 26 Dec 2026 23:15:23 GMT  
		Size: 92.6 MB (92613960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24e249f31a0e301e5bd138f8a4236e32fbf810594825de1954f336722f7c077e`  
		Last Modified: Sat, 26 Dec 2026 23:15:22 GMT  
		Size: 83.2 MB (83166642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f77b4a5b208adcf30273ffc55b575cba9c60194f3411d5ad7f57821b7c26553c`  
		Last Modified: Sat, 26 Dec 2026 23:15:19 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0d9654d43bcca6e5817b59ca55344179e58012429c8ac626d713280fbf68993`  
		Last Modified: Sat, 26 Dec 2026 23:15:19 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1691-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:aa68f669369575c5a579f5dd6377e0d633e49b307c0568feab4040fe39d329a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7502166 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:51171e42c9030394c656f1cc9d63441124a16542167bfe5d30f3fd9b0ff6304a`

```dockerfile
```

-	Layers:
	-	`sha256:7150558af6900ebccf4fbf84baf13b84f871e713aa12f8c2f8d3b3f636a4fbd9`  
		Last Modified: Sat, 26 Dec 2026 23:15:20 GMT  
		Size: 7.5 MB (7485597 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8a529c84ca3a56ad759bf156ca2951c58b67ad4c806f0d65411957831aa0e205`  
		Last Modified: Sat, 26 Dec 2026 23:15:19 GMT  
		Size: 16.6 KB (16569 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.8.1691-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:822ce7e0737f8f6219583bc2568503d1d03b24aa3a93bed95ab70329e6d43067
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **224.4 MB (224423425 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd73033ca3eaec80b98ba6b333a96b47872326e603a0609e6ff0c80cc675546f`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 23:21:19 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:21:19 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:21:19 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:21:19 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:21:19 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:21:37 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:21:38 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:21:38 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:21:38 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:21:38 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8e8113bf790daec1449eb5be2b44c0f9fbc92dc35dafa021c7cd278bedf0eac`  
		Last Modified: Sat, 26 Dec 2026 23:22:29 GMT  
		Size: 91.6 MB (91553977 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b76d51d1b55715e0ac413228bc0bcfdf86a588817b938c049681a2f5cf0be6b3`  
		Last Modified: Sat, 26 Dec 2026 23:22:29 GMT  
		Size: 83.0 MB (82999836 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed1852797031b03b74e610e95bf9b704d889c5a0579503877e758b775c502a28`  
		Last Modified: Sat, 26 Dec 2026 23:22:25 GMT  
		Size: 615.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e0f26d4df211a541480734c81ea2047e314878c21dccb954ef7afba9762e2b5`  
		Last Modified: Sat, 26 Dec 2026 23:22:25 GMT  
		Size: 900.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1691-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:78ea22f99b5c6fb5bcf01599f68938e1535a13e5611df45ae2610bbeab6befff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7508750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b89036745b8c4d65e92721b20aa7a1c8ac9ece6c05e8e565b002d79f1810920`

```dockerfile
```

-	Layers:
	-	`sha256:ee0e15f7ee86bc2c656234373b61ffc0018b75d04552b592e298fe01f45d73da`  
		Last Modified: Sat, 26 Dec 2026 23:22:26 GMT  
		Size: 7.5 MB (7492039 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:80bdfa8392fd761c595f0e41f8488f47f230fae368c494ae48128e185ab72e43`  
		Last Modified: Sat, 26 Dec 2026 23:22:25 GMT  
		Size: 16.7 KB (16711 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.8.1691-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:6543a4116ea10493008c08f88e0fc3503b2295f5a7ebce5918ad8550ac6b5a6a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **232.0 MB (232013654 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba4000f5f6b06264d7277cf6b31734327610f64ac4da138d2425666d33e4772b`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:46:05 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:46:05 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:46:05 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:46:05 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 10:46:06 GMT
WORKDIR /tmp
# Sun, 27 Dec 2026 00:16:26 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sun, 27 Dec 2026 00:16:26 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sun, 27 Dec 2026 00:16:27 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sun, 27 Dec 2026 00:16:27 GMT
ENTRYPOINT ["entrypoint"]
# Sun, 27 Dec 2026 00:16:27 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41861245e266c8f3b3e3c9de9c15ee15592af66d49f4fb6f037851e7dbd53a07`  
		Last Modified: Sat, 19 Dec 2026 10:50:34 GMT  
		Size: 90.1 MB (90119608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71359fe0e4afc78f83b603d403c0c6dd37f20b9614825b0c23a1256da0e2fb4a`  
		Last Modified: Sun, 27 Dec 2026 00:18:13 GMT  
		Size: 88.6 MB (88579503 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f958153addbbbc231600057cb04267dc5b151254725573db6c8c64a21f0f88f5`  
		Last Modified: Sun, 27 Dec 2026 00:18:10 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5e9d5820233c88055b1c82e936a289cb360b2869c352afd77c770fbec9cba15`  
		Last Modified: Sun, 27 Dec 2026 00:18:10 GMT  
		Size: 899.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1691-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:1a3f6120e239eec6ed2a5a7fc2e916ca74c265a236c80b846ea824f0d093e248
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7487439 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8b181f64c56d6771a6a2d356b90adec7fb01c471c2c2dd42cd5f1e277a0a25cd`

```dockerfile
```

-	Layers:
	-	`sha256:856c2be25e19e552440da0f9af79c18d3b18de35c020c9de421e95d4f11d689d`  
		Last Modified: Sun, 27 Dec 2026 00:18:11 GMT  
		Size: 7.5 MB (7471763 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e68d485ec5e3fecbed40eda89a99f13d603396126cf6e81c86ec863ab1489c0f`  
		Last Modified: Sun, 27 Dec 2026 00:18:10 GMT  
		Size: 15.7 KB (15676 bytes)  
		MIME: application/vnd.in-toto+json
