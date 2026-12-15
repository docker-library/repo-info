<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `mysql`

-	[`mysql:26`](#mysql26)
-	[`mysql:26-oracle`](#mysql26-oracle)
-	[`mysql:26-oraclelinux9`](#mysql26-oraclelinux9)
-	[`mysql:26.10`](#mysql2610)
-	[`mysql:26.10-oracle`](#mysql2610-oracle)
-	[`mysql:26.10-oraclelinux9`](#mysql2610-oraclelinux9)
-	[`mysql:26.10.0`](#mysql26100)
-	[`mysql:26.10.0-oracle`](#mysql26100-oracle)
-	[`mysql:26.10.0-oraclelinux9`](#mysql26100-oraclelinux9)
-	[`mysql:26.10.0.1`](#mysql261001)
-	[`mysql:26.10.0.1-oracle`](#mysql261001-oracle)
-	[`mysql:26.10.0.1-oraclelinux9`](#mysql261001-oraclelinux9)
-	[`mysql:8`](#mysql8)
-	[`mysql:8-oracle`](#mysql8-oracle)
-	[`mysql:8-oraclelinux9`](#mysql8-oraclelinux9)
-	[`mysql:8.4`](#mysql84)
-	[`mysql:8.4-oracle`](#mysql84-oracle)
-	[`mysql:8.4-oraclelinux9`](#mysql84-oraclelinux9)
-	[`mysql:8.4.13`](#mysql8413)
-	[`mysql:8.4.13-oracle`](#mysql8413-oracle)
-	[`mysql:8.4.13-oraclelinux9`](#mysql8413-oraclelinux9)
-	[`mysql:8.4.13.1`](#mysql84131)
-	[`mysql:8.4.13.1-oracle`](#mysql84131-oracle)
-	[`mysql:8.4.13.1-oraclelinux9`](#mysql84131-oraclelinux9)
-	[`mysql:9`](#mysql9)
-	[`mysql:9-oracle`](#mysql9-oracle)
-	[`mysql:9-oraclelinux9`](#mysql9-oraclelinux9)
-	[`mysql:9.7`](#mysql97)
-	[`mysql:9.7-oracle`](#mysql97-oracle)
-	[`mysql:9.7-oraclelinux9`](#mysql97-oraclelinux9)
-	[`mysql:9.7.4`](#mysql974)
-	[`mysql:9.7.4-oracle`](#mysql974-oracle)
-	[`mysql:9.7.4-oraclelinux9`](#mysql974-oraclelinux9)
-	[`mysql:9.7.4.1`](#mysql9741)
-	[`mysql:9.7.4.1-oracle`](#mysql9741-oracle)
-	[`mysql:9.7.4.1-oraclelinux9`](#mysql9741-oraclelinux9)
-	[`mysql:innovation`](#mysqlinnovation)
-	[`mysql:innovation-oracle`](#mysqlinnovation-oracle)
-	[`mysql:innovation-oraclelinux9`](#mysqlinnovation-oraclelinux9)
-	[`mysql:latest`](#mysqllatest)
-	[`mysql:lts`](#mysqllts)
-	[`mysql:lts-oracle`](#mysqllts-oracle)
-	[`mysql:lts-oraclelinux9`](#mysqllts-oraclelinux9)
-	[`mysql:oracle`](#mysqloracle)
-	[`mysql:oraclelinux9`](#mysqloraclelinux9)

## `mysql:26`

```console
$ docker pull mysql@sha256:b2d806b60b499a55279a781a292f057263190c4a769e81cd18af013b31ebee92
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26` - linux; amd64

```console
$ docker pull mysql@sha256:62cd5fc0d9728037d615af48d90d3e3c01534d83ca9187a319964cfc501273c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291964370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d4d4fecb8b2d018de00da828d74276bf7b4e884c2b17b224594a63ddcc72ce0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:48 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:50 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:50 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:36 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:33 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:33 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:33 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72cf744ccdf83e0b86c5a5e45fa6010f61e44405248f7fea3d38ff66e015026b`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d3a5dda610babf76b3499d8c31c970690f4ac5e30b82185e7d659d54d3d56f`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:843ef9a08ea9a8dcc2babaebc76cfe356519b285e928c0d8bc0772744c5e42ae`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebbae063e14fcac36f93b503707e7e76ca32b0225df9f1bbb74c1153126f9619`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c739c2f1b9df4aac9ae483d395fb5734b3c7e717a0e53eda47ead6d2497c90`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c129fe475bec266fb99ebefc51b64c9ef0522291489cbffeb316f71d03c1e0a6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 63.8 MB (63782743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dda8c567e901afcfd3c4439ee64a8ec7f8beed8ed3c9b629f99372e31b907185`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3129defcdefa2b65a4eb138028f890dfaa847212d135d55f35a70a4391ef79c7`  
		Last Modified: Mon, 14 Dec 2026 22:13:06 GMT  
		Size: 181.2 MB (181245165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:322b29035fe1472d1588e7dd5855c98f147773346945f6d076aa743167ad87f0`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26` - unknown; unknown

```console
$ docker pull mysql@sha256:562e52131be78d5785d4b15e6ef1e2b5d4864b4dc1bafbfda3d35f8ef52efe69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07583b06dfa1320f8c7db708de73daf6425439d0248a26d903b59b73b6751997`

```dockerfile
```

-	Layers:
	-	`sha256:39002ac4947a12cbfa6fcd3dc3cea50116b8fe048cb6a9c7ecfcfc5320b07878`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 5.3 MB (5320761 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cacb4fcc96cd697e211b41efc2212fad46a3b395848eb94a23ab68a7b1511755`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dc8d0ffa21ad7eec9170be85a19fb064ea67a62a1b71bec98e366486b95e00cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288361895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9121d1c53f74ce4d2fc264b9a514061043b41b16b1e40f245a6f79cab7d01c5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:38 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:39 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:39 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:23 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:11 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:11 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:11 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cb20f51f2f172571331fd1ef91470063db1fdc6d9aa824716ac4a906070ea8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a65606519f61562485bc40d9a11f1056712bf0be9cbd54364b745745f985fd74`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 737.5 KB (737528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a41b7be17e17f67159a104c8a7774e75bca8146dc5706a76f5e4b3c27130807d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.8 MB (5800589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3814fe2e38db4f73f85f6dd2a06b5c90c94b0a1e9ded9f6cd941c02daf3d4afa`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 2.6 KB (2611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19e4c118c250ab113b14a2543ac3c8c4c28b564d12cc65a7d2835fde84749c16`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6c6cde5e0e4380e7e4ffdf2c003c4b453c266373249d16632edcbdb01e992c`  
		Last Modified: Mon, 14 Dec 2026 22:12:42 GMT  
		Size: 63.8 MB (63806753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f44e3b6829a03023b3bea1d58fbf273ee231850e560ef8fdbb0f92dca99cdb2`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8c1b9ab505f8bb74db02294c67b9cb1245ed4c4e5b620a3bfce5a8ac6ef7f54`  
		Last Modified: Mon, 14 Dec 2026 22:12:44 GMT  
		Size: 179.5 MB (179514004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44a76a810cc9efc59ebf32373f14c58b255f6fb80707471fc84fcbcc522466dd`  
		Last Modified: Mon, 14 Dec 2026 22:12:40 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26` - unknown; unknown

```console
$ docker pull mysql@sha256:807073dece6c66132f83d9a7bfc40de0b605c0762e4cc0c072e5cc0ddba324fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c03c79cfc8e15edf9b5d5f1aab98caa850d7c168a082b938adfb5316ca7e389`

```dockerfile
```

-	Layers:
	-	`sha256:0885cf2bdad36f825e69d610a9a0d2b28af114116dabf5422718120c54d88f6d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.3 MB (5319270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b101acf89501238c03ce913619ccf5ac89eca1033c828dc16ac0a404ae2dc642`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26-oracle`

```console
$ docker pull mysql@sha256:b2d806b60b499a55279a781a292f057263190c4a769e81cd18af013b31ebee92
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:62cd5fc0d9728037d615af48d90d3e3c01534d83ca9187a319964cfc501273c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291964370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d4d4fecb8b2d018de00da828d74276bf7b4e884c2b17b224594a63ddcc72ce0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:48 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:50 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:50 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:36 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:33 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:33 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:33 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72cf744ccdf83e0b86c5a5e45fa6010f61e44405248f7fea3d38ff66e015026b`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d3a5dda610babf76b3499d8c31c970690f4ac5e30b82185e7d659d54d3d56f`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:843ef9a08ea9a8dcc2babaebc76cfe356519b285e928c0d8bc0772744c5e42ae`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebbae063e14fcac36f93b503707e7e76ca32b0225df9f1bbb74c1153126f9619`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c739c2f1b9df4aac9ae483d395fb5734b3c7e717a0e53eda47ead6d2497c90`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c129fe475bec266fb99ebefc51b64c9ef0522291489cbffeb316f71d03c1e0a6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 63.8 MB (63782743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dda8c567e901afcfd3c4439ee64a8ec7f8beed8ed3c9b629f99372e31b907185`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3129defcdefa2b65a4eb138028f890dfaa847212d135d55f35a70a4391ef79c7`  
		Last Modified: Mon, 14 Dec 2026 22:13:06 GMT  
		Size: 181.2 MB (181245165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:322b29035fe1472d1588e7dd5855c98f147773346945f6d076aa743167ad87f0`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:562e52131be78d5785d4b15e6ef1e2b5d4864b4dc1bafbfda3d35f8ef52efe69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07583b06dfa1320f8c7db708de73daf6425439d0248a26d903b59b73b6751997`

```dockerfile
```

-	Layers:
	-	`sha256:39002ac4947a12cbfa6fcd3dc3cea50116b8fe048cb6a9c7ecfcfc5320b07878`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 5.3 MB (5320761 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cacb4fcc96cd697e211b41efc2212fad46a3b395848eb94a23ab68a7b1511755`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dc8d0ffa21ad7eec9170be85a19fb064ea67a62a1b71bec98e366486b95e00cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288361895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9121d1c53f74ce4d2fc264b9a514061043b41b16b1e40f245a6f79cab7d01c5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:38 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:39 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:39 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:23 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:11 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:11 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:11 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cb20f51f2f172571331fd1ef91470063db1fdc6d9aa824716ac4a906070ea8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a65606519f61562485bc40d9a11f1056712bf0be9cbd54364b745745f985fd74`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 737.5 KB (737528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a41b7be17e17f67159a104c8a7774e75bca8146dc5706a76f5e4b3c27130807d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.8 MB (5800589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3814fe2e38db4f73f85f6dd2a06b5c90c94b0a1e9ded9f6cd941c02daf3d4afa`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 2.6 KB (2611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19e4c118c250ab113b14a2543ac3c8c4c28b564d12cc65a7d2835fde84749c16`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6c6cde5e0e4380e7e4ffdf2c003c4b453c266373249d16632edcbdb01e992c`  
		Last Modified: Mon, 14 Dec 2026 22:12:42 GMT  
		Size: 63.8 MB (63806753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f44e3b6829a03023b3bea1d58fbf273ee231850e560ef8fdbb0f92dca99cdb2`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8c1b9ab505f8bb74db02294c67b9cb1245ed4c4e5b620a3bfce5a8ac6ef7f54`  
		Last Modified: Mon, 14 Dec 2026 22:12:44 GMT  
		Size: 179.5 MB (179514004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44a76a810cc9efc59ebf32373f14c58b255f6fb80707471fc84fcbcc522466dd`  
		Last Modified: Mon, 14 Dec 2026 22:12:40 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:807073dece6c66132f83d9a7bfc40de0b605c0762e4cc0c072e5cc0ddba324fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c03c79cfc8e15edf9b5d5f1aab98caa850d7c168a082b938adfb5316ca7e389`

```dockerfile
```

-	Layers:
	-	`sha256:0885cf2bdad36f825e69d610a9a0d2b28af114116dabf5422718120c54d88f6d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.3 MB (5319270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b101acf89501238c03ce913619ccf5ac89eca1033c828dc16ac0a404ae2dc642`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26-oraclelinux9`

```console
$ docker pull mysql@sha256:b2d806b60b499a55279a781a292f057263190c4a769e81cd18af013b31ebee92
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:62cd5fc0d9728037d615af48d90d3e3c01534d83ca9187a319964cfc501273c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291964370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d4d4fecb8b2d018de00da828d74276bf7b4e884c2b17b224594a63ddcc72ce0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:48 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:50 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:50 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:36 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:33 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:33 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:33 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72cf744ccdf83e0b86c5a5e45fa6010f61e44405248f7fea3d38ff66e015026b`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d3a5dda610babf76b3499d8c31c970690f4ac5e30b82185e7d659d54d3d56f`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:843ef9a08ea9a8dcc2babaebc76cfe356519b285e928c0d8bc0772744c5e42ae`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebbae063e14fcac36f93b503707e7e76ca32b0225df9f1bbb74c1153126f9619`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c739c2f1b9df4aac9ae483d395fb5734b3c7e717a0e53eda47ead6d2497c90`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c129fe475bec266fb99ebefc51b64c9ef0522291489cbffeb316f71d03c1e0a6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 63.8 MB (63782743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dda8c567e901afcfd3c4439ee64a8ec7f8beed8ed3c9b629f99372e31b907185`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3129defcdefa2b65a4eb138028f890dfaa847212d135d55f35a70a4391ef79c7`  
		Last Modified: Mon, 14 Dec 2026 22:13:06 GMT  
		Size: 181.2 MB (181245165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:322b29035fe1472d1588e7dd5855c98f147773346945f6d076aa743167ad87f0`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:562e52131be78d5785d4b15e6ef1e2b5d4864b4dc1bafbfda3d35f8ef52efe69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07583b06dfa1320f8c7db708de73daf6425439d0248a26d903b59b73b6751997`

```dockerfile
```

-	Layers:
	-	`sha256:39002ac4947a12cbfa6fcd3dc3cea50116b8fe048cb6a9c7ecfcfc5320b07878`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 5.3 MB (5320761 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cacb4fcc96cd697e211b41efc2212fad46a3b395848eb94a23ab68a7b1511755`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dc8d0ffa21ad7eec9170be85a19fb064ea67a62a1b71bec98e366486b95e00cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288361895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9121d1c53f74ce4d2fc264b9a514061043b41b16b1e40f245a6f79cab7d01c5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:38 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:39 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:39 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:23 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:11 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:11 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:11 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cb20f51f2f172571331fd1ef91470063db1fdc6d9aa824716ac4a906070ea8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a65606519f61562485bc40d9a11f1056712bf0be9cbd54364b745745f985fd74`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 737.5 KB (737528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a41b7be17e17f67159a104c8a7774e75bca8146dc5706a76f5e4b3c27130807d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.8 MB (5800589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3814fe2e38db4f73f85f6dd2a06b5c90c94b0a1e9ded9f6cd941c02daf3d4afa`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 2.6 KB (2611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19e4c118c250ab113b14a2543ac3c8c4c28b564d12cc65a7d2835fde84749c16`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6c6cde5e0e4380e7e4ffdf2c003c4b453c266373249d16632edcbdb01e992c`  
		Last Modified: Mon, 14 Dec 2026 22:12:42 GMT  
		Size: 63.8 MB (63806753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f44e3b6829a03023b3bea1d58fbf273ee231850e560ef8fdbb0f92dca99cdb2`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8c1b9ab505f8bb74db02294c67b9cb1245ed4c4e5b620a3bfce5a8ac6ef7f54`  
		Last Modified: Mon, 14 Dec 2026 22:12:44 GMT  
		Size: 179.5 MB (179514004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44a76a810cc9efc59ebf32373f14c58b255f6fb80707471fc84fcbcc522466dd`  
		Last Modified: Mon, 14 Dec 2026 22:12:40 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:807073dece6c66132f83d9a7bfc40de0b605c0762e4cc0c072e5cc0ddba324fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c03c79cfc8e15edf9b5d5f1aab98caa850d7c168a082b938adfb5316ca7e389`

```dockerfile
```

-	Layers:
	-	`sha256:0885cf2bdad36f825e69d610a9a0d2b28af114116dabf5422718120c54d88f6d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.3 MB (5319270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b101acf89501238c03ce913619ccf5ac89eca1033c828dc16ac0a404ae2dc642`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10`

```console
$ docker pull mysql@sha256:b2d806b60b499a55279a781a292f057263190c4a769e81cd18af013b31ebee92
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10` - linux; amd64

```console
$ docker pull mysql@sha256:62cd5fc0d9728037d615af48d90d3e3c01534d83ca9187a319964cfc501273c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291964370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d4d4fecb8b2d018de00da828d74276bf7b4e884c2b17b224594a63ddcc72ce0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:48 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:50 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:50 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:36 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:33 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:33 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:33 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72cf744ccdf83e0b86c5a5e45fa6010f61e44405248f7fea3d38ff66e015026b`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d3a5dda610babf76b3499d8c31c970690f4ac5e30b82185e7d659d54d3d56f`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:843ef9a08ea9a8dcc2babaebc76cfe356519b285e928c0d8bc0772744c5e42ae`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebbae063e14fcac36f93b503707e7e76ca32b0225df9f1bbb74c1153126f9619`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c739c2f1b9df4aac9ae483d395fb5734b3c7e717a0e53eda47ead6d2497c90`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c129fe475bec266fb99ebefc51b64c9ef0522291489cbffeb316f71d03c1e0a6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 63.8 MB (63782743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dda8c567e901afcfd3c4439ee64a8ec7f8beed8ed3c9b629f99372e31b907185`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3129defcdefa2b65a4eb138028f890dfaa847212d135d55f35a70a4391ef79c7`  
		Last Modified: Mon, 14 Dec 2026 22:13:06 GMT  
		Size: 181.2 MB (181245165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:322b29035fe1472d1588e7dd5855c98f147773346945f6d076aa743167ad87f0`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10` - unknown; unknown

```console
$ docker pull mysql@sha256:562e52131be78d5785d4b15e6ef1e2b5d4864b4dc1bafbfda3d35f8ef52efe69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07583b06dfa1320f8c7db708de73daf6425439d0248a26d903b59b73b6751997`

```dockerfile
```

-	Layers:
	-	`sha256:39002ac4947a12cbfa6fcd3dc3cea50116b8fe048cb6a9c7ecfcfc5320b07878`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 5.3 MB (5320761 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cacb4fcc96cd697e211b41efc2212fad46a3b395848eb94a23ab68a7b1511755`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dc8d0ffa21ad7eec9170be85a19fb064ea67a62a1b71bec98e366486b95e00cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288361895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9121d1c53f74ce4d2fc264b9a514061043b41b16b1e40f245a6f79cab7d01c5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:38 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:39 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:39 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:23 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:11 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:11 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:11 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cb20f51f2f172571331fd1ef91470063db1fdc6d9aa824716ac4a906070ea8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a65606519f61562485bc40d9a11f1056712bf0be9cbd54364b745745f985fd74`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 737.5 KB (737528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a41b7be17e17f67159a104c8a7774e75bca8146dc5706a76f5e4b3c27130807d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.8 MB (5800589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3814fe2e38db4f73f85f6dd2a06b5c90c94b0a1e9ded9f6cd941c02daf3d4afa`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 2.6 KB (2611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19e4c118c250ab113b14a2543ac3c8c4c28b564d12cc65a7d2835fde84749c16`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6c6cde5e0e4380e7e4ffdf2c003c4b453c266373249d16632edcbdb01e992c`  
		Last Modified: Mon, 14 Dec 2026 22:12:42 GMT  
		Size: 63.8 MB (63806753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f44e3b6829a03023b3bea1d58fbf273ee231850e560ef8fdbb0f92dca99cdb2`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8c1b9ab505f8bb74db02294c67b9cb1245ed4c4e5b620a3bfce5a8ac6ef7f54`  
		Last Modified: Mon, 14 Dec 2026 22:12:44 GMT  
		Size: 179.5 MB (179514004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44a76a810cc9efc59ebf32373f14c58b255f6fb80707471fc84fcbcc522466dd`  
		Last Modified: Mon, 14 Dec 2026 22:12:40 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10` - unknown; unknown

```console
$ docker pull mysql@sha256:807073dece6c66132f83d9a7bfc40de0b605c0762e4cc0c072e5cc0ddba324fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c03c79cfc8e15edf9b5d5f1aab98caa850d7c168a082b938adfb5316ca7e389`

```dockerfile
```

-	Layers:
	-	`sha256:0885cf2bdad36f825e69d610a9a0d2b28af114116dabf5422718120c54d88f6d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.3 MB (5319270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b101acf89501238c03ce913619ccf5ac89eca1033c828dc16ac0a404ae2dc642`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10-oracle`

```console
$ docker pull mysql@sha256:b2d806b60b499a55279a781a292f057263190c4a769e81cd18af013b31ebee92
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:62cd5fc0d9728037d615af48d90d3e3c01534d83ca9187a319964cfc501273c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291964370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d4d4fecb8b2d018de00da828d74276bf7b4e884c2b17b224594a63ddcc72ce0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:48 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:50 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:50 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:36 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:33 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:33 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:33 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72cf744ccdf83e0b86c5a5e45fa6010f61e44405248f7fea3d38ff66e015026b`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d3a5dda610babf76b3499d8c31c970690f4ac5e30b82185e7d659d54d3d56f`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:843ef9a08ea9a8dcc2babaebc76cfe356519b285e928c0d8bc0772744c5e42ae`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebbae063e14fcac36f93b503707e7e76ca32b0225df9f1bbb74c1153126f9619`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c739c2f1b9df4aac9ae483d395fb5734b3c7e717a0e53eda47ead6d2497c90`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c129fe475bec266fb99ebefc51b64c9ef0522291489cbffeb316f71d03c1e0a6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 63.8 MB (63782743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dda8c567e901afcfd3c4439ee64a8ec7f8beed8ed3c9b629f99372e31b907185`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3129defcdefa2b65a4eb138028f890dfaa847212d135d55f35a70a4391ef79c7`  
		Last Modified: Mon, 14 Dec 2026 22:13:06 GMT  
		Size: 181.2 MB (181245165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:322b29035fe1472d1588e7dd5855c98f147773346945f6d076aa743167ad87f0`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:562e52131be78d5785d4b15e6ef1e2b5d4864b4dc1bafbfda3d35f8ef52efe69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07583b06dfa1320f8c7db708de73daf6425439d0248a26d903b59b73b6751997`

```dockerfile
```

-	Layers:
	-	`sha256:39002ac4947a12cbfa6fcd3dc3cea50116b8fe048cb6a9c7ecfcfc5320b07878`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 5.3 MB (5320761 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cacb4fcc96cd697e211b41efc2212fad46a3b395848eb94a23ab68a7b1511755`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dc8d0ffa21ad7eec9170be85a19fb064ea67a62a1b71bec98e366486b95e00cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288361895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9121d1c53f74ce4d2fc264b9a514061043b41b16b1e40f245a6f79cab7d01c5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:38 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:39 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:39 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:23 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:11 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:11 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:11 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cb20f51f2f172571331fd1ef91470063db1fdc6d9aa824716ac4a906070ea8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a65606519f61562485bc40d9a11f1056712bf0be9cbd54364b745745f985fd74`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 737.5 KB (737528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a41b7be17e17f67159a104c8a7774e75bca8146dc5706a76f5e4b3c27130807d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.8 MB (5800589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3814fe2e38db4f73f85f6dd2a06b5c90c94b0a1e9ded9f6cd941c02daf3d4afa`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 2.6 KB (2611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19e4c118c250ab113b14a2543ac3c8c4c28b564d12cc65a7d2835fde84749c16`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6c6cde5e0e4380e7e4ffdf2c003c4b453c266373249d16632edcbdb01e992c`  
		Last Modified: Mon, 14 Dec 2026 22:12:42 GMT  
		Size: 63.8 MB (63806753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f44e3b6829a03023b3bea1d58fbf273ee231850e560ef8fdbb0f92dca99cdb2`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8c1b9ab505f8bb74db02294c67b9cb1245ed4c4e5b620a3bfce5a8ac6ef7f54`  
		Last Modified: Mon, 14 Dec 2026 22:12:44 GMT  
		Size: 179.5 MB (179514004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44a76a810cc9efc59ebf32373f14c58b255f6fb80707471fc84fcbcc522466dd`  
		Last Modified: Mon, 14 Dec 2026 22:12:40 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:807073dece6c66132f83d9a7bfc40de0b605c0762e4cc0c072e5cc0ddba324fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c03c79cfc8e15edf9b5d5f1aab98caa850d7c168a082b938adfb5316ca7e389`

```dockerfile
```

-	Layers:
	-	`sha256:0885cf2bdad36f825e69d610a9a0d2b28af114116dabf5422718120c54d88f6d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.3 MB (5319270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b101acf89501238c03ce913619ccf5ac89eca1033c828dc16ac0a404ae2dc642`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10-oraclelinux9`

```console
$ docker pull mysql@sha256:b2d806b60b499a55279a781a292f057263190c4a769e81cd18af013b31ebee92
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:62cd5fc0d9728037d615af48d90d3e3c01534d83ca9187a319964cfc501273c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291964370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d4d4fecb8b2d018de00da828d74276bf7b4e884c2b17b224594a63ddcc72ce0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:48 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:50 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:50 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:36 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:33 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:33 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:33 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72cf744ccdf83e0b86c5a5e45fa6010f61e44405248f7fea3d38ff66e015026b`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d3a5dda610babf76b3499d8c31c970690f4ac5e30b82185e7d659d54d3d56f`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:843ef9a08ea9a8dcc2babaebc76cfe356519b285e928c0d8bc0772744c5e42ae`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebbae063e14fcac36f93b503707e7e76ca32b0225df9f1bbb74c1153126f9619`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c739c2f1b9df4aac9ae483d395fb5734b3c7e717a0e53eda47ead6d2497c90`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c129fe475bec266fb99ebefc51b64c9ef0522291489cbffeb316f71d03c1e0a6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 63.8 MB (63782743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dda8c567e901afcfd3c4439ee64a8ec7f8beed8ed3c9b629f99372e31b907185`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3129defcdefa2b65a4eb138028f890dfaa847212d135d55f35a70a4391ef79c7`  
		Last Modified: Mon, 14 Dec 2026 22:13:06 GMT  
		Size: 181.2 MB (181245165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:322b29035fe1472d1588e7dd5855c98f147773346945f6d076aa743167ad87f0`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:562e52131be78d5785d4b15e6ef1e2b5d4864b4dc1bafbfda3d35f8ef52efe69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07583b06dfa1320f8c7db708de73daf6425439d0248a26d903b59b73b6751997`

```dockerfile
```

-	Layers:
	-	`sha256:39002ac4947a12cbfa6fcd3dc3cea50116b8fe048cb6a9c7ecfcfc5320b07878`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 5.3 MB (5320761 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cacb4fcc96cd697e211b41efc2212fad46a3b395848eb94a23ab68a7b1511755`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dc8d0ffa21ad7eec9170be85a19fb064ea67a62a1b71bec98e366486b95e00cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288361895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9121d1c53f74ce4d2fc264b9a514061043b41b16b1e40f245a6f79cab7d01c5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:38 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:39 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:39 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:23 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:11 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:11 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:11 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cb20f51f2f172571331fd1ef91470063db1fdc6d9aa824716ac4a906070ea8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a65606519f61562485bc40d9a11f1056712bf0be9cbd54364b745745f985fd74`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 737.5 KB (737528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a41b7be17e17f67159a104c8a7774e75bca8146dc5706a76f5e4b3c27130807d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.8 MB (5800589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3814fe2e38db4f73f85f6dd2a06b5c90c94b0a1e9ded9f6cd941c02daf3d4afa`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 2.6 KB (2611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19e4c118c250ab113b14a2543ac3c8c4c28b564d12cc65a7d2835fde84749c16`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6c6cde5e0e4380e7e4ffdf2c003c4b453c266373249d16632edcbdb01e992c`  
		Last Modified: Mon, 14 Dec 2026 22:12:42 GMT  
		Size: 63.8 MB (63806753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f44e3b6829a03023b3bea1d58fbf273ee231850e560ef8fdbb0f92dca99cdb2`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8c1b9ab505f8bb74db02294c67b9cb1245ed4c4e5b620a3bfce5a8ac6ef7f54`  
		Last Modified: Mon, 14 Dec 2026 22:12:44 GMT  
		Size: 179.5 MB (179514004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44a76a810cc9efc59ebf32373f14c58b255f6fb80707471fc84fcbcc522466dd`  
		Last Modified: Mon, 14 Dec 2026 22:12:40 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:807073dece6c66132f83d9a7bfc40de0b605c0762e4cc0c072e5cc0ddba324fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c03c79cfc8e15edf9b5d5f1aab98caa850d7c168a082b938adfb5316ca7e389`

```dockerfile
```

-	Layers:
	-	`sha256:0885cf2bdad36f825e69d610a9a0d2b28af114116dabf5422718120c54d88f6d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.3 MB (5319270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b101acf89501238c03ce913619ccf5ac89eca1033c828dc16ac0a404ae2dc642`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10.0`

```console
$ docker pull mysql@sha256:b2d806b60b499a55279a781a292f057263190c4a769e81cd18af013b31ebee92
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10.0` - linux; amd64

```console
$ docker pull mysql@sha256:62cd5fc0d9728037d615af48d90d3e3c01534d83ca9187a319964cfc501273c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291964370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d4d4fecb8b2d018de00da828d74276bf7b4e884c2b17b224594a63ddcc72ce0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:48 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:50 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:50 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:36 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:33 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:33 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:33 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72cf744ccdf83e0b86c5a5e45fa6010f61e44405248f7fea3d38ff66e015026b`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d3a5dda610babf76b3499d8c31c970690f4ac5e30b82185e7d659d54d3d56f`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:843ef9a08ea9a8dcc2babaebc76cfe356519b285e928c0d8bc0772744c5e42ae`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebbae063e14fcac36f93b503707e7e76ca32b0225df9f1bbb74c1153126f9619`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c739c2f1b9df4aac9ae483d395fb5734b3c7e717a0e53eda47ead6d2497c90`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c129fe475bec266fb99ebefc51b64c9ef0522291489cbffeb316f71d03c1e0a6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 63.8 MB (63782743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dda8c567e901afcfd3c4439ee64a8ec7f8beed8ed3c9b629f99372e31b907185`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3129defcdefa2b65a4eb138028f890dfaa847212d135d55f35a70a4391ef79c7`  
		Last Modified: Mon, 14 Dec 2026 22:13:06 GMT  
		Size: 181.2 MB (181245165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:322b29035fe1472d1588e7dd5855c98f147773346945f6d076aa743167ad87f0`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0` - unknown; unknown

```console
$ docker pull mysql@sha256:562e52131be78d5785d4b15e6ef1e2b5d4864b4dc1bafbfda3d35f8ef52efe69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07583b06dfa1320f8c7db708de73daf6425439d0248a26d903b59b73b6751997`

```dockerfile
```

-	Layers:
	-	`sha256:39002ac4947a12cbfa6fcd3dc3cea50116b8fe048cb6a9c7ecfcfc5320b07878`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 5.3 MB (5320761 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cacb4fcc96cd697e211b41efc2212fad46a3b395848eb94a23ab68a7b1511755`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10.0` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dc8d0ffa21ad7eec9170be85a19fb064ea67a62a1b71bec98e366486b95e00cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288361895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9121d1c53f74ce4d2fc264b9a514061043b41b16b1e40f245a6f79cab7d01c5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:38 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:39 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:39 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:23 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:11 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:11 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:11 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cb20f51f2f172571331fd1ef91470063db1fdc6d9aa824716ac4a906070ea8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a65606519f61562485bc40d9a11f1056712bf0be9cbd54364b745745f985fd74`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 737.5 KB (737528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a41b7be17e17f67159a104c8a7774e75bca8146dc5706a76f5e4b3c27130807d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.8 MB (5800589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3814fe2e38db4f73f85f6dd2a06b5c90c94b0a1e9ded9f6cd941c02daf3d4afa`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 2.6 KB (2611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19e4c118c250ab113b14a2543ac3c8c4c28b564d12cc65a7d2835fde84749c16`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6c6cde5e0e4380e7e4ffdf2c003c4b453c266373249d16632edcbdb01e992c`  
		Last Modified: Mon, 14 Dec 2026 22:12:42 GMT  
		Size: 63.8 MB (63806753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f44e3b6829a03023b3bea1d58fbf273ee231850e560ef8fdbb0f92dca99cdb2`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8c1b9ab505f8bb74db02294c67b9cb1245ed4c4e5b620a3bfce5a8ac6ef7f54`  
		Last Modified: Mon, 14 Dec 2026 22:12:44 GMT  
		Size: 179.5 MB (179514004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44a76a810cc9efc59ebf32373f14c58b255f6fb80707471fc84fcbcc522466dd`  
		Last Modified: Mon, 14 Dec 2026 22:12:40 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0` - unknown; unknown

```console
$ docker pull mysql@sha256:807073dece6c66132f83d9a7bfc40de0b605c0762e4cc0c072e5cc0ddba324fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c03c79cfc8e15edf9b5d5f1aab98caa850d7c168a082b938adfb5316ca7e389`

```dockerfile
```

-	Layers:
	-	`sha256:0885cf2bdad36f825e69d610a9a0d2b28af114116dabf5422718120c54d88f6d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.3 MB (5319270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b101acf89501238c03ce913619ccf5ac89eca1033c828dc16ac0a404ae2dc642`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10.0-oracle`

```console
$ docker pull mysql@sha256:b2d806b60b499a55279a781a292f057263190c4a769e81cd18af013b31ebee92
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10.0-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:62cd5fc0d9728037d615af48d90d3e3c01534d83ca9187a319964cfc501273c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291964370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d4d4fecb8b2d018de00da828d74276bf7b4e884c2b17b224594a63ddcc72ce0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:48 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:50 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:50 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:36 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:33 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:33 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:33 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72cf744ccdf83e0b86c5a5e45fa6010f61e44405248f7fea3d38ff66e015026b`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d3a5dda610babf76b3499d8c31c970690f4ac5e30b82185e7d659d54d3d56f`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:843ef9a08ea9a8dcc2babaebc76cfe356519b285e928c0d8bc0772744c5e42ae`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebbae063e14fcac36f93b503707e7e76ca32b0225df9f1bbb74c1153126f9619`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c739c2f1b9df4aac9ae483d395fb5734b3c7e717a0e53eda47ead6d2497c90`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c129fe475bec266fb99ebefc51b64c9ef0522291489cbffeb316f71d03c1e0a6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 63.8 MB (63782743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dda8c567e901afcfd3c4439ee64a8ec7f8beed8ed3c9b629f99372e31b907185`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3129defcdefa2b65a4eb138028f890dfaa847212d135d55f35a70a4391ef79c7`  
		Last Modified: Mon, 14 Dec 2026 22:13:06 GMT  
		Size: 181.2 MB (181245165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:322b29035fe1472d1588e7dd5855c98f147773346945f6d076aa743167ad87f0`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:562e52131be78d5785d4b15e6ef1e2b5d4864b4dc1bafbfda3d35f8ef52efe69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07583b06dfa1320f8c7db708de73daf6425439d0248a26d903b59b73b6751997`

```dockerfile
```

-	Layers:
	-	`sha256:39002ac4947a12cbfa6fcd3dc3cea50116b8fe048cb6a9c7ecfcfc5320b07878`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 5.3 MB (5320761 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cacb4fcc96cd697e211b41efc2212fad46a3b395848eb94a23ab68a7b1511755`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10.0-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dc8d0ffa21ad7eec9170be85a19fb064ea67a62a1b71bec98e366486b95e00cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288361895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9121d1c53f74ce4d2fc264b9a514061043b41b16b1e40f245a6f79cab7d01c5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:38 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:39 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:39 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:23 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:11 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:11 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:11 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cb20f51f2f172571331fd1ef91470063db1fdc6d9aa824716ac4a906070ea8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a65606519f61562485bc40d9a11f1056712bf0be9cbd54364b745745f985fd74`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 737.5 KB (737528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a41b7be17e17f67159a104c8a7774e75bca8146dc5706a76f5e4b3c27130807d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.8 MB (5800589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3814fe2e38db4f73f85f6dd2a06b5c90c94b0a1e9ded9f6cd941c02daf3d4afa`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 2.6 KB (2611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19e4c118c250ab113b14a2543ac3c8c4c28b564d12cc65a7d2835fde84749c16`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6c6cde5e0e4380e7e4ffdf2c003c4b453c266373249d16632edcbdb01e992c`  
		Last Modified: Mon, 14 Dec 2026 22:12:42 GMT  
		Size: 63.8 MB (63806753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f44e3b6829a03023b3bea1d58fbf273ee231850e560ef8fdbb0f92dca99cdb2`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8c1b9ab505f8bb74db02294c67b9cb1245ed4c4e5b620a3bfce5a8ac6ef7f54`  
		Last Modified: Mon, 14 Dec 2026 22:12:44 GMT  
		Size: 179.5 MB (179514004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44a76a810cc9efc59ebf32373f14c58b255f6fb80707471fc84fcbcc522466dd`  
		Last Modified: Mon, 14 Dec 2026 22:12:40 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:807073dece6c66132f83d9a7bfc40de0b605c0762e4cc0c072e5cc0ddba324fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c03c79cfc8e15edf9b5d5f1aab98caa850d7c168a082b938adfb5316ca7e389`

```dockerfile
```

-	Layers:
	-	`sha256:0885cf2bdad36f825e69d610a9a0d2b28af114116dabf5422718120c54d88f6d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.3 MB (5319270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b101acf89501238c03ce913619ccf5ac89eca1033c828dc16ac0a404ae2dc642`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10.0-oraclelinux9`

```console
$ docker pull mysql@sha256:b2d806b60b499a55279a781a292f057263190c4a769e81cd18af013b31ebee92
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10.0-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:62cd5fc0d9728037d615af48d90d3e3c01534d83ca9187a319964cfc501273c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291964370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d4d4fecb8b2d018de00da828d74276bf7b4e884c2b17b224594a63ddcc72ce0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:48 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:50 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:50 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:36 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:33 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:33 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:33 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72cf744ccdf83e0b86c5a5e45fa6010f61e44405248f7fea3d38ff66e015026b`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d3a5dda610babf76b3499d8c31c970690f4ac5e30b82185e7d659d54d3d56f`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:843ef9a08ea9a8dcc2babaebc76cfe356519b285e928c0d8bc0772744c5e42ae`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebbae063e14fcac36f93b503707e7e76ca32b0225df9f1bbb74c1153126f9619`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c739c2f1b9df4aac9ae483d395fb5734b3c7e717a0e53eda47ead6d2497c90`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c129fe475bec266fb99ebefc51b64c9ef0522291489cbffeb316f71d03c1e0a6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 63.8 MB (63782743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dda8c567e901afcfd3c4439ee64a8ec7f8beed8ed3c9b629f99372e31b907185`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3129defcdefa2b65a4eb138028f890dfaa847212d135d55f35a70a4391ef79c7`  
		Last Modified: Mon, 14 Dec 2026 22:13:06 GMT  
		Size: 181.2 MB (181245165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:322b29035fe1472d1588e7dd5855c98f147773346945f6d076aa743167ad87f0`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:562e52131be78d5785d4b15e6ef1e2b5d4864b4dc1bafbfda3d35f8ef52efe69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07583b06dfa1320f8c7db708de73daf6425439d0248a26d903b59b73b6751997`

```dockerfile
```

-	Layers:
	-	`sha256:39002ac4947a12cbfa6fcd3dc3cea50116b8fe048cb6a9c7ecfcfc5320b07878`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 5.3 MB (5320761 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cacb4fcc96cd697e211b41efc2212fad46a3b395848eb94a23ab68a7b1511755`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10.0-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dc8d0ffa21ad7eec9170be85a19fb064ea67a62a1b71bec98e366486b95e00cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288361895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9121d1c53f74ce4d2fc264b9a514061043b41b16b1e40f245a6f79cab7d01c5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:38 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:39 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:39 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:23 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:11 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:11 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:11 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cb20f51f2f172571331fd1ef91470063db1fdc6d9aa824716ac4a906070ea8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a65606519f61562485bc40d9a11f1056712bf0be9cbd54364b745745f985fd74`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 737.5 KB (737528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a41b7be17e17f67159a104c8a7774e75bca8146dc5706a76f5e4b3c27130807d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.8 MB (5800589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3814fe2e38db4f73f85f6dd2a06b5c90c94b0a1e9ded9f6cd941c02daf3d4afa`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 2.6 KB (2611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19e4c118c250ab113b14a2543ac3c8c4c28b564d12cc65a7d2835fde84749c16`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6c6cde5e0e4380e7e4ffdf2c003c4b453c266373249d16632edcbdb01e992c`  
		Last Modified: Mon, 14 Dec 2026 22:12:42 GMT  
		Size: 63.8 MB (63806753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f44e3b6829a03023b3bea1d58fbf273ee231850e560ef8fdbb0f92dca99cdb2`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8c1b9ab505f8bb74db02294c67b9cb1245ed4c4e5b620a3bfce5a8ac6ef7f54`  
		Last Modified: Mon, 14 Dec 2026 22:12:44 GMT  
		Size: 179.5 MB (179514004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44a76a810cc9efc59ebf32373f14c58b255f6fb80707471fc84fcbcc522466dd`  
		Last Modified: Mon, 14 Dec 2026 22:12:40 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:807073dece6c66132f83d9a7bfc40de0b605c0762e4cc0c072e5cc0ddba324fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c03c79cfc8e15edf9b5d5f1aab98caa850d7c168a082b938adfb5316ca7e389`

```dockerfile
```

-	Layers:
	-	`sha256:0885cf2bdad36f825e69d610a9a0d2b28af114116dabf5422718120c54d88f6d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.3 MB (5319270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b101acf89501238c03ce913619ccf5ac89eca1033c828dc16ac0a404ae2dc642`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10.0.1`

```console
$ docker pull mysql@sha256:b2d806b60b499a55279a781a292f057263190c4a769e81cd18af013b31ebee92
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10.0.1` - linux; amd64

```console
$ docker pull mysql@sha256:62cd5fc0d9728037d615af48d90d3e3c01534d83ca9187a319964cfc501273c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291964370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d4d4fecb8b2d018de00da828d74276bf7b4e884c2b17b224594a63ddcc72ce0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:48 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:50 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:50 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:36 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:33 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:33 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:33 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72cf744ccdf83e0b86c5a5e45fa6010f61e44405248f7fea3d38ff66e015026b`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d3a5dda610babf76b3499d8c31c970690f4ac5e30b82185e7d659d54d3d56f`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:843ef9a08ea9a8dcc2babaebc76cfe356519b285e928c0d8bc0772744c5e42ae`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebbae063e14fcac36f93b503707e7e76ca32b0225df9f1bbb74c1153126f9619`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c739c2f1b9df4aac9ae483d395fb5734b3c7e717a0e53eda47ead6d2497c90`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c129fe475bec266fb99ebefc51b64c9ef0522291489cbffeb316f71d03c1e0a6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 63.8 MB (63782743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dda8c567e901afcfd3c4439ee64a8ec7f8beed8ed3c9b629f99372e31b907185`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3129defcdefa2b65a4eb138028f890dfaa847212d135d55f35a70a4391ef79c7`  
		Last Modified: Mon, 14 Dec 2026 22:13:06 GMT  
		Size: 181.2 MB (181245165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:322b29035fe1472d1588e7dd5855c98f147773346945f6d076aa743167ad87f0`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0.1` - unknown; unknown

```console
$ docker pull mysql@sha256:562e52131be78d5785d4b15e6ef1e2b5d4864b4dc1bafbfda3d35f8ef52efe69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07583b06dfa1320f8c7db708de73daf6425439d0248a26d903b59b73b6751997`

```dockerfile
```

-	Layers:
	-	`sha256:39002ac4947a12cbfa6fcd3dc3cea50116b8fe048cb6a9c7ecfcfc5320b07878`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 5.3 MB (5320761 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cacb4fcc96cd697e211b41efc2212fad46a3b395848eb94a23ab68a7b1511755`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10.0.1` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dc8d0ffa21ad7eec9170be85a19fb064ea67a62a1b71bec98e366486b95e00cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288361895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9121d1c53f74ce4d2fc264b9a514061043b41b16b1e40f245a6f79cab7d01c5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:38 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:39 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:39 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:23 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:11 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:11 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:11 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cb20f51f2f172571331fd1ef91470063db1fdc6d9aa824716ac4a906070ea8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a65606519f61562485bc40d9a11f1056712bf0be9cbd54364b745745f985fd74`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 737.5 KB (737528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a41b7be17e17f67159a104c8a7774e75bca8146dc5706a76f5e4b3c27130807d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.8 MB (5800589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3814fe2e38db4f73f85f6dd2a06b5c90c94b0a1e9ded9f6cd941c02daf3d4afa`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 2.6 KB (2611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19e4c118c250ab113b14a2543ac3c8c4c28b564d12cc65a7d2835fde84749c16`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6c6cde5e0e4380e7e4ffdf2c003c4b453c266373249d16632edcbdb01e992c`  
		Last Modified: Mon, 14 Dec 2026 22:12:42 GMT  
		Size: 63.8 MB (63806753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f44e3b6829a03023b3bea1d58fbf273ee231850e560ef8fdbb0f92dca99cdb2`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8c1b9ab505f8bb74db02294c67b9cb1245ed4c4e5b620a3bfce5a8ac6ef7f54`  
		Last Modified: Mon, 14 Dec 2026 22:12:44 GMT  
		Size: 179.5 MB (179514004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44a76a810cc9efc59ebf32373f14c58b255f6fb80707471fc84fcbcc522466dd`  
		Last Modified: Mon, 14 Dec 2026 22:12:40 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0.1` - unknown; unknown

```console
$ docker pull mysql@sha256:807073dece6c66132f83d9a7bfc40de0b605c0762e4cc0c072e5cc0ddba324fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c03c79cfc8e15edf9b5d5f1aab98caa850d7c168a082b938adfb5316ca7e389`

```dockerfile
```

-	Layers:
	-	`sha256:0885cf2bdad36f825e69d610a9a0d2b28af114116dabf5422718120c54d88f6d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.3 MB (5319270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b101acf89501238c03ce913619ccf5ac89eca1033c828dc16ac0a404ae2dc642`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10.0.1-oracle`

```console
$ docker pull mysql@sha256:b2d806b60b499a55279a781a292f057263190c4a769e81cd18af013b31ebee92
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10.0.1-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:62cd5fc0d9728037d615af48d90d3e3c01534d83ca9187a319964cfc501273c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291964370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d4d4fecb8b2d018de00da828d74276bf7b4e884c2b17b224594a63ddcc72ce0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:48 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:50 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:50 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:36 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:33 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:33 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:33 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72cf744ccdf83e0b86c5a5e45fa6010f61e44405248f7fea3d38ff66e015026b`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d3a5dda610babf76b3499d8c31c970690f4ac5e30b82185e7d659d54d3d56f`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:843ef9a08ea9a8dcc2babaebc76cfe356519b285e928c0d8bc0772744c5e42ae`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebbae063e14fcac36f93b503707e7e76ca32b0225df9f1bbb74c1153126f9619`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c739c2f1b9df4aac9ae483d395fb5734b3c7e717a0e53eda47ead6d2497c90`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c129fe475bec266fb99ebefc51b64c9ef0522291489cbffeb316f71d03c1e0a6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 63.8 MB (63782743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dda8c567e901afcfd3c4439ee64a8ec7f8beed8ed3c9b629f99372e31b907185`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3129defcdefa2b65a4eb138028f890dfaa847212d135d55f35a70a4391ef79c7`  
		Last Modified: Mon, 14 Dec 2026 22:13:06 GMT  
		Size: 181.2 MB (181245165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:322b29035fe1472d1588e7dd5855c98f147773346945f6d076aa743167ad87f0`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0.1-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:562e52131be78d5785d4b15e6ef1e2b5d4864b4dc1bafbfda3d35f8ef52efe69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07583b06dfa1320f8c7db708de73daf6425439d0248a26d903b59b73b6751997`

```dockerfile
```

-	Layers:
	-	`sha256:39002ac4947a12cbfa6fcd3dc3cea50116b8fe048cb6a9c7ecfcfc5320b07878`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 5.3 MB (5320761 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cacb4fcc96cd697e211b41efc2212fad46a3b395848eb94a23ab68a7b1511755`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10.0.1-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dc8d0ffa21ad7eec9170be85a19fb064ea67a62a1b71bec98e366486b95e00cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288361895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9121d1c53f74ce4d2fc264b9a514061043b41b16b1e40f245a6f79cab7d01c5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:38 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:39 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:39 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:23 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:11 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:11 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:11 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cb20f51f2f172571331fd1ef91470063db1fdc6d9aa824716ac4a906070ea8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a65606519f61562485bc40d9a11f1056712bf0be9cbd54364b745745f985fd74`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 737.5 KB (737528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a41b7be17e17f67159a104c8a7774e75bca8146dc5706a76f5e4b3c27130807d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.8 MB (5800589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3814fe2e38db4f73f85f6dd2a06b5c90c94b0a1e9ded9f6cd941c02daf3d4afa`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 2.6 KB (2611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19e4c118c250ab113b14a2543ac3c8c4c28b564d12cc65a7d2835fde84749c16`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6c6cde5e0e4380e7e4ffdf2c003c4b453c266373249d16632edcbdb01e992c`  
		Last Modified: Mon, 14 Dec 2026 22:12:42 GMT  
		Size: 63.8 MB (63806753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f44e3b6829a03023b3bea1d58fbf273ee231850e560ef8fdbb0f92dca99cdb2`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8c1b9ab505f8bb74db02294c67b9cb1245ed4c4e5b620a3bfce5a8ac6ef7f54`  
		Last Modified: Mon, 14 Dec 2026 22:12:44 GMT  
		Size: 179.5 MB (179514004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44a76a810cc9efc59ebf32373f14c58b255f6fb80707471fc84fcbcc522466dd`  
		Last Modified: Mon, 14 Dec 2026 22:12:40 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0.1-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:807073dece6c66132f83d9a7bfc40de0b605c0762e4cc0c072e5cc0ddba324fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c03c79cfc8e15edf9b5d5f1aab98caa850d7c168a082b938adfb5316ca7e389`

```dockerfile
```

-	Layers:
	-	`sha256:0885cf2bdad36f825e69d610a9a0d2b28af114116dabf5422718120c54d88f6d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.3 MB (5319270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b101acf89501238c03ce913619ccf5ac89eca1033c828dc16ac0a404ae2dc642`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:26.10.0.1-oraclelinux9`

```console
$ docker pull mysql@sha256:b2d806b60b499a55279a781a292f057263190c4a769e81cd18af013b31ebee92
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:26.10.0.1-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:62cd5fc0d9728037d615af48d90d3e3c01534d83ca9187a319964cfc501273c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291964370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d4d4fecb8b2d018de00da828d74276bf7b4e884c2b17b224594a63ddcc72ce0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:48 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:50 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:50 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:36 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:33 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:33 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:33 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72cf744ccdf83e0b86c5a5e45fa6010f61e44405248f7fea3d38ff66e015026b`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d3a5dda610babf76b3499d8c31c970690f4ac5e30b82185e7d659d54d3d56f`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:843ef9a08ea9a8dcc2babaebc76cfe356519b285e928c0d8bc0772744c5e42ae`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebbae063e14fcac36f93b503707e7e76ca32b0225df9f1bbb74c1153126f9619`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c739c2f1b9df4aac9ae483d395fb5734b3c7e717a0e53eda47ead6d2497c90`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c129fe475bec266fb99ebefc51b64c9ef0522291489cbffeb316f71d03c1e0a6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 63.8 MB (63782743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dda8c567e901afcfd3c4439ee64a8ec7f8beed8ed3c9b629f99372e31b907185`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3129defcdefa2b65a4eb138028f890dfaa847212d135d55f35a70a4391ef79c7`  
		Last Modified: Mon, 14 Dec 2026 22:13:06 GMT  
		Size: 181.2 MB (181245165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:322b29035fe1472d1588e7dd5855c98f147773346945f6d076aa743167ad87f0`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0.1-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:562e52131be78d5785d4b15e6ef1e2b5d4864b4dc1bafbfda3d35f8ef52efe69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07583b06dfa1320f8c7db708de73daf6425439d0248a26d903b59b73b6751997`

```dockerfile
```

-	Layers:
	-	`sha256:39002ac4947a12cbfa6fcd3dc3cea50116b8fe048cb6a9c7ecfcfc5320b07878`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 5.3 MB (5320761 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cacb4fcc96cd697e211b41efc2212fad46a3b395848eb94a23ab68a7b1511755`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:26.10.0.1-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dc8d0ffa21ad7eec9170be85a19fb064ea67a62a1b71bec98e366486b95e00cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288361895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9121d1c53f74ce4d2fc264b9a514061043b41b16b1e40f245a6f79cab7d01c5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:38 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:39 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:39 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:23 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:11 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:11 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:11 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cb20f51f2f172571331fd1ef91470063db1fdc6d9aa824716ac4a906070ea8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a65606519f61562485bc40d9a11f1056712bf0be9cbd54364b745745f985fd74`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 737.5 KB (737528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a41b7be17e17f67159a104c8a7774e75bca8146dc5706a76f5e4b3c27130807d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.8 MB (5800589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3814fe2e38db4f73f85f6dd2a06b5c90c94b0a1e9ded9f6cd941c02daf3d4afa`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 2.6 KB (2611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19e4c118c250ab113b14a2543ac3c8c4c28b564d12cc65a7d2835fde84749c16`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6c6cde5e0e4380e7e4ffdf2c003c4b453c266373249d16632edcbdb01e992c`  
		Last Modified: Mon, 14 Dec 2026 22:12:42 GMT  
		Size: 63.8 MB (63806753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f44e3b6829a03023b3bea1d58fbf273ee231850e560ef8fdbb0f92dca99cdb2`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8c1b9ab505f8bb74db02294c67b9cb1245ed4c4e5b620a3bfce5a8ac6ef7f54`  
		Last Modified: Mon, 14 Dec 2026 22:12:44 GMT  
		Size: 179.5 MB (179514004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44a76a810cc9efc59ebf32373f14c58b255f6fb80707471fc84fcbcc522466dd`  
		Last Modified: Mon, 14 Dec 2026 22:12:40 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:26.10.0.1-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:807073dece6c66132f83d9a7bfc40de0b605c0762e4cc0c072e5cc0ddba324fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c03c79cfc8e15edf9b5d5f1aab98caa850d7c168a082b938adfb5316ca7e389`

```dockerfile
```

-	Layers:
	-	`sha256:0885cf2bdad36f825e69d610a9a0d2b28af114116dabf5422718120c54d88f6d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.3 MB (5319270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b101acf89501238c03ce913619ccf5ac89eca1033c828dc16ac0a404ae2dc642`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8`

```console
$ docker pull mysql@sha256:2eefa37102820b382a2655dd5f0d3c237dc9e7101881cf8606f0552b134676ac
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8` - linux; amd64

```console
$ docker pull mysql@sha256:539c92df902f18a8128404ed8f13ed30a5fb12ae6b0849187aafaa0e278cf7c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231015036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b95150ba8d7fe1febd2ea2de206c0c5b8ba748d0d852b9c74556dba19b345e8c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:10:08 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:10:09 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:10:09 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:53 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:40 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:40 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:40 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03d72ba1513a426ec9d06f1b3895ed4628d5bcfe7abddd3c7481e39cf6bdd5b5`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79bd3270d3277ddf591dc8024b580d3151de7453137695fb8699807bfd2642ac`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0a06b14467ac952d1a14ec9a2395bc863ec13c0c6cbd7d2796ccf299b7e2630`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 6.2 MB (6185322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e44a902851f9226a149bc1fab12f93fc5787d7110cb8432ca0e7f12896fa2bb0`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5732e5d6f134a143a757d61c2e04bd9cf2cacb8e30ea01c3d5809523435a14de`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e0bef96c96eed1b4622dfa7babcd9cfdd7d41a2fdd8a1b0f898a03a0cda2fc1`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 51.7 MB (51669098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54c9de00c3e56798f89df76d5abca298ca519dd574098d422bef64bc5da385e6`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9994b4c57ac50de18167b328a0b30c6952a358714c1d575f440d3942eef28b9f`  
		Last Modified: Mon, 14 Dec 2026 22:13:17 GMT  
		Size: 132.4 MB (132409413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f8a7541e1c6c7245e286eee5c406e462006736b936966fc33a697b118b2db24`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8` - unknown; unknown

```console
$ docker pull mysql@sha256:7cb96685c417855d54d7e425e28d301d995fd4dbaed723b12ecf5293618e9d37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728648 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04e3d0ba48dab390ccf65817612bd22e0cb1053d7bba1370e8f78d36853e4d25`

```dockerfile
```

-	Layers:
	-	`sha256:408ebbc0af28cf12bf617465a425dcf63e0cc3e9930c9e825b0a6c9f7da158a8`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 15.7 MB (15694387 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ac4eec43f03dd67c1f30879028b27f097815f2a434a7f74e004ef99201276b9`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:499bc21f390219c18d05b092c84d667bbcc1dcad282fbdf5a467b90e2cf092f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225659611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eafc133d1af31522f35303cdecedd70083a32cd864f52b4d9476a70df1811801`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:46 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:32 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:23 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:23 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:23 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67214858faec7cfaec05f407ac37169a8801e1af67e4b88f200b3ff45853de25`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 890.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb274053918426739a2642a1bb4500dbd7b16563e7bc38a6af0d87e3623df9d9`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:160c55f2497a3edc47e91ed009f580ffb7fb10f683a3f29dda2c603d5b782248`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5e66fa58a17091cb4a623499200dc15d2c7b8fed9215ef0a1e4874bcaf8f594`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d7979924d3faa2ed6381fb9561fbe413799833abe84298095db422b9ce21077`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c83a93add32a02b0399a90e83619b7a37160f349405013981005f3aecf9f7ff8`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 49.9 MB (49850182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef7ddd07e89589a9168d84e6a2bdc0ad0a54795846bfa100d9ffc1c314073857`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb5a98f2a251eca03759be173180d752dee1d5ff9f878a84291f24ca9d20e431`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 130.8 MB (130768254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de11515a211b7cc74640e5bd1b67ea9e4bd6c0f9075eb8ea15cd3a8281b9fbb3`  
		Last Modified: Mon, 14 Dec 2026 22:12:57 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8` - unknown; unknown

```console
$ docker pull mysql@sha256:bd8ca254086ae4c24ea0df0e306d46608564656c37d13d65fc1b567356dd95f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727389 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80af08b8291969efe1b3b853716acb244e08f4a0e5f90ed07e027901713e84a1`

```dockerfile
```

-	Layers:
	-	`sha256:c24e4d736b5adba1f88c9d5cf3edabb3a32a9a0628485b24665feb1e6a00ca03`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 15.7 MB (15692823 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff5a000f60f0f6a71a0fe3b4912e9cc50fd9ff648f9e32aca3eed5ce4b1eaa3f`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8-oracle`

```console
$ docker pull mysql@sha256:2eefa37102820b382a2655dd5f0d3c237dc9e7101881cf8606f0552b134676ac
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:539c92df902f18a8128404ed8f13ed30a5fb12ae6b0849187aafaa0e278cf7c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231015036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b95150ba8d7fe1febd2ea2de206c0c5b8ba748d0d852b9c74556dba19b345e8c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:10:08 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:10:09 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:10:09 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:53 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:40 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:40 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:40 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03d72ba1513a426ec9d06f1b3895ed4628d5bcfe7abddd3c7481e39cf6bdd5b5`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79bd3270d3277ddf591dc8024b580d3151de7453137695fb8699807bfd2642ac`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0a06b14467ac952d1a14ec9a2395bc863ec13c0c6cbd7d2796ccf299b7e2630`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 6.2 MB (6185322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e44a902851f9226a149bc1fab12f93fc5787d7110cb8432ca0e7f12896fa2bb0`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5732e5d6f134a143a757d61c2e04bd9cf2cacb8e30ea01c3d5809523435a14de`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e0bef96c96eed1b4622dfa7babcd9cfdd7d41a2fdd8a1b0f898a03a0cda2fc1`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 51.7 MB (51669098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54c9de00c3e56798f89df76d5abca298ca519dd574098d422bef64bc5da385e6`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9994b4c57ac50de18167b328a0b30c6952a358714c1d575f440d3942eef28b9f`  
		Last Modified: Mon, 14 Dec 2026 22:13:17 GMT  
		Size: 132.4 MB (132409413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f8a7541e1c6c7245e286eee5c406e462006736b936966fc33a697b118b2db24`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:7cb96685c417855d54d7e425e28d301d995fd4dbaed723b12ecf5293618e9d37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728648 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04e3d0ba48dab390ccf65817612bd22e0cb1053d7bba1370e8f78d36853e4d25`

```dockerfile
```

-	Layers:
	-	`sha256:408ebbc0af28cf12bf617465a425dcf63e0cc3e9930c9e825b0a6c9f7da158a8`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 15.7 MB (15694387 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ac4eec43f03dd67c1f30879028b27f097815f2a434a7f74e004ef99201276b9`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:499bc21f390219c18d05b092c84d667bbcc1dcad282fbdf5a467b90e2cf092f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225659611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eafc133d1af31522f35303cdecedd70083a32cd864f52b4d9476a70df1811801`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:46 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:32 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:23 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:23 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:23 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67214858faec7cfaec05f407ac37169a8801e1af67e4b88f200b3ff45853de25`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 890.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb274053918426739a2642a1bb4500dbd7b16563e7bc38a6af0d87e3623df9d9`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:160c55f2497a3edc47e91ed009f580ffb7fb10f683a3f29dda2c603d5b782248`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5e66fa58a17091cb4a623499200dc15d2c7b8fed9215ef0a1e4874bcaf8f594`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d7979924d3faa2ed6381fb9561fbe413799833abe84298095db422b9ce21077`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c83a93add32a02b0399a90e83619b7a37160f349405013981005f3aecf9f7ff8`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 49.9 MB (49850182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef7ddd07e89589a9168d84e6a2bdc0ad0a54795846bfa100d9ffc1c314073857`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb5a98f2a251eca03759be173180d752dee1d5ff9f878a84291f24ca9d20e431`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 130.8 MB (130768254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de11515a211b7cc74640e5bd1b67ea9e4bd6c0f9075eb8ea15cd3a8281b9fbb3`  
		Last Modified: Mon, 14 Dec 2026 22:12:57 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:bd8ca254086ae4c24ea0df0e306d46608564656c37d13d65fc1b567356dd95f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727389 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80af08b8291969efe1b3b853716acb244e08f4a0e5f90ed07e027901713e84a1`

```dockerfile
```

-	Layers:
	-	`sha256:c24e4d736b5adba1f88c9d5cf3edabb3a32a9a0628485b24665feb1e6a00ca03`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 15.7 MB (15692823 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff5a000f60f0f6a71a0fe3b4912e9cc50fd9ff648f9e32aca3eed5ce4b1eaa3f`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8-oraclelinux9`

```console
$ docker pull mysql@sha256:2eefa37102820b382a2655dd5f0d3c237dc9e7101881cf8606f0552b134676ac
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:539c92df902f18a8128404ed8f13ed30a5fb12ae6b0849187aafaa0e278cf7c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231015036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b95150ba8d7fe1febd2ea2de206c0c5b8ba748d0d852b9c74556dba19b345e8c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:10:08 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:10:09 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:10:09 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:53 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:40 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:40 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:40 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03d72ba1513a426ec9d06f1b3895ed4628d5bcfe7abddd3c7481e39cf6bdd5b5`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79bd3270d3277ddf591dc8024b580d3151de7453137695fb8699807bfd2642ac`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0a06b14467ac952d1a14ec9a2395bc863ec13c0c6cbd7d2796ccf299b7e2630`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 6.2 MB (6185322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e44a902851f9226a149bc1fab12f93fc5787d7110cb8432ca0e7f12896fa2bb0`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5732e5d6f134a143a757d61c2e04bd9cf2cacb8e30ea01c3d5809523435a14de`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e0bef96c96eed1b4622dfa7babcd9cfdd7d41a2fdd8a1b0f898a03a0cda2fc1`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 51.7 MB (51669098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54c9de00c3e56798f89df76d5abca298ca519dd574098d422bef64bc5da385e6`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9994b4c57ac50de18167b328a0b30c6952a358714c1d575f440d3942eef28b9f`  
		Last Modified: Mon, 14 Dec 2026 22:13:17 GMT  
		Size: 132.4 MB (132409413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f8a7541e1c6c7245e286eee5c406e462006736b936966fc33a697b118b2db24`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:7cb96685c417855d54d7e425e28d301d995fd4dbaed723b12ecf5293618e9d37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728648 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04e3d0ba48dab390ccf65817612bd22e0cb1053d7bba1370e8f78d36853e4d25`

```dockerfile
```

-	Layers:
	-	`sha256:408ebbc0af28cf12bf617465a425dcf63e0cc3e9930c9e825b0a6c9f7da158a8`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 15.7 MB (15694387 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ac4eec43f03dd67c1f30879028b27f097815f2a434a7f74e004ef99201276b9`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:499bc21f390219c18d05b092c84d667bbcc1dcad282fbdf5a467b90e2cf092f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225659611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eafc133d1af31522f35303cdecedd70083a32cd864f52b4d9476a70df1811801`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:46 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:32 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:23 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:23 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:23 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67214858faec7cfaec05f407ac37169a8801e1af67e4b88f200b3ff45853de25`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 890.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb274053918426739a2642a1bb4500dbd7b16563e7bc38a6af0d87e3623df9d9`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:160c55f2497a3edc47e91ed009f580ffb7fb10f683a3f29dda2c603d5b782248`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5e66fa58a17091cb4a623499200dc15d2c7b8fed9215ef0a1e4874bcaf8f594`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d7979924d3faa2ed6381fb9561fbe413799833abe84298095db422b9ce21077`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c83a93add32a02b0399a90e83619b7a37160f349405013981005f3aecf9f7ff8`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 49.9 MB (49850182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef7ddd07e89589a9168d84e6a2bdc0ad0a54795846bfa100d9ffc1c314073857`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb5a98f2a251eca03759be173180d752dee1d5ff9f878a84291f24ca9d20e431`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 130.8 MB (130768254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de11515a211b7cc74640e5bd1b67ea9e4bd6c0f9075eb8ea15cd3a8281b9fbb3`  
		Last Modified: Mon, 14 Dec 2026 22:12:57 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:bd8ca254086ae4c24ea0df0e306d46608564656c37d13d65fc1b567356dd95f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727389 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80af08b8291969efe1b3b853716acb244e08f4a0e5f90ed07e027901713e84a1`

```dockerfile
```

-	Layers:
	-	`sha256:c24e4d736b5adba1f88c9d5cf3edabb3a32a9a0628485b24665feb1e6a00ca03`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 15.7 MB (15692823 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff5a000f60f0f6a71a0fe3b4912e9cc50fd9ff648f9e32aca3eed5ce4b1eaa3f`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4`

```console
$ docker pull mysql@sha256:2eefa37102820b382a2655dd5f0d3c237dc9e7101881cf8606f0552b134676ac
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4` - linux; amd64

```console
$ docker pull mysql@sha256:539c92df902f18a8128404ed8f13ed30a5fb12ae6b0849187aafaa0e278cf7c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231015036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b95150ba8d7fe1febd2ea2de206c0c5b8ba748d0d852b9c74556dba19b345e8c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:10:08 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:10:09 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:10:09 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:53 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:40 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:40 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:40 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03d72ba1513a426ec9d06f1b3895ed4628d5bcfe7abddd3c7481e39cf6bdd5b5`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79bd3270d3277ddf591dc8024b580d3151de7453137695fb8699807bfd2642ac`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0a06b14467ac952d1a14ec9a2395bc863ec13c0c6cbd7d2796ccf299b7e2630`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 6.2 MB (6185322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e44a902851f9226a149bc1fab12f93fc5787d7110cb8432ca0e7f12896fa2bb0`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5732e5d6f134a143a757d61c2e04bd9cf2cacb8e30ea01c3d5809523435a14de`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e0bef96c96eed1b4622dfa7babcd9cfdd7d41a2fdd8a1b0f898a03a0cda2fc1`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 51.7 MB (51669098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54c9de00c3e56798f89df76d5abca298ca519dd574098d422bef64bc5da385e6`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9994b4c57ac50de18167b328a0b30c6952a358714c1d575f440d3942eef28b9f`  
		Last Modified: Mon, 14 Dec 2026 22:13:17 GMT  
		Size: 132.4 MB (132409413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f8a7541e1c6c7245e286eee5c406e462006736b936966fc33a697b118b2db24`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4` - unknown; unknown

```console
$ docker pull mysql@sha256:7cb96685c417855d54d7e425e28d301d995fd4dbaed723b12ecf5293618e9d37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728648 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04e3d0ba48dab390ccf65817612bd22e0cb1053d7bba1370e8f78d36853e4d25`

```dockerfile
```

-	Layers:
	-	`sha256:408ebbc0af28cf12bf617465a425dcf63e0cc3e9930c9e825b0a6c9f7da158a8`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 15.7 MB (15694387 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ac4eec43f03dd67c1f30879028b27f097815f2a434a7f74e004ef99201276b9`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:499bc21f390219c18d05b092c84d667bbcc1dcad282fbdf5a467b90e2cf092f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225659611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eafc133d1af31522f35303cdecedd70083a32cd864f52b4d9476a70df1811801`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:46 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:32 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:23 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:23 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:23 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67214858faec7cfaec05f407ac37169a8801e1af67e4b88f200b3ff45853de25`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 890.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb274053918426739a2642a1bb4500dbd7b16563e7bc38a6af0d87e3623df9d9`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:160c55f2497a3edc47e91ed009f580ffb7fb10f683a3f29dda2c603d5b782248`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5e66fa58a17091cb4a623499200dc15d2c7b8fed9215ef0a1e4874bcaf8f594`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d7979924d3faa2ed6381fb9561fbe413799833abe84298095db422b9ce21077`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c83a93add32a02b0399a90e83619b7a37160f349405013981005f3aecf9f7ff8`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 49.9 MB (49850182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef7ddd07e89589a9168d84e6a2bdc0ad0a54795846bfa100d9ffc1c314073857`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb5a98f2a251eca03759be173180d752dee1d5ff9f878a84291f24ca9d20e431`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 130.8 MB (130768254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de11515a211b7cc74640e5bd1b67ea9e4bd6c0f9075eb8ea15cd3a8281b9fbb3`  
		Last Modified: Mon, 14 Dec 2026 22:12:57 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4` - unknown; unknown

```console
$ docker pull mysql@sha256:bd8ca254086ae4c24ea0df0e306d46608564656c37d13d65fc1b567356dd95f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727389 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80af08b8291969efe1b3b853716acb244e08f4a0e5f90ed07e027901713e84a1`

```dockerfile
```

-	Layers:
	-	`sha256:c24e4d736b5adba1f88c9d5cf3edabb3a32a9a0628485b24665feb1e6a00ca03`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 15.7 MB (15692823 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff5a000f60f0f6a71a0fe3b4912e9cc50fd9ff648f9e32aca3eed5ce4b1eaa3f`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4-oracle`

```console
$ docker pull mysql@sha256:2eefa37102820b382a2655dd5f0d3c237dc9e7101881cf8606f0552b134676ac
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:539c92df902f18a8128404ed8f13ed30a5fb12ae6b0849187aafaa0e278cf7c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231015036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b95150ba8d7fe1febd2ea2de206c0c5b8ba748d0d852b9c74556dba19b345e8c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:10:08 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:10:09 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:10:09 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:53 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:40 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:40 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:40 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03d72ba1513a426ec9d06f1b3895ed4628d5bcfe7abddd3c7481e39cf6bdd5b5`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79bd3270d3277ddf591dc8024b580d3151de7453137695fb8699807bfd2642ac`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0a06b14467ac952d1a14ec9a2395bc863ec13c0c6cbd7d2796ccf299b7e2630`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 6.2 MB (6185322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e44a902851f9226a149bc1fab12f93fc5787d7110cb8432ca0e7f12896fa2bb0`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5732e5d6f134a143a757d61c2e04bd9cf2cacb8e30ea01c3d5809523435a14de`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e0bef96c96eed1b4622dfa7babcd9cfdd7d41a2fdd8a1b0f898a03a0cda2fc1`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 51.7 MB (51669098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54c9de00c3e56798f89df76d5abca298ca519dd574098d422bef64bc5da385e6`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9994b4c57ac50de18167b328a0b30c6952a358714c1d575f440d3942eef28b9f`  
		Last Modified: Mon, 14 Dec 2026 22:13:17 GMT  
		Size: 132.4 MB (132409413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f8a7541e1c6c7245e286eee5c406e462006736b936966fc33a697b118b2db24`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:7cb96685c417855d54d7e425e28d301d995fd4dbaed723b12ecf5293618e9d37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728648 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04e3d0ba48dab390ccf65817612bd22e0cb1053d7bba1370e8f78d36853e4d25`

```dockerfile
```

-	Layers:
	-	`sha256:408ebbc0af28cf12bf617465a425dcf63e0cc3e9930c9e825b0a6c9f7da158a8`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 15.7 MB (15694387 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ac4eec43f03dd67c1f30879028b27f097815f2a434a7f74e004ef99201276b9`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:499bc21f390219c18d05b092c84d667bbcc1dcad282fbdf5a467b90e2cf092f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225659611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eafc133d1af31522f35303cdecedd70083a32cd864f52b4d9476a70df1811801`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:46 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:32 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:23 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:23 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:23 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67214858faec7cfaec05f407ac37169a8801e1af67e4b88f200b3ff45853de25`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 890.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb274053918426739a2642a1bb4500dbd7b16563e7bc38a6af0d87e3623df9d9`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:160c55f2497a3edc47e91ed009f580ffb7fb10f683a3f29dda2c603d5b782248`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5e66fa58a17091cb4a623499200dc15d2c7b8fed9215ef0a1e4874bcaf8f594`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d7979924d3faa2ed6381fb9561fbe413799833abe84298095db422b9ce21077`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c83a93add32a02b0399a90e83619b7a37160f349405013981005f3aecf9f7ff8`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 49.9 MB (49850182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef7ddd07e89589a9168d84e6a2bdc0ad0a54795846bfa100d9ffc1c314073857`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb5a98f2a251eca03759be173180d752dee1d5ff9f878a84291f24ca9d20e431`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 130.8 MB (130768254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de11515a211b7cc74640e5bd1b67ea9e4bd6c0f9075eb8ea15cd3a8281b9fbb3`  
		Last Modified: Mon, 14 Dec 2026 22:12:57 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:bd8ca254086ae4c24ea0df0e306d46608564656c37d13d65fc1b567356dd95f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727389 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80af08b8291969efe1b3b853716acb244e08f4a0e5f90ed07e027901713e84a1`

```dockerfile
```

-	Layers:
	-	`sha256:c24e4d736b5adba1f88c9d5cf3edabb3a32a9a0628485b24665feb1e6a00ca03`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 15.7 MB (15692823 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff5a000f60f0f6a71a0fe3b4912e9cc50fd9ff648f9e32aca3eed5ce4b1eaa3f`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4-oraclelinux9`

```console
$ docker pull mysql@sha256:2eefa37102820b382a2655dd5f0d3c237dc9e7101881cf8606f0552b134676ac
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:539c92df902f18a8128404ed8f13ed30a5fb12ae6b0849187aafaa0e278cf7c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231015036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b95150ba8d7fe1febd2ea2de206c0c5b8ba748d0d852b9c74556dba19b345e8c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:10:08 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:10:09 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:10:09 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:53 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:40 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:40 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:40 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03d72ba1513a426ec9d06f1b3895ed4628d5bcfe7abddd3c7481e39cf6bdd5b5`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79bd3270d3277ddf591dc8024b580d3151de7453137695fb8699807bfd2642ac`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0a06b14467ac952d1a14ec9a2395bc863ec13c0c6cbd7d2796ccf299b7e2630`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 6.2 MB (6185322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e44a902851f9226a149bc1fab12f93fc5787d7110cb8432ca0e7f12896fa2bb0`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5732e5d6f134a143a757d61c2e04bd9cf2cacb8e30ea01c3d5809523435a14de`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e0bef96c96eed1b4622dfa7babcd9cfdd7d41a2fdd8a1b0f898a03a0cda2fc1`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 51.7 MB (51669098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54c9de00c3e56798f89df76d5abca298ca519dd574098d422bef64bc5da385e6`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9994b4c57ac50de18167b328a0b30c6952a358714c1d575f440d3942eef28b9f`  
		Last Modified: Mon, 14 Dec 2026 22:13:17 GMT  
		Size: 132.4 MB (132409413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f8a7541e1c6c7245e286eee5c406e462006736b936966fc33a697b118b2db24`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:7cb96685c417855d54d7e425e28d301d995fd4dbaed723b12ecf5293618e9d37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728648 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04e3d0ba48dab390ccf65817612bd22e0cb1053d7bba1370e8f78d36853e4d25`

```dockerfile
```

-	Layers:
	-	`sha256:408ebbc0af28cf12bf617465a425dcf63e0cc3e9930c9e825b0a6c9f7da158a8`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 15.7 MB (15694387 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ac4eec43f03dd67c1f30879028b27f097815f2a434a7f74e004ef99201276b9`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:499bc21f390219c18d05b092c84d667bbcc1dcad282fbdf5a467b90e2cf092f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225659611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eafc133d1af31522f35303cdecedd70083a32cd864f52b4d9476a70df1811801`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:46 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:32 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:23 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:23 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:23 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67214858faec7cfaec05f407ac37169a8801e1af67e4b88f200b3ff45853de25`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 890.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb274053918426739a2642a1bb4500dbd7b16563e7bc38a6af0d87e3623df9d9`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:160c55f2497a3edc47e91ed009f580ffb7fb10f683a3f29dda2c603d5b782248`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5e66fa58a17091cb4a623499200dc15d2c7b8fed9215ef0a1e4874bcaf8f594`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d7979924d3faa2ed6381fb9561fbe413799833abe84298095db422b9ce21077`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c83a93add32a02b0399a90e83619b7a37160f349405013981005f3aecf9f7ff8`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 49.9 MB (49850182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef7ddd07e89589a9168d84e6a2bdc0ad0a54795846bfa100d9ffc1c314073857`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb5a98f2a251eca03759be173180d752dee1d5ff9f878a84291f24ca9d20e431`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 130.8 MB (130768254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de11515a211b7cc74640e5bd1b67ea9e4bd6c0f9075eb8ea15cd3a8281b9fbb3`  
		Last Modified: Mon, 14 Dec 2026 22:12:57 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:bd8ca254086ae4c24ea0df0e306d46608564656c37d13d65fc1b567356dd95f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727389 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80af08b8291969efe1b3b853716acb244e08f4a0e5f90ed07e027901713e84a1`

```dockerfile
```

-	Layers:
	-	`sha256:c24e4d736b5adba1f88c9d5cf3edabb3a32a9a0628485b24665feb1e6a00ca03`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 15.7 MB (15692823 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff5a000f60f0f6a71a0fe3b4912e9cc50fd9ff648f9e32aca3eed5ce4b1eaa3f`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4.13`

```console
$ docker pull mysql@sha256:2eefa37102820b382a2655dd5f0d3c237dc9e7101881cf8606f0552b134676ac
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4.13` - linux; amd64

```console
$ docker pull mysql@sha256:539c92df902f18a8128404ed8f13ed30a5fb12ae6b0849187aafaa0e278cf7c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231015036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b95150ba8d7fe1febd2ea2de206c0c5b8ba748d0d852b9c74556dba19b345e8c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:10:08 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:10:09 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:10:09 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:53 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:40 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:40 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:40 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03d72ba1513a426ec9d06f1b3895ed4628d5bcfe7abddd3c7481e39cf6bdd5b5`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79bd3270d3277ddf591dc8024b580d3151de7453137695fb8699807bfd2642ac`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0a06b14467ac952d1a14ec9a2395bc863ec13c0c6cbd7d2796ccf299b7e2630`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 6.2 MB (6185322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e44a902851f9226a149bc1fab12f93fc5787d7110cb8432ca0e7f12896fa2bb0`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5732e5d6f134a143a757d61c2e04bd9cf2cacb8e30ea01c3d5809523435a14de`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e0bef96c96eed1b4622dfa7babcd9cfdd7d41a2fdd8a1b0f898a03a0cda2fc1`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 51.7 MB (51669098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54c9de00c3e56798f89df76d5abca298ca519dd574098d422bef64bc5da385e6`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9994b4c57ac50de18167b328a0b30c6952a358714c1d575f440d3942eef28b9f`  
		Last Modified: Mon, 14 Dec 2026 22:13:17 GMT  
		Size: 132.4 MB (132409413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f8a7541e1c6c7245e286eee5c406e462006736b936966fc33a697b118b2db24`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13` - unknown; unknown

```console
$ docker pull mysql@sha256:7cb96685c417855d54d7e425e28d301d995fd4dbaed723b12ecf5293618e9d37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728648 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04e3d0ba48dab390ccf65817612bd22e0cb1053d7bba1370e8f78d36853e4d25`

```dockerfile
```

-	Layers:
	-	`sha256:408ebbc0af28cf12bf617465a425dcf63e0cc3e9930c9e825b0a6c9f7da158a8`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 15.7 MB (15694387 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ac4eec43f03dd67c1f30879028b27f097815f2a434a7f74e004ef99201276b9`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4.13` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:499bc21f390219c18d05b092c84d667bbcc1dcad282fbdf5a467b90e2cf092f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225659611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eafc133d1af31522f35303cdecedd70083a32cd864f52b4d9476a70df1811801`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:46 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:32 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:23 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:23 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:23 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67214858faec7cfaec05f407ac37169a8801e1af67e4b88f200b3ff45853de25`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 890.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb274053918426739a2642a1bb4500dbd7b16563e7bc38a6af0d87e3623df9d9`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:160c55f2497a3edc47e91ed009f580ffb7fb10f683a3f29dda2c603d5b782248`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5e66fa58a17091cb4a623499200dc15d2c7b8fed9215ef0a1e4874bcaf8f594`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d7979924d3faa2ed6381fb9561fbe413799833abe84298095db422b9ce21077`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c83a93add32a02b0399a90e83619b7a37160f349405013981005f3aecf9f7ff8`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 49.9 MB (49850182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef7ddd07e89589a9168d84e6a2bdc0ad0a54795846bfa100d9ffc1c314073857`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb5a98f2a251eca03759be173180d752dee1d5ff9f878a84291f24ca9d20e431`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 130.8 MB (130768254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de11515a211b7cc74640e5bd1b67ea9e4bd6c0f9075eb8ea15cd3a8281b9fbb3`  
		Last Modified: Mon, 14 Dec 2026 22:12:57 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13` - unknown; unknown

```console
$ docker pull mysql@sha256:bd8ca254086ae4c24ea0df0e306d46608564656c37d13d65fc1b567356dd95f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727389 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80af08b8291969efe1b3b853716acb244e08f4a0e5f90ed07e027901713e84a1`

```dockerfile
```

-	Layers:
	-	`sha256:c24e4d736b5adba1f88c9d5cf3edabb3a32a9a0628485b24665feb1e6a00ca03`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 15.7 MB (15692823 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff5a000f60f0f6a71a0fe3b4912e9cc50fd9ff648f9e32aca3eed5ce4b1eaa3f`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4.13-oracle`

```console
$ docker pull mysql@sha256:2eefa37102820b382a2655dd5f0d3c237dc9e7101881cf8606f0552b134676ac
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4.13-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:539c92df902f18a8128404ed8f13ed30a5fb12ae6b0849187aafaa0e278cf7c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231015036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b95150ba8d7fe1febd2ea2de206c0c5b8ba748d0d852b9c74556dba19b345e8c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:10:08 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:10:09 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:10:09 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:53 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:40 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:40 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:40 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03d72ba1513a426ec9d06f1b3895ed4628d5bcfe7abddd3c7481e39cf6bdd5b5`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79bd3270d3277ddf591dc8024b580d3151de7453137695fb8699807bfd2642ac`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0a06b14467ac952d1a14ec9a2395bc863ec13c0c6cbd7d2796ccf299b7e2630`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 6.2 MB (6185322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e44a902851f9226a149bc1fab12f93fc5787d7110cb8432ca0e7f12896fa2bb0`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5732e5d6f134a143a757d61c2e04bd9cf2cacb8e30ea01c3d5809523435a14de`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e0bef96c96eed1b4622dfa7babcd9cfdd7d41a2fdd8a1b0f898a03a0cda2fc1`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 51.7 MB (51669098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54c9de00c3e56798f89df76d5abca298ca519dd574098d422bef64bc5da385e6`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9994b4c57ac50de18167b328a0b30c6952a358714c1d575f440d3942eef28b9f`  
		Last Modified: Mon, 14 Dec 2026 22:13:17 GMT  
		Size: 132.4 MB (132409413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f8a7541e1c6c7245e286eee5c406e462006736b936966fc33a697b118b2db24`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:7cb96685c417855d54d7e425e28d301d995fd4dbaed723b12ecf5293618e9d37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728648 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04e3d0ba48dab390ccf65817612bd22e0cb1053d7bba1370e8f78d36853e4d25`

```dockerfile
```

-	Layers:
	-	`sha256:408ebbc0af28cf12bf617465a425dcf63e0cc3e9930c9e825b0a6c9f7da158a8`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 15.7 MB (15694387 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ac4eec43f03dd67c1f30879028b27f097815f2a434a7f74e004ef99201276b9`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4.13-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:499bc21f390219c18d05b092c84d667bbcc1dcad282fbdf5a467b90e2cf092f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225659611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eafc133d1af31522f35303cdecedd70083a32cd864f52b4d9476a70df1811801`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:46 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:32 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:23 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:23 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:23 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67214858faec7cfaec05f407ac37169a8801e1af67e4b88f200b3ff45853de25`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 890.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb274053918426739a2642a1bb4500dbd7b16563e7bc38a6af0d87e3623df9d9`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:160c55f2497a3edc47e91ed009f580ffb7fb10f683a3f29dda2c603d5b782248`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5e66fa58a17091cb4a623499200dc15d2c7b8fed9215ef0a1e4874bcaf8f594`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d7979924d3faa2ed6381fb9561fbe413799833abe84298095db422b9ce21077`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c83a93add32a02b0399a90e83619b7a37160f349405013981005f3aecf9f7ff8`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 49.9 MB (49850182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef7ddd07e89589a9168d84e6a2bdc0ad0a54795846bfa100d9ffc1c314073857`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb5a98f2a251eca03759be173180d752dee1d5ff9f878a84291f24ca9d20e431`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 130.8 MB (130768254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de11515a211b7cc74640e5bd1b67ea9e4bd6c0f9075eb8ea15cd3a8281b9fbb3`  
		Last Modified: Mon, 14 Dec 2026 22:12:57 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:bd8ca254086ae4c24ea0df0e306d46608564656c37d13d65fc1b567356dd95f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727389 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80af08b8291969efe1b3b853716acb244e08f4a0e5f90ed07e027901713e84a1`

```dockerfile
```

-	Layers:
	-	`sha256:c24e4d736b5adba1f88c9d5cf3edabb3a32a9a0628485b24665feb1e6a00ca03`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 15.7 MB (15692823 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff5a000f60f0f6a71a0fe3b4912e9cc50fd9ff648f9e32aca3eed5ce4b1eaa3f`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4.13-oraclelinux9`

```console
$ docker pull mysql@sha256:2eefa37102820b382a2655dd5f0d3c237dc9e7101881cf8606f0552b134676ac
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4.13-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:539c92df902f18a8128404ed8f13ed30a5fb12ae6b0849187aafaa0e278cf7c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231015036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b95150ba8d7fe1febd2ea2de206c0c5b8ba748d0d852b9c74556dba19b345e8c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:10:08 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:10:09 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:10:09 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:53 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:40 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:40 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:40 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03d72ba1513a426ec9d06f1b3895ed4628d5bcfe7abddd3c7481e39cf6bdd5b5`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79bd3270d3277ddf591dc8024b580d3151de7453137695fb8699807bfd2642ac`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0a06b14467ac952d1a14ec9a2395bc863ec13c0c6cbd7d2796ccf299b7e2630`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 6.2 MB (6185322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e44a902851f9226a149bc1fab12f93fc5787d7110cb8432ca0e7f12896fa2bb0`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5732e5d6f134a143a757d61c2e04bd9cf2cacb8e30ea01c3d5809523435a14de`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e0bef96c96eed1b4622dfa7babcd9cfdd7d41a2fdd8a1b0f898a03a0cda2fc1`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 51.7 MB (51669098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54c9de00c3e56798f89df76d5abca298ca519dd574098d422bef64bc5da385e6`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9994b4c57ac50de18167b328a0b30c6952a358714c1d575f440d3942eef28b9f`  
		Last Modified: Mon, 14 Dec 2026 22:13:17 GMT  
		Size: 132.4 MB (132409413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f8a7541e1c6c7245e286eee5c406e462006736b936966fc33a697b118b2db24`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:7cb96685c417855d54d7e425e28d301d995fd4dbaed723b12ecf5293618e9d37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728648 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04e3d0ba48dab390ccf65817612bd22e0cb1053d7bba1370e8f78d36853e4d25`

```dockerfile
```

-	Layers:
	-	`sha256:408ebbc0af28cf12bf617465a425dcf63e0cc3e9930c9e825b0a6c9f7da158a8`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 15.7 MB (15694387 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ac4eec43f03dd67c1f30879028b27f097815f2a434a7f74e004ef99201276b9`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4.13-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:499bc21f390219c18d05b092c84d667bbcc1dcad282fbdf5a467b90e2cf092f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225659611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eafc133d1af31522f35303cdecedd70083a32cd864f52b4d9476a70df1811801`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:46 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:32 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:23 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:23 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:23 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67214858faec7cfaec05f407ac37169a8801e1af67e4b88f200b3ff45853de25`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 890.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb274053918426739a2642a1bb4500dbd7b16563e7bc38a6af0d87e3623df9d9`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:160c55f2497a3edc47e91ed009f580ffb7fb10f683a3f29dda2c603d5b782248`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5e66fa58a17091cb4a623499200dc15d2c7b8fed9215ef0a1e4874bcaf8f594`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d7979924d3faa2ed6381fb9561fbe413799833abe84298095db422b9ce21077`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c83a93add32a02b0399a90e83619b7a37160f349405013981005f3aecf9f7ff8`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 49.9 MB (49850182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef7ddd07e89589a9168d84e6a2bdc0ad0a54795846bfa100d9ffc1c314073857`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb5a98f2a251eca03759be173180d752dee1d5ff9f878a84291f24ca9d20e431`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 130.8 MB (130768254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de11515a211b7cc74640e5bd1b67ea9e4bd6c0f9075eb8ea15cd3a8281b9fbb3`  
		Last Modified: Mon, 14 Dec 2026 22:12:57 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:bd8ca254086ae4c24ea0df0e306d46608564656c37d13d65fc1b567356dd95f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727389 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80af08b8291969efe1b3b853716acb244e08f4a0e5f90ed07e027901713e84a1`

```dockerfile
```

-	Layers:
	-	`sha256:c24e4d736b5adba1f88c9d5cf3edabb3a32a9a0628485b24665feb1e6a00ca03`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 15.7 MB (15692823 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff5a000f60f0f6a71a0fe3b4912e9cc50fd9ff648f9e32aca3eed5ce4b1eaa3f`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4.13.1`

```console
$ docker pull mysql@sha256:2eefa37102820b382a2655dd5f0d3c237dc9e7101881cf8606f0552b134676ac
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4.13.1` - linux; amd64

```console
$ docker pull mysql@sha256:539c92df902f18a8128404ed8f13ed30a5fb12ae6b0849187aafaa0e278cf7c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231015036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b95150ba8d7fe1febd2ea2de206c0c5b8ba748d0d852b9c74556dba19b345e8c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:10:08 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:10:09 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:10:09 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:53 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:40 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:40 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:40 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03d72ba1513a426ec9d06f1b3895ed4628d5bcfe7abddd3c7481e39cf6bdd5b5`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79bd3270d3277ddf591dc8024b580d3151de7453137695fb8699807bfd2642ac`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0a06b14467ac952d1a14ec9a2395bc863ec13c0c6cbd7d2796ccf299b7e2630`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 6.2 MB (6185322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e44a902851f9226a149bc1fab12f93fc5787d7110cb8432ca0e7f12896fa2bb0`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5732e5d6f134a143a757d61c2e04bd9cf2cacb8e30ea01c3d5809523435a14de`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e0bef96c96eed1b4622dfa7babcd9cfdd7d41a2fdd8a1b0f898a03a0cda2fc1`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 51.7 MB (51669098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54c9de00c3e56798f89df76d5abca298ca519dd574098d422bef64bc5da385e6`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9994b4c57ac50de18167b328a0b30c6952a358714c1d575f440d3942eef28b9f`  
		Last Modified: Mon, 14 Dec 2026 22:13:17 GMT  
		Size: 132.4 MB (132409413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f8a7541e1c6c7245e286eee5c406e462006736b936966fc33a697b118b2db24`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13.1` - unknown; unknown

```console
$ docker pull mysql@sha256:7cb96685c417855d54d7e425e28d301d995fd4dbaed723b12ecf5293618e9d37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728648 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04e3d0ba48dab390ccf65817612bd22e0cb1053d7bba1370e8f78d36853e4d25`

```dockerfile
```

-	Layers:
	-	`sha256:408ebbc0af28cf12bf617465a425dcf63e0cc3e9930c9e825b0a6c9f7da158a8`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 15.7 MB (15694387 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ac4eec43f03dd67c1f30879028b27f097815f2a434a7f74e004ef99201276b9`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4.13.1` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:499bc21f390219c18d05b092c84d667bbcc1dcad282fbdf5a467b90e2cf092f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225659611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eafc133d1af31522f35303cdecedd70083a32cd864f52b4d9476a70df1811801`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:46 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:32 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:23 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:23 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:23 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67214858faec7cfaec05f407ac37169a8801e1af67e4b88f200b3ff45853de25`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 890.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb274053918426739a2642a1bb4500dbd7b16563e7bc38a6af0d87e3623df9d9`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:160c55f2497a3edc47e91ed009f580ffb7fb10f683a3f29dda2c603d5b782248`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5e66fa58a17091cb4a623499200dc15d2c7b8fed9215ef0a1e4874bcaf8f594`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d7979924d3faa2ed6381fb9561fbe413799833abe84298095db422b9ce21077`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c83a93add32a02b0399a90e83619b7a37160f349405013981005f3aecf9f7ff8`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 49.9 MB (49850182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef7ddd07e89589a9168d84e6a2bdc0ad0a54795846bfa100d9ffc1c314073857`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb5a98f2a251eca03759be173180d752dee1d5ff9f878a84291f24ca9d20e431`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 130.8 MB (130768254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de11515a211b7cc74640e5bd1b67ea9e4bd6c0f9075eb8ea15cd3a8281b9fbb3`  
		Last Modified: Mon, 14 Dec 2026 22:12:57 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13.1` - unknown; unknown

```console
$ docker pull mysql@sha256:bd8ca254086ae4c24ea0df0e306d46608564656c37d13d65fc1b567356dd95f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727389 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80af08b8291969efe1b3b853716acb244e08f4a0e5f90ed07e027901713e84a1`

```dockerfile
```

-	Layers:
	-	`sha256:c24e4d736b5adba1f88c9d5cf3edabb3a32a9a0628485b24665feb1e6a00ca03`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 15.7 MB (15692823 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff5a000f60f0f6a71a0fe3b4912e9cc50fd9ff648f9e32aca3eed5ce4b1eaa3f`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4.13.1-oracle`

```console
$ docker pull mysql@sha256:2eefa37102820b382a2655dd5f0d3c237dc9e7101881cf8606f0552b134676ac
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4.13.1-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:539c92df902f18a8128404ed8f13ed30a5fb12ae6b0849187aafaa0e278cf7c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231015036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b95150ba8d7fe1febd2ea2de206c0c5b8ba748d0d852b9c74556dba19b345e8c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:10:08 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:10:09 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:10:09 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:53 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:40 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:40 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:40 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03d72ba1513a426ec9d06f1b3895ed4628d5bcfe7abddd3c7481e39cf6bdd5b5`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79bd3270d3277ddf591dc8024b580d3151de7453137695fb8699807bfd2642ac`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0a06b14467ac952d1a14ec9a2395bc863ec13c0c6cbd7d2796ccf299b7e2630`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 6.2 MB (6185322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e44a902851f9226a149bc1fab12f93fc5787d7110cb8432ca0e7f12896fa2bb0`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5732e5d6f134a143a757d61c2e04bd9cf2cacb8e30ea01c3d5809523435a14de`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e0bef96c96eed1b4622dfa7babcd9cfdd7d41a2fdd8a1b0f898a03a0cda2fc1`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 51.7 MB (51669098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54c9de00c3e56798f89df76d5abca298ca519dd574098d422bef64bc5da385e6`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9994b4c57ac50de18167b328a0b30c6952a358714c1d575f440d3942eef28b9f`  
		Last Modified: Mon, 14 Dec 2026 22:13:17 GMT  
		Size: 132.4 MB (132409413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f8a7541e1c6c7245e286eee5c406e462006736b936966fc33a697b118b2db24`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13.1-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:7cb96685c417855d54d7e425e28d301d995fd4dbaed723b12ecf5293618e9d37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728648 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04e3d0ba48dab390ccf65817612bd22e0cb1053d7bba1370e8f78d36853e4d25`

```dockerfile
```

-	Layers:
	-	`sha256:408ebbc0af28cf12bf617465a425dcf63e0cc3e9930c9e825b0a6c9f7da158a8`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 15.7 MB (15694387 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ac4eec43f03dd67c1f30879028b27f097815f2a434a7f74e004ef99201276b9`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4.13.1-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:499bc21f390219c18d05b092c84d667bbcc1dcad282fbdf5a467b90e2cf092f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225659611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eafc133d1af31522f35303cdecedd70083a32cd864f52b4d9476a70df1811801`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:46 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:32 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:23 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:23 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:23 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67214858faec7cfaec05f407ac37169a8801e1af67e4b88f200b3ff45853de25`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 890.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb274053918426739a2642a1bb4500dbd7b16563e7bc38a6af0d87e3623df9d9`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:160c55f2497a3edc47e91ed009f580ffb7fb10f683a3f29dda2c603d5b782248`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5e66fa58a17091cb4a623499200dc15d2c7b8fed9215ef0a1e4874bcaf8f594`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d7979924d3faa2ed6381fb9561fbe413799833abe84298095db422b9ce21077`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c83a93add32a02b0399a90e83619b7a37160f349405013981005f3aecf9f7ff8`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 49.9 MB (49850182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef7ddd07e89589a9168d84e6a2bdc0ad0a54795846bfa100d9ffc1c314073857`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb5a98f2a251eca03759be173180d752dee1d5ff9f878a84291f24ca9d20e431`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 130.8 MB (130768254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de11515a211b7cc74640e5bd1b67ea9e4bd6c0f9075eb8ea15cd3a8281b9fbb3`  
		Last Modified: Mon, 14 Dec 2026 22:12:57 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13.1-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:bd8ca254086ae4c24ea0df0e306d46608564656c37d13d65fc1b567356dd95f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727389 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80af08b8291969efe1b3b853716acb244e08f4a0e5f90ed07e027901713e84a1`

```dockerfile
```

-	Layers:
	-	`sha256:c24e4d736b5adba1f88c9d5cf3edabb3a32a9a0628485b24665feb1e6a00ca03`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 15.7 MB (15692823 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff5a000f60f0f6a71a0fe3b4912e9cc50fd9ff648f9e32aca3eed5ce4b1eaa3f`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:8.4.13.1-oraclelinux9`

```console
$ docker pull mysql@sha256:2eefa37102820b382a2655dd5f0d3c237dc9e7101881cf8606f0552b134676ac
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8.4.13.1-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:539c92df902f18a8128404ed8f13ed30a5fb12ae6b0849187aafaa0e278cf7c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231015036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b95150ba8d7fe1febd2ea2de206c0c5b8ba748d0d852b9c74556dba19b345e8c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:10:08 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:10:09 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:10:09 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:53 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:40 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:40 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:40 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03d72ba1513a426ec9d06f1b3895ed4628d5bcfe7abddd3c7481e39cf6bdd5b5`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79bd3270d3277ddf591dc8024b580d3151de7453137695fb8699807bfd2642ac`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0a06b14467ac952d1a14ec9a2395bc863ec13c0c6cbd7d2796ccf299b7e2630`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 6.2 MB (6185322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e44a902851f9226a149bc1fab12f93fc5787d7110cb8432ca0e7f12896fa2bb0`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5732e5d6f134a143a757d61c2e04bd9cf2cacb8e30ea01c3d5809523435a14de`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e0bef96c96eed1b4622dfa7babcd9cfdd7d41a2fdd8a1b0f898a03a0cda2fc1`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 51.7 MB (51669098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54c9de00c3e56798f89df76d5abca298ca519dd574098d422bef64bc5da385e6`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9994b4c57ac50de18167b328a0b30c6952a358714c1d575f440d3942eef28b9f`  
		Last Modified: Mon, 14 Dec 2026 22:13:17 GMT  
		Size: 132.4 MB (132409413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f8a7541e1c6c7245e286eee5c406e462006736b936966fc33a697b118b2db24`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13.1-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:7cb96685c417855d54d7e425e28d301d995fd4dbaed723b12ecf5293618e9d37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728648 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04e3d0ba48dab390ccf65817612bd22e0cb1053d7bba1370e8f78d36853e4d25`

```dockerfile
```

-	Layers:
	-	`sha256:408ebbc0af28cf12bf617465a425dcf63e0cc3e9930c9e825b0a6c9f7da158a8`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 15.7 MB (15694387 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ac4eec43f03dd67c1f30879028b27f097815f2a434a7f74e004ef99201276b9`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8.4.13.1-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:499bc21f390219c18d05b092c84d667bbcc1dcad282fbdf5a467b90e2cf092f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225659611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eafc133d1af31522f35303cdecedd70083a32cd864f52b4d9476a70df1811801`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:46 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:32 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:23 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:23 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:23 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67214858faec7cfaec05f407ac37169a8801e1af67e4b88f200b3ff45853de25`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 890.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb274053918426739a2642a1bb4500dbd7b16563e7bc38a6af0d87e3623df9d9`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:160c55f2497a3edc47e91ed009f580ffb7fb10f683a3f29dda2c603d5b782248`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5e66fa58a17091cb4a623499200dc15d2c7b8fed9215ef0a1e4874bcaf8f594`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d7979924d3faa2ed6381fb9561fbe413799833abe84298095db422b9ce21077`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c83a93add32a02b0399a90e83619b7a37160f349405013981005f3aecf9f7ff8`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 49.9 MB (49850182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef7ddd07e89589a9168d84e6a2bdc0ad0a54795846bfa100d9ffc1c314073857`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb5a98f2a251eca03759be173180d752dee1d5ff9f878a84291f24ca9d20e431`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 130.8 MB (130768254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de11515a211b7cc74640e5bd1b67ea9e4bd6c0f9075eb8ea15cd3a8281b9fbb3`  
		Last Modified: Mon, 14 Dec 2026 22:12:57 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8.4.13.1-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:bd8ca254086ae4c24ea0df0e306d46608564656c37d13d65fc1b567356dd95f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727389 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80af08b8291969efe1b3b853716acb244e08f4a0e5f90ed07e027901713e84a1`

```dockerfile
```

-	Layers:
	-	`sha256:c24e4d736b5adba1f88c9d5cf3edabb3a32a9a0628485b24665feb1e6a00ca03`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 15.7 MB (15692823 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff5a000f60f0f6a71a0fe3b4912e9cc50fd9ff648f9e32aca3eed5ce4b1eaa3f`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9`

```console
$ docker pull mysql@sha256:2649e23cc0ddb47550b1d4159662390e43a2326a190ae40365479ef94bded9c0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9` - linux; amd64

```console
$ docker pull mysql@sha256:835e0f9229bca4b11f1b64ed1a199c94f6b9f2612d4658db6fc184ec9ac381ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263003785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf5b408776199c8ec364844a07904d8dab63260562e0054bb47f3bb33a18b50f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:56 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:58 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:58 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:40 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:26 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:26 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:26 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82d0c50eb079db24d9becacfc5fd5ab3cf401e23c090fb1e7afe8b406ea59103`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148cdcae3966684c9c5a6405dd8aaceca35db4320d2904bbb5c618a183b29923`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:287490aab8a1ae6e6243cbbc7390b0670d0c64b6d4f6104883ca11efba9ced8c`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e7ddcc44b8c4816a4177491a5591b93825d8c56c35480651f6663016dd963ea`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c00065199cc745aff88c06a7eba56896e1b347eb89229689bb67337915da51a`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4874b56e73a18820cdd8f6f680579a54537b698099f5d107ca15e18178e5d6f6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 57.2 MB (57156014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a0b0fd5edb110f1214a34046278414599026cf72ce96915e164f86f224e4aa5`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a58cf0326b37c253ef6386077009e66cf7e1f89e3b6ee13d5186091e19aad8`  
		Last Modified: Mon, 14 Dec 2026 22:13:08 GMT  
		Size: 158.9 MB (158911290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aec7726bb42e565d4a6bd071ff572470243a89f471f443698a4b9a5554d66f7a`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9` - unknown; unknown

```console
$ docker pull mysql@sha256:0545a67ac3d0a7020a06b85dd11f5bb34c6e9749cc941118b4c78be69bc7b4d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817603 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68143fcb06531d9eb3bd35197164e4ff90cb94a176a1b0309d30579f21a91dfe`

```dockerfile
```

-	Layers:
	-	`sha256:b7d2b7fb4b887b1c841a4d3865162ce07a6b973113353ac7f308223833c33ac6`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 16.8 MB (16782449 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:57c8430993ae54669ce4b6f48b94e9d863c04780a30641d20320025319888ee8`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:660b1c062df7e2bf2b15d531d0c0cdf1a9cfaa0a3621cb54ca16de68ada8002a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259400495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7dbca38bac14ea5ecd33854c1403788c0e1fd2e7e20b8f6fc7ac2eca86e8832e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:45 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:47 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:47 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:30 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:20 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:20 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:20 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1484b6b6953d4ca35909083e19892aadd2a246119225eb51b6d8fda9bc30f24a`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bab5113d40aef160d76eae613cc5a7df61ebe432cb3e4cc7faea894f031e6cf`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9626714bb788c568e2f9711a513acaf272b8633b78fad7d7cd210c2696071d19`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3019c203094f03cf9bc8a256840959ac2c93a1d2f079a8f32443718909cce536`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3151fa7dd35b507504b31bf84beacd283f54a6e47b3bf75ae5c46f29ccba7a97`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1efe561aba1508041010d4bccc4f6cfade8cd7aec9c117612783d9e21725cfeb`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 57.2 MB (57168795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd47f0cf9a5e3ffed25f6f2970b5f4c4ff462f16238b5c79b1fb654d95fdce8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0991a53ffecdd5b6a115331113256046a3074c73d8f1196b8b53a2a74d301795`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 157.2 MB (157190548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd92bcfcddf872c02fb256b46a1713cb162d7b322f65185fa1a5a474dcc9d92e`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9` - unknown; unknown

```console
$ docker pull mysql@sha256:400e6eff05ee1eb391d6bc6c7d6d881fdf2a5e74ec3d449ec4a0b1f971c3a2d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6deb623e7b4767d577d7756ae32333d43b996d773b13a541b0bbe0410ac163b6`

```dockerfile
```

-	Layers:
	-	`sha256:be0acc8c2cedb3a340450e77fc5f6ccbe039871a3e5958b59c21d1e42a725ce8`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 16.8 MB (16780921 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5206697951a146033849d8fb59de1379216855aa2a6341c6359d09993d81b43`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9-oracle`

```console
$ docker pull mysql@sha256:2649e23cc0ddb47550b1d4159662390e43a2326a190ae40365479ef94bded9c0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:835e0f9229bca4b11f1b64ed1a199c94f6b9f2612d4658db6fc184ec9ac381ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263003785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf5b408776199c8ec364844a07904d8dab63260562e0054bb47f3bb33a18b50f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:56 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:58 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:58 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:40 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:26 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:26 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:26 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82d0c50eb079db24d9becacfc5fd5ab3cf401e23c090fb1e7afe8b406ea59103`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148cdcae3966684c9c5a6405dd8aaceca35db4320d2904bbb5c618a183b29923`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:287490aab8a1ae6e6243cbbc7390b0670d0c64b6d4f6104883ca11efba9ced8c`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e7ddcc44b8c4816a4177491a5591b93825d8c56c35480651f6663016dd963ea`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c00065199cc745aff88c06a7eba56896e1b347eb89229689bb67337915da51a`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4874b56e73a18820cdd8f6f680579a54537b698099f5d107ca15e18178e5d6f6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 57.2 MB (57156014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a0b0fd5edb110f1214a34046278414599026cf72ce96915e164f86f224e4aa5`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a58cf0326b37c253ef6386077009e66cf7e1f89e3b6ee13d5186091e19aad8`  
		Last Modified: Mon, 14 Dec 2026 22:13:08 GMT  
		Size: 158.9 MB (158911290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aec7726bb42e565d4a6bd071ff572470243a89f471f443698a4b9a5554d66f7a`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:0545a67ac3d0a7020a06b85dd11f5bb34c6e9749cc941118b4c78be69bc7b4d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817603 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68143fcb06531d9eb3bd35197164e4ff90cb94a176a1b0309d30579f21a91dfe`

```dockerfile
```

-	Layers:
	-	`sha256:b7d2b7fb4b887b1c841a4d3865162ce07a6b973113353ac7f308223833c33ac6`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 16.8 MB (16782449 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:57c8430993ae54669ce4b6f48b94e9d863c04780a30641d20320025319888ee8`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:660b1c062df7e2bf2b15d531d0c0cdf1a9cfaa0a3621cb54ca16de68ada8002a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259400495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7dbca38bac14ea5ecd33854c1403788c0e1fd2e7e20b8f6fc7ac2eca86e8832e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:45 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:47 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:47 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:30 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:20 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:20 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:20 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1484b6b6953d4ca35909083e19892aadd2a246119225eb51b6d8fda9bc30f24a`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bab5113d40aef160d76eae613cc5a7df61ebe432cb3e4cc7faea894f031e6cf`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9626714bb788c568e2f9711a513acaf272b8633b78fad7d7cd210c2696071d19`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3019c203094f03cf9bc8a256840959ac2c93a1d2f079a8f32443718909cce536`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3151fa7dd35b507504b31bf84beacd283f54a6e47b3bf75ae5c46f29ccba7a97`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1efe561aba1508041010d4bccc4f6cfade8cd7aec9c117612783d9e21725cfeb`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 57.2 MB (57168795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd47f0cf9a5e3ffed25f6f2970b5f4c4ff462f16238b5c79b1fb654d95fdce8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0991a53ffecdd5b6a115331113256046a3074c73d8f1196b8b53a2a74d301795`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 157.2 MB (157190548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd92bcfcddf872c02fb256b46a1713cb162d7b322f65185fa1a5a474dcc9d92e`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:400e6eff05ee1eb391d6bc6c7d6d881fdf2a5e74ec3d449ec4a0b1f971c3a2d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6deb623e7b4767d577d7756ae32333d43b996d773b13a541b0bbe0410ac163b6`

```dockerfile
```

-	Layers:
	-	`sha256:be0acc8c2cedb3a340450e77fc5f6ccbe039871a3e5958b59c21d1e42a725ce8`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 16.8 MB (16780921 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5206697951a146033849d8fb59de1379216855aa2a6341c6359d09993d81b43`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9-oraclelinux9`

```console
$ docker pull mysql@sha256:2649e23cc0ddb47550b1d4159662390e43a2326a190ae40365479ef94bded9c0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:835e0f9229bca4b11f1b64ed1a199c94f6b9f2612d4658db6fc184ec9ac381ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263003785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf5b408776199c8ec364844a07904d8dab63260562e0054bb47f3bb33a18b50f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:56 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:58 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:58 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:40 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:26 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:26 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:26 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82d0c50eb079db24d9becacfc5fd5ab3cf401e23c090fb1e7afe8b406ea59103`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148cdcae3966684c9c5a6405dd8aaceca35db4320d2904bbb5c618a183b29923`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:287490aab8a1ae6e6243cbbc7390b0670d0c64b6d4f6104883ca11efba9ced8c`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e7ddcc44b8c4816a4177491a5591b93825d8c56c35480651f6663016dd963ea`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c00065199cc745aff88c06a7eba56896e1b347eb89229689bb67337915da51a`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4874b56e73a18820cdd8f6f680579a54537b698099f5d107ca15e18178e5d6f6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 57.2 MB (57156014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a0b0fd5edb110f1214a34046278414599026cf72ce96915e164f86f224e4aa5`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a58cf0326b37c253ef6386077009e66cf7e1f89e3b6ee13d5186091e19aad8`  
		Last Modified: Mon, 14 Dec 2026 22:13:08 GMT  
		Size: 158.9 MB (158911290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aec7726bb42e565d4a6bd071ff572470243a89f471f443698a4b9a5554d66f7a`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:0545a67ac3d0a7020a06b85dd11f5bb34c6e9749cc941118b4c78be69bc7b4d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817603 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68143fcb06531d9eb3bd35197164e4ff90cb94a176a1b0309d30579f21a91dfe`

```dockerfile
```

-	Layers:
	-	`sha256:b7d2b7fb4b887b1c841a4d3865162ce07a6b973113353ac7f308223833c33ac6`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 16.8 MB (16782449 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:57c8430993ae54669ce4b6f48b94e9d863c04780a30641d20320025319888ee8`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:660b1c062df7e2bf2b15d531d0c0cdf1a9cfaa0a3621cb54ca16de68ada8002a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259400495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7dbca38bac14ea5ecd33854c1403788c0e1fd2e7e20b8f6fc7ac2eca86e8832e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:45 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:47 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:47 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:30 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:20 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:20 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:20 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1484b6b6953d4ca35909083e19892aadd2a246119225eb51b6d8fda9bc30f24a`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bab5113d40aef160d76eae613cc5a7df61ebe432cb3e4cc7faea894f031e6cf`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9626714bb788c568e2f9711a513acaf272b8633b78fad7d7cd210c2696071d19`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3019c203094f03cf9bc8a256840959ac2c93a1d2f079a8f32443718909cce536`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3151fa7dd35b507504b31bf84beacd283f54a6e47b3bf75ae5c46f29ccba7a97`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1efe561aba1508041010d4bccc4f6cfade8cd7aec9c117612783d9e21725cfeb`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 57.2 MB (57168795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd47f0cf9a5e3ffed25f6f2970b5f4c4ff462f16238b5c79b1fb654d95fdce8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0991a53ffecdd5b6a115331113256046a3074c73d8f1196b8b53a2a74d301795`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 157.2 MB (157190548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd92bcfcddf872c02fb256b46a1713cb162d7b322f65185fa1a5a474dcc9d92e`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:400e6eff05ee1eb391d6bc6c7d6d881fdf2a5e74ec3d449ec4a0b1f971c3a2d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6deb623e7b4767d577d7756ae32333d43b996d773b13a541b0bbe0410ac163b6`

```dockerfile
```

-	Layers:
	-	`sha256:be0acc8c2cedb3a340450e77fc5f6ccbe039871a3e5958b59c21d1e42a725ce8`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 16.8 MB (16780921 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5206697951a146033849d8fb59de1379216855aa2a6341c6359d09993d81b43`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7`

```console
$ docker pull mysql@sha256:2649e23cc0ddb47550b1d4159662390e43a2326a190ae40365479ef94bded9c0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7` - linux; amd64

```console
$ docker pull mysql@sha256:835e0f9229bca4b11f1b64ed1a199c94f6b9f2612d4658db6fc184ec9ac381ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263003785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf5b408776199c8ec364844a07904d8dab63260562e0054bb47f3bb33a18b50f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:56 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:58 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:58 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:40 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:26 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:26 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:26 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82d0c50eb079db24d9becacfc5fd5ab3cf401e23c090fb1e7afe8b406ea59103`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148cdcae3966684c9c5a6405dd8aaceca35db4320d2904bbb5c618a183b29923`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:287490aab8a1ae6e6243cbbc7390b0670d0c64b6d4f6104883ca11efba9ced8c`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e7ddcc44b8c4816a4177491a5591b93825d8c56c35480651f6663016dd963ea`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c00065199cc745aff88c06a7eba56896e1b347eb89229689bb67337915da51a`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4874b56e73a18820cdd8f6f680579a54537b698099f5d107ca15e18178e5d6f6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 57.2 MB (57156014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a0b0fd5edb110f1214a34046278414599026cf72ce96915e164f86f224e4aa5`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a58cf0326b37c253ef6386077009e66cf7e1f89e3b6ee13d5186091e19aad8`  
		Last Modified: Mon, 14 Dec 2026 22:13:08 GMT  
		Size: 158.9 MB (158911290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aec7726bb42e565d4a6bd071ff572470243a89f471f443698a4b9a5554d66f7a`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7` - unknown; unknown

```console
$ docker pull mysql@sha256:0545a67ac3d0a7020a06b85dd11f5bb34c6e9749cc941118b4c78be69bc7b4d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817603 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68143fcb06531d9eb3bd35197164e4ff90cb94a176a1b0309d30579f21a91dfe`

```dockerfile
```

-	Layers:
	-	`sha256:b7d2b7fb4b887b1c841a4d3865162ce07a6b973113353ac7f308223833c33ac6`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 16.8 MB (16782449 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:57c8430993ae54669ce4b6f48b94e9d863c04780a30641d20320025319888ee8`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:660b1c062df7e2bf2b15d531d0c0cdf1a9cfaa0a3621cb54ca16de68ada8002a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259400495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7dbca38bac14ea5ecd33854c1403788c0e1fd2e7e20b8f6fc7ac2eca86e8832e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:45 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:47 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:47 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:30 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:20 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:20 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:20 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1484b6b6953d4ca35909083e19892aadd2a246119225eb51b6d8fda9bc30f24a`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bab5113d40aef160d76eae613cc5a7df61ebe432cb3e4cc7faea894f031e6cf`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9626714bb788c568e2f9711a513acaf272b8633b78fad7d7cd210c2696071d19`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3019c203094f03cf9bc8a256840959ac2c93a1d2f079a8f32443718909cce536`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3151fa7dd35b507504b31bf84beacd283f54a6e47b3bf75ae5c46f29ccba7a97`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1efe561aba1508041010d4bccc4f6cfade8cd7aec9c117612783d9e21725cfeb`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 57.2 MB (57168795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd47f0cf9a5e3ffed25f6f2970b5f4c4ff462f16238b5c79b1fb654d95fdce8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0991a53ffecdd5b6a115331113256046a3074c73d8f1196b8b53a2a74d301795`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 157.2 MB (157190548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd92bcfcddf872c02fb256b46a1713cb162d7b322f65185fa1a5a474dcc9d92e`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7` - unknown; unknown

```console
$ docker pull mysql@sha256:400e6eff05ee1eb391d6bc6c7d6d881fdf2a5e74ec3d449ec4a0b1f971c3a2d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6deb623e7b4767d577d7756ae32333d43b996d773b13a541b0bbe0410ac163b6`

```dockerfile
```

-	Layers:
	-	`sha256:be0acc8c2cedb3a340450e77fc5f6ccbe039871a3e5958b59c21d1e42a725ce8`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 16.8 MB (16780921 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5206697951a146033849d8fb59de1379216855aa2a6341c6359d09993d81b43`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7-oracle`

```console
$ docker pull mysql@sha256:2649e23cc0ddb47550b1d4159662390e43a2326a190ae40365479ef94bded9c0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:835e0f9229bca4b11f1b64ed1a199c94f6b9f2612d4658db6fc184ec9ac381ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263003785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf5b408776199c8ec364844a07904d8dab63260562e0054bb47f3bb33a18b50f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:56 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:58 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:58 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:40 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:26 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:26 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:26 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82d0c50eb079db24d9becacfc5fd5ab3cf401e23c090fb1e7afe8b406ea59103`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148cdcae3966684c9c5a6405dd8aaceca35db4320d2904bbb5c618a183b29923`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:287490aab8a1ae6e6243cbbc7390b0670d0c64b6d4f6104883ca11efba9ced8c`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e7ddcc44b8c4816a4177491a5591b93825d8c56c35480651f6663016dd963ea`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c00065199cc745aff88c06a7eba56896e1b347eb89229689bb67337915da51a`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4874b56e73a18820cdd8f6f680579a54537b698099f5d107ca15e18178e5d6f6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 57.2 MB (57156014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a0b0fd5edb110f1214a34046278414599026cf72ce96915e164f86f224e4aa5`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a58cf0326b37c253ef6386077009e66cf7e1f89e3b6ee13d5186091e19aad8`  
		Last Modified: Mon, 14 Dec 2026 22:13:08 GMT  
		Size: 158.9 MB (158911290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aec7726bb42e565d4a6bd071ff572470243a89f471f443698a4b9a5554d66f7a`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:0545a67ac3d0a7020a06b85dd11f5bb34c6e9749cc941118b4c78be69bc7b4d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817603 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68143fcb06531d9eb3bd35197164e4ff90cb94a176a1b0309d30579f21a91dfe`

```dockerfile
```

-	Layers:
	-	`sha256:b7d2b7fb4b887b1c841a4d3865162ce07a6b973113353ac7f308223833c33ac6`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 16.8 MB (16782449 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:57c8430993ae54669ce4b6f48b94e9d863c04780a30641d20320025319888ee8`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:660b1c062df7e2bf2b15d531d0c0cdf1a9cfaa0a3621cb54ca16de68ada8002a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259400495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7dbca38bac14ea5ecd33854c1403788c0e1fd2e7e20b8f6fc7ac2eca86e8832e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:45 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:47 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:47 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:30 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:20 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:20 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:20 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1484b6b6953d4ca35909083e19892aadd2a246119225eb51b6d8fda9bc30f24a`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bab5113d40aef160d76eae613cc5a7df61ebe432cb3e4cc7faea894f031e6cf`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9626714bb788c568e2f9711a513acaf272b8633b78fad7d7cd210c2696071d19`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3019c203094f03cf9bc8a256840959ac2c93a1d2f079a8f32443718909cce536`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3151fa7dd35b507504b31bf84beacd283f54a6e47b3bf75ae5c46f29ccba7a97`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1efe561aba1508041010d4bccc4f6cfade8cd7aec9c117612783d9e21725cfeb`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 57.2 MB (57168795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd47f0cf9a5e3ffed25f6f2970b5f4c4ff462f16238b5c79b1fb654d95fdce8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0991a53ffecdd5b6a115331113256046a3074c73d8f1196b8b53a2a74d301795`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 157.2 MB (157190548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd92bcfcddf872c02fb256b46a1713cb162d7b322f65185fa1a5a474dcc9d92e`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:400e6eff05ee1eb391d6bc6c7d6d881fdf2a5e74ec3d449ec4a0b1f971c3a2d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6deb623e7b4767d577d7756ae32333d43b996d773b13a541b0bbe0410ac163b6`

```dockerfile
```

-	Layers:
	-	`sha256:be0acc8c2cedb3a340450e77fc5f6ccbe039871a3e5958b59c21d1e42a725ce8`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 16.8 MB (16780921 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5206697951a146033849d8fb59de1379216855aa2a6341c6359d09993d81b43`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7-oraclelinux9`

```console
$ docker pull mysql@sha256:2649e23cc0ddb47550b1d4159662390e43a2326a190ae40365479ef94bded9c0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:835e0f9229bca4b11f1b64ed1a199c94f6b9f2612d4658db6fc184ec9ac381ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263003785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf5b408776199c8ec364844a07904d8dab63260562e0054bb47f3bb33a18b50f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:56 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:58 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:58 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:40 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:26 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:26 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:26 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82d0c50eb079db24d9becacfc5fd5ab3cf401e23c090fb1e7afe8b406ea59103`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148cdcae3966684c9c5a6405dd8aaceca35db4320d2904bbb5c618a183b29923`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:287490aab8a1ae6e6243cbbc7390b0670d0c64b6d4f6104883ca11efba9ced8c`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e7ddcc44b8c4816a4177491a5591b93825d8c56c35480651f6663016dd963ea`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c00065199cc745aff88c06a7eba56896e1b347eb89229689bb67337915da51a`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4874b56e73a18820cdd8f6f680579a54537b698099f5d107ca15e18178e5d6f6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 57.2 MB (57156014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a0b0fd5edb110f1214a34046278414599026cf72ce96915e164f86f224e4aa5`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a58cf0326b37c253ef6386077009e66cf7e1f89e3b6ee13d5186091e19aad8`  
		Last Modified: Mon, 14 Dec 2026 22:13:08 GMT  
		Size: 158.9 MB (158911290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aec7726bb42e565d4a6bd071ff572470243a89f471f443698a4b9a5554d66f7a`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:0545a67ac3d0a7020a06b85dd11f5bb34c6e9749cc941118b4c78be69bc7b4d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817603 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68143fcb06531d9eb3bd35197164e4ff90cb94a176a1b0309d30579f21a91dfe`

```dockerfile
```

-	Layers:
	-	`sha256:b7d2b7fb4b887b1c841a4d3865162ce07a6b973113353ac7f308223833c33ac6`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 16.8 MB (16782449 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:57c8430993ae54669ce4b6f48b94e9d863c04780a30641d20320025319888ee8`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:660b1c062df7e2bf2b15d531d0c0cdf1a9cfaa0a3621cb54ca16de68ada8002a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259400495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7dbca38bac14ea5ecd33854c1403788c0e1fd2e7e20b8f6fc7ac2eca86e8832e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:45 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:47 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:47 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:30 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:20 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:20 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:20 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1484b6b6953d4ca35909083e19892aadd2a246119225eb51b6d8fda9bc30f24a`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bab5113d40aef160d76eae613cc5a7df61ebe432cb3e4cc7faea894f031e6cf`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9626714bb788c568e2f9711a513acaf272b8633b78fad7d7cd210c2696071d19`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3019c203094f03cf9bc8a256840959ac2c93a1d2f079a8f32443718909cce536`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3151fa7dd35b507504b31bf84beacd283f54a6e47b3bf75ae5c46f29ccba7a97`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1efe561aba1508041010d4bccc4f6cfade8cd7aec9c117612783d9e21725cfeb`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 57.2 MB (57168795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd47f0cf9a5e3ffed25f6f2970b5f4c4ff462f16238b5c79b1fb654d95fdce8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0991a53ffecdd5b6a115331113256046a3074c73d8f1196b8b53a2a74d301795`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 157.2 MB (157190548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd92bcfcddf872c02fb256b46a1713cb162d7b322f65185fa1a5a474dcc9d92e`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:400e6eff05ee1eb391d6bc6c7d6d881fdf2a5e74ec3d449ec4a0b1f971c3a2d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6deb623e7b4767d577d7756ae32333d43b996d773b13a541b0bbe0410ac163b6`

```dockerfile
```

-	Layers:
	-	`sha256:be0acc8c2cedb3a340450e77fc5f6ccbe039871a3e5958b59c21d1e42a725ce8`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 16.8 MB (16780921 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5206697951a146033849d8fb59de1379216855aa2a6341c6359d09993d81b43`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7.4`

```console
$ docker pull mysql@sha256:2649e23cc0ddb47550b1d4159662390e43a2326a190ae40365479ef94bded9c0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7.4` - linux; amd64

```console
$ docker pull mysql@sha256:835e0f9229bca4b11f1b64ed1a199c94f6b9f2612d4658db6fc184ec9ac381ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263003785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf5b408776199c8ec364844a07904d8dab63260562e0054bb47f3bb33a18b50f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:56 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:58 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:58 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:40 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:26 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:26 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:26 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82d0c50eb079db24d9becacfc5fd5ab3cf401e23c090fb1e7afe8b406ea59103`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148cdcae3966684c9c5a6405dd8aaceca35db4320d2904bbb5c618a183b29923`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:287490aab8a1ae6e6243cbbc7390b0670d0c64b6d4f6104883ca11efba9ced8c`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e7ddcc44b8c4816a4177491a5591b93825d8c56c35480651f6663016dd963ea`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c00065199cc745aff88c06a7eba56896e1b347eb89229689bb67337915da51a`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4874b56e73a18820cdd8f6f680579a54537b698099f5d107ca15e18178e5d6f6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 57.2 MB (57156014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a0b0fd5edb110f1214a34046278414599026cf72ce96915e164f86f224e4aa5`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a58cf0326b37c253ef6386077009e66cf7e1f89e3b6ee13d5186091e19aad8`  
		Last Modified: Mon, 14 Dec 2026 22:13:08 GMT  
		Size: 158.9 MB (158911290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aec7726bb42e565d4a6bd071ff572470243a89f471f443698a4b9a5554d66f7a`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4` - unknown; unknown

```console
$ docker pull mysql@sha256:0545a67ac3d0a7020a06b85dd11f5bb34c6e9749cc941118b4c78be69bc7b4d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817603 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68143fcb06531d9eb3bd35197164e4ff90cb94a176a1b0309d30579f21a91dfe`

```dockerfile
```

-	Layers:
	-	`sha256:b7d2b7fb4b887b1c841a4d3865162ce07a6b973113353ac7f308223833c33ac6`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 16.8 MB (16782449 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:57c8430993ae54669ce4b6f48b94e9d863c04780a30641d20320025319888ee8`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7.4` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:660b1c062df7e2bf2b15d531d0c0cdf1a9cfaa0a3621cb54ca16de68ada8002a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259400495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7dbca38bac14ea5ecd33854c1403788c0e1fd2e7e20b8f6fc7ac2eca86e8832e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:45 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:47 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:47 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:30 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:20 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:20 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:20 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1484b6b6953d4ca35909083e19892aadd2a246119225eb51b6d8fda9bc30f24a`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bab5113d40aef160d76eae613cc5a7df61ebe432cb3e4cc7faea894f031e6cf`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9626714bb788c568e2f9711a513acaf272b8633b78fad7d7cd210c2696071d19`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3019c203094f03cf9bc8a256840959ac2c93a1d2f079a8f32443718909cce536`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3151fa7dd35b507504b31bf84beacd283f54a6e47b3bf75ae5c46f29ccba7a97`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1efe561aba1508041010d4bccc4f6cfade8cd7aec9c117612783d9e21725cfeb`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 57.2 MB (57168795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd47f0cf9a5e3ffed25f6f2970b5f4c4ff462f16238b5c79b1fb654d95fdce8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0991a53ffecdd5b6a115331113256046a3074c73d8f1196b8b53a2a74d301795`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 157.2 MB (157190548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd92bcfcddf872c02fb256b46a1713cb162d7b322f65185fa1a5a474dcc9d92e`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4` - unknown; unknown

```console
$ docker pull mysql@sha256:400e6eff05ee1eb391d6bc6c7d6d881fdf2a5e74ec3d449ec4a0b1f971c3a2d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6deb623e7b4767d577d7756ae32333d43b996d773b13a541b0bbe0410ac163b6`

```dockerfile
```

-	Layers:
	-	`sha256:be0acc8c2cedb3a340450e77fc5f6ccbe039871a3e5958b59c21d1e42a725ce8`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 16.8 MB (16780921 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5206697951a146033849d8fb59de1379216855aa2a6341c6359d09993d81b43`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7.4-oracle`

```console
$ docker pull mysql@sha256:2649e23cc0ddb47550b1d4159662390e43a2326a190ae40365479ef94bded9c0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7.4-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:835e0f9229bca4b11f1b64ed1a199c94f6b9f2612d4658db6fc184ec9ac381ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263003785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf5b408776199c8ec364844a07904d8dab63260562e0054bb47f3bb33a18b50f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:56 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:58 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:58 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:40 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:26 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:26 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:26 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82d0c50eb079db24d9becacfc5fd5ab3cf401e23c090fb1e7afe8b406ea59103`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148cdcae3966684c9c5a6405dd8aaceca35db4320d2904bbb5c618a183b29923`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:287490aab8a1ae6e6243cbbc7390b0670d0c64b6d4f6104883ca11efba9ced8c`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e7ddcc44b8c4816a4177491a5591b93825d8c56c35480651f6663016dd963ea`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c00065199cc745aff88c06a7eba56896e1b347eb89229689bb67337915da51a`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4874b56e73a18820cdd8f6f680579a54537b698099f5d107ca15e18178e5d6f6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 57.2 MB (57156014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a0b0fd5edb110f1214a34046278414599026cf72ce96915e164f86f224e4aa5`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a58cf0326b37c253ef6386077009e66cf7e1f89e3b6ee13d5186091e19aad8`  
		Last Modified: Mon, 14 Dec 2026 22:13:08 GMT  
		Size: 158.9 MB (158911290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aec7726bb42e565d4a6bd071ff572470243a89f471f443698a4b9a5554d66f7a`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:0545a67ac3d0a7020a06b85dd11f5bb34c6e9749cc941118b4c78be69bc7b4d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817603 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68143fcb06531d9eb3bd35197164e4ff90cb94a176a1b0309d30579f21a91dfe`

```dockerfile
```

-	Layers:
	-	`sha256:b7d2b7fb4b887b1c841a4d3865162ce07a6b973113353ac7f308223833c33ac6`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 16.8 MB (16782449 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:57c8430993ae54669ce4b6f48b94e9d863c04780a30641d20320025319888ee8`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7.4-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:660b1c062df7e2bf2b15d531d0c0cdf1a9cfaa0a3621cb54ca16de68ada8002a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259400495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7dbca38bac14ea5ecd33854c1403788c0e1fd2e7e20b8f6fc7ac2eca86e8832e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:45 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:47 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:47 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:30 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:20 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:20 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:20 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1484b6b6953d4ca35909083e19892aadd2a246119225eb51b6d8fda9bc30f24a`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bab5113d40aef160d76eae613cc5a7df61ebe432cb3e4cc7faea894f031e6cf`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9626714bb788c568e2f9711a513acaf272b8633b78fad7d7cd210c2696071d19`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3019c203094f03cf9bc8a256840959ac2c93a1d2f079a8f32443718909cce536`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3151fa7dd35b507504b31bf84beacd283f54a6e47b3bf75ae5c46f29ccba7a97`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1efe561aba1508041010d4bccc4f6cfade8cd7aec9c117612783d9e21725cfeb`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 57.2 MB (57168795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd47f0cf9a5e3ffed25f6f2970b5f4c4ff462f16238b5c79b1fb654d95fdce8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0991a53ffecdd5b6a115331113256046a3074c73d8f1196b8b53a2a74d301795`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 157.2 MB (157190548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd92bcfcddf872c02fb256b46a1713cb162d7b322f65185fa1a5a474dcc9d92e`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:400e6eff05ee1eb391d6bc6c7d6d881fdf2a5e74ec3d449ec4a0b1f971c3a2d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6deb623e7b4767d577d7756ae32333d43b996d773b13a541b0bbe0410ac163b6`

```dockerfile
```

-	Layers:
	-	`sha256:be0acc8c2cedb3a340450e77fc5f6ccbe039871a3e5958b59c21d1e42a725ce8`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 16.8 MB (16780921 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5206697951a146033849d8fb59de1379216855aa2a6341c6359d09993d81b43`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7.4-oraclelinux9`

```console
$ docker pull mysql@sha256:2649e23cc0ddb47550b1d4159662390e43a2326a190ae40365479ef94bded9c0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7.4-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:835e0f9229bca4b11f1b64ed1a199c94f6b9f2612d4658db6fc184ec9ac381ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263003785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf5b408776199c8ec364844a07904d8dab63260562e0054bb47f3bb33a18b50f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:56 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:58 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:58 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:40 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:26 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:26 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:26 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82d0c50eb079db24d9becacfc5fd5ab3cf401e23c090fb1e7afe8b406ea59103`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148cdcae3966684c9c5a6405dd8aaceca35db4320d2904bbb5c618a183b29923`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:287490aab8a1ae6e6243cbbc7390b0670d0c64b6d4f6104883ca11efba9ced8c`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e7ddcc44b8c4816a4177491a5591b93825d8c56c35480651f6663016dd963ea`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c00065199cc745aff88c06a7eba56896e1b347eb89229689bb67337915da51a`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4874b56e73a18820cdd8f6f680579a54537b698099f5d107ca15e18178e5d6f6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 57.2 MB (57156014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a0b0fd5edb110f1214a34046278414599026cf72ce96915e164f86f224e4aa5`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a58cf0326b37c253ef6386077009e66cf7e1f89e3b6ee13d5186091e19aad8`  
		Last Modified: Mon, 14 Dec 2026 22:13:08 GMT  
		Size: 158.9 MB (158911290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aec7726bb42e565d4a6bd071ff572470243a89f471f443698a4b9a5554d66f7a`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:0545a67ac3d0a7020a06b85dd11f5bb34c6e9749cc941118b4c78be69bc7b4d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817603 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68143fcb06531d9eb3bd35197164e4ff90cb94a176a1b0309d30579f21a91dfe`

```dockerfile
```

-	Layers:
	-	`sha256:b7d2b7fb4b887b1c841a4d3865162ce07a6b973113353ac7f308223833c33ac6`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 16.8 MB (16782449 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:57c8430993ae54669ce4b6f48b94e9d863c04780a30641d20320025319888ee8`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7.4-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:660b1c062df7e2bf2b15d531d0c0cdf1a9cfaa0a3621cb54ca16de68ada8002a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259400495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7dbca38bac14ea5ecd33854c1403788c0e1fd2e7e20b8f6fc7ac2eca86e8832e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:45 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:47 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:47 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:30 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:20 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:20 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:20 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1484b6b6953d4ca35909083e19892aadd2a246119225eb51b6d8fda9bc30f24a`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bab5113d40aef160d76eae613cc5a7df61ebe432cb3e4cc7faea894f031e6cf`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9626714bb788c568e2f9711a513acaf272b8633b78fad7d7cd210c2696071d19`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3019c203094f03cf9bc8a256840959ac2c93a1d2f079a8f32443718909cce536`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3151fa7dd35b507504b31bf84beacd283f54a6e47b3bf75ae5c46f29ccba7a97`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1efe561aba1508041010d4bccc4f6cfade8cd7aec9c117612783d9e21725cfeb`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 57.2 MB (57168795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd47f0cf9a5e3ffed25f6f2970b5f4c4ff462f16238b5c79b1fb654d95fdce8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0991a53ffecdd5b6a115331113256046a3074c73d8f1196b8b53a2a74d301795`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 157.2 MB (157190548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd92bcfcddf872c02fb256b46a1713cb162d7b322f65185fa1a5a474dcc9d92e`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:400e6eff05ee1eb391d6bc6c7d6d881fdf2a5e74ec3d449ec4a0b1f971c3a2d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6deb623e7b4767d577d7756ae32333d43b996d773b13a541b0bbe0410ac163b6`

```dockerfile
```

-	Layers:
	-	`sha256:be0acc8c2cedb3a340450e77fc5f6ccbe039871a3e5958b59c21d1e42a725ce8`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 16.8 MB (16780921 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5206697951a146033849d8fb59de1379216855aa2a6341c6359d09993d81b43`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7.4.1`

```console
$ docker pull mysql@sha256:2649e23cc0ddb47550b1d4159662390e43a2326a190ae40365479ef94bded9c0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7.4.1` - linux; amd64

```console
$ docker pull mysql@sha256:835e0f9229bca4b11f1b64ed1a199c94f6b9f2612d4658db6fc184ec9ac381ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263003785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf5b408776199c8ec364844a07904d8dab63260562e0054bb47f3bb33a18b50f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:56 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:58 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:58 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:40 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:26 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:26 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:26 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82d0c50eb079db24d9becacfc5fd5ab3cf401e23c090fb1e7afe8b406ea59103`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148cdcae3966684c9c5a6405dd8aaceca35db4320d2904bbb5c618a183b29923`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:287490aab8a1ae6e6243cbbc7390b0670d0c64b6d4f6104883ca11efba9ced8c`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e7ddcc44b8c4816a4177491a5591b93825d8c56c35480651f6663016dd963ea`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c00065199cc745aff88c06a7eba56896e1b347eb89229689bb67337915da51a`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4874b56e73a18820cdd8f6f680579a54537b698099f5d107ca15e18178e5d6f6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 57.2 MB (57156014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a0b0fd5edb110f1214a34046278414599026cf72ce96915e164f86f224e4aa5`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a58cf0326b37c253ef6386077009e66cf7e1f89e3b6ee13d5186091e19aad8`  
		Last Modified: Mon, 14 Dec 2026 22:13:08 GMT  
		Size: 158.9 MB (158911290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aec7726bb42e565d4a6bd071ff572470243a89f471f443698a4b9a5554d66f7a`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4.1` - unknown; unknown

```console
$ docker pull mysql@sha256:0545a67ac3d0a7020a06b85dd11f5bb34c6e9749cc941118b4c78be69bc7b4d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817603 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68143fcb06531d9eb3bd35197164e4ff90cb94a176a1b0309d30579f21a91dfe`

```dockerfile
```

-	Layers:
	-	`sha256:b7d2b7fb4b887b1c841a4d3865162ce07a6b973113353ac7f308223833c33ac6`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 16.8 MB (16782449 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:57c8430993ae54669ce4b6f48b94e9d863c04780a30641d20320025319888ee8`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7.4.1` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:660b1c062df7e2bf2b15d531d0c0cdf1a9cfaa0a3621cb54ca16de68ada8002a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259400495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7dbca38bac14ea5ecd33854c1403788c0e1fd2e7e20b8f6fc7ac2eca86e8832e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:45 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:47 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:47 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:30 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:20 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:20 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:20 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1484b6b6953d4ca35909083e19892aadd2a246119225eb51b6d8fda9bc30f24a`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bab5113d40aef160d76eae613cc5a7df61ebe432cb3e4cc7faea894f031e6cf`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9626714bb788c568e2f9711a513acaf272b8633b78fad7d7cd210c2696071d19`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3019c203094f03cf9bc8a256840959ac2c93a1d2f079a8f32443718909cce536`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3151fa7dd35b507504b31bf84beacd283f54a6e47b3bf75ae5c46f29ccba7a97`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1efe561aba1508041010d4bccc4f6cfade8cd7aec9c117612783d9e21725cfeb`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 57.2 MB (57168795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd47f0cf9a5e3ffed25f6f2970b5f4c4ff462f16238b5c79b1fb654d95fdce8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0991a53ffecdd5b6a115331113256046a3074c73d8f1196b8b53a2a74d301795`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 157.2 MB (157190548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd92bcfcddf872c02fb256b46a1713cb162d7b322f65185fa1a5a474dcc9d92e`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4.1` - unknown; unknown

```console
$ docker pull mysql@sha256:400e6eff05ee1eb391d6bc6c7d6d881fdf2a5e74ec3d449ec4a0b1f971c3a2d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6deb623e7b4767d577d7756ae32333d43b996d773b13a541b0bbe0410ac163b6`

```dockerfile
```

-	Layers:
	-	`sha256:be0acc8c2cedb3a340450e77fc5f6ccbe039871a3e5958b59c21d1e42a725ce8`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 16.8 MB (16780921 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5206697951a146033849d8fb59de1379216855aa2a6341c6359d09993d81b43`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7.4.1-oracle`

```console
$ docker pull mysql@sha256:2649e23cc0ddb47550b1d4159662390e43a2326a190ae40365479ef94bded9c0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7.4.1-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:835e0f9229bca4b11f1b64ed1a199c94f6b9f2612d4658db6fc184ec9ac381ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263003785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf5b408776199c8ec364844a07904d8dab63260562e0054bb47f3bb33a18b50f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:56 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:58 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:58 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:40 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:26 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:26 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:26 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82d0c50eb079db24d9becacfc5fd5ab3cf401e23c090fb1e7afe8b406ea59103`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148cdcae3966684c9c5a6405dd8aaceca35db4320d2904bbb5c618a183b29923`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:287490aab8a1ae6e6243cbbc7390b0670d0c64b6d4f6104883ca11efba9ced8c`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e7ddcc44b8c4816a4177491a5591b93825d8c56c35480651f6663016dd963ea`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c00065199cc745aff88c06a7eba56896e1b347eb89229689bb67337915da51a`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4874b56e73a18820cdd8f6f680579a54537b698099f5d107ca15e18178e5d6f6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 57.2 MB (57156014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a0b0fd5edb110f1214a34046278414599026cf72ce96915e164f86f224e4aa5`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a58cf0326b37c253ef6386077009e66cf7e1f89e3b6ee13d5186091e19aad8`  
		Last Modified: Mon, 14 Dec 2026 22:13:08 GMT  
		Size: 158.9 MB (158911290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aec7726bb42e565d4a6bd071ff572470243a89f471f443698a4b9a5554d66f7a`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4.1-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:0545a67ac3d0a7020a06b85dd11f5bb34c6e9749cc941118b4c78be69bc7b4d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817603 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68143fcb06531d9eb3bd35197164e4ff90cb94a176a1b0309d30579f21a91dfe`

```dockerfile
```

-	Layers:
	-	`sha256:b7d2b7fb4b887b1c841a4d3865162ce07a6b973113353ac7f308223833c33ac6`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 16.8 MB (16782449 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:57c8430993ae54669ce4b6f48b94e9d863c04780a30641d20320025319888ee8`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7.4.1-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:660b1c062df7e2bf2b15d531d0c0cdf1a9cfaa0a3621cb54ca16de68ada8002a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259400495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7dbca38bac14ea5ecd33854c1403788c0e1fd2e7e20b8f6fc7ac2eca86e8832e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:45 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:47 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:47 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:30 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:20 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:20 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:20 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1484b6b6953d4ca35909083e19892aadd2a246119225eb51b6d8fda9bc30f24a`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bab5113d40aef160d76eae613cc5a7df61ebe432cb3e4cc7faea894f031e6cf`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9626714bb788c568e2f9711a513acaf272b8633b78fad7d7cd210c2696071d19`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3019c203094f03cf9bc8a256840959ac2c93a1d2f079a8f32443718909cce536`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3151fa7dd35b507504b31bf84beacd283f54a6e47b3bf75ae5c46f29ccba7a97`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1efe561aba1508041010d4bccc4f6cfade8cd7aec9c117612783d9e21725cfeb`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 57.2 MB (57168795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd47f0cf9a5e3ffed25f6f2970b5f4c4ff462f16238b5c79b1fb654d95fdce8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0991a53ffecdd5b6a115331113256046a3074c73d8f1196b8b53a2a74d301795`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 157.2 MB (157190548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd92bcfcddf872c02fb256b46a1713cb162d7b322f65185fa1a5a474dcc9d92e`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4.1-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:400e6eff05ee1eb391d6bc6c7d6d881fdf2a5e74ec3d449ec4a0b1f971c3a2d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6deb623e7b4767d577d7756ae32333d43b996d773b13a541b0bbe0410ac163b6`

```dockerfile
```

-	Layers:
	-	`sha256:be0acc8c2cedb3a340450e77fc5f6ccbe039871a3e5958b59c21d1e42a725ce8`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 16.8 MB (16780921 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5206697951a146033849d8fb59de1379216855aa2a6341c6359d09993d81b43`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:9.7.4.1-oraclelinux9`

```console
$ docker pull mysql@sha256:2649e23cc0ddb47550b1d4159662390e43a2326a190ae40365479ef94bded9c0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:9.7.4.1-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:835e0f9229bca4b11f1b64ed1a199c94f6b9f2612d4658db6fc184ec9ac381ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263003785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf5b408776199c8ec364844a07904d8dab63260562e0054bb47f3bb33a18b50f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:56 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:58 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:58 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:40 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:26 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:26 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:26 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82d0c50eb079db24d9becacfc5fd5ab3cf401e23c090fb1e7afe8b406ea59103`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148cdcae3966684c9c5a6405dd8aaceca35db4320d2904bbb5c618a183b29923`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:287490aab8a1ae6e6243cbbc7390b0670d0c64b6d4f6104883ca11efba9ced8c`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e7ddcc44b8c4816a4177491a5591b93825d8c56c35480651f6663016dd963ea`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c00065199cc745aff88c06a7eba56896e1b347eb89229689bb67337915da51a`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4874b56e73a18820cdd8f6f680579a54537b698099f5d107ca15e18178e5d6f6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 57.2 MB (57156014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a0b0fd5edb110f1214a34046278414599026cf72ce96915e164f86f224e4aa5`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a58cf0326b37c253ef6386077009e66cf7e1f89e3b6ee13d5186091e19aad8`  
		Last Modified: Mon, 14 Dec 2026 22:13:08 GMT  
		Size: 158.9 MB (158911290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aec7726bb42e565d4a6bd071ff572470243a89f471f443698a4b9a5554d66f7a`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4.1-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:0545a67ac3d0a7020a06b85dd11f5bb34c6e9749cc941118b4c78be69bc7b4d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817603 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68143fcb06531d9eb3bd35197164e4ff90cb94a176a1b0309d30579f21a91dfe`

```dockerfile
```

-	Layers:
	-	`sha256:b7d2b7fb4b887b1c841a4d3865162ce07a6b973113353ac7f308223833c33ac6`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 16.8 MB (16782449 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:57c8430993ae54669ce4b6f48b94e9d863c04780a30641d20320025319888ee8`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:9.7.4.1-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:660b1c062df7e2bf2b15d531d0c0cdf1a9cfaa0a3621cb54ca16de68ada8002a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259400495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7dbca38bac14ea5ecd33854c1403788c0e1fd2e7e20b8f6fc7ac2eca86e8832e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:45 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:47 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:47 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:30 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:20 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:20 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:20 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1484b6b6953d4ca35909083e19892aadd2a246119225eb51b6d8fda9bc30f24a`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bab5113d40aef160d76eae613cc5a7df61ebe432cb3e4cc7faea894f031e6cf`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9626714bb788c568e2f9711a513acaf272b8633b78fad7d7cd210c2696071d19`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3019c203094f03cf9bc8a256840959ac2c93a1d2f079a8f32443718909cce536`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3151fa7dd35b507504b31bf84beacd283f54a6e47b3bf75ae5c46f29ccba7a97`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1efe561aba1508041010d4bccc4f6cfade8cd7aec9c117612783d9e21725cfeb`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 57.2 MB (57168795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd47f0cf9a5e3ffed25f6f2970b5f4c4ff462f16238b5c79b1fb654d95fdce8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0991a53ffecdd5b6a115331113256046a3074c73d8f1196b8b53a2a74d301795`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 157.2 MB (157190548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd92bcfcddf872c02fb256b46a1713cb162d7b322f65185fa1a5a474dcc9d92e`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:9.7.4.1-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:400e6eff05ee1eb391d6bc6c7d6d881fdf2a5e74ec3d449ec4a0b1f971c3a2d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6deb623e7b4767d577d7756ae32333d43b996d773b13a541b0bbe0410ac163b6`

```dockerfile
```

-	Layers:
	-	`sha256:be0acc8c2cedb3a340450e77fc5f6ccbe039871a3e5958b59c21d1e42a725ce8`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 16.8 MB (16780921 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5206697951a146033849d8fb59de1379216855aa2a6341c6359d09993d81b43`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:innovation`

```console
$ docker pull mysql@sha256:b2d806b60b499a55279a781a292f057263190c4a769e81cd18af013b31ebee92
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:innovation` - linux; amd64

```console
$ docker pull mysql@sha256:62cd5fc0d9728037d615af48d90d3e3c01534d83ca9187a319964cfc501273c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291964370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d4d4fecb8b2d018de00da828d74276bf7b4e884c2b17b224594a63ddcc72ce0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:48 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:50 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:50 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:36 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:33 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:33 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:33 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72cf744ccdf83e0b86c5a5e45fa6010f61e44405248f7fea3d38ff66e015026b`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d3a5dda610babf76b3499d8c31c970690f4ac5e30b82185e7d659d54d3d56f`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:843ef9a08ea9a8dcc2babaebc76cfe356519b285e928c0d8bc0772744c5e42ae`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebbae063e14fcac36f93b503707e7e76ca32b0225df9f1bbb74c1153126f9619`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c739c2f1b9df4aac9ae483d395fb5734b3c7e717a0e53eda47ead6d2497c90`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c129fe475bec266fb99ebefc51b64c9ef0522291489cbffeb316f71d03c1e0a6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 63.8 MB (63782743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dda8c567e901afcfd3c4439ee64a8ec7f8beed8ed3c9b629f99372e31b907185`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3129defcdefa2b65a4eb138028f890dfaa847212d135d55f35a70a4391ef79c7`  
		Last Modified: Mon, 14 Dec 2026 22:13:06 GMT  
		Size: 181.2 MB (181245165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:322b29035fe1472d1588e7dd5855c98f147773346945f6d076aa743167ad87f0`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation` - unknown; unknown

```console
$ docker pull mysql@sha256:562e52131be78d5785d4b15e6ef1e2b5d4864b4dc1bafbfda3d35f8ef52efe69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07583b06dfa1320f8c7db708de73daf6425439d0248a26d903b59b73b6751997`

```dockerfile
```

-	Layers:
	-	`sha256:39002ac4947a12cbfa6fcd3dc3cea50116b8fe048cb6a9c7ecfcfc5320b07878`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 5.3 MB (5320761 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cacb4fcc96cd697e211b41efc2212fad46a3b395848eb94a23ab68a7b1511755`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:innovation` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dc8d0ffa21ad7eec9170be85a19fb064ea67a62a1b71bec98e366486b95e00cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288361895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9121d1c53f74ce4d2fc264b9a514061043b41b16b1e40f245a6f79cab7d01c5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:38 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:39 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:39 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:23 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:11 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:11 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:11 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cb20f51f2f172571331fd1ef91470063db1fdc6d9aa824716ac4a906070ea8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a65606519f61562485bc40d9a11f1056712bf0be9cbd54364b745745f985fd74`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 737.5 KB (737528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a41b7be17e17f67159a104c8a7774e75bca8146dc5706a76f5e4b3c27130807d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.8 MB (5800589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3814fe2e38db4f73f85f6dd2a06b5c90c94b0a1e9ded9f6cd941c02daf3d4afa`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 2.6 KB (2611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19e4c118c250ab113b14a2543ac3c8c4c28b564d12cc65a7d2835fde84749c16`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6c6cde5e0e4380e7e4ffdf2c003c4b453c266373249d16632edcbdb01e992c`  
		Last Modified: Mon, 14 Dec 2026 22:12:42 GMT  
		Size: 63.8 MB (63806753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f44e3b6829a03023b3bea1d58fbf273ee231850e560ef8fdbb0f92dca99cdb2`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8c1b9ab505f8bb74db02294c67b9cb1245ed4c4e5b620a3bfce5a8ac6ef7f54`  
		Last Modified: Mon, 14 Dec 2026 22:12:44 GMT  
		Size: 179.5 MB (179514004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44a76a810cc9efc59ebf32373f14c58b255f6fb80707471fc84fcbcc522466dd`  
		Last Modified: Mon, 14 Dec 2026 22:12:40 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation` - unknown; unknown

```console
$ docker pull mysql@sha256:807073dece6c66132f83d9a7bfc40de0b605c0762e4cc0c072e5cc0ddba324fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c03c79cfc8e15edf9b5d5f1aab98caa850d7c168a082b938adfb5316ca7e389`

```dockerfile
```

-	Layers:
	-	`sha256:0885cf2bdad36f825e69d610a9a0d2b28af114116dabf5422718120c54d88f6d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.3 MB (5319270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b101acf89501238c03ce913619ccf5ac89eca1033c828dc16ac0a404ae2dc642`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:innovation-oracle`

```console
$ docker pull mysql@sha256:b2d806b60b499a55279a781a292f057263190c4a769e81cd18af013b31ebee92
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:innovation-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:62cd5fc0d9728037d615af48d90d3e3c01534d83ca9187a319964cfc501273c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291964370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d4d4fecb8b2d018de00da828d74276bf7b4e884c2b17b224594a63ddcc72ce0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:48 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:50 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:50 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:36 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:33 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:33 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:33 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72cf744ccdf83e0b86c5a5e45fa6010f61e44405248f7fea3d38ff66e015026b`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d3a5dda610babf76b3499d8c31c970690f4ac5e30b82185e7d659d54d3d56f`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:843ef9a08ea9a8dcc2babaebc76cfe356519b285e928c0d8bc0772744c5e42ae`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebbae063e14fcac36f93b503707e7e76ca32b0225df9f1bbb74c1153126f9619`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c739c2f1b9df4aac9ae483d395fb5734b3c7e717a0e53eda47ead6d2497c90`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c129fe475bec266fb99ebefc51b64c9ef0522291489cbffeb316f71d03c1e0a6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 63.8 MB (63782743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dda8c567e901afcfd3c4439ee64a8ec7f8beed8ed3c9b629f99372e31b907185`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3129defcdefa2b65a4eb138028f890dfaa847212d135d55f35a70a4391ef79c7`  
		Last Modified: Mon, 14 Dec 2026 22:13:06 GMT  
		Size: 181.2 MB (181245165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:322b29035fe1472d1588e7dd5855c98f147773346945f6d076aa743167ad87f0`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:562e52131be78d5785d4b15e6ef1e2b5d4864b4dc1bafbfda3d35f8ef52efe69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07583b06dfa1320f8c7db708de73daf6425439d0248a26d903b59b73b6751997`

```dockerfile
```

-	Layers:
	-	`sha256:39002ac4947a12cbfa6fcd3dc3cea50116b8fe048cb6a9c7ecfcfc5320b07878`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 5.3 MB (5320761 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cacb4fcc96cd697e211b41efc2212fad46a3b395848eb94a23ab68a7b1511755`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:innovation-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dc8d0ffa21ad7eec9170be85a19fb064ea67a62a1b71bec98e366486b95e00cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288361895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9121d1c53f74ce4d2fc264b9a514061043b41b16b1e40f245a6f79cab7d01c5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:38 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:39 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:39 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:23 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:11 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:11 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:11 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cb20f51f2f172571331fd1ef91470063db1fdc6d9aa824716ac4a906070ea8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a65606519f61562485bc40d9a11f1056712bf0be9cbd54364b745745f985fd74`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 737.5 KB (737528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a41b7be17e17f67159a104c8a7774e75bca8146dc5706a76f5e4b3c27130807d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.8 MB (5800589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3814fe2e38db4f73f85f6dd2a06b5c90c94b0a1e9ded9f6cd941c02daf3d4afa`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 2.6 KB (2611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19e4c118c250ab113b14a2543ac3c8c4c28b564d12cc65a7d2835fde84749c16`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6c6cde5e0e4380e7e4ffdf2c003c4b453c266373249d16632edcbdb01e992c`  
		Last Modified: Mon, 14 Dec 2026 22:12:42 GMT  
		Size: 63.8 MB (63806753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f44e3b6829a03023b3bea1d58fbf273ee231850e560ef8fdbb0f92dca99cdb2`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8c1b9ab505f8bb74db02294c67b9cb1245ed4c4e5b620a3bfce5a8ac6ef7f54`  
		Last Modified: Mon, 14 Dec 2026 22:12:44 GMT  
		Size: 179.5 MB (179514004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44a76a810cc9efc59ebf32373f14c58b255f6fb80707471fc84fcbcc522466dd`  
		Last Modified: Mon, 14 Dec 2026 22:12:40 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:807073dece6c66132f83d9a7bfc40de0b605c0762e4cc0c072e5cc0ddba324fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c03c79cfc8e15edf9b5d5f1aab98caa850d7c168a082b938adfb5316ca7e389`

```dockerfile
```

-	Layers:
	-	`sha256:0885cf2bdad36f825e69d610a9a0d2b28af114116dabf5422718120c54d88f6d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.3 MB (5319270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b101acf89501238c03ce913619ccf5ac89eca1033c828dc16ac0a404ae2dc642`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:innovation-oraclelinux9`

```console
$ docker pull mysql@sha256:b2d806b60b499a55279a781a292f057263190c4a769e81cd18af013b31ebee92
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:innovation-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:62cd5fc0d9728037d615af48d90d3e3c01534d83ca9187a319964cfc501273c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291964370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d4d4fecb8b2d018de00da828d74276bf7b4e884c2b17b224594a63ddcc72ce0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:48 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:50 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:50 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:36 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:33 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:33 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:33 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72cf744ccdf83e0b86c5a5e45fa6010f61e44405248f7fea3d38ff66e015026b`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d3a5dda610babf76b3499d8c31c970690f4ac5e30b82185e7d659d54d3d56f`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:843ef9a08ea9a8dcc2babaebc76cfe356519b285e928c0d8bc0772744c5e42ae`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebbae063e14fcac36f93b503707e7e76ca32b0225df9f1bbb74c1153126f9619`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c739c2f1b9df4aac9ae483d395fb5734b3c7e717a0e53eda47ead6d2497c90`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c129fe475bec266fb99ebefc51b64c9ef0522291489cbffeb316f71d03c1e0a6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 63.8 MB (63782743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dda8c567e901afcfd3c4439ee64a8ec7f8beed8ed3c9b629f99372e31b907185`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3129defcdefa2b65a4eb138028f890dfaa847212d135d55f35a70a4391ef79c7`  
		Last Modified: Mon, 14 Dec 2026 22:13:06 GMT  
		Size: 181.2 MB (181245165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:322b29035fe1472d1588e7dd5855c98f147773346945f6d076aa743167ad87f0`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:562e52131be78d5785d4b15e6ef1e2b5d4864b4dc1bafbfda3d35f8ef52efe69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07583b06dfa1320f8c7db708de73daf6425439d0248a26d903b59b73b6751997`

```dockerfile
```

-	Layers:
	-	`sha256:39002ac4947a12cbfa6fcd3dc3cea50116b8fe048cb6a9c7ecfcfc5320b07878`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 5.3 MB (5320761 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cacb4fcc96cd697e211b41efc2212fad46a3b395848eb94a23ab68a7b1511755`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:innovation-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dc8d0ffa21ad7eec9170be85a19fb064ea67a62a1b71bec98e366486b95e00cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288361895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9121d1c53f74ce4d2fc264b9a514061043b41b16b1e40f245a6f79cab7d01c5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:38 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:39 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:39 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:23 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:11 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:11 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:11 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cb20f51f2f172571331fd1ef91470063db1fdc6d9aa824716ac4a906070ea8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a65606519f61562485bc40d9a11f1056712bf0be9cbd54364b745745f985fd74`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 737.5 KB (737528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a41b7be17e17f67159a104c8a7774e75bca8146dc5706a76f5e4b3c27130807d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.8 MB (5800589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3814fe2e38db4f73f85f6dd2a06b5c90c94b0a1e9ded9f6cd941c02daf3d4afa`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 2.6 KB (2611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19e4c118c250ab113b14a2543ac3c8c4c28b564d12cc65a7d2835fde84749c16`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6c6cde5e0e4380e7e4ffdf2c003c4b453c266373249d16632edcbdb01e992c`  
		Last Modified: Mon, 14 Dec 2026 22:12:42 GMT  
		Size: 63.8 MB (63806753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f44e3b6829a03023b3bea1d58fbf273ee231850e560ef8fdbb0f92dca99cdb2`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8c1b9ab505f8bb74db02294c67b9cb1245ed4c4e5b620a3bfce5a8ac6ef7f54`  
		Last Modified: Mon, 14 Dec 2026 22:12:44 GMT  
		Size: 179.5 MB (179514004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44a76a810cc9efc59ebf32373f14c58b255f6fb80707471fc84fcbcc522466dd`  
		Last Modified: Mon, 14 Dec 2026 22:12:40 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:807073dece6c66132f83d9a7bfc40de0b605c0762e4cc0c072e5cc0ddba324fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c03c79cfc8e15edf9b5d5f1aab98caa850d7c168a082b938adfb5316ca7e389`

```dockerfile
```

-	Layers:
	-	`sha256:0885cf2bdad36f825e69d610a9a0d2b28af114116dabf5422718120c54d88f6d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.3 MB (5319270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b101acf89501238c03ce913619ccf5ac89eca1033c828dc16ac0a404ae2dc642`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:latest`

```console
$ docker pull mysql@sha256:b2d806b60b499a55279a781a292f057263190c4a769e81cd18af013b31ebee92
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:latest` - linux; amd64

```console
$ docker pull mysql@sha256:62cd5fc0d9728037d615af48d90d3e3c01534d83ca9187a319964cfc501273c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291964370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d4d4fecb8b2d018de00da828d74276bf7b4e884c2b17b224594a63ddcc72ce0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:48 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:50 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:50 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:36 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:33 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:33 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:33 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72cf744ccdf83e0b86c5a5e45fa6010f61e44405248f7fea3d38ff66e015026b`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d3a5dda610babf76b3499d8c31c970690f4ac5e30b82185e7d659d54d3d56f`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:843ef9a08ea9a8dcc2babaebc76cfe356519b285e928c0d8bc0772744c5e42ae`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebbae063e14fcac36f93b503707e7e76ca32b0225df9f1bbb74c1153126f9619`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c739c2f1b9df4aac9ae483d395fb5734b3c7e717a0e53eda47ead6d2497c90`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c129fe475bec266fb99ebefc51b64c9ef0522291489cbffeb316f71d03c1e0a6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 63.8 MB (63782743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dda8c567e901afcfd3c4439ee64a8ec7f8beed8ed3c9b629f99372e31b907185`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3129defcdefa2b65a4eb138028f890dfaa847212d135d55f35a70a4391ef79c7`  
		Last Modified: Mon, 14 Dec 2026 22:13:06 GMT  
		Size: 181.2 MB (181245165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:322b29035fe1472d1588e7dd5855c98f147773346945f6d076aa743167ad87f0`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:latest` - unknown; unknown

```console
$ docker pull mysql@sha256:562e52131be78d5785d4b15e6ef1e2b5d4864b4dc1bafbfda3d35f8ef52efe69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07583b06dfa1320f8c7db708de73daf6425439d0248a26d903b59b73b6751997`

```dockerfile
```

-	Layers:
	-	`sha256:39002ac4947a12cbfa6fcd3dc3cea50116b8fe048cb6a9c7ecfcfc5320b07878`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 5.3 MB (5320761 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cacb4fcc96cd697e211b41efc2212fad46a3b395848eb94a23ab68a7b1511755`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:latest` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dc8d0ffa21ad7eec9170be85a19fb064ea67a62a1b71bec98e366486b95e00cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288361895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9121d1c53f74ce4d2fc264b9a514061043b41b16b1e40f245a6f79cab7d01c5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:38 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:39 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:39 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:23 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:11 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:11 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:11 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cb20f51f2f172571331fd1ef91470063db1fdc6d9aa824716ac4a906070ea8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a65606519f61562485bc40d9a11f1056712bf0be9cbd54364b745745f985fd74`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 737.5 KB (737528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a41b7be17e17f67159a104c8a7774e75bca8146dc5706a76f5e4b3c27130807d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.8 MB (5800589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3814fe2e38db4f73f85f6dd2a06b5c90c94b0a1e9ded9f6cd941c02daf3d4afa`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 2.6 KB (2611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19e4c118c250ab113b14a2543ac3c8c4c28b564d12cc65a7d2835fde84749c16`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6c6cde5e0e4380e7e4ffdf2c003c4b453c266373249d16632edcbdb01e992c`  
		Last Modified: Mon, 14 Dec 2026 22:12:42 GMT  
		Size: 63.8 MB (63806753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f44e3b6829a03023b3bea1d58fbf273ee231850e560ef8fdbb0f92dca99cdb2`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8c1b9ab505f8bb74db02294c67b9cb1245ed4c4e5b620a3bfce5a8ac6ef7f54`  
		Last Modified: Mon, 14 Dec 2026 22:12:44 GMT  
		Size: 179.5 MB (179514004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44a76a810cc9efc59ebf32373f14c58b255f6fb80707471fc84fcbcc522466dd`  
		Last Modified: Mon, 14 Dec 2026 22:12:40 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:latest` - unknown; unknown

```console
$ docker pull mysql@sha256:807073dece6c66132f83d9a7bfc40de0b605c0762e4cc0c072e5cc0ddba324fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c03c79cfc8e15edf9b5d5f1aab98caa850d7c168a082b938adfb5316ca7e389`

```dockerfile
```

-	Layers:
	-	`sha256:0885cf2bdad36f825e69d610a9a0d2b28af114116dabf5422718120c54d88f6d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.3 MB (5319270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b101acf89501238c03ce913619ccf5ac89eca1033c828dc16ac0a404ae2dc642`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:lts`

```console
$ docker pull mysql@sha256:2649e23cc0ddb47550b1d4159662390e43a2326a190ae40365479ef94bded9c0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:lts` - linux; amd64

```console
$ docker pull mysql@sha256:835e0f9229bca4b11f1b64ed1a199c94f6b9f2612d4658db6fc184ec9ac381ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263003785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf5b408776199c8ec364844a07904d8dab63260562e0054bb47f3bb33a18b50f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:56 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:58 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:58 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:40 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:26 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:26 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:26 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82d0c50eb079db24d9becacfc5fd5ab3cf401e23c090fb1e7afe8b406ea59103`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148cdcae3966684c9c5a6405dd8aaceca35db4320d2904bbb5c618a183b29923`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:287490aab8a1ae6e6243cbbc7390b0670d0c64b6d4f6104883ca11efba9ced8c`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e7ddcc44b8c4816a4177491a5591b93825d8c56c35480651f6663016dd963ea`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c00065199cc745aff88c06a7eba56896e1b347eb89229689bb67337915da51a`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4874b56e73a18820cdd8f6f680579a54537b698099f5d107ca15e18178e5d6f6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 57.2 MB (57156014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a0b0fd5edb110f1214a34046278414599026cf72ce96915e164f86f224e4aa5`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a58cf0326b37c253ef6386077009e66cf7e1f89e3b6ee13d5186091e19aad8`  
		Last Modified: Mon, 14 Dec 2026 22:13:08 GMT  
		Size: 158.9 MB (158911290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aec7726bb42e565d4a6bd071ff572470243a89f471f443698a4b9a5554d66f7a`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts` - unknown; unknown

```console
$ docker pull mysql@sha256:0545a67ac3d0a7020a06b85dd11f5bb34c6e9749cc941118b4c78be69bc7b4d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817603 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68143fcb06531d9eb3bd35197164e4ff90cb94a176a1b0309d30579f21a91dfe`

```dockerfile
```

-	Layers:
	-	`sha256:b7d2b7fb4b887b1c841a4d3865162ce07a6b973113353ac7f308223833c33ac6`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 16.8 MB (16782449 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:57c8430993ae54669ce4b6f48b94e9d863c04780a30641d20320025319888ee8`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:lts` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:660b1c062df7e2bf2b15d531d0c0cdf1a9cfaa0a3621cb54ca16de68ada8002a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259400495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7dbca38bac14ea5ecd33854c1403788c0e1fd2e7e20b8f6fc7ac2eca86e8832e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:45 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:47 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:47 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:30 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:20 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:20 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:20 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1484b6b6953d4ca35909083e19892aadd2a246119225eb51b6d8fda9bc30f24a`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bab5113d40aef160d76eae613cc5a7df61ebe432cb3e4cc7faea894f031e6cf`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9626714bb788c568e2f9711a513acaf272b8633b78fad7d7cd210c2696071d19`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3019c203094f03cf9bc8a256840959ac2c93a1d2f079a8f32443718909cce536`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3151fa7dd35b507504b31bf84beacd283f54a6e47b3bf75ae5c46f29ccba7a97`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1efe561aba1508041010d4bccc4f6cfade8cd7aec9c117612783d9e21725cfeb`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 57.2 MB (57168795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd47f0cf9a5e3ffed25f6f2970b5f4c4ff462f16238b5c79b1fb654d95fdce8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0991a53ffecdd5b6a115331113256046a3074c73d8f1196b8b53a2a74d301795`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 157.2 MB (157190548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd92bcfcddf872c02fb256b46a1713cb162d7b322f65185fa1a5a474dcc9d92e`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts` - unknown; unknown

```console
$ docker pull mysql@sha256:400e6eff05ee1eb391d6bc6c7d6d881fdf2a5e74ec3d449ec4a0b1f971c3a2d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6deb623e7b4767d577d7756ae32333d43b996d773b13a541b0bbe0410ac163b6`

```dockerfile
```

-	Layers:
	-	`sha256:be0acc8c2cedb3a340450e77fc5f6ccbe039871a3e5958b59c21d1e42a725ce8`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 16.8 MB (16780921 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5206697951a146033849d8fb59de1379216855aa2a6341c6359d09993d81b43`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:lts-oracle`

```console
$ docker pull mysql@sha256:2649e23cc0ddb47550b1d4159662390e43a2326a190ae40365479ef94bded9c0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:lts-oracle` - linux; amd64

```console
$ docker pull mysql@sha256:835e0f9229bca4b11f1b64ed1a199c94f6b9f2612d4658db6fc184ec9ac381ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263003785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf5b408776199c8ec364844a07904d8dab63260562e0054bb47f3bb33a18b50f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:56 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:58 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:58 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:40 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:26 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:26 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:26 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82d0c50eb079db24d9becacfc5fd5ab3cf401e23c090fb1e7afe8b406ea59103`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148cdcae3966684c9c5a6405dd8aaceca35db4320d2904bbb5c618a183b29923`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:287490aab8a1ae6e6243cbbc7390b0670d0c64b6d4f6104883ca11efba9ced8c`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e7ddcc44b8c4816a4177491a5591b93825d8c56c35480651f6663016dd963ea`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c00065199cc745aff88c06a7eba56896e1b347eb89229689bb67337915da51a`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4874b56e73a18820cdd8f6f680579a54537b698099f5d107ca15e18178e5d6f6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 57.2 MB (57156014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a0b0fd5edb110f1214a34046278414599026cf72ce96915e164f86f224e4aa5`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a58cf0326b37c253ef6386077009e66cf7e1f89e3b6ee13d5186091e19aad8`  
		Last Modified: Mon, 14 Dec 2026 22:13:08 GMT  
		Size: 158.9 MB (158911290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aec7726bb42e565d4a6bd071ff572470243a89f471f443698a4b9a5554d66f7a`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:0545a67ac3d0a7020a06b85dd11f5bb34c6e9749cc941118b4c78be69bc7b4d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817603 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68143fcb06531d9eb3bd35197164e4ff90cb94a176a1b0309d30579f21a91dfe`

```dockerfile
```

-	Layers:
	-	`sha256:b7d2b7fb4b887b1c841a4d3865162ce07a6b973113353ac7f308223833c33ac6`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 16.8 MB (16782449 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:57c8430993ae54669ce4b6f48b94e9d863c04780a30641d20320025319888ee8`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:lts-oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:660b1c062df7e2bf2b15d531d0c0cdf1a9cfaa0a3621cb54ca16de68ada8002a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259400495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7dbca38bac14ea5ecd33854c1403788c0e1fd2e7e20b8f6fc7ac2eca86e8832e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:45 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:47 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:47 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:30 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:20 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:20 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:20 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1484b6b6953d4ca35909083e19892aadd2a246119225eb51b6d8fda9bc30f24a`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bab5113d40aef160d76eae613cc5a7df61ebe432cb3e4cc7faea894f031e6cf`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9626714bb788c568e2f9711a513acaf272b8633b78fad7d7cd210c2696071d19`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3019c203094f03cf9bc8a256840959ac2c93a1d2f079a8f32443718909cce536`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3151fa7dd35b507504b31bf84beacd283f54a6e47b3bf75ae5c46f29ccba7a97`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1efe561aba1508041010d4bccc4f6cfade8cd7aec9c117612783d9e21725cfeb`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 57.2 MB (57168795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd47f0cf9a5e3ffed25f6f2970b5f4c4ff462f16238b5c79b1fb654d95fdce8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0991a53ffecdd5b6a115331113256046a3074c73d8f1196b8b53a2a74d301795`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 157.2 MB (157190548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd92bcfcddf872c02fb256b46a1713cb162d7b322f65185fa1a5a474dcc9d92e`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts-oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:400e6eff05ee1eb391d6bc6c7d6d881fdf2a5e74ec3d449ec4a0b1f971c3a2d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6deb623e7b4767d577d7756ae32333d43b996d773b13a541b0bbe0410ac163b6`

```dockerfile
```

-	Layers:
	-	`sha256:be0acc8c2cedb3a340450e77fc5f6ccbe039871a3e5958b59c21d1e42a725ce8`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 16.8 MB (16780921 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5206697951a146033849d8fb59de1379216855aa2a6341c6359d09993d81b43`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:lts-oraclelinux9`

```console
$ docker pull mysql@sha256:2649e23cc0ddb47550b1d4159662390e43a2326a190ae40365479ef94bded9c0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:lts-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:835e0f9229bca4b11f1b64ed1a199c94f6b9f2612d4658db6fc184ec9ac381ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263003785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf5b408776199c8ec364844a07904d8dab63260562e0054bb47f3bb33a18b50f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:56 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:58 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:58 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:40 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:26 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:26 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:26 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82d0c50eb079db24d9becacfc5fd5ab3cf401e23c090fb1e7afe8b406ea59103`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148cdcae3966684c9c5a6405dd8aaceca35db4320d2904bbb5c618a183b29923`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:287490aab8a1ae6e6243cbbc7390b0670d0c64b6d4f6104883ca11efba9ced8c`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e7ddcc44b8c4816a4177491a5591b93825d8c56c35480651f6663016dd963ea`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c00065199cc745aff88c06a7eba56896e1b347eb89229689bb67337915da51a`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4874b56e73a18820cdd8f6f680579a54537b698099f5d107ca15e18178e5d6f6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 57.2 MB (57156014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a0b0fd5edb110f1214a34046278414599026cf72ce96915e164f86f224e4aa5`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a58cf0326b37c253ef6386077009e66cf7e1f89e3b6ee13d5186091e19aad8`  
		Last Modified: Mon, 14 Dec 2026 22:13:08 GMT  
		Size: 158.9 MB (158911290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aec7726bb42e565d4a6bd071ff572470243a89f471f443698a4b9a5554d66f7a`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:0545a67ac3d0a7020a06b85dd11f5bb34c6e9749cc941118b4c78be69bc7b4d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817603 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68143fcb06531d9eb3bd35197164e4ff90cb94a176a1b0309d30579f21a91dfe`

```dockerfile
```

-	Layers:
	-	`sha256:b7d2b7fb4b887b1c841a4d3865162ce07a6b973113353ac7f308223833c33ac6`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 16.8 MB (16782449 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:57c8430993ae54669ce4b6f48b94e9d863c04780a30641d20320025319888ee8`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:lts-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:660b1c062df7e2bf2b15d531d0c0cdf1a9cfaa0a3621cb54ca16de68ada8002a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259400495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7dbca38bac14ea5ecd33854c1403788c0e1fd2e7e20b8f6fc7ac2eca86e8832e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:45 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:47 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:47 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:30 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:20 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:20 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:20 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1484b6b6953d4ca35909083e19892aadd2a246119225eb51b6d8fda9bc30f24a`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bab5113d40aef160d76eae613cc5a7df61ebe432cb3e4cc7faea894f031e6cf`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9626714bb788c568e2f9711a513acaf272b8633b78fad7d7cd210c2696071d19`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3019c203094f03cf9bc8a256840959ac2c93a1d2f079a8f32443718909cce536`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3151fa7dd35b507504b31bf84beacd283f54a6e47b3bf75ae5c46f29ccba7a97`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1efe561aba1508041010d4bccc4f6cfade8cd7aec9c117612783d9e21725cfeb`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 57.2 MB (57168795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd47f0cf9a5e3ffed25f6f2970b5f4c4ff462f16238b5c79b1fb654d95fdce8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0991a53ffecdd5b6a115331113256046a3074c73d8f1196b8b53a2a74d301795`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 157.2 MB (157190548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd92bcfcddf872c02fb256b46a1713cb162d7b322f65185fa1a5a474dcc9d92e`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:400e6eff05ee1eb391d6bc6c7d6d881fdf2a5e74ec3d449ec4a0b1f971c3a2d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6deb623e7b4767d577d7756ae32333d43b996d773b13a541b0bbe0410ac163b6`

```dockerfile
```

-	Layers:
	-	`sha256:be0acc8c2cedb3a340450e77fc5f6ccbe039871a3e5958b59c21d1e42a725ce8`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 16.8 MB (16780921 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5206697951a146033849d8fb59de1379216855aa2a6341c6359d09993d81b43`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:oracle`

```console
$ docker pull mysql@sha256:b2d806b60b499a55279a781a292f057263190c4a769e81cd18af013b31ebee92
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:oracle` - linux; amd64

```console
$ docker pull mysql@sha256:62cd5fc0d9728037d615af48d90d3e3c01534d83ca9187a319964cfc501273c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291964370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d4d4fecb8b2d018de00da828d74276bf7b4e884c2b17b224594a63ddcc72ce0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:48 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:50 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:50 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:36 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:33 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:33 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:33 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72cf744ccdf83e0b86c5a5e45fa6010f61e44405248f7fea3d38ff66e015026b`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d3a5dda610babf76b3499d8c31c970690f4ac5e30b82185e7d659d54d3d56f`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:843ef9a08ea9a8dcc2babaebc76cfe356519b285e928c0d8bc0772744c5e42ae`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebbae063e14fcac36f93b503707e7e76ca32b0225df9f1bbb74c1153126f9619`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c739c2f1b9df4aac9ae483d395fb5734b3c7e717a0e53eda47ead6d2497c90`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c129fe475bec266fb99ebefc51b64c9ef0522291489cbffeb316f71d03c1e0a6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 63.8 MB (63782743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dda8c567e901afcfd3c4439ee64a8ec7f8beed8ed3c9b629f99372e31b907185`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3129defcdefa2b65a4eb138028f890dfaa847212d135d55f35a70a4391ef79c7`  
		Last Modified: Mon, 14 Dec 2026 22:13:06 GMT  
		Size: 181.2 MB (181245165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:322b29035fe1472d1588e7dd5855c98f147773346945f6d076aa743167ad87f0`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:562e52131be78d5785d4b15e6ef1e2b5d4864b4dc1bafbfda3d35f8ef52efe69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07583b06dfa1320f8c7db708de73daf6425439d0248a26d903b59b73b6751997`

```dockerfile
```

-	Layers:
	-	`sha256:39002ac4947a12cbfa6fcd3dc3cea50116b8fe048cb6a9c7ecfcfc5320b07878`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 5.3 MB (5320761 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cacb4fcc96cd697e211b41efc2212fad46a3b395848eb94a23ab68a7b1511755`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:oracle` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dc8d0ffa21ad7eec9170be85a19fb064ea67a62a1b71bec98e366486b95e00cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288361895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9121d1c53f74ce4d2fc264b9a514061043b41b16b1e40f245a6f79cab7d01c5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:38 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:39 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:39 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:23 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:11 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:11 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:11 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cb20f51f2f172571331fd1ef91470063db1fdc6d9aa824716ac4a906070ea8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a65606519f61562485bc40d9a11f1056712bf0be9cbd54364b745745f985fd74`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 737.5 KB (737528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a41b7be17e17f67159a104c8a7774e75bca8146dc5706a76f5e4b3c27130807d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.8 MB (5800589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3814fe2e38db4f73f85f6dd2a06b5c90c94b0a1e9ded9f6cd941c02daf3d4afa`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 2.6 KB (2611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19e4c118c250ab113b14a2543ac3c8c4c28b564d12cc65a7d2835fde84749c16`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6c6cde5e0e4380e7e4ffdf2c003c4b453c266373249d16632edcbdb01e992c`  
		Last Modified: Mon, 14 Dec 2026 22:12:42 GMT  
		Size: 63.8 MB (63806753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f44e3b6829a03023b3bea1d58fbf273ee231850e560ef8fdbb0f92dca99cdb2`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8c1b9ab505f8bb74db02294c67b9cb1245ed4c4e5b620a3bfce5a8ac6ef7f54`  
		Last Modified: Mon, 14 Dec 2026 22:12:44 GMT  
		Size: 179.5 MB (179514004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44a76a810cc9efc59ebf32373f14c58b255f6fb80707471fc84fcbcc522466dd`  
		Last Modified: Mon, 14 Dec 2026 22:12:40 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:oracle` - unknown; unknown

```console
$ docker pull mysql@sha256:807073dece6c66132f83d9a7bfc40de0b605c0762e4cc0c072e5cc0ddba324fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c03c79cfc8e15edf9b5d5f1aab98caa850d7c168a082b938adfb5316ca7e389`

```dockerfile
```

-	Layers:
	-	`sha256:0885cf2bdad36f825e69d610a9a0d2b28af114116dabf5422718120c54d88f6d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.3 MB (5319270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b101acf89501238c03ce913619ccf5ac89eca1033c828dc16ac0a404ae2dc642`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json

## `mysql:oraclelinux9`

```console
$ docker pull mysql@sha256:b2d806b60b499a55279a781a292f057263190c4a769e81cd18af013b31ebee92
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:62cd5fc0d9728037d615af48d90d3e3c01534d83ca9187a319964cfc501273c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291964370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d4d4fecb8b2d018de00da828d74276bf7b4e884c2b17b224594a63ddcc72ce0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:48 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:50 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:50 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:36 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:37 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:37 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:30 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:33 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:33 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:33 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72cf744ccdf83e0b86c5a5e45fa6010f61e44405248f7fea3d38ff66e015026b`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d3a5dda610babf76b3499d8c31c970690f4ac5e30b82185e7d659d54d3d56f`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:843ef9a08ea9a8dcc2babaebc76cfe356519b285e928c0d8bc0772744c5e42ae`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebbae063e14fcac36f93b503707e7e76ca32b0225df9f1bbb74c1153126f9619`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c739c2f1b9df4aac9ae483d395fb5734b3c7e717a0e53eda47ead6d2497c90`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c129fe475bec266fb99ebefc51b64c9ef0522291489cbffeb316f71d03c1e0a6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 63.8 MB (63782743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dda8c567e901afcfd3c4439ee64a8ec7f8beed8ed3c9b629f99372e31b907185`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3129defcdefa2b65a4eb138028f890dfaa847212d135d55f35a70a4391ef79c7`  
		Last Modified: Mon, 14 Dec 2026 22:13:06 GMT  
		Size: 181.2 MB (181245165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:322b29035fe1472d1588e7dd5855c98f147773346945f6d076aa743167ad87f0`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:562e52131be78d5785d4b15e6ef1e2b5d4864b4dc1bafbfda3d35f8ef52efe69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07583b06dfa1320f8c7db708de73daf6425439d0248a26d903b59b73b6751997`

```dockerfile
```

-	Layers:
	-	`sha256:39002ac4947a12cbfa6fcd3dc3cea50116b8fe048cb6a9c7ecfcfc5320b07878`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 5.3 MB (5320761 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cacb4fcc96cd697e211b41efc2212fad46a3b395848eb94a23ab68a7b1511755`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dc8d0ffa21ad7eec9170be85a19fb064ea67a62a1b71bec98e366486b95e00cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288361895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9121d1c53f74ce4d2fc264b9a514061043b41b16b1e40f245a6f79cab7d01c5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:38 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:39 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:39 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:23 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 14 Dec 2026 22:10:24 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:10:24 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:13 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 14 Dec 2026 22:12:11 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:11 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:11 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cb20f51f2f172571331fd1ef91470063db1fdc6d9aa824716ac4a906070ea8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a65606519f61562485bc40d9a11f1056712bf0be9cbd54364b745745f985fd74`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 737.5 KB (737528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a41b7be17e17f67159a104c8a7774e75bca8146dc5706a76f5e4b3c27130807d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.8 MB (5800589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3814fe2e38db4f73f85f6dd2a06b5c90c94b0a1e9ded9f6cd941c02daf3d4afa`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 2.6 KB (2611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19e4c118c250ab113b14a2543ac3c8c4c28b564d12cc65a7d2835fde84749c16`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6c6cde5e0e4380e7e4ffdf2c003c4b453c266373249d16632edcbdb01e992c`  
		Last Modified: Mon, 14 Dec 2026 22:12:42 GMT  
		Size: 63.8 MB (63806753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f44e3b6829a03023b3bea1d58fbf273ee231850e560ef8fdbb0f92dca99cdb2`  
		Last Modified: Mon, 14 Dec 2026 22:12:39 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8c1b9ab505f8bb74db02294c67b9cb1245ed4c4e5b620a3bfce5a8ac6ef7f54`  
		Last Modified: Mon, 14 Dec 2026 22:12:44 GMT  
		Size: 179.5 MB (179514004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44a76a810cc9efc59ebf32373f14c58b255f6fb80707471fc84fcbcc522466dd`  
		Last Modified: Mon, 14 Dec 2026 22:12:40 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:807073dece6c66132f83d9a7bfc40de0b605c0762e4cc0c072e5cc0ddba324fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c03c79cfc8e15edf9b5d5f1aab98caa850d7c168a082b938adfb5316ca7e389`

```dockerfile
```

-	Layers:
	-	`sha256:0885cf2bdad36f825e69d610a9a0d2b28af114116dabf5422718120c54d88f6d`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 5.3 MB (5319270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b101acf89501238c03ce913619ccf5ac89eca1033c828dc16ac0a404ae2dc642`  
		Last Modified: Mon, 14 Dec 2026 22:12:38 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json
