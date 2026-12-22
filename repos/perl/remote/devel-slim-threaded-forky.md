## `perl:devel-slim-threaded-forky`

```console
$ docker pull perl@sha256:91278160f7a7752485d1826fda5860dea122c3a24217bbee4454b2a89e09e54f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `perl:devel-slim-threaded-forky` - linux; amd64

```console
$ docker pull perl@sha256:859c8259968268bed833fff4910780d7b8bacade1ee2a1a3e864a91824ca7137
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.0 MB (64994792 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56a15c7f2763c4231c492f7de54d9cf34ad6b02b6111069c1d9cedc6a061627f`
-	Default Command: `["perl5.45.6","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'forky' '@1797552000'
# Tue, 22 Dec 2026 00:59:47 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 01:04:35 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/C/CO/CORION/perl-5.45.6.tar.gz -o perl-5.45.6.tar.gz     && echo 'b26065040d58bc4edd724b77b779bb85eb7cbaca2b2ac0ec8ebbad6c41dd3141 *perl-5.45.6.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.6.tar.gz -C /usr/src/perl     && rm perl-5.45.6.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Dusethreads -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 01:04:35 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 01:04:35 GMT
CMD ["perl5.45.6" "-de0"]
```

-	Layers:
	-	`sha256:eb7c34be919fdf2bf8716fadec96ffcfc9393756591b0351c393bbb65faaf5fc`  
		Last Modified: Sat, 19 Dec 2026 01:16:37 GMT  
		Size: 31.7 MB (31699674 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e7c808c6657a5178011b9aa82e2019483e40c6745673fcc08ade91a3050c0aa`  
		Last Modified: Tue, 22 Dec 2026 01:04:49 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc10ae624f4aa8860b39d2778d5e966c5c9424b672a9fbd54ee5840d019aee76`  
		Last Modified: Tue, 22 Dec 2026 01:04:50 GMT  
		Size: 33.3 MB (33294850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:343073a474420aee49901828b19fdba7d23c69689d0d40348fb119d4ba1edc5d`  
		Last Modified: Tue, 22 Dec 2026 01:04:49 GMT  
		Size: 133.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-threaded-forky` - unknown; unknown

```console
$ docker pull perl@sha256:b6b67194ce84ab3f6a2254091c2babfd33260533bf7c490d6da32d8fafdc9bbd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4091972 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb62c33b5a453eafc833c6f0f0dc3fcf996894e7f0f891ac8b23c65ec4314e05`

```dockerfile
```

-	Layers:
	-	`sha256:efc02665e2c2e471f9497f5aedbaa582035cc431adf2db320ec6a4635c5487c7`  
		Last Modified: Tue, 22 Dec 2026 01:04:49 GMT  
		Size: 4.1 MB (4073664 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:36295f81f8310bfe70a6fd6b45764a625f85f9bf6ab28498473814b109857b6d`  
		Last Modified: Tue, 22 Dec 2026 01:04:49 GMT  
		Size: 18.3 KB (18308 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-slim-threaded-forky` - linux; arm variant v7

```console
$ docker pull perl@sha256:6fa163c28b646d0a2a9b612f14c50d355eb5134d1d1cf1f84b8800bc752724e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.7 MB (56694356 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:724b8a73e441d958fa4e1ad00692ed36ffa1e7fa4e39502396a1f708e6e0e870`
-	Default Command: `["perl5.45.6","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'forky' '@1797552000'
# Tue, 22 Dec 2026 01:11:57 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 01:18:17 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/C/CO/CORION/perl-5.45.6.tar.gz -o perl-5.45.6.tar.gz     && echo 'b26065040d58bc4edd724b77b779bb85eb7cbaca2b2ac0ec8ebbad6c41dd3141 *perl-5.45.6.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.6.tar.gz -C /usr/src/perl     && rm perl-5.45.6.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Dusethreads -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 01:18:17 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 01:18:17 GMT
CMD ["perl5.45.6" "-de0"]
```

-	Layers:
	-	`sha256:5422d7346ea00e0a8187fa5016a5569fbf74966a7bbc2184bb6aa9ce65b29830`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 27.6 MB (27590197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f04f454812675da5427d58f099c40a78dfb4da76b232e892c42e61566bc003d`  
		Last Modified: Tue, 22 Dec 2026 01:18:32 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a31f29fd5adeb2b15c11eaa4371cd52d13c30155c9c47c15bef6ab1b61d6c5a`  
		Last Modified: Tue, 22 Dec 2026 01:18:33 GMT  
		Size: 29.1 MB (29103892 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed12ec20291d731c54c5ef8ea9fdd347b7bcf5f15653439737bc3053389a10b9`  
		Last Modified: Tue, 22 Dec 2026 01:18:32 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-threaded-forky` - unknown; unknown

```console
$ docker pull perl@sha256:8886b201f659a6b026f8942da8dbdab9b0fc9effce6b449ab772ce2d0695ded2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4084463 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:57af864f1e3d8ba481e82e2d842dcb6fca11a6fb50d3509c11d4a2b4e5e3f43e`

```dockerfile
```

-	Layers:
	-	`sha256:1a55fb2b82e51e7af6c7ebe74f3262f1dd9cfc41c61979709fc8537330a8a9f9`  
		Last Modified: Tue, 22 Dec 2026 01:18:32 GMT  
		Size: 4.1 MB (4066083 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:151cb9a6ae2a703bf4a5294cdd88ab49baf4b29ba2e1a46ab36d46134d601f25`  
		Last Modified: Tue, 22 Dec 2026 01:18:32 GMT  
		Size: 18.4 KB (18380 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-slim-threaded-forky` - linux; arm64 variant v8

```console
$ docker pull perl@sha256:953e4803f12fe7971fbe5f1f88daf6109937f444070b90eede6b83e8451e9914
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.2 MB (63238931 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56812b3b69e598881a4870087613ef40d7f5d99132fb475b4f1b1332a0564a4c`
-	Default Command: `["perl5.45.6","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'forky' '@1797552000'
# Tue, 22 Dec 2026 01:00:42 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 01:06:10 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/C/CO/CORION/perl-5.45.6.tar.gz -o perl-5.45.6.tar.gz     && echo 'b26065040d58bc4edd724b77b779bb85eb7cbaca2b2ac0ec8ebbad6c41dd3141 *perl-5.45.6.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.6.tar.gz -C /usr/src/perl     && rm perl-5.45.6.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Dusethreads -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 01:06:10 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 01:06:10 GMT
CMD ["perl5.45.6" "-de0"]
```

-	Layers:
	-	`sha256:95fbf5c65486d96b3035c28a9de94f4ce65eacbb6a032fe8e26d78a01bcc85d5`  
		Last Modified: Sat, 19 Dec 2026 01:16:16 GMT  
		Size: 30.8 MB (30796134 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57a139a0a6c8e52e181d3acb92a2a86f778f538cb7bf4d9172ab3ac7fe66b358`  
		Last Modified: Tue, 22 Dec 2026 01:06:26 GMT  
		Size: 136.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:071d0706b0b765e48f6f0dc65df046c7f083101d589fb42df94696b63040de6b`  
		Last Modified: Tue, 22 Dec 2026 01:06:27 GMT  
		Size: 32.4 MB (32442528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58eda9138f7e855c2c98d0787b5554a77ab325aea199ec1cc4ee636dbd828652`  
		Last Modified: Tue, 22 Dec 2026 01:06:26 GMT  
		Size: 133.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-threaded-forky` - unknown; unknown

```console
$ docker pull perl@sha256:efb85ded8442d17496373cdcba7e9da4971a4d69a2c09e8f26bd524f95089290
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4087347 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d88b5631b9da10cde795bd8644c4d8ea73603b527c1cd93d05fb729df67eefe5`

```dockerfile
```

-	Layers:
	-	`sha256:b976cadc0c3ae50deec47d2de9e2fb1a503b13f37d86d1f6fa081b2ce264a377`  
		Last Modified: Tue, 22 Dec 2026 01:06:26 GMT  
		Size: 4.1 MB (4068947 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f018115c8e16549268d4583fd6b5ac9b32285cf6bef7a95f48e9a37f7c26d93`  
		Last Modified: Tue, 22 Dec 2026 01:06:26 GMT  
		Size: 18.4 KB (18400 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-slim-threaded-forky` - linux; ppc64le

```console
$ docker pull perl@sha256:336e3051944a0386dc4c642dbc0a7c0e958370c6ef9849f5d9a20b6331a81151
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **68.9 MB (68883450 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9117da6084a4a4e2c4d99d92377216a98704a0e80ceaeb13e0b33df927894534`
-	Default Command: `["perl5.45.5","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 06:09:32 GMT
WORKDIR /usr/src/perl
# Sat, 19 Dec 2026 06:34:33 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/E/EH/EHERMAN/perl-5.45.5.tar.gz -o perl-5.45.5.tar.gz     && echo '43942ec8a80396abe4d688a6abbc27287442a8073e1a563fb70feb74676db131 *perl-5.45.5.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.5.tar.gz -C /usr/src/perl     && rm perl-5.45.5.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Dusethreads -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-1.96.tar.gz'     && echo 'ab213691685fb2a576c669cbc8d9266f8165a31563ad15b7c4030b94adfc0753 *Net-SSLeay-1.96.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-1.96.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-1.96* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Sat, 19 Dec 2026 06:34:33 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 06:34:33 GMT
CMD ["perl5.45.5" "-de0"]
```

-	Layers:
	-	`sha256:597ccaf38f6320e829bfba16e88a547f2c7457135be690c19e5bf6a0eadfcbc5`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 36.3 MB (36269445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9eec69faffbac72e4b221230443c6ab06879967f1e85a48800b92d6f49d7fc34`  
		Last Modified: Sat, 19 Dec 2026 06:19:46 GMT  
		Size: 134.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b70597a8942a1bfd1f58945662672157fca6fb068b8b044267531b4c2bba5d44`  
		Last Modified: Sat, 19 Dec 2026 06:35:05 GMT  
		Size: 32.6 MB (32613740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a04a3c176aaf85f093811161486bafaa7be920abd868d530350c4710254aa809`  
		Last Modified: Sat, 19 Dec 2026 06:35:04 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-threaded-forky` - unknown; unknown

```console
$ docker pull perl@sha256:e192fce20c63a3da456f3605366c7acdabd8662c32218587fe51c2d272f31e84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4088492 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fab4126f9c3c5b12b1e6f08dab94542b07a062389e71cbb9627bd9b9d50745b3`

```dockerfile
```

-	Layers:
	-	`sha256:27f2d686a5f7761675a1aa52e26ea88f6f01a60668b4750eb5ec802c4d83ab16`  
		Last Modified: Sat, 19 Dec 2026 06:35:04 GMT  
		Size: 4.1 MB (4070141 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:64c01d37d90a4fd1f1a4f0ff7cdfe57c65dcf364ecb0ba62b60aab3018c518df`  
		Last Modified: Sat, 19 Dec 2026 06:35:04 GMT  
		Size: 18.4 KB (18351 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-slim-threaded-forky` - linux; riscv64

```console
$ docker pull perl@sha256:2978f889c10894d34a28eade7de18b04d6de15699ec12282df5dad0f53e00081
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **75.0 MB (75033656 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:36bdc9707a6d4b13e799a6fd318484ce8fda6c9c5ac551ca7d57d5a3dab224cf`
-	Default Command: `["perl5.45.5","-de0"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'forky' '@1795392000'
# Fri, 27 Nov 2026 12:15:55 GMT
WORKDIR /usr/src/perl
# Fri, 27 Nov 2026 16:33:22 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/E/EH/EHERMAN/perl-5.45.5.tar.gz -o perl-5.45.5.tar.gz     && echo '43942ec8a80396abe4d688a6abbc27287442a8073e1a563fb70feb74676db131 *perl-5.45.5.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.5.tar.gz -C /usr/src/perl     && rm perl-5.45.5.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Dusethreads -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-1.96.tar.gz'     && echo 'ab213691685fb2a576c669cbc8d9266f8165a31563ad15b7c4030b94adfc0753 *Net-SSLeay-1.96.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-1.96.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-1.96* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Fri, 27 Nov 2026 16:33:23 GMT
WORKDIR /usr/src/app
# Fri, 27 Nov 2026 16:33:23 GMT
CMD ["perl5.45.5" "-de0"]
```

-	Layers:
	-	`sha256:bfa7984160ff0cbb427e9b6a9338d3736ffa9003e6d47ea82d6cf126dd9271f3`  
		Last Modified: Tue, 24 Nov 2026 03:42:41 GMT  
		Size: 28.8 MB (28827258 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e473235e79fb7376e6fe451513fa9ed91ce41c03ef3226d3a92d280b6fcfede`  
		Last Modified: Fri, 27 Nov 2026 13:38:17 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59be6aa01dc826368f33a5c129e0a7941b2868b85ebe76630fa931b71d316db2`  
		Last Modified: Fri, 27 Nov 2026 16:36:08 GMT  
		Size: 46.2 MB (46206133 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60656cf3b50b4dcf804a05c95bf0ec4a85e3447a384504c39c4659d3ab5788dd`  
		Last Modified: Fri, 27 Nov 2026 16:36:00 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-threaded-forky` - unknown; unknown

```console
$ docker pull perl@sha256:be877ce0e496a9385b235ac49a89db61c482f54069b68ac7ab01b9c722ee66d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4055972 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7847c39968c8cadf764b0b6648cc70c1e9b8e156d0128315791d7f8ce05e078`

```dockerfile
```

-	Layers:
	-	`sha256:300aa5661a075b6a1f1bf8563cf6e0604416e0cc378a9efa826df4eb4c0c269c`  
		Last Modified: Fri, 27 Nov 2026 16:36:02 GMT  
		Size: 4.0 MB (4037621 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:23a24835d59d7ad4d602e13298a302cf723dc39dd4403c6c6082585474fd292d`  
		Last Modified: Fri, 27 Nov 2026 16:36:00 GMT  
		Size: 18.4 KB (18351 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-slim-threaded-forky` - linux; s390x

```console
$ docker pull perl@sha256:2c06246087c39938b57f8e0a04821f2ace765941fc1478f0d16604b1a0805124
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.0 MB (62997850 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:38084cbbd5e90a3127c9f8a988ba4de94d53ed04362125e2685fd69675b6bf22`
-	Default Command: `["perl5.45.6","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 03:39:19 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 01:44:18 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/C/CO/CORION/perl-5.45.6.tar.gz -o perl-5.45.6.tar.gz     && echo 'b26065040d58bc4edd724b77b779bb85eb7cbaca2b2ac0ec8ebbad6c41dd3141 *perl-5.45.6.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.6.tar.gz -C /usr/src/perl     && rm perl-5.45.6.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Dusethreads -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 01:44:18 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 01:44:18 GMT
CMD ["perl5.45.6" "-de0"]
```

-	Layers:
	-	`sha256:71132e01fe43bf12dbf8537141c9ef3b5a31d4ac33e3c075da7dcd8fa21be738`  
		Last Modified: Sat, 19 Dec 2026 01:15:29 GMT  
		Size: 30.7 MB (30699870 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cce846f4278dbc828171e1da3125cd8910ce549d7d11380510d2858d2bfe15f`  
		Last Modified: Sat, 19 Dec 2026 03:47:34 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55c08dc6b704749fcbd469c3d2fee2740a63f22101a5a4e8ccc75104f8f1e22e`  
		Last Modified: Tue, 22 Dec 2026 01:44:41 GMT  
		Size: 32.3 MB (32297712 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cee18c260a8b876060d3f00617a1cf9765da217263be375f66a08caaa9e969ad`  
		Last Modified: Tue, 22 Dec 2026 01:44:41 GMT  
		Size: 133.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-threaded-forky` - unknown; unknown

```console
$ docker pull perl@sha256:66b0869af7c855ba0106928e373a4c53d49d7bc60935b4599a9cef937874c5ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4084231 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8b5ae2645ca37cba1d4654b5746de53a172fb977796cd4f327f982868eff2fa4`

```dockerfile
```

-	Layers:
	-	`sha256:1aa39862f943a59e030746174ae419a8d6a94f19108a940ccd80801f467bff29`  
		Last Modified: Tue, 22 Dec 2026 01:44:41 GMT  
		Size: 4.1 MB (4065923 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:376f4e328d0174aa989c095cd50bea50a9ca4ad7ddffd7a273032bb508cbdcbb`  
		Last Modified: Tue, 22 Dec 2026 01:44:41 GMT  
		Size: 18.3 KB (18308 bytes)  
		MIME: application/vnd.in-toto+json
