# Watchexec 2.9.0

## Release notes

<h2 dir="auto">New</h2>
<ul dir="auto">
<li><code class="notranslate">--initial-events=create</code>: paths which already exist at startup are reported as <code class="notranslate">create</code> events to the first run of the command (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="5832030215" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/1147" data-hovercard-type="pull_request" data-hovercard-url="/watchexec/watchexec/pull/1147/hovercard" href="https://github.com/watchexec/watchexec/pull/1147">#1147</a>, thanks <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/Boulea7/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/Boulea7">@Boulea7</a>)</li>
</ul>
<h2 dir="auto">CLI fixes</h2>
<ul dir="auto">
<li>Events on a watched directory itself no longer bypass <code class="notranslate">--filter</code> and <code class="notranslate">--exts</code> [regression] (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6463434734" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/1182" data-hovercard-type="pull_request" data-hovercard-url="/watchexec/watchexec/pull/1182/hovercard" href="https://github.com/watchexec/watchexec/pull/1182">#1182</a>, thanks <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/akesson/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/akesson">@akesson</a>)</li>
<li>Support allowlist-style <code class="notranslate">.gitignore</code>s (<code class="notranslate">*</code> then <code class="notranslate">!src/</code>), at any level (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6075061396" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/1165" data-hovercard-type="pull_request" data-hovercard-url="/watchexec/watchexec/pull/1165/hovercard" href="https://github.com/watchexec/watchexec/pull/1165">#1165</a>, <a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6487911394" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/1183" data-hovercard-type="pull_request" data-hovercard-url="/watchexec/watchexec/pull/1183/hovercard" href="https://github.com/watchexec/watchexec/pull/1183">#1183</a>, thanks <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/iBreaker/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/iBreaker">@iBreaker</a> and <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/noc7c9/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/noc7c9">@noc7c9</a>)</li>
<li>On macOS, quitting no longer hangs until you press enter when Watchexec is reading the keyboard [regression] (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6738091537" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/1188" data-hovercard-type="pull_request" data-hovercard-url="/watchexec/watchexec/pull/1188/hovercard" href="https://github.com/watchexec/watchexec/pull/1188">#1188</a>, thanks <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/tonycoder-hub/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/tonycoder-hub">@tonycoder-hub</a>)</li>
<li><code class="notranslate">--timeout</code> and passed-on signals no longer hit the next run when a restart is in progress (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="5903366161" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/1154" data-hovercard-type="pull_request" data-hovercard-url="/watchexec/watchexec/pull/1154/hovercard" href="https://github.com/watchexec/watchexec/pull/1154">#1154</a>, thanks <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/fzakaria/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/fzakaria">@fzakaria</a>)</li>
<li>Start even if <code class="notranslate">$HOME</code> doesn't exist, like in Nix builds (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="5903341472" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/1153" data-hovercard-type="pull_request" data-hovercard-url="/watchexec/watchexec/pull/1153/hovercard" href="https://github.com/watchexec/watchexec/pull/1153">#1153</a>, thanks <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/fzakaria/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/fzakaria">@fzakaria</a>)</li>
<li><code class="notranslate">--ignore-file</code> is no longer dropped by <code class="notranslate">--ignore-nothing</code> and <code class="notranslate">--no-discover-ignore</code> (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6771109594" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/1190" data-hovercard-type="pull_request" data-hovercard-url="/watchexec/watchexec/pull/1190/hovercard" href="https://github.com/watchexec/watchexec/pull/1190">#1190</a>, thanks <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/Boulea7/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/Boulea7">@Boulea7</a>)</li>
<li><code class="notranslate">STOP</code> now means <code class="notranslate">SIGSTOP</code> on unix, not <code class="notranslate">SIGKILL</code> (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6787886083" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/1192" data-hovercard-type="pull_request" data-hovercard-url="/watchexec/watchexec/pull/1192/hovercard" href="https://github.com/watchexec/watchexec/pull/1192">#1192</a>, thanks <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/Harp404/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/Harp404">@Harp404</a>)</li>
<li>Trim whitespace in <code class="notranslate">--exts "rs, txt"</code> (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6374359333" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/1180" data-hovercard-type="pull_request" data-hovercard-url="/watchexec/watchexec/pull/1180/hovercard" href="https://github.com/watchexec/watchexec/pull/1180">#1180</a>, thanks <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/HarpeLm/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/HarpeLm">@HarpeLm</a>)</li>
<li>With <code class="notranslate">--poll</code>, writes to a file now count as <code class="notranslate">modify</code> instead of <code class="notranslate">metadata</code> (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6887559619" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/1202" data-hovercard-type="pull_request" data-hovercard-url="/watchexec/watchexec/pull/1202/hovercard" href="https://github.com/watchexec/watchexec/pull/1202">#1202</a>)</li>
</ul>
<p dir="auto">In <code class="notranslate">--filter-prog</code>:</p>
<ul dir="auto">
<li>Watchexec now exits on Ctrl-C and SIGTERM (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6882983898" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/1198" data-hovercard-type="pull_request" data-hovercard-url="/watchexec/watchexec/pull/1198/hovercard" href="https://github.com/watchexec/watchexec/pull/1198">#1198</a>)</li>
<li><code class="notranslate">file_read(n)</code>, <code class="notranslate">log(level)</code>, and updating through <code class="notranslate">printout</code>, <code class="notranslate">printerr</code>, and <code class="notranslate">log</code> now work (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6887560214" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/1203" data-hovercard-type="pull_request" data-hovercard-url="/watchexec/watchexec/pull/1203/hovercard" href="https://github.com/watchexec/watchexec/pull/1203">#1203</a>)</li>
<li>Programs now run on jaq 3, so some of the standard filters are new or behave differently (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6887560214" data-permission-text="Title is private" data-url="https://github.com/watchexec/watchexec/issues/1203" data-hovercard-type="pull_request" data-hovercard-url="/watchexec/watchexec/pull/1203/hovercard" href="https://github.com/watchexec/watchexec/pull/1203">#1203</a>)</li>
</ul>
<p dir="auto">Building the CLI now requires rustc 1.95.</p>
<p dir="auto">There are no binaries for this version, use 2.9.1.</p>

## Packages

<table class="downloads">
<thead>
<tr>
<th>OS</th>
<th>Arch</th>
<th>Variant</th>
<th>Download</th>


</tr>
</thead>
<tbody></tbody>
</table>


View release [on GitHub](https://github.com/watchexec/watchexec/releases/v2.9.0).

## Checksums





>	 version released on 2026-12-09
>	|
>	this page built on 2026-12-28 at 20:25
>	| generator v0.0.2
>	| [json metadata](meta.json)

