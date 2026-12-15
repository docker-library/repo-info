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
