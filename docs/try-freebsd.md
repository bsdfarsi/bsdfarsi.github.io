<div class="lang-fa" markdown="1">

# آزمایش آنلاین FreeBSD و خانواده BSD در مرورگر

بدون نیاز به دانلود فایل ISO، ساخت ماشین مجازی یا نصب QEMU/VirtualBox روی سیستم شخصی، می‌توانید سیستم‌عامل **FreeBSD** و نسخه‌های کلاسیک و مدرن خانواده **BSD** را مستقیماً درون مرورگر خود اجرا و آزمایش کنید.

این آزمایشگاه ترکیبی دو مسیر مکمل در اختیار شما می‌گذارد:

1. **اجرای آنی درون مرورگر (Client-Side WebAssembly):** مبتنی بر شبیه‌ساز `v86` که مستقیماً روی مرورگر شما اجرا می‌شود و علاوه بر FreeBSD، امکان تجربه **دوران طلایی تاریخ BSD** (از `386BSD 0.1` و `BSD/OS` تا `NetBSD` و `OpenBSD`) را در چند ثانیه فراهم می‌کند.
2. **ماشین‌های ابری QEMU (نسخه‌های ۶۴بیتی جدید):** برای تست نسخه‌های جدید **FreeBSD 14.x / 15.x** و **DragonFly BSD** با منابع کامل سرور ابری از طریق سرویس‌های معتبر آنلاین.

</div>

<div class="lang-en" markdown="1">

# Try FreeBSD & the BSD Era Online in Your Browser

Test and explore **FreeBSD**—alongside modern and historic **BSD** operating systems—directly inside your web browser with zero ISO downloads, zero local hypervisor setup, and zero installation overhead.

This interactive lab combines two complementary approaches for maximum efficiency:

1. **Instant In-Browser Sandbox (Client-Side WebAssembly):** Powered by `v86`, running directly inside this page to boot **FreeBSD 12.0** instantaneously from a saved memory snapshot—plus key milestones across the **BSD era** (`386BSD 0.1`, `BSD/OS`, `NetBSD 4.0`, and `OpenBSD 6.6`).
2. **Cloud-Hosted 64-bit QEMU Instances:** Direct launchers to trusted cloud virtualization platforms for testing the latest **FreeBSD 14.x / 15.x** releases and **DragonFly BSD** with full server resources.

</div>

<div class="bsd-lab-shell" id="bsdLabShell" data-state="idle">
    <div class="bsd-lab-toolbar">
        <div class="bsd-lab-status">
            <span class="bsd-status-dot" aria-hidden="true"></span>
            <span id="bsdActiveTitle">FreeBSD 12.0 (Instant)</span>
            <span class="bsd-era-badge" id="bsdActiveBadge">
                <span class="lang-fa">آماده اجرا</span>
                <span class="lang-en">Ready</span>
            </span>
        </div>
        <div class="bsd-lab-actions">
            <button type="button" class="bsd-btn bsd-btn-primary" id="bsdBootBtn">
                <span class="lang-fa">▶ اجرای زنده</span>
                <span class="lang-en">▶ Boot Live</span>
            </button>
            <button type="button" class="bsd-btn" id="bsdResetBtn" disabled>
                <span class="lang-fa">↻ راه‌اندازی مجدد</span>
                <span class="lang-en">↻ Reload</span>
            </button>
            <button type="button" class="bsd-btn" id="bsdStopBtn" disabled>
                <span class="lang-fa">■ توقف</span>
                <span class="lang-en">■ Stop</span>
            </button>
            <button type="button" class="bsd-btn" id="bsdFullscreenBtn">
                <span class="lang-fa">⛶ تمام‌صفحه</span>
                <span class="lang-en">⛶ Fullscreen</span>
            </button>
            <a class="bsd-btn" id="bsdExternalLink" href="https://copy.sh/v86/?profile=freebsd" target="_blank" rel="noopener noreferrer">
                <span class="lang-fa">↗ تب جدید</span>
                <span class="lang-en">↗ New Tab</span>
            </a>
        </div>
    </div>
    <div class="bsd-profile-strip" id="bsdProfileStrip" role="tablist" aria-label="BSD Profiles">
        <button type="button" class="bsd-profile-btn active" data-profile="freebsd" role="tab" aria-selected="true">
            <span class="bsd-profile-title">FreeBSD 12.0 <span class="bsd-profile-tag">Snapshot</span></span>
            <span class="bsd-profile-meta">
                <span class="lang-fa">بوت فوری • CLI • ۱۶+ مگابایت</span>
                <span class="lang-en">Instant boot • CLI • 16+ MB</span>
            </span>
        </button>
        <button type="button" class="bsd-profile-btn" data-profile="freebsd-boot" role="tab" aria-selected="false">
            <span class="bsd-profile-title">FreeBSD 12.0 <span class="bsd-profile-tag">Cold Boot</span></span>
            <span class="bsd-profile-meta">
                <span class="lang-fa">بوت کامل از کرنل و لودر</span>
                <span class="lang-en">Full loader &amp; kernel boot</span>
            </span>
        </button>
        <button type="button" class="bsd-profile-btn" data-profile="openbsd" role="tab" aria-selected="false">
            <span class="bsd-profile-title">OpenBSD 6.6 <span class="bsd-profile-tag">Security</span></span>
            <span class="bsd-profile-meta">
                <span class="lang-fa">محیط CLI • ۱۱+ مگابایت</span>
                <span class="lang-en">CLI shell • 11+ MB</span>
            </span>
        </button>
        <button type="button" class="bsd-profile-btn" data-profile="netbsd" role="tab" aria-selected="false">
            <span class="bsd-profile-title">NetBSD 4.0 <span class="bsd-profile-tag">Xorg GUI</span></span>
            <span class="bsd-profile-meta">
                <span class="lang-fa">محیط گرافیکی X11 • ۲۳+ مگابایت</span>
                <span class="lang-en">Xorg desktop • 23+ MB</span>
            </span>
        </button>
        <button type="button" class="bsd-profile-btn" data-profile="386bsd" role="tab" aria-selected="false">
            <span class="bsd-profile-title">386BSD 0.1 <span class="bsd-profile-tag">1992 Era</span></span>
            <span class="bsd-profile-meta">
                <span class="lang-fa">آغاز عصر BSD آزاد • ۵ مگابایت</span>
                <span class="lang-en">Early free i386 BSD • 5+ MB</span>
            </span>
        </button>
        <button type="button" class="bsd-profile-btn" data-profile="bsdos" role="tab" aria-selected="false">
            <span class="bsd-profile-title">BSD/OS <span class="bsd-profile-tag">1993 Era</span></span>
            <span class="bsd-profile-meta">
                <span class="lang-fa">یونیکس برکلی با gcc • ۱۰+ مگابایت</span>
                <span class="lang-en">Historic BSD + gcc • 10+ MB</span>
            </span>
        </button>
    </div>
    <div class="bsd-viewport" id="bsdViewport">
        <div class="bsd-standby" id="bsdStandby">
            <div class="bsd-standby-icon">BSD</div>
            <h3 id="bsdStandbyHeading">FreeBSD 12.0 (Instant Snapshot)</h3>
            <p id="bsdStandbyDesc">
                <span class="lang-fa">پروفایل انتخاب‌شده مستقیماً با WebAssembly در مرورگر شما بوت می‌شود (بدون نیاز به دانلود ISO کامل). برای شروع، دکمه زیر را بزنید.</span>
                <span class="lang-en">The selected profile boots directly in your browser via WebAssembly using chunked streaming (no full ISO download). Click below to launch.</span>
            </p>
            <div class="bsd-standby-specs" id="bsdStandbySpecs">
                <span class="bsd-spec-pill">x86 WebAssembly (v86)</span>
                <span class="bsd-spec-pill">
                    <span class="lang-fa">استریم هوشمند دیسک</span>
                    <span class="lang-en">Chunked Disk Streaming</span>
                </span>
                <span class="bsd-spec-pill">
                    <span class="lang-fa">بدون نصب و ایزوله</span>
                    <span class="lang-en">Zero-Install Sandbox</span>
                </span>
            </div>
            <button type="button" class="bsd-btn bsd-btn-primary bsd-standby-cta" id="bsdStandbyStartBtn">
                <span class="lang-fa">▶ اجرای FreeBSD در مرورگر</span>
                <span class="lang-en">▶ Launch FreeBSD in Browser</span>
            </button>
        </div>
    </div>
    <div class="bsd-lab-note">
        <span>
            <span class="lang-fa">نکته: پس از بارگذاری محیط، برای فعال شدن کیبورد یک بار روی صفحه کنسول کلیک کنید. قدرت‌گرفته از موتور متن‌باز <strong>v86 (copy.sh)</strong>.</span>
            <span class="lang-en">Tip: Click inside the console screen after boot to capture keyboard input. Powered by the open-source <strong>v86 (copy.sh)</strong> WebAssembly emulator.</span>
        </span>
        <span id="bsdProfileHint">
            <span class="lang-fa">پروفایل فعال: <code>?profile=freebsd</code></span>
            <span class="lang-en">Active profile: <code>?profile=freebsd</code></span>
        </span>
    </div>
</div>

<div class="lang-fa" markdown="1">

> ### پلتفرم‌های ابری برای تست نسخه‌های جدید ۶۴بیتی (FreeBSD 14.x / 15.x و DragonFly BSD)

اگر به **آخرین نسخه‌های ۶۴بیتی FreeBSD** (مثل FreeBSD 14 و 15)، رم بالاتر، شبکه کامل یا تست محیط نصاب `bsdinstall` و فایل‌سیستم ZFS نیاز دارید، ماشین‌های ابری QEMU زیر بدون نیاز به نصب روی سیستم شما مستقیماً در مرورگر اجرا می‌شوند:

<div class="bsd-cloud-grid">
<div class="bsd-cloud-card">
<div class="bsd-cloud-header">
<span class="bsd-cloud-title">DistroSea — FreeBSD</span>
<span class="bsd-cloud-badge">FreeBSD 12.4 – 15.1</span>
</div>
<p class="bsd-cloud-desc">اجرای مستقیم ایمیج‌های رسمی DVD1 فری‌بی‌اس‌دی روی سرورهای ابری QEMU و نمایش زنده در مرورگر. مناسب برای تست نسخه‌های روز و بررسی نصاب bsdinstall و ZFS.</p>
<a class="bsd-btn bsd-btn-primary" href="https://distrosea.com/select/freebsd/" target="_blank" rel="noopener noreferrer">اجرای FreeBSD در DistroSea ↗</a>
</div>
<div class="bsd-cloud-card">
<div class="bsd-cloud-header">
<span class="bsd-cloud-title">DistroSea — DragonFly BSD</span>
<span class="bsd-cloud-badge">QEMU Cloud</span>
</div>
<p class="bsd-cloud-desc">آزمایش آنلاین سیستم‌عامل DragonFly BSD بدون دانلود ISO. مکملی عالی برای مطالعه مقاله معرفی DragonFly و فایل‌سیستم HAMMER2 در همین سایت.</p>
<a class="bsd-btn" href="https://distrosea.com/select/dragonflybsd/" target="_blank" rel="noopener noreferrer">اجرای DragonFly در DistroSea ↗</a>
</div>
<div class="bsd-cloud-card">
<div class="bsd-cloud-header">
<span class="bsd-cloud-title">Instant Workstation</span>
<span class="bsd-cloud-badge">VNC &amp; SSH</span>
</div>
<p class="bsd-cloud-desc">ایستگاه کاری آنلاین با پشتیبانی از FreeBSD، OpenBSD، NetBSD، DragonFly BSD، GhostBSD و HardenedBSD از طریق مرورگر (VNC گرافیکی یا ترمینال SSH).</p>
<a class="bsd-btn" href="https://instantworkstation.com/app/" target="_blank" rel="noopener noreferrer">ورود به Instant Workstation ↗</a>
</div>
<div class="bsd-cloud-card">
<div class="bsd-cloud-header">
<span class="bsd-cloud-title">SDF Public Access UNIX</span>
<span class="bsd-cloud-badge">NetBSD Shell</span>
</div>
<p class="bsd-cloud-desc">یکی از قدیمی‌ترین سیستم‌های یونیکس عمومی جهان (تأسیس ۱۹۸۷) بر پایه NetBSD؛ مناسب برای تجربه شل واقعی، ابزارهای کلاسیک یونیکس و کامپایلرها.</p>
<a class="bsd-btn" href="https://sdf.org/" target="_blank" rel="noopener noreferrer">مشاهده SDF.org ↗</a>
</div>
</div>

> ### مقایسه سریع: کدام روش تست آنلاین برای شما بهتر است؟

| معیار | شبیه‌ساز مرورگری داخلی (v86) | ماشین ابری DistroSea / Instant Workstation | شل عمومی SDF |
| --- | --- | --- | --- |
| **سرعت شروع** | بسیار سریع (چند ثانیه با Snapshot) | نیازمند صف و بوت QEMU ابری | فوری پس از ساخت اکانت |
| **معماری و نسخه** | ۳۲بیتی (FreeBSD 12.0 و نسخه‌های تاریخی BSD) | ۶۴بیتی جدید (تا FreeBSD 15.x) | NetBSD چندکاربره واقعی |
| **محل اجرا** | ۱۰۰٪ سمت کاربر (WebAssembly) | سرور ابری راه‌دور | سرور یونیکس راه‌دور |
| **کاربرد پیشنهادی** | تست سریع شل، یادگیری دستورات BSD و مرور تاریخ BSD | تست ZFS، نصاب bsdinstall و نسخه‌های مدرن | تمرین کار روزمره در محیط کلاسیک UNIX/BSD |

> ### دستورات پیشنهادی برای شروع تست در FreeBSD

پس از بوت شدن کنسول FreeBSD، می‌توانید با دستورات زیر ساختار سیستم، کرنل و ابزارهای بومی را بررسی کنید:

<div class="bsd-cheatsheet-grid">
<div class="bsd-cmd-card">
<div class="bsd-cmd-top">
<code class="bsd-cmd-code">uname -a</code>
<button type="button" class="bsd-copy-btn" data-copy="uname -a">کپی</button>
</div>
<div class="bsd-cmd-desc">نمایش نسخه کرنل، معماری پردازنده و نام میزبان در BSD</div>
</div>
<div class="bsd-cmd-card">
<div class="bsd-cmd-top">
<code class="bsd-cmd-code">freebsd-version -ku</code>
<button type="button" class="bsd-copy-btn" data-copy="freebsd-version -ku">کپی</button>
</div>
<div class="bsd-cmd-desc">مشاهده دقیق نسخه کرنل (Kernel) و فضای کاربری (Userland)</div>
</div>
<div class="bsd-cmd-card">
<div class="bsd-cmd-top">
<code class="bsd-cmd-code">dmesg | head -n 25</code>
<button type="button" class="bsd-copy-btn" data-copy="dmesg | head -n 25">کپی</button>
</div>
<div class="bsd-cmd-desc">بررسی گزارش شناسایی سخت‌افزار و بوت کرنل</div>
</div>
<div class="bsd-cmd-card">
<div class="bsd-cmd-top">
<code class="bsd-cmd-code">man hier</code>
<button type="button" class="bsd-copy-btn" data-copy="man hier">کپی</button>
</div>
<div class="bsd-cmd-desc">مطالعه مستند بومی ساختار دایرکتوری‌های سیستم‌عامل BSD</div>
</div>
<div class="bsd-cmd-card">
<div class="bsd-cmd-top">
<code class="bsd-cmd-code">sysctl hw.model hw.ncpu hw.physmem</code>
<button type="button" class="bsd-copy-btn" data-copy="sysctl hw.model hw.ncpu hw.physmem">کپی</button>
</div>
<div class="bsd-cmd-desc">مشاهده مشخصات سخت‌افزاری ماشین مجازی از طریق sysctl</div>
</div>
<div class="bsd-cmd-card">
<div class="bsd-cmd-top">
<code class="bsd-cmd-code">ifconfig -a</code>
<button type="button" class="bsd-copy-btn" data-copy="ifconfig -a">کپی</button>
</div>
<div class="bsd-cmd-desc">مشاهده اینترفیس‌های شبکه و وضعیت آدرس‌دهی</div>
</div>
</div>

> ### راهنمای پروفایل‌های دوران BSD در آزمایشگاه مرورگر

* **FreeBSD 12.0 (Instant Snapshot):** بهترین انتخاب برای تست فوری شل `sh`/`csh`، ساختار فایل‌سیستم، ابزارهای `sysctl`، `ifconfig` و آزمایش دستورات پایه بدون معطلی.
* **FreeBSD 12.0 (Cold Boot):** مناسب زمانی که می‌خواهید منوی بوت معروف FreeBSD (Beastie Loader) و خروجی کامل بوت کرنل را از ثانیه صفر ببینید.
* **OpenBSD 6.6:** مناسب برای آشنایی با طراحی امنیتی‌محور پروژه OpenBSD، شل `ksh` و ابزارهای بومی آن.
* **NetBSD 4.0 (Xorg):** نمایش عملی شعار *"Of course it runs NetBSD"* به همراه محیط گرافیکی X11 مستقیم در مرورگر.
* **386BSD 0.1 (1992) و BSD/OS (1993):** سفر به ریشه‌های تاریخی خانواده BSD؛ `386BSD` نقطه عطفی است که بعدها پروژه‌های FreeBSD و NetBSD از دل آن متولد شدند.

</div>

<div class="lang-en" markdown="1">

> ### Cloud QEMU Platforms for Modern 64-bit FreeBSD (14.x / 15.x) & DragonFly BSD

When you need **the latest 64-bit FreeBSD releases** (14.x / 15.x), higher memory, ZFS testing, or the `bsdinstall` workflow, these cloud-hosted QEMU platforms run full virtual machines on remote servers and stream directly to your browser:

<div class="bsd-cloud-grid">
<div class="bsd-cloud-card">
<div class="bsd-cloud-header">
<span class="bsd-cloud-title">DistroSea — FreeBSD</span>
<span class="bsd-cloud-badge">FreeBSD 12.4 – 15.1</span>
</div>
<p class="bsd-cloud-desc">Boots official FreeBSD DVD1 installation media inside cloud-hosted QEMU sessions. Ideal for testing recent releases, ZFS pools, and the interactive installer.</p>
<a class="bsd-btn bsd-btn-primary" href="https://distrosea.com/select/freebsd/" target="_blank" rel="noopener noreferrer">Launch FreeBSD on DistroSea ↗</a>
</div>
<div class="bsd-cloud-card">
<div class="bsd-cloud-header">
<span class="bsd-cloud-title">DistroSea — DragonFly BSD</span>
<span class="bsd-cloud-badge">QEMU Cloud</span>
</div>
<p class="bsd-cloud-desc">Test DragonFly BSD online without downloading an ISO—a great hands-on companion to our DragonFly BSD &amp; HAMMER2 technical deep dive.</p>
<a class="bsd-btn" href="https://distrosea.com/select/dragonflybsd/" target="_blank" rel="noopener noreferrer">Launch DragonFly on DistroSea ↗</a>
</div>
<div class="bsd-cloud-card">
<div class="bsd-cloud-header">
<span class="bsd-cloud-title">Instant Workstation</span>
<span class="bsd-cloud-badge">VNC &amp; SSH</span>
</div>
<p class="bsd-cloud-desc">On-demand browser workstations supporting FreeBSD, OpenBSD, NetBSD, DragonFly BSD, GhostBSD, and HardenedBSD via VNC desktop or SSH terminal views.</p>
<a class="bsd-btn" href="https://instantworkstation.com/app/" target="_blank" rel="noopener noreferrer">Open Instant Workstation ↗</a>
</div>
<div class="bsd-cloud-card">
<div class="bsd-cloud-header">
<span class="bsd-cloud-title">SDF Public Access UNIX</span>
<span class="bsd-cloud-badge">NetBSD Shell</span>
</div>
<p class="bsd-cloud-desc">Historic public-access UNIX system (est. 1987) powered by NetBSD. Ideal for practicing real multi-user UNIX shells, compilers, and classic BSD tooling.</p>
<a class="bsd-btn" href="https://sdf.org/" target="_blank" rel="noopener noreferrer">Visit SDF.org ↗</a>
</div>
</div>

> ### Quick Comparison: Choosing the Right Online BSD Environment

| Criteria | Embedded Browser Sandbox (`v86`) | Cloud QEMU (`DistroSea` / `Instant Workstation`) | Public UNIX Shell (`SDF`) |
| --- | --- | --- | --- |
| **Startup Speed** | Near-instant (via state snapshot) | Queue + cloud VM boot time | Instant once registered |
| **Architecture & Era** | 32-bit x86 (FreeBSD 12.0 &amp; historic BSDs) | Modern 64-bit (up to FreeBSD 15.x) | Live multi-user NetBSD |
| **Execution** | 100% client-side (WebAssembly) | Remote cloud hypervisor | Remote UNIX host |
| **Best For** | Fast CLI practice, `man` pages, BSD history exploration | Testing ZFS, `bsdinstall`, latest releases | Real persistent shell &amp; UNIX workflow |

> ### First Commands to Try Inside FreeBSD

Once the FreeBSD console is up, explore the kernel, userland separation, hardware tree, and BSD manual pages with these commands:

<div class="bsd-cheatsheet-grid">
<div class="bsd-cmd-card">
<div class="bsd-cmd-top">
<code class="bsd-cmd-code">uname -a</code>
<button type="button" class="bsd-copy-btn" data-copy="uname -a">Copy</button>
</div>
<div class="bsd-cmd-desc">Inspect BSD kernel version, architecture, and system identity</div>
</div>
<div class="bsd-cmd-card">
<div class="bsd-cmd-top">
<code class="bsd-cmd-code">freebsd-version -ku</code>
<button type="button" class="bsd-copy-btn" data-copy="freebsd-version -ku">Copy</button>
</div>
<div class="bsd-cmd-desc">Check installed kernel and userland versions separately</div>
</div>
<div class="bsd-cmd-card">
<div class="bsd-cmd-top">
<code class="bsd-cmd-code">dmesg | head -n 25</code>
<button type="button" class="bsd-copy-btn" data-copy="dmesg | head -n 25">Copy</button>
</div>
<div class="bsd-cmd-desc">Inspect kernel boot diagnostics and detected devices</div>
</div>
<div class="bsd-cmd-card">
<div class="bsd-cmd-top">
<code class="bsd-cmd-code">man hier</code>
<button type="button" class="bsd-copy-btn" data-copy="man hier">Copy</button>
</div>
<div class="bsd-cmd-desc">Read the native BSD filesystem hierarchy manual page</div>
</div>
<div class="bsd-cmd-card">
<div class="bsd-cmd-top">
<code class="bsd-cmd-code">sysctl hw.model hw.ncpu hw.physmem</code>
<button type="button" class="bsd-copy-btn" data-copy="sysctl hw.model hw.ncpu hw.physmem">Copy</button>
</div>
<div class="bsd-cmd-desc">Query virtual CPU and memory parameters via sysctl</div>
</div>
<div class="bsd-cmd-card">
<div class="bsd-cmd-top">
<code class="bsd-cmd-code">ifconfig -a</code>
<button type="button" class="bsd-copy-btn" data-copy="ifconfig -a">Copy</button>
</div>
<div class="bsd-cmd-desc">List network interfaces and link status</div>
</div>
</div>

> ### Guide to the BSD Era Profiles in the Browser Lab

* **FreeBSD 12.0 (Instant Snapshot):** Best for immediate shell experimentation (`sh`/`csh`), `sysctl`, `man` pages, and core base utilities without waiting for boot.
* **FreeBSD 12.0 (Cold Boot):** Watch the iconic FreeBSD Beastie loader menu and complete kernel initialization from scratch.
* **OpenBSD 6.6:** Explore OpenBSD's minimalist, security-first design and default `ksh` environment.
* **NetBSD 4.0 (Xorg):** Experience NetBSD with a full X11 graphical desktop running inside WebAssembly.
* **386BSD 0.1 (1992) & BSD/OS (1993):** Step back into the foundational BSD era—`386BSD` is the historic release from which both FreeBSD and NetBSD originally branched.

</div>

<script>
(function() {
    const PROFILES = {
        freebsd: {
            title: 'FreeBSD 12.0 (Instant)',
            heading: 'FreeBSD 12.0 (Instant Snapshot)',
            descFa: 'بوت فوری سیستم‌عامل FreeBSD 12.0 از اسنپ‌شات فشرده در مرورگر؛ مناسب برای تست سریع شل، ابزارهای پایه و دستورات سیستمی.',
            descEn: 'Instant-boot FreeBSD 12.0 from a compressed state snapshot directly in WebAssembly—ideal for quick CLI and base-system testing.',
            specs: ['FreeBSD 12.0', '32-bit x86', 'Instant Snapshot', 'CLI Shell']
        },
        'freebsd-boot': {
            title: 'FreeBSD 12.0 (Cold Boot)',
            heading: 'FreeBSD 12.0 (Full Kernel Boot)',
            descFa: 'راه‌اندازی کامل FreeBSD از مرحله بوت‌لودر Beastie و نمایش لاگ‌های کرنل تا ورود به محیط شل.',
            descEn: 'Cold boots FreeBSD from the Beastie bootloader through full kernel initialization into the console.',
            specs: ['FreeBSD 12.0', '32-bit x86', 'Full Bootloader', 'dmesg Logs']
        },
        openbsd: {
            title: 'OpenBSD 6.6',
            heading: 'OpenBSD 6.6 (Security-Focused BSD)',
            descFa: 'تجربه سیستم‌عامل امنیتی‌محور OpenBSD در مرورگر با شل پیش‌فرض ksh و ابزارهای کلاسیک برکلی.',
            descEn: 'Run security-focused OpenBSD 6.6 inside your browser with its default ksh shell and clean base system.',
            specs: ['OpenBSD 6.6', '32-bit x86', '11+ MB Stream', 'CLI Shell']
        },
        netbsd: {
            title: 'NetBSD 4.0 (Xorg)',
            heading: 'NetBSD 4.0 with Xorg Desktop',
            descFa: 'اجرای NetBSD همراه با محیط گرافیکی X11/Xorg درون مرورگر؛ مناسب برای مشاهده فضای دسکتاپ کلاسیک BSD.',
            descEn: 'Run NetBSD 4.0 with a live Xorg graphical environment directly inside your browser.',
            specs: ['NetBSD 4.0', '32-bit x86', 'Xorg GUI', '23+ MB Stream']
        },
        '386bsd': {
            title: '386BSD 0.1 (1992)',
            heading: '386BSD 0.1 — The 1992 BSD Era Milestone',
            descFa: 'نسخه تاریخی 386BSD محصول سال ۱۹۹۲؛ ریشه مستقیمی که پروژه‌های FreeBSD و NetBSD از آن متولد شدند.',
            descEn: 'Historic 1992 release of 386BSD 0.1—the pivotal i386 BSD distribution that gave rise to FreeBSD and NetBSD.',
            specs: ['386BSD 0.1', '1992 Historic', '5+ MB Stream', 'i386']
        },
        bsdos: {
            title: 'BSD/OS (1993)',
            heading: 'BSD/OS — 1993 Commercial Berkeley UNIX',
            descFa: 'سیستم‌عامل تاریخی BSD/OS محصول ۱۹۹۳ شامل کامپایلر gcc و perl5 برای لمس فضای کلاسیک یونیکس دهه ۹۰.',
            descEn: 'Historic 1993 Berkeley Software Design UNIX environment featuring gcc and perl5.',
            specs: ['BSD/OS 1993', 'Historic Era', 'gcc + perl5', '10+ MB Stream']
        }
    };

    const shell = document.getElementById('bsdLabShell');
    const viewport = document.getElementById('bsdViewport');
    const standby = document.getElementById('bsdStandby');
    const activeTitle = document.getElementById('bsdActiveTitle');
    const activeBadge = document.getElementById('bsdActiveBadge');
    const standbyHeading = document.getElementById('bsdStandbyHeading');
    const standbyDesc = document.getElementById('bsdStandbyDesc');
    const standbySpecs = document.getElementById('bsdStandbySpecs');
    const profileHint = document.getElementById('bsdProfileHint');
    const bootBtn = document.getElementById('bsdBootBtn');
    const standbyStartBtn = document.getElementById('bsdStandbyStartBtn');
    const resetBtn = document.getElementById('bsdResetBtn');
    const stopBtn = document.getElementById('bsdStopBtn');
    const fullscreenBtn = document.getElementById('bsdFullscreenBtn');
    const externalLink = document.getElementById('bsdExternalLink');
    const profileButtons = document.querySelectorAll('#bsdProfileStrip .bsd-profile-btn');

    if (!shell || !viewport) return;

    let currentProfile = 'freebsd';
    let activeIframe = null;

    function profileUrl(id) {
        return 'https://copy.sh/v86/?profile=' + encodeURIComponent(id);
    }

    function setBadge(isRunning) {
        shell.setAttribute('data-state', isRunning ? 'running' : 'idle');
        activeBadge.innerHTML = isRunning
            ? '<span class="lang-fa">در حال اجرا</span><span class="lang-en">Running</span>'
            : '<span class="lang-fa">آماده اجرا</span><span class="lang-en">Ready</span>';
        resetBtn.disabled = !isRunning;
        stopBtn.disabled = !isRunning;
    }

    function renderSelectedMeta() {
        const meta = PROFILES[currentProfile] || PROFILES.freebsd;
        const url = profileUrl(currentProfile);

        activeTitle.textContent = meta.title;
        standbyHeading.textContent = meta.heading;
        standbyDesc.innerHTML =
            '<span class="lang-fa">' + meta.descFa + '</span>' +
            '<span class="lang-en">' + meta.descEn + '</span>';

        standbySpecs.innerHTML = meta.specs
            .map(spec => '<span class="bsd-spec-pill">' + spec + '</span>')
            .join('');

        profileHint.innerHTML =
            '<span class="lang-fa">پروفایل فعال: <code>?profile=' + currentProfile + '</code></span>' +
            '<span class="lang-en">Active profile: <code>?profile=' + currentProfile + '</code></span>';

        externalLink.href = url;
        standbyStartBtn.innerHTML =
            '<span class="lang-fa">▶ اجرای ' + meta.title + ' در مرورگر</span>' +
            '<span class="lang-en">▶ Launch ' + meta.title + ' in Browser</span>';

        profileButtons.forEach(btn => {
            const selected = btn.dataset.profile === currentProfile;
            btn.classList.toggle('active', selected);
            btn.setAttribute('aria-selected', String(selected));
        });
    }

    function bootSandbox() {
        const url = profileUrl(currentProfile);
        if (activeIframe) {
            activeIframe.remove();
            activeIframe = null;
        }
        standby.style.display = 'none';

        const iframe = document.createElement('iframe');
        iframe.className = 'bsd-iframe';
        iframe.src = url;
        iframe.title = (PROFILES[currentProfile] || PROFILES.freebsd).title + ' Browser Sandbox';
        iframe.setAttribute('allow', 'fullscreen');
        iframe.loading = 'eager';

        viewport.appendChild(iframe);
        activeIframe = iframe;
        setBadge(true);
    }

    function stopSandbox() {
        if (activeIframe) {
            activeIframe.src = 'about:blank';
            activeIframe.remove();
            activeIframe = null;
        }
        standby.style.display = 'flex';
        setBadge(false);
    }

    profileButtons.forEach(btn => {
        btn.addEventListener('click', () => {
            const next = btn.dataset.profile;
            if (!next || !PROFILES[next]) return;
            currentProfile = next;
            renderSelectedMeta();
            if (activeIframe) {
                bootSandbox();
            }
        });
    });

    bootBtn.addEventListener('click', bootSandbox);
    standbyStartBtn.addEventListener('click', bootSandbox);
    resetBtn.addEventListener('click', bootSandbox);
    stopBtn.addEventListener('click', stopSandbox);

    fullscreenBtn.addEventListener('click', () => {
        if (document.fullscreenElement) {
            document.exitFullscreen();
        } else if (shell.requestFullscreen) {
            shell.requestFullscreen();
        }
    });

    document.addEventListener('click', event => {
        const copyBtn = event.target.closest('.bsd-copy-btn');
        if (!copyBtn) return;
        const text = copyBtn.getAttribute('data-copy');
        if (!text || !navigator.clipboard) return;
        navigator.clipboard.writeText(text).then(() => {
            if (!copyBtn.dataset.originalLabel) {
                copyBtn.dataset.originalLabel = copyBtn.textContent;
            }
            const isEn = document.documentElement.getAttribute('lang') === 'en';
            copyBtn.textContent = isEn ? 'Copied!' : 'کپی شد!';
            clearTimeout(Number(copyBtn.dataset.resetTimer || 0));
            copyBtn.dataset.resetTimer = String(setTimeout(() => {
                copyBtn.textContent = copyBtn.dataset.originalLabel;
            }, 1400));
        }).catch(() => {});
    });

    renderSelectedMeta();
    setBadge(false);
})();
</script>
