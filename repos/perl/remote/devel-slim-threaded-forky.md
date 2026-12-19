## `perl:devel-slim-threaded-forky`

```console
$ docker pull perl@sha256:430ab9e9b7513d58731ee5dbcfd1c637ca8d9690fb35b7ccca350c9cdc24a0c2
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
$ docker pull perl@sha256:e6e4eccaed2be7c604d41d6cb0832e797d4e76fad7a829f68d87e98fbdfcebc6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.8 MB (63758378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:baa2efc78f85b97931ba61c0fe21bcd33600cb5897c5aed7044627f11741f058`
-	Default Command: `["perl5.45.5","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:51:29 GMT
WORKDIR /usr/src/perl
# Sat, 19 Dec 2026 02:56:20 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/E/EH/EHERMAN/perl-5.45.5.tar.gz -o perl-5.45.5.tar.gz     && echo '43942ec8a80396abe4d688a6abbc27287442a8073e1a563fb70feb74676db131 *perl-5.45.5.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.5.tar.gz -C /usr/src/perl     && rm perl-5.45.5.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Dusethreads -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-1.96.tar.gz'     && echo 'ab213691685fb2a576c669cbc8d9266f8165a31563ad15b7c4030b94adfc0753 *Net-SSLeay-1.96.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-1.96.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-1.96* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Sat, 19 Dec 2026 02:56:20 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:56:20 GMT
CMD ["perl5.45.5" "-de0"]
```

-	Layers:
	-	`sha256:eb7c34be919fdf2bf8716fadec96ffcfc9393756591b0351c393bbb65faaf5fc`  
		Last Modified: Sat, 19 Dec 2026 01:16:37 GMT  
		Size: 31.7 MB (31699674 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:926caecc07207aa38ccd8a0963a045c9d7312df18f2b01048a81ba80872a3415`  
		Last Modified: Sat, 19 Dec 2026 02:56:35 GMT  
		Size: 133.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73457b7a302b68f13516669c99d34c687f8bff0f15fedc5c03168be66f745338`  
		Last Modified: Sat, 19 Dec 2026 02:56:36 GMT  
		Size: 32.1 MB (32058439 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69582a6af77e7fd29518935040c9406496bff474f3ef6b7239e06a49224d219c`  
		Last Modified: Sat, 19 Dec 2026 02:56:35 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-threaded-forky` - unknown; unknown

```console
$ docker pull perl@sha256:6c881d47563940f326c81c6e996914a5ba8af44f8a4cb5e89020227d9b681a8e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4091916 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e2d7762ae32509baba32a069147e4750b4a355531aa38b1088f3aeacf72cf99c`

```dockerfile
```

-	Layers:
	-	`sha256:5fd958b9dff09223c716083331830dbb66d427b5fb3913bd33b60663a6ffcd32`  
		Last Modified: Sat, 19 Dec 2026 02:56:36 GMT  
		Size: 4.1 MB (4073604 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f3a8bd59c5bc2c4b32740db4db5f7f014efd7d01421df9c7fa47a8cf06877787`  
		Last Modified: Sat, 19 Dec 2026 02:56:35 GMT  
		Size: 18.3 KB (18312 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-slim-threaded-forky` - linux; arm variant v7

```console
$ docker pull perl@sha256:3ce3a73a87a68450277123d62f46e2f1c81fec76948d3e965042fd6809c0315b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.7 MB (55711343 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:434ed22751ea309ca4ab9e510a67ebb3eb4333efe59f4f5cac0b468d3354cd25`
-	Default Command: `["perl5.45.5","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 03:32:01 GMT
WORKDIR /usr/src/perl
# Sat, 19 Dec 2026 03:38:31 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/E/EH/EHERMAN/perl-5.45.5.tar.gz -o perl-5.45.5.tar.gz     && echo '43942ec8a80396abe4d688a6abbc27287442a8073e1a563fb70feb74676db131 *perl-5.45.5.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.5.tar.gz -C /usr/src/perl     && rm perl-5.45.5.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Dusethreads -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-1.96.tar.gz'     && echo 'ab213691685fb2a576c669cbc8d9266f8165a31563ad15b7c4030b94adfc0753 *Net-SSLeay-1.96.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-1.96.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-1.96* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Sat, 19 Dec 2026 03:38:31 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 03:38:31 GMT
CMD ["perl5.45.5" "-de0"]
```

-	Layers:
	-	`sha256:5422d7346ea00e0a8187fa5016a5569fbf74966a7bbc2184bb6aa9ce65b29830`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 27.6 MB (27590197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82d1fdd390c22fd993df5e067b361d745de53639381ea7519223859dccbe4940`  
		Last Modified: Sat, 19 Dec 2026 03:38:46 GMT  
		Size: 134.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b21b448a52beff5aaef32d438666eaa1d65eca71f5274aabf710afe674761c56`  
		Last Modified: Sat, 19 Dec 2026 03:38:47 GMT  
		Size: 28.1 MB (28120880 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:534316fa3e3a93d0a0e256ea39b24b6734bd64f76713cd858ceba00100178c60`  
		Last Modified: Sat, 19 Dec 2026 03:38:46 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-threaded-forky` - unknown; unknown

```console
$ docker pull perl@sha256:d21e12dbe3a61993f009775f4aed31727192be3a7875436051142c37781ea1d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4084408 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dac59957e83383fe452531e8e5af56648afaab5d5e7fda61dd1902613f089646`

```dockerfile
```

-	Layers:
	-	`sha256:5700d2079920bfa2e54dec4d5dcf2c6473b0eec54d43b62067e681136cbb40bc`  
		Last Modified: Sat, 19 Dec 2026 03:38:46 GMT  
		Size: 4.1 MB (4066023 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:707a08f8629f80cefa5269cab486b8ad8642391aeda60ffda792dbfb03c5a714`  
		Last Modified: Sat, 19 Dec 2026 03:38:46 GMT  
		Size: 18.4 KB (18385 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-slim-threaded-forky` - linux; arm64 variant v8

```console
$ docker pull perl@sha256:212e7570bb050ebf9c8ae6b0ab296802e0eff37bde32c0119e6bf98709bd4688
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.1 MB (62120192 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bcba2f833ee7e49f2aa49d521ff7311573362249b2307778110696fd46399849`
-	Default Command: `["perl5.45.5","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:56:35 GMT
WORKDIR /usr/src/perl
# Sat, 19 Dec 2026 03:02:01 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/E/EH/EHERMAN/perl-5.45.5.tar.gz -o perl-5.45.5.tar.gz     && echo '43942ec8a80396abe4d688a6abbc27287442a8073e1a563fb70feb74676db131 *perl-5.45.5.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.5.tar.gz -C /usr/src/perl     && rm perl-5.45.5.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Dusethreads -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-1.96.tar.gz'     && echo 'ab213691685fb2a576c669cbc8d9266f8165a31563ad15b7c4030b94adfc0753 *Net-SSLeay-1.96.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-1.96.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-1.96* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Sat, 19 Dec 2026 03:02:01 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 03:02:01 GMT
CMD ["perl5.45.5" "-de0"]
```

-	Layers:
	-	`sha256:95fbf5c65486d96b3035c28a9de94f4ce65eacbb6a032fe8e26d78a01bcc85d5`  
		Last Modified: Sat, 19 Dec 2026 01:16:16 GMT  
		Size: 30.8 MB (30796134 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdf93b2faefeed8a3539bbb5e8302a08a5b2b86b578de40677fb7b16b06a845d`  
		Last Modified: Sat, 19 Dec 2026 03:02:17 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1295ae858e4204431830b4d871b71ead297b6aec6e892a28378cb9fe2a654308`  
		Last Modified: Sat, 19 Dec 2026 03:02:18 GMT  
		Size: 31.3 MB (31323791 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64e96373e58a86b29a8d87e7c39034eb20bf5611ce507f86b9e620d2aeb9c72e`  
		Last Modified: Sat, 19 Dec 2026 03:02:17 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-threaded-forky` - unknown; unknown

```console
$ docker pull perl@sha256:239da1154a0da476f7e2e7adf92ef990c97275e6777a35a8470f5cef58996926
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4087292 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f675cc74af71bb0d2971135e5f707250c8678e8560b7259849a4743aae8a0402`

```dockerfile
```

-	Layers:
	-	`sha256:089f0cabb1883577382ba5b4180c59abe5b8720c8c8f3791c3561a7b437ce6c6`  
		Last Modified: Sat, 19 Dec 2026 03:02:17 GMT  
		Size: 4.1 MB (4068887 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f4dd1a1cd511139ce135f44baa3d1f3b2c24336206463845ee53850c46340646`  
		Last Modified: Sat, 19 Dec 2026 03:02:17 GMT  
		Size: 18.4 KB (18405 bytes)  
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
$ docker pull perl@sha256:0bb2ceb9501c3a2da27ade27f2228dbbc5dda1c848a200aedfd4b651555198b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.7 MB (61691823 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:51e29889821e338a5930798f618075f66504f9ec3cd7055a93c426d2694fe452`
-	Default Command: `["perl5.45.5","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 03:44:22 GMT
WORKDIR /usr/src/perl
# Sat, 19 Dec 2026 03:52:39 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/E/EH/EHERMAN/perl-5.45.5.tar.gz -o perl-5.45.5.tar.gz     && echo '43942ec8a80396abe4d688a6abbc27287442a8073e1a563fb70feb74676db131 *perl-5.45.5.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.5.tar.gz -C /usr/src/perl     && rm perl-5.45.5.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Dusethreads -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-1.96.tar.gz'     && echo 'ab213691685fb2a576c669cbc8d9266f8165a31563ad15b7c4030b94adfc0753 *Net-SSLeay-1.96.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-1.96.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-1.96* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Sat, 19 Dec 2026 03:52:39 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 03:52:39 GMT
CMD ["perl5.45.5" "-de0"]
```

-	Layers:
	-	`sha256:71132e01fe43bf12dbf8537141c9ef3b5a31d4ac33e3c075da7dcd8fa21be738`  
		Last Modified: Sat, 19 Dec 2026 01:15:29 GMT  
		Size: 30.7 MB (30699870 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:810c32fbaead42a9864965db363d0f9bc69a43aecf665d4369d4e334fda426b8`  
		Last Modified: Sat, 19 Dec 2026 03:53:06 GMT  
		Size: 134.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79d69d501edbcd19d3475c621bd89d7c6df06f78bc18b4cb96cc0e3da506a208`  
		Last Modified: Sat, 19 Dec 2026 03:53:07 GMT  
		Size: 31.0 MB (30991687 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33020b824ae8317fd66128a504256eaf9050f19698abeaa7510d00454352f3e1`  
		Last Modified: Sat, 19 Dec 2026 03:53:05 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-threaded-forky` - unknown; unknown

```console
$ docker pull perl@sha256:43fce40d8dbd834ed5948e8f54363b8e6a94a7beac87c37fcbc11776b21cc5c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4084176 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:531cf8c58a6bc2d2448e32c5fe0cddea7a4945b27a51d172b414a49f0e171804`

```dockerfile
```

-	Layers:
	-	`sha256:8a2182b02f7540546923f52fb9f3c2004cf5abf7e091dc00f898a85a97a2b0bf`  
		Last Modified: Sat, 19 Dec 2026 03:53:06 GMT  
		Size: 4.1 MB (4065863 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e96c9d93a1a7f25a834956a00bad694d2f438b53dce664a05a7752d759e61856`  
		Last Modified: Sat, 19 Dec 2026 03:53:06 GMT  
		Size: 18.3 KB (18313 bytes)  
		MIME: application/vnd.in-toto+json
