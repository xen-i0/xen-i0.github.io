# Portfolio Content Inventory

Source repository: `/home/darth/jinxed/portfolio/xen-i0.github.io`
Remote: `https://github.com/xen-i0/xen-i0.github.io`
Inventory date: 2026-12-29

This file records the content that existed before the UI rewrite. Every text block used in the rewritten pages comes from the files listed here. No projects, CVEs, roles, dates, certifications, skills or metrics were added.

## Stack and deploy

- Stack: plain static HTML, CSS and JavaScript. No generator, no Jekyll, no npm, no bundler.
- GitHub Pages flow: serve the repository root from branch `master` as-is. No build command. No GitHub Actions workflow present.
- Local preview: `python3 -m http.server 8080 --directory /home/darth/jinxed/portfolio/xen-i0.github.io`.
- No `CNAME`, `robots.txt`, `sitemap.xml`, `README.md` or `404.html` existed before the rewrite. `404.html` is added by the rewrite.
- Added `.nojekyll` so GitHub Pages serves the files directly without Jekyll processing.
- All asset, stylesheet, script and page references are relative paths. Pages work through `python3 -m http.server`, through GitHub Pages, and when opened directly as `file://` HTML in a browser. Content is visible without JavaScript; the typewriter, reveal, palette and drawer are progressive enhancements.

## Existing URL paths (must keep returning 200)

Page files:

- `/` and `/index.html`
- `/blog.html` (linked as `/blog`)
- `/contact.html` (linked as `/contact`)
- `/blogs/mastering_reflective_memory_injection.html` (linked as `/blogs/mastering_reflective_memory_injection`)
- `/blogs/post-bypass-disabled-function.html` (linked as `/blogs/post-bypass-disabled-function`)
- `/blogs/post-disassemble.html` (linked as `/blogs/post-disassemble`)
- `/blogs/post-flag.html` (linked as `/blogs/post-flag`)
- `/blogs/post-unpackme.html` (linked as `/blogs/post-unpackme`)

The extensionless links worked on GitHub Pages but not on `python3 -m http.server`. The rewrite keeps every page at the same filename and adds small meta-refresh index pages at `/blog/`, `/contact/` and `/blogs/<post>/` so the extensionless paths also resolve locally. No content page was moved.

## Removed files

- `css/style.css`: replaced by `assets/css/tokens.css` and `assets/css/site.css`.
- `js/main.js`: Formspree submit handler moved into `assets/js/site.js`.
- `js/player.js`: unused. No HTML file in the repository referenced it.

All image files, `assets/favicon.jpg`, `assets/images/profile.jpg` and `assets/videos/videos.txt` are kept at their original paths.

## Existing assets

- `assets/favicon.jpg`
- `assets/images/profile.jpg` (640x640)
- `assets/images/auto_sample_submission.png`
- `assets/images/dis.png`
- `assets/images/diss1.png` to `assets/images/diss9.png`
- `assets/images/exp_app.png`, `exp_frm.png`, `exprv.png`, `exp_se.png`, `exptr.png`, `exp_x.png`
- `assets/images/first_flagged.png`, `flag1.png` to `flag4.png`, `hex_encoding.png`
- `assets/images/injection_part.png`, `no_threats_found.png`, `original_flagged.png`
- `assets/images/phpinfo.png`, `run_check.png`, `string_concat.png`, `string_reverse.png`
- `assets/images/upx1.png` to `upx5.png`
- Root duplicates: `auto_sample_submission.png`, `first_flagged.png`, `hex_encoding.png`, `injection_part.png`, `no_threats_found.png`, `original_flagged.png`, `run_check.png`, `string_concat.png`, `string_reverse.png`
- Unused by current HTML: `assets/images/exp_frm.png`, `exp_se.png`, `exp_x.png`

New assets added by the rewrite:

- `assets/fonts/Inter-Regular.ttf`, `Inter-Bold.ttf`, `JetBrainsMono-Regular.ttf`, `JetBrainsMono-SemiBold.ttf` copied from `/home/darth/jinxed/xenC2/client/resources/fonts/`.
- `assets/img/backdrop.jpg` re-encoded from `/home/darth/jinxed/xenC2/client/src/images/desktop_2560x1440.jpg`.
- `assets/img/mark.jpg` square crop from `/home/darth/jinxed/xenC2/client/src/images/standard_1600x1200.jpg`.

## Content by source file

### index.html

Header / nav:

- Logo text: `XENON`
- Links: `Home` (`/`), `Blog` (`/blog`), `Contact` (`/contact`)

Hero:

- Tagline: `xenon | Application Security Researcher`
- Image: `assets/images/profile.jpg`, alt `Profile`

Terminal block:

- Title: `xen@localhost: ~`
- `$ whoami` -> `Red Teamer, Web application security researcher`
- `$ ls` -> `total 16`, `drwxrwxr-x 4 xen xen 4096 Mar 13 08:43 .`, `drwxrwxr-x 3 xen xen 4096 Mar 13 08:42 ..`, `drwxrwxr-x 2 xen xen 4096 Mar 13 08:43 blog`, `drwxrwxr-x 1 xen xen 4096 Mar 13 08:43 contact` (original shows both directories), `$ _`

Project spotlight:

- Section label: `Project`
- Project name: `Jinxed Agent`
- Description: `Jinxed is a native Linux agent for AdaptixC2, packaged as a teamserver extender. It implements the Adaptix beacon wire protocol on Linux instead of emulating Windows behavior. Sessions, tasking, file and process browsers, downloads, jobs, tunnels and the remote terminal all work through the stock teamserver and client.`
- Link: `View Project` -> `https://github.com/xen-i0/jinxed-agent`

Featured blogs:

- Heading: `Featured Blogs`
- Card: `Mastering Reflective Memory Injection + Evade AMSI`, image `assets/images/injection_part.png`, description `This research explains Reflective Memory Injection and how to evade AMSI detection for a module written in C++ and then later staged using powershell.`, link `/blogs/mastering_reflective_memory_injection`, label `Read Full Analysis`

Quick Contact:

- Heading: `Quick Contact`
- Form: `action="https://formspree.io/f/xgooyloz" method="POST"`, fields `name` (placeholder `Name`), `email` (placeholder `Email`), `message` (placeholder `Message`), submit button `Execute`, status element `home-status`
- Status strings in `js/main.js`: `[...] SENDING SIGNAL...`, `[SUCCESS] Message Sent.`, `[ERROR] Message Failed.`, `[ERROR] Network Error.`

Footer:

- `© 2026. Security Research Archive.`

### blog.html

Header / nav: same logo and links, Blog active.

Page header:

- Heading: `Blogs / Writeups`
- Subtitle: `A collection of my doings and projects.`

Post cards (order as in source):

1. `UnpackMe - PicoCTF` | image `assets/images/upx3.png` alt `PicoCTF UnpackMe` | `Deconstructing UPX-packed binaries and navigating stripped symbols to recover the flag logic.` | `/blogs/post-unpackme`
2. `Pwnable.tw: Flag` | image `assets/images/flag1.png` alt `Pwnable.tw Flag` | `Detailed analysis of statically linked binaries and identifying hidden internal functions.` | `/blogs/post-flag`
3. `Stripped Binary Analysis` | image `assets/images/diss9.png` alt `Stripped Binary Analysis` | `Strategies for disassembling and debugging binaries when metadata and function names are removed.` | `/blogs/post-disassemble`
4. `Bypass PHP Disabled Function` | image `assets/images/exprv.png` alt `Bypass PHP Disabled Function` | `Bypass one of the most common PHP security measures: the disable_functions which is used by most php application/web servers` | `/blogs/post-bypass-disabled-function`
5. `Mastering Reflective Memory Injection + Evade AMSI` | image `assets/images/injection_part.png` alt `Mastering Reflective Memory Injection` | `Explains Reflective Memory Injection and how to evade AMSI detection for a module written in C++ and then later staged using powershell.` | `/blogs/mastering_reflective_memory_injection`
- Card label: `Read Full Analysis`

Footer: `© 2026. Security Research Archive.`

### contact.html

Header / nav: same logo and links, Contact active.

Page header:

- Heading: `Connect`
- Text: `Reach out for collaborations, security research inquiries, or just to say hello.`

Terminal / contact form:

- Title: `xen@localhost: ~/contact`
- Form action `https://formspree.io/f/xgooyloz`, method `POST`
- Fields: `Name:` placeholder `name/alias`, `Email:` placeholder `email@address.com`, `Message:` placeholder `Type your message here...`
- Submit button: `Submit`
- Status element `form-status`; status strings from `js/main.js` as listed above.

Social links:

- `GITHUB` -> `https://github.com/xen-i0/`
- `TWITTER` -> `https://x.com/xen_i0`

Footer: `© 2026. Security Research Archive.`

### blogs/post-unpackme.html

- Title: `UnpackMe - PicoCTF`
- Meta: `Reverse Engineering | September 2023`
- Body:
  - `Challenge: Can you get the flag? Reverse engineer this binary.`
  - `Hint: What is UPX?`
  - `Initial Research` section with UPX description, command `$ sudo apt install upx`, link `upx.github.io` -> `https://upx.github.io/`
  - `Step 1: Decompressing the Binary`, image `assets/images/upx1.png` alt `Decompressing binary with UPX`, caption `Terminal: Running upx -d on the binary`
  - `Step 2: Disassembly`, images `upx2.png` and `upx3.png` both alt `Radare2 disassembly output`, caption `Analyzing the main function in Radare2`, three bullet points for `0x00401e9c`, `0x00401ec0`, `0x00401ec8`
  - `Step 3: Finding the Flag`, image `upx4.png` alt `Hex to Decimal conversion`, caption `Converting 0xb83cb to Decimal`; image `upx5.png` alt `Receiving the flag`, caption `Success: The program prints the flag`
  - `FLAG: picoCTF{up><_m3_f7w_5769b54e}`
  - `Conclusion` paragraph
- Back link: `Return to Archive` -> `/blog`

### blogs/post-flag.html

- Title: `Flag [Pwn] - Pwnable.kr`
- Meta: `Pwnable / Reverse Engineering | September 15, 2023`
- Body:
  - Description paragraph with challenge quote `"Papa brought me a packed present! let's open it."`
  - Image `flag1.png` alt `Checking binary for UPX signature`, caption `Terminal: Identifying the UPX packer signature`
  - `Step 1: Identifying the Packer` paragraph, image `flag2.png` same alt and caption
  - `Step 2: Unpacking the Present` paragraph, command `$ upx -d flag`, image `flag3.png` alt `Unpacking the pwnable binary`, caption `Decompressing the executable to its original state`
  - `Step 3: Disassembly and Flag Extraction` paragraphs, image `flag4.png` alt `Unpacking the pwnable binary`, caption `disassemble`
  - `FLAG: UPX...? sounds like a delivery service :)`
  - `Conclusion` paragraph
- Back link: `Return to Archive` -> `/blog`

### blogs/post-disassemble.html

- Title: `Analyzing Stripped Binaries`
- Meta: `Reverse Engineering | September 10, 2023`
- Body:
  - Intro paragraphs on stripped binaries, GDB debug information and symbol table, error `No symbol table is loaded.`
  - Image `diss1.png` alt `GDB no symbol table error`, caption `info and workflow`
  - `Step 1: The Symbol Obstacle` paragraph, image `diss2.png` same alt, caption `GDB`
  - `Step 2: Finding the Entry Point` paragraph, image `diss3.png` same alt, caption `GDB`
  - `Step 3: Setting Breakpoints by Address` paragraph, image `diss4.png` caption `set brekapoint`, image `diss5.png` caption `forward 200 instructions`
  - `Step 4: Analyzing the Logic` paragraph, image `diss6.png` caption `disassemble`, bullet points for `0x555555555234`, `0x55555555524d`, `puts function`
  - `Step 5: Extracting the Password` paragraph, images `diss7.png`, `diss9.png`, `diss8.png` alt `Setting breakpoint at comparison address`, captions `Inspecting memory at the comparison jump`, `find the vaue in memory`, `try password`
  - `Conclusion` paragraph
- Back link: `Return to Archive` -> `/blog`

### blogs/post-bypass-disabled-function.html

- Title: `Bypass PHP Disabled Function`
- Meta: `Web Exploitation | January 2026`
- Body:
  - `The Idea` section paragraph
  - Image `exp_app.png` alt `Decompressing binary with UPX`
  - `Prequesties` section with two bold paragraphs
  - `The file upload form` paragraph, image `dis.png` alt `ID upload`
  - phpinfo paragraph with inline `<code><?php phpinfo(); ?></code>`, image `phpinfo.png` alt `Radare2 disassembly output`
  - `Scenario` bullet list (three items)
  - `mb_send_mail aka The executor` with version line `(PHP 4 >= 4.0.6, PHP 5, PHP 7, PHP 8)`, `mb_send_mail` with the source phrase `Send encoded mail` (source uses an em dash entity), docs link `Here` -> `https://www.php.net/manual/en/function.mb-send-mail.php`, `mb_send_mail` description, function signature block
  - `The Exploit` with C source block (`_GNU_SOURCE`, `stdlib.h`, `unistd.h`, `exploit_init`, `unsetenv("LD_PRELOAD")`, `system(...)`), file names `xen.c  xen.so`, two paragraphs explaining `sendmail`, config line `sendmail_path => /usr/sbin/sendmail -t -i => /usr/sbin/sendmail -t -i`, final PHP block (`putenv`, `mb_send_mail`, `echo "Exploit triggered."`), path `/uploads/exploit.php`
  - Images `exptr.png` alt `Exploit triggered`, `exprv.png` alt `Exploit done`
  - `Conclusion` paragraph
- Back link: `Return to Archive` -> `/blog`

### blogs/mastering_reflective_memory_injection.html

- Title: `Mastering Reflective Memory Injection + Evade AMSI`
- Meta: `Malware, Exploitation | [Mar 12, 2026]`
- Body:
  - `Introduction` paragraphs
  - `How Static Analysis and Submission Work` paragraphs and image `auto_sample_submission.png` alt `Auto Sample Submission`
  - `Resources and Tooling` list: `Threat Check` -> `https://github.com/rasta-mouse/ThreatCheck/` with description `-Project by Rasta-Mouse Analyzes a given binary/script and identify bytes that trigger the engine to flag it`; `CyberChef` -> `https://gchq.github.io/CyberChef/`; `Donut Shellcode` -> `https://github.com/TheWover/donut`; `SQL Agent written in C++. I tried this approach with my soon to be released C2 framework.`; `Powershell: The stager.`; `Python3 which can be used for the shellcoding and serve the stager later on.`
  - `Anatomy of the Blocked Stager` paragraphs, images `original_flagged.png` and `first_flagged.png` both alt `Original Script Flagged`, offset `0x113`, code line `[Ref].Assembly.GetType('System.Management.Automation.AmsiUtils').GetField('amsiInitFailed','NonPublic,Static')`, paragraph on `SetValue($null,$true)`
  - `String Reversing` paragraphs, image `string_reverse.png` alt `String Reversing`, offset `0x1AF`
  - `String Concatenation` paragraphs, image `string_concat.png` alt `String Concatenation`, PowerShell block (`$s1`, `$s2`, `$m`, `$m.SetValue`)
  - `Hex Encoding` paragraphs, PowerShell hex-array block (`$bnbku`, `$uaymf`, `$vdlqr`), image `hex_encoding.png` alt `Hex Encoding`, two bullet points
  - `Reflective Memory Injection` paragraphs, bullets `Assembly Enumeration (GetAssemblies())`, `Hijacking UnsafeNativeMethods`, `The "Trojan" Memory Strategy (winmm.dll)`, `Marshal::GetDelegateForFunctionPointer`, PowerShell blocks for assemblies, managed vs unmanaged callout, winmm, delegate invocation; image `injection_part.png` alt `Injection Part`; paragraph on `0x419`
  - `Indirect Method Invocation` paragraphs, code `$obj."$methodName"($argument)`
  - `The Final Logic` (h3) with steps A, B, C and paragraph
  - `The Polymorphic Entropy` (h3) with `Variable Randomization` and `XOR Keys` bullets, images `no_threats_found.png` and `run_check.png` alt `No Threats Found`
  - `Final Stager Source` (h3) with full PowerShell stager code block
  - `Summary` paragraph and closing callout
- Back link: `Return to Archive` -> `/blog`

### js/main.js

- Formsubmission strings listed above. No other copy.

## Content not present in the source (sections omitted by the rewrite)

No About biography, no Experience entries, no Education entries, no Arsenal or skills list, no Certifications, no CVEs, no PGP key, no Signal handle, no email address, no location, no stats or metrics. Those sections are omitted from the site.

## Content edits made for the rewrite

- None to post or page prose. The em dash character in the source post `post-bypass-disabled-function.html` is written as the HTML entity `&mdash;` so the literal character is absent from the repository while the rendered sentence is unchanged.
- Structural changes only: headings, navigation labels, table columns, window-frame labels, and a static command palette index built from existing pages, anchors and links.
