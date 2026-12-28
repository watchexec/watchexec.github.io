# Watchexec 2.10.0

## Release notes

<h2 dir="auto">New</h2>
<ul dir="auto">
<li><code class="notranslate">--rerun-after</code>: run the command again if it hasn't run for some time, for when it depends on more than files (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="5350820529" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/1107" data-hovercard-type="issue" data-hovercard-url="/watchexec/watchexec/issues/1107/hovercard" href="https://github.com/watchexec/watchexec/issues/1107">#1107</a>)</li>
<li><code class="notranslate">-f</code> with an exact path now selects that file even if an ignore file excludes it (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="1169531225" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/265" data-hovercard-type="issue" data-hovercard-url="/watchexec/watchexec/issues/265/hovercard" href="https://github.com/watchexec/watchexec/issues/265">#265</a>, thanks <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/xgbtxy/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/xgbtxy">@xgbtxy</a>)</li>
</ul>
<h2 dir="auto">CLI fixes</h2>
<ul dir="auto">
<li>On macOS, the command was sometimes killed before it could start (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="4016934875" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/1030" data-hovercard-type="issue" data-hovercard-url="/watchexec/watchexec/issues/1030/hovercard" href="https://github.com/watchexec/watchexec/issues/1030">#1030</a>, thanks <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/injust/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/injust">@injust</a> for the crash report)</li>
<li>Shell builtins like <code class="notranslate">source</code>, <code class="notranslate">exit</code>, and <code class="notranslate">export</code> now work as the command (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="7227167111" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/1233" data-hovercard-type="pull_request" data-hovercard-url="/watchexec/watchexec/pull/1233/hovercard" href="https://github.com/watchexec/watchexec/pull/1233">#1233</a>, thanks <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/ksuvar/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/ksuvar">@ksuvar</a>)</li>
<li>Find a relative <code class="notranslate">--ignore-file</code> when starting in a subdirectory of the project [regression] (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="7261989990" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/1235" data-hovercard-type="pull_request" data-hovercard-url="/watchexec/watchexec/pull/1235/hovercard" href="https://github.com/watchexec/watchexec/pull/1235">#1235</a>, thanks <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/ksuvar/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/ksuvar">@ksuvar</a>)</li>
<li><code class="notranslate">--poll 0</code> is now an error, as it would scan constantly (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="7303202166" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/1240" data-hovercard-type="pull_request" data-hovercard-url="/watchexec/watchexec/pull/1240/hovercard" href="https://github.com/watchexec/watchexec/pull/1240">#1240</a>, thanks <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/Cohenjikan/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/Cohenjikan">@Cohenjikan</a>)</li>
<li>Show the name of the signal which killed the command, instead of <code class="notranslate">Custom(4)</code> (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6901106642" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/1208" data-hovercard-type="pull_request" data-hovercard-url="/watchexec/watchexec/pull/1208/hovercard" href="https://github.com/watchexec/watchexec/pull/1208">#1208</a>, thanks <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/goul4rt/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/goul4rt">@goul4rt</a>)</li>
</ul>
<h2 dir="auto">Library fixes</h2>
<ul dir="auto">
<li>watchexec: on macOS, changing the pathset no longer loses events on paths which stay watched (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="7322411263" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/1242" data-hovercard-type="pull_request" data-hovercard-url="/watchexec/watchexec/pull/1242/hovercard" href="https://github.com/watchexec/watchexec/pull/1242">#1242</a>, thanks <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/Jac0b-Shi/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/Jac0b-Shi">@Jac0b-Shi</a> for the report)</li>
<li>watchexec: ignore path events without a kind when summarising events for the environment (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6999038629" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/1220" data-hovercard-type="pull_request" data-hovercard-url="/watchexec/watchexec/pull/1220/hovercard" href="https://github.com/watchexec/watchexec/pull/1220">#1220</a>, thanks <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/lkjsxc/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/lkjsxc">@lkjsxc</a>)</li>
<li>events: convert stopped and continued statuses correctly (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6999037880" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/1219" data-hovercard-type="pull_request" data-hovercard-url="/watchexec/watchexec/pull/1219/hovercard" href="https://github.com/watchexec/watchexec/pull/1219">#1219</a>, thanks <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/lkjsxc/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/lkjsxc">@lkjsxc</a>)</li>
<li>project-origins: treat Go and Zig as software project types (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6976667668" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/1216" data-hovercard-type="pull_request" data-hovercard-url="/watchexec/watchexec/pull/1216/hovercard" href="https://github.com/watchexec/watchexec/pull/1216">#1216</a>, thanks <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/v3rysp3d/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/v3rysp3d">@v3rysp3d</a>)</li>
</ul>

## Packages

<table class="downloads">
<thead>
<tr>
<th>OS</th>
<th>Arch</th>
<th>Variant</th>
<th>Download</th>

<th>Checksums</th>
</tr>
</thead>
<tbody>
<tr>
						<td rowspan="1">FreeBSD</td>
						
<td rowspan="1">x86-64</td>
            
						
<td rowspan="1"></td>
            
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-freebsd.tar.xz">XZ</a> (2.8 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-freebsd.tar.xz.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-freebsd.tar.xz.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-freebsd.tar.xz.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						<td rowspan="27">Linux</td>
						
<td rowspan="6">AArch64</td>
            
						
<td rowspan="3">glibc</td>
            
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-unknown-linux-gnu.deb">DEB</a> (2.5 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-unknown-linux-gnu.deb.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-unknown-linux-gnu.deb.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-unknown-linux-gnu.deb.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
						
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-unknown-linux-gnu.rpm">RPM</a> (2.9 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-unknown-linux-gnu.rpm.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-unknown-linux-gnu.rpm.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-unknown-linux-gnu.rpm.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
						
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-unknown-linux-gnu.tar.xz">XZ</a> (2.5 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-unknown-linux-gnu.tar.xz.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-unknown-linux-gnu.tar.xz.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-unknown-linux-gnu.tar.xz.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
						
<td rowspan="3">musl</td>
            
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-unknown-linux-musl.deb">DEB</a> (2.7 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-unknown-linux-musl.deb.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-unknown-linux-musl.deb.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-unknown-linux-musl.deb.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
						
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-unknown-linux-musl.rpm">RPM</a> (3.1 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-unknown-linux-musl.rpm.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-unknown-linux-musl.rpm.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-unknown-linux-musl.rpm.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
						
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-unknown-linux-musl.tar.xz">XZ</a> (2.7 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-unknown-linux-musl.tar.xz.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-unknown-linux-musl.tar.xz.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-unknown-linux-musl.tar.xz.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
<td rowspan="3">ARMv7 HF</td>
            
						
<td rowspan="3">glibc</td>
            
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-armv7-unknown-linux-gnueabihf.deb">DEB</a> (2.6 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-armv7-unknown-linux-gnueabihf.deb.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-armv7-unknown-linux-gnueabihf.deb.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-armv7-unknown-linux-gnueabihf.deb.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
						
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-armv7-unknown-linux-gnueabihf.rpm">RPM</a> (3.1 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-armv7-unknown-linux-gnueabihf.rpm.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-armv7-unknown-linux-gnueabihf.rpm.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-armv7-unknown-linux-gnueabihf.rpm.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
						
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-armv7-unknown-linux-gnueabihf.tar.xz">XZ</a> (2.6 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-armv7-unknown-linux-gnueabihf.tar.xz.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-armv7-unknown-linux-gnueabihf.tar.xz.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-armv7-unknown-linux-gnueabihf.tar.xz.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
<td rowspan="3">IBM Z</td>
            
						
<td rowspan="3">glibc</td>
            
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-s390x-unknown-linux-gnu.deb">DEB</a> (2.8 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-s390x-unknown-linux-gnu.deb.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-s390x-unknown-linux-gnu.deb.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-s390x-unknown-linux-gnu.deb.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
						
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-s390x-unknown-linux-gnu.rpm">RPM</a> (3.2 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-s390x-unknown-linux-gnu.rpm.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-s390x-unknown-linux-gnu.rpm.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-s390x-unknown-linux-gnu.rpm.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
						
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-s390x-unknown-linux-gnu.tar.xz">XZ</a> (2.8 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-s390x-unknown-linux-gnu.tar.xz.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-s390x-unknown-linux-gnu.tar.xz.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-s390x-unknown-linux-gnu.tar.xz.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
<td rowspan="3">PowerPC</td>
            
						
<td rowspan="3">glibc</td>
            
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-powerpc64le-unknown-linux-gnu.deb">DEB</a> (2.8 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-powerpc64le-unknown-linux-gnu.deb.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-powerpc64le-unknown-linux-gnu.deb.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-powerpc64le-unknown-linux-gnu.deb.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
						
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-powerpc64le-unknown-linux-gnu.rpm">RPM</a> (3.2 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-powerpc64le-unknown-linux-gnu.rpm.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-powerpc64le-unknown-linux-gnu.rpm.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-powerpc64le-unknown-linux-gnu.rpm.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
						
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-powerpc64le-unknown-linux-gnu.tar.xz">XZ</a> (2.8 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-powerpc64le-unknown-linux-gnu.tar.xz.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-powerpc64le-unknown-linux-gnu.tar.xz.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-powerpc64le-unknown-linux-gnu.tar.xz.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
<td rowspan="3">RISC-V</td>
            
						
<td rowspan="3">glibc</td>
            
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-riscv64gc-unknown-linux-gnu.deb">DEB</a> (2.9 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-riscv64gc-unknown-linux-gnu.deb.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-riscv64gc-unknown-linux-gnu.deb.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-riscv64gc-unknown-linux-gnu.deb.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
						
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-riscv64gc-unknown-linux-gnu.rpm">RPM</a> (3.2 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-riscv64gc-unknown-linux-gnu.rpm.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-riscv64gc-unknown-linux-gnu.rpm.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-riscv64gc-unknown-linux-gnu.rpm.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
						
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-riscv64gc-unknown-linux-gnu.tar.xz">XZ</a> (2.9 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-riscv64gc-unknown-linux-gnu.tar.xz.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-riscv64gc-unknown-linux-gnu.tar.xz.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-riscv64gc-unknown-linux-gnu.tar.xz.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
<td rowspan="3">x86</td>
            
						
<td rowspan="3">musl</td>
            
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-i686-unknown-linux-musl.deb">DEB</a> (3.2 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-i686-unknown-linux-musl.deb.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-i686-unknown-linux-musl.deb.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-i686-unknown-linux-musl.deb.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
						
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-i686-unknown-linux-musl.rpm">RPM</a> (3.5 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-i686-unknown-linux-musl.rpm.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-i686-unknown-linux-musl.rpm.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-i686-unknown-linux-musl.rpm.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
						
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-i686-unknown-linux-musl.tar.xz">XZ</a> (3.2 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-i686-unknown-linux-musl.tar.xz.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-i686-unknown-linux-musl.tar.xz.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-i686-unknown-linux-musl.tar.xz.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
<td rowspan="6">x86-64</td>
            
						
<td rowspan="3">glibc</td>
            
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-linux-gnu.deb">DEB</a> (2.9 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-linux-gnu.deb.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-linux-gnu.deb.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-linux-gnu.deb.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
						
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-linux-gnu.rpm">RPM</a> (3.2 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-linux-gnu.rpm.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-linux-gnu.rpm.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-linux-gnu.rpm.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
						
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-linux-gnu.tar.xz">XZ</a> (2.9 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-linux-gnu.tar.xz.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-linux-gnu.tar.xz.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-linux-gnu.tar.xz.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
						
<td rowspan="3">musl</td>
            
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-linux-musl.deb">DEB</a> (3.2 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-linux-musl.deb.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-linux-musl.deb.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-linux-musl.deb.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
						
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-linux-musl.rpm">RPM</a> (3.4 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-linux-musl.rpm.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-linux-musl.rpm.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-linux-musl.rpm.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
						
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-linux-musl.tar.xz">XZ</a> (3.2 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-linux-musl.tar.xz.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-linux-musl.tar.xz.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-unknown-linux-musl.tar.xz.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						<td rowspan="2">Windows</td>
						
<td rowspan="1">AArch64</td>
            
						
<td rowspan="1">MSVC</td>
            
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-pc-windows-msvc.zip">Zip</a> (3.5 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-pc-windows-msvc.zip.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-pc-windows-msvc.zip.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-pc-windows-msvc.zip.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
<td rowspan="1">x86-64</td>
            
						
<td rowspan="1">MSVC</td>
            
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-pc-windows-msvc.zip">Zip</a> (3.8 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-pc-windows-msvc.zip.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-pc-windows-msvc.zip.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-pc-windows-msvc.zip.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						<td rowspan="2">macOS</td>
						
<td rowspan="1">AArch64</td>
            
						
<td rowspan="1"></td>
            
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-apple-darwin.tar.xz">XZ</a> (2.2 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-apple-darwin.tar.xz.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-apple-darwin.tar.xz.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-aarch64-apple-darwin.tar.xz.sha512">SHA512</a></small></td>
</tr>
					
<tr>
						
						
<td rowspan="1">x86-64</td>
            
						
<td rowspan="1"></td>
            
<td><a class="download" href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-apple-darwin.tar.xz">XZ</a> (2.6 MB)</td>
						<td><small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-apple-darwin.tar.xz.b3">BLAKE3</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-apple-darwin.tar.xz.sha256">SHA256</a></small> <small><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/watchexec-2.10.0-x86_64-apple-darwin.tar.xz.sha512">SHA512</a></small></td>
</tr>
					</tbody>
</table>


View release [on GitHub](https://github.com/watchexec/watchexec/releases/v2.10.0).

## Checksums

<table class="signatures">
	
<tr>
<th><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/B3SUMS">BLAKE3 checksums</a></th>
		
</tr>
	
<tr>
<th><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/SHA256SUMS">SHA256 checksums</a></th>
		
</tr>
	
<tr>
<th><a href="https://github.com/watchexec/watchexec/releases/download/v2.10.0/SHA512SUMS">SHA512 checksums</a></th>
		
</tr>
	
</table>




>	 version released on 2026-12-28
>	|
>	this page built on 2026-12-28 at 20:38
>	| generator v0.0.2
>	| [json metadata](meta.json)

