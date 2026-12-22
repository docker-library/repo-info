## `perl:stable-slim-bookworm`

```console
$ docker pull perl@sha256:43dd8a42518c01e827a13e4a8a8b534f63cbf79160a774718f73b77fe0c060f1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 10
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `perl:stable-slim-bookworm` - linux; amd64

```console
$ docker pull perl@sha256:a28647492fa15296fccd55a8dc31003e6ce31f6cf89177913244a94ef46ffb4e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.5 MB (58478341 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a12e91c58c4ed5c22d2830c32794675e1d7e2d3b483d69db0ae787ef04bb773f`
-	Default Command: `["perl5.44.0","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Tue, 22 Dec 2026 00:44:44 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 00:49:26 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/L/LE/LEONT/perl-5.44.0.tar.gz -o perl-5.44.0.tar.gz     && echo '3b855066b92491cb40e86affb1ca57d1a388aa43e51b91c7806a32c2f65f96c3 *perl-5.44.0.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.44.0.tar.gz -C /usr/src/perl     && rm perl-5.44.0.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local  -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 00:49:26 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 00:49:26 GMT
CMD ["perl5.44.0" "-de0"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbd8be86cf844ffae637980e44ef2f5992c7077bb990742f2685d562ce2d26ca`  
		Last Modified: Tue, 22 Dec 2026 00:49:40 GMT  
		Size: 136.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd8801d08b374c7327c7fdef62fd77503533c353264a115a796ac7a43aba510b`  
		Last Modified: Tue, 22 Dec 2026 00:49:41 GMT  
		Size: 30.2 MB (30224290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e31230e84edc675762d9fe5dcb503626f795307cb32baeaea87ff0c078ff93d`  
		Last Modified: Tue, 22 Dec 2026 00:49:40 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:stable-slim-bookworm` - unknown; unknown

```console
$ docker pull perl@sha256:a25907518426f5efdbe428d1f699062fab49613bb2b5f1dd499ae283c91582f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (3982208 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7795fd6a50d621bed5f4762728e1039d5fdbb6fa515ad60da060e18cb81a538c`

```dockerfile
```

-	Layers:
	-	`sha256:ac00e17a717100e4fc971c1771798a618fb00c3fd1ab0a696bf45151e712acbd`  
		Last Modified: Tue, 22 Dec 2026 00:49:40 GMT  
		Size: 4.0 MB (3963419 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff4c747240137b9c1c13b93ee0127c8ecf75039b090df22f5a9d8c825ee8eb5d`  
		Last Modified: Tue, 22 Dec 2026 00:49:40 GMT  
		Size: 18.8 KB (18789 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:stable-slim-bookworm` - linux; arm variant v7

```console
$ docker pull perl@sha256:ac86c0c898a5306f10d72da12dc53a80a4402e0a2f3fa2578ca6f0d11a075082
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.4 MB (50351187 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b532dfb460a0b1c0b45a378d54746a38064c9508b6049a1350425ecf7cc57949`
-	Default Command: `["perl5.44.0","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Tue, 22 Dec 2026 00:45:39 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 00:51:34 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/L/LE/LEONT/perl-5.44.0.tar.gz -o perl-5.44.0.tar.gz     && echo '3b855066b92491cb40e86affb1ca57d1a388aa43e51b91c7806a32c2f65f96c3 *perl-5.44.0.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.44.0.tar.gz -C /usr/src/perl     && rm perl-5.44.0.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local  -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 00:51:35 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 00:51:35 GMT
CMD ["perl5.44.0" "-de0"]
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d20808b96c08b6ac828bcfe180633595d1bfb1a3a60e4f35371046d58338fa36`  
		Last Modified: Tue, 22 Dec 2026 00:51:48 GMT  
		Size: 136.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40c7db074361820a385fe6690c45f178e37c8637506d74417b618bf2f043d6ee`  
		Last Modified: Tue, 22 Dec 2026 00:51:49 GMT  
		Size: 26.4 MB (26385570 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2bf2ae527a02c7b63d843ef40de0c3ee4562a1b44004f5ca6746c34a7019836`  
		Last Modified: Tue, 22 Dec 2026 00:51:47 GMT  
		Size: 133.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:stable-slim-bookworm` - unknown; unknown

```console
$ docker pull perl@sha256:1327e508f68bb94827b09bdf34669fa50d5d9985387971a8a465568ec451faff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (3952391 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ed0c3a145101f37d0f56408be079ab7edc1c85df14abd659b5537b06bf2c623f`

```dockerfile
```

-	Layers:
	-	`sha256:278cd1f1346c8c6cf12af537e698da6e71a94e286cc675683e3183cd07428635`  
		Last Modified: Tue, 22 Dec 2026 00:51:49 GMT  
		Size: 3.9 MB (3933514 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:60dc3d46f062d746067b1ea73e011c3936051af3b98979c6818a6e1f7990f1e5`  
		Last Modified: Tue, 22 Dec 2026 00:51:48 GMT  
		Size: 18.9 KB (18877 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:stable-slim-bookworm` - linux; arm64 variant v8

```console
$ docker pull perl@sha256:3314c0c1e122acb830b634ccb0a180b967fc42205d77d61c35634f9e3925add2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **57.2 MB (57230244 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bee9e373cb6e1bb3bb1ac6bcdea9f3a4985a66edf999d8ccc560017ce0c76222`
-	Default Command: `["perl5.44.0","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Tue, 22 Dec 2026 00:43:54 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 00:48:47 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/L/LE/LEONT/perl-5.44.0.tar.gz -o perl-5.44.0.tar.gz     && echo '3b855066b92491cb40e86affb1ca57d1a388aa43e51b91c7806a32c2f65f96c3 *perl-5.44.0.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.44.0.tar.gz -C /usr/src/perl     && rm perl-5.44.0.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local  -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 00:48:47 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 00:48:47 GMT
CMD ["perl5.44.0" "-de0"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c63f4eb76f26d1001ec1e673b2abd9d7206dd1280b4e226bb7f38db22fea263b`  
		Last Modified: Tue, 22 Dec 2026 00:49:01 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53343ef6c8fbd1f5dd9f6f19183c5f38de1469347203c789e4353d1a4d12270d`  
		Last Modified: Tue, 22 Dec 2026 00:49:02 GMT  
		Size: 29.1 MB (29075862 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3b09f51814ab3b9d79b678bd71789cc2ac62cc843e6e56d92f212522cff86a6`  
		Last Modified: Tue, 22 Dec 2026 00:49:01 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:stable-slim-bookworm` - unknown; unknown

```console
$ docker pull perl@sha256:852c53d9097f17a11790bbcbe5ede334ea0a90d5b53a904c96d2e7f6417a3cb2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (3953586 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:477c6e23040300e7ab90fc8925affb1706e47bfbe23805486c686a725c9935c0`

```dockerfile
```

-	Layers:
	-	`sha256:b7148453215318af1244de224b5ee1c5f3695b1366868ea9528e544093645985`  
		Last Modified: Tue, 22 Dec 2026 00:49:01 GMT  
		Size: 3.9 MB (3934681 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3a30ea2f63bd7172f52f9bcc995ef2920870e5c8048affc675bc0600e9001262`  
		Last Modified: Tue, 22 Dec 2026 00:49:01 GMT  
		Size: 18.9 KB (18905 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:stable-slim-bookworm` - linux; 386

```console
$ docker pull perl@sha256:96ff08c5ecc161e8c0dddd821c0a861dc368b1ee0b20cea07daac61de9b91f0b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.6 MB (58595850 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:818e1b4b8be46a5c6518a255e82f402fa8ffaab5ddd03bc30de098de2b699371`
-	Default Command: `["perl5.44.0","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Tue, 22 Dec 2026 00:41:04 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 00:46:13 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/L/LE/LEONT/perl-5.44.0.tar.gz -o perl-5.44.0.tar.gz     && echo '3b855066b92491cb40e86affb1ca57d1a388aa43e51b91c7806a32c2f65f96c3 *perl-5.44.0.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.44.0.tar.gz -C /usr/src/perl     && rm perl-5.44.0.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local  -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 00:46:13 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 00:46:13 GMT
CMD ["perl5.44.0" "-de0"]
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31cc32d0658c5efa3297102625c44f40ee393377bd1f4738b6dc85b12b719795`  
		Last Modified: Tue, 22 Dec 2026 00:46:26 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3937c021993f85d401debc0a873890b3b7f776ebaf53689e3d273aca0694b6fe`  
		Last Modified: Tue, 22 Dec 2026 00:46:27 GMT  
		Size: 29.4 MB (29353065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca3a75ba5db60d2a89a4b993d5a477300bc5e4fc0dac9f521a237b5f5c433e71`  
		Last Modified: Tue, 22 Dec 2026 00:46:26 GMT  
		Size: 133.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:stable-slim-bookworm` - unknown; unknown

```console
$ docker pull perl@sha256:f0256c231a234672c64212cb6084c4003588884cadb01e2030fa1fffc4152389
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (3975983 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b54f59fe22eaa72719abe10675708ffe84e93d39d1c379eee280ce25607859f6`

```dockerfile
```

-	Layers:
	-	`sha256:6e863049ecd966b2597bb4463ef4948ecd03bc8a228de8b8a98115453b5a568d`  
		Last Modified: Tue, 22 Dec 2026 00:46:27 GMT  
		Size: 4.0 MB (3957231 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:271db4bed484fbff3a8b33d28a2ee8d4160417f867346d836ca56090d2641bbe`  
		Last Modified: Tue, 22 Dec 2026 00:46:26 GMT  
		Size: 18.8 KB (18752 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:stable-slim-bookworm` - linux; ppc64le

```console
$ docker pull perl@sha256:743c9fb76c2af5f5299b611e633cc67a16154506f386f6843a7abed5d4d5ad2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.1 MB (63111258 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59dd4b782b4fbf465bf586736995006a6d0137cc8deb7a7cca783f38090292d4`
-	Default Command: `["perl5.44.0","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 05:05:02 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 01:15:43 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/L/LE/LEONT/perl-5.44.0.tar.gz -o perl-5.44.0.tar.gz     && echo '3b855066b92491cb40e86affb1ca57d1a388aa43e51b91c7806a32c2f65f96c3 *perl-5.44.0.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.44.0.tar.gz -C /usr/src/perl     && rm perl-5.44.0.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local  -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 01:15:44 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 01:15:44 GMT
CMD ["perl5.44.0" "-de0"]
```

-	Layers:
	-	`sha256:fbd221c38139283867b43213e565333d03e80e13ea06e98d50f7efdac0381ae6`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 32.1 MB (32087386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7868189b0da592f4d73ab1d10b5cbcc2eaf5b0186c60b32419dcc621ad334ec8`  
		Last Modified: Sat, 19 Dec 2026 05:15:10 GMT  
		Size: 134.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bf93fcb0eae39012a39aa8bc7c4fd8d5511c6e896f269ce8b70f49af87aea18`  
		Last Modified: Tue, 22 Dec 2026 01:16:15 GMT  
		Size: 31.0 MB (31023606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4dc34d36c7a7f36260b94163c3053e7ae18a838a35cfa2a19f5a82d6e51385ac`  
		Last Modified: Tue, 22 Dec 2026 01:16:14 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:stable-slim-bookworm` - unknown; unknown

```console
$ docker pull perl@sha256:2fb9ee04cfb8769f8d5ac5b68b84ad54537c63995ccd97614f3f7ef21048fef5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (3968438 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc398111ee06874e823702c62f0ebf87f561c37445268c9be29f26d70cf5a714`

```dockerfile
```

-	Layers:
	-	`sha256:5c80a95b8f30f13208fc3befb6d4123bfc75bc7d5b955132f5c34397a1f21db8`  
		Last Modified: Tue, 22 Dec 2026 01:16:14 GMT  
		Size: 3.9 MB (3949600 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fb716ddf23f5cc95081a219de2def56de77f842030e716395794d7ab8529fdd1`  
		Last Modified: Tue, 22 Dec 2026 01:16:14 GMT  
		Size: 18.8 KB (18838 bytes)  
		MIME: application/vnd.in-toto+json
