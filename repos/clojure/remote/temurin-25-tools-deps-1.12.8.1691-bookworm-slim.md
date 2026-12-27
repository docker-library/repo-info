## `clojure:temurin-25-tools-deps-1.12.8.1691-bookworm-slim`

```console
$ docker pull clojure@sha256:5a3588439dfd56cc07cd3d2fa21a398771cfddba6c15c36ef33a025b8c188d0e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-25-tools-deps-1.12.8.1691-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:64c2857106ac63cec9809cfcbadf7d2f6743d1e89c139e5b1ad94c90a8fd6686
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **187.9 MB (187939244 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84f14db00335ce77879ec412d4afae4f4baa334ab895839dddb5894238a511a8`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:14:02 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:14:02 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:14:02 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:14:02 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:14:02 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:14:14 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:14:14 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:14:14 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:14:14 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:14:14 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce74196c23575fb23b635f0a253f3deebfd344bfe6b19366470c3cbce50edd23`  
		Last Modified: Sat, 26 Dec 2026 23:15:01 GMT  
		Size: 92.6 MB (92613942 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9900fd70f0ae1ca508a0bf960b22957ae39d82364627b5e3fc146d43b0b90e97`  
		Last Modified: Sat, 26 Dec 2026 23:15:00 GMT  
		Size: 67.1 MB (67069977 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92e6caec2b66834b8fc759f6c97d0244cde5e834b977126833c971a103def807`  
		Last Modified: Sat, 26 Dec 2026 23:14:57 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e198348e5abcf777b95efb29e4b5815bde1b5daee6f32ac1563f6f3eff70c629`  
		Last Modified: Sat, 26 Dec 2026 23:14:57 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1691-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:bcb3764d04581f411a429b71a2c3aea6bb9133f056eef9856883f458021a4b53
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5144018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f403f82e9e316b4bb2b739ee2c1cf98b6872f53f6a34b4e5df990494770eced`

```dockerfile
```

-	Layers:
	-	`sha256:227f6965adc525b06286f2c3ceef4c04a3da322d158858f8c14cfd1ecae8ba1c`  
		Last Modified: Sat, 26 Dec 2026 23:14:58 GMT  
		Size: 5.1 MB (5127339 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8370cdf34c5954d0e916b9dfccdc6b5199ebc357868c5dff00b1d0f4da2b1f4b`  
		Last Modified: Sat, 26 Dec 2026 23:14:57 GMT  
		Size: 16.7 KB (16679 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.8.1691-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:b2b1bdef521234cb430c7c0d18c837e716ed30b02be13ee70ced33ef496bb234
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **186.8 MB (186780729 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:274a0e1b0a079b0433916c1645ed418368bea9febf20ce05c16abaa9afe3c644`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:20:40 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:20:40 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:20:40 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:20:40 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:20:40 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:20:54 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:20:54 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:20:54 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:20:54 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:20:54 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:052351dab7fb4b86364bd9d7a8ed9925b87de1bcdeda94df4fd0ab52895fc0a3`  
		Last Modified: Sat, 26 Dec 2026 23:21:44 GMT  
		Size: 91.6 MB (91553895 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0df7daa5df0f615fed0c9b58415ca0a9c2f027d97bdc2d638cc583a07eaf4f00`  
		Last Modified: Sat, 26 Dec 2026 23:21:44 GMT  
		Size: 67.1 MB (67071180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a3fb247263a1e670ed69a2acb8ca7f6d9dd73ed223d7c94b207a9d1414f4c4b`  
		Last Modified: Sat, 26 Dec 2026 23:21:41 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c57ddb137f98503813feb1000d7b59197bfdb9e0d8aa12483396bb96f6e690db`  
		Last Modified: Sat, 26 Dec 2026 23:21:41 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1691-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:51db814752cc6d817dc837302a661bc9596bfea14dc075a50c6800969739d38b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5149942 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4552da27169ffc97c85d61a2d19ca4e67b465e2d09c047ec9c71e3fef4504b06`

```dockerfile
```

-	Layers:
	-	`sha256:61305c86f3353cd27223fd970555e26529fc56126704ff5318b23215b5583898`  
		Last Modified: Sat, 26 Dec 2026 23:21:41 GMT  
		Size: 5.1 MB (5133121 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:624796d8082e727783fb10d57d666b6860f8456371955a8fb1e67941d5d8cef9`  
		Last Modified: Sat, 26 Dec 2026 23:21:41 GMT  
		Size: 16.8 KB (16821 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.8.1691-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:d01806ed4d618a0182991d37a9f59ed16b541330513358a85f5f52841e6540b5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **195.1 MB (195125308 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b721aa1f9e473eab806ab9ea5f3227a87e75c4d5b87e83ec9190cf3e7205042`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 10:45:59 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:45:59 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:45:59 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:45:59 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 10:46:00 GMT
WORKDIR /tmp
# Sun, 27 Dec 2026 00:13:36 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sun, 27 Dec 2026 00:13:36 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sun, 27 Dec 2026 00:13:36 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sun, 27 Dec 2026 00:13:36 GMT
ENTRYPOINT ["entrypoint"]
# Sun, 27 Dec 2026 00:13:36 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:fbd221c38139283867b43213e565333d03e80e13ea06e98d50f7efdac0381ae6`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 32.1 MB (32087386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5b981ee7c1d44fe197e990b2e6957da8070b880dbb173b1ec5087a7b5b20e30`  
		Last Modified: Sat, 19 Dec 2026 10:50:34 GMT  
		Size: 90.1 MB (90119584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c3d38dbe653b367dbbc932e2c4a05466830f76a46dcab949f102717ed6e3b81`  
		Last Modified: Sun, 27 Dec 2026 00:15:08 GMT  
		Size: 72.9 MB (72916794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3ba37f020ac45f6c9779edca184b3f8eeea564289df7c68478bae2d73306e7d`  
		Last Modified: Sun, 27 Dec 2026 00:15:06 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c64c9446f605b198ccf2f66efd505e0f6a71649b158bb2eba754ef0b98090a9`  
		Last Modified: Sun, 27 Dec 2026 00:15:06 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1691-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:380d85c229544fb0e39b305a17285f376d7868fc1cc1b05f715da9d9ac3cd85b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5130038 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a064f5b8a06622538d309beb01e81d2eb666413a62b40b63ae8cd96f91af78f`

```dockerfile
```

-	Layers:
	-	`sha256:0bafe444e96e54c607f61e6d76fe7a05425f27b39d26ea1fca8fdb6e11ca1f03`  
		Last Modified: Sun, 27 Dec 2026 00:15:06 GMT  
		Size: 5.1 MB (5114252 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1d43dc573924dd079d164d61166dc7cbfa998c92c88c4c4b017883ad08de96ba`  
		Last Modified: Sun, 27 Dec 2026 00:15:06 GMT  
		Size: 15.8 KB (15786 bytes)  
		MIME: application/vnd.in-toto+json
