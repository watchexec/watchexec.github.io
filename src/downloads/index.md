# Downloads

## Watchexec CLI

Latest release: [2.10.0](./watchexec/2.10.0/index.md) (2026-12-28)

### Release notes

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

**[→ Download this release](./watchexec/2.10.0/index.md)**

[→ Previous releases](./watchexec/index.md)

## Cargo Watch

Latest release: [8.5.3](./cargo-watch/8.5.3/index.md) (2024-10-02)

### Release notes

<p dir="auto">This is the final release of Cargo Watch.</p>
<hr>
<p dir="auto">Cargo Watch is now dormant: it will not receive further updates, but does remain available.</p>
<p dir="auto">I (<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/passcod/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/passcod">@passcod</a>) currently have very little time to dedicate to unpaid OSS. There is a significant amount of work I deem required to get Watchexec (the library) to a good-enough state to bring its improvements to Cargo Watch, and that has been the case for years without a realistic end in sight. I have had dwindling motivation in the face of having spent 10 years on or around this project and its dependencies (it was a long while ago, but once upon a time the Notify library was spun off from Cargo Watch!), when at the very start, this tool was only made to clear a quick hurdle that I'd encountered while trying to code <em>other, probably more interesting, yet now long-forgotten</em> Rust adventures.</p>
<p dir="auto">However, not all is lost, dear users. For almost the entire life of the project, I have had a thought: that someone with more resources, skill, time, and/or the benefit of hindsight would come around and make something <em>better</em>. Granted, I thought this would happen to Notify. But Notify has persisted, has been passed on to live a long life, and instead the contender is <a href="https://dystroy.org/bacon/" rel="nofollow">Bacon</a>.</p>
<p dir="auto">I have had no involvement in Bacon. Yet it is everything I have wanted to achieve in Cargo Watch. Indeed some five years ago I started development on a Cargo Watch replacement I called "Overwatch", which would have a TUI, a tasks file, a rich pager, and more long-desired features. That never eventuated, though a lot of the low-level improvements that I wrote in preparation for Overwatch "made it" into Notify version 5 and the Watchexec library version 2.<br>
Bacon today is what I wanted Overwatch to be.</p>
<p dir="auto">Let's face it: Cargo Watch has gone through too many incremental changes, with too little overarching design. It sports no less than four different syntaxes to run commands. Its lackluster filtering options can be obnoxious to use. Pager support is non-existent, sometimes requiring arcane invocations to get right. It can conflict with Rust Analyzer (which didn't exist 10 years ago!), though that has improved a lot over the years.</p>
<p dir="auto">It's time to let it go.<br>
Use <a href="https://dystroy.org/bacon/" rel="nofollow">Bacon</a>.<br>
Remember Cargo Watch.</p>
<hr>
<p dir="auto"><a href="https://github.com/watchexec/watchexec">Watchexec</a> is also available for a similar experience that will continue to be maintained, albeit slowly.</p>
<p dir="auto">Discuss at <a href="https://www.reddit.com/r/rust/comments/1ftc7cj/cargo_watch_is_on_life_support/" rel="nofollow">https://www.reddit.com/r/rust/comments/1ftc7cj/cargo_watch_is_on_life_support/</a></p>

**[→ Download this release](./cargo-watch/8.5.3/index.md)**

[→ Previous releases](./cargo-watch/index.md)

