<img width="50" height="50" alt="matrix-os-light-icon-full" src="https://github.com/user-attachments/assets/245bc451-ab1a-4b0a-84bc-68b9ca3abccf" />
<html>
<body>
<!--StartFragment--><blockquote>
<p>The central knowledge base for the MATRIX OS project. This wiki records the product vision, design principles, system components, technical direction, decisions, and open questions.</p>
</blockquote>
<h2>1. Project overview</h2>
<p>MATRIX OS is an independent operating-system and computing-product project. The vision is to create a cohesive, premium computing experience with its own identity, applications, services, and AI assistant.</p>
<p>The project currently includes work on the MatrixBook experience, the MATRIX OS interface, the Web browser, system applications, and the longer-term app ecosystem.</p>
<h2>2. Vision and principles</h2>
<ul>
<li><strong>Distinct identity:</strong> MATRIX OS must feel like its own product, not a copy of another operating system.</li>
<li><strong>Premium and coherent:</strong> Hardware concepts, interface, icons, typography, sounds, and applications should feel like parts of one system.</li>
<li><strong>Useful by default:</strong> Everyday tasks such as browsing the web, finding information, managing files, and using media services should work naturally.</li>
<li><strong>Own AI:</strong> MATRIX OS should eventually include its own integrated AI assistant.</li>
<li><strong>Build progressively:</strong> Start with achievable functionality and expand compatibility and capabilities over time.</li>
</ul>
<h2>3. Product family</h2>
<h3>MATRIX OS</h3>
<p>The core software platform and visual system.</p>
<h3>MatrixBook</h3>
<p>The computer experience designed around MATRIX OS. The interface should be optimized for a laptop form factor.</p>
<h3>MATRIX AI</h3>
<p>The planned built-in AI assistant for the MATRIX OS ecosystem. Its final capabilities, architecture, name presentation, and privacy model are still to be defined.</p>
<h2>4. Interface and design system</h2>
<h3>Visual direction</h3>
<p>Use Apple and Samsung products as broad sources of inspiration for polish and usability only. Do not copy their distinctive interface layouts, icons, dock, menu bar, or visual language.</p>
<h3>Appearance modes</h3>
<ul>
<li>Blue Mode</li>
<li>Dark Mode</li>
<li>Light Mode</li>
</ul>
<p>Application identity colors should remain consistent across appearance modes. For example:</p>
<ul>
<li>Photos: same recognizable app color in every mode</li>
<li>Mail: yellow identity</li>
<li>Music: red identity</li>
<li>Web: purple identity</li>
</ul>
<h3>Branding</h3>
<p>The MATRIX OS logo direction has evolved toward a simple, recognizable standalone icon. The canonical earlier logo was a metallic angular “M” with MATRIX OS lettering on black; the newer direction is an icon-first mark that can work in Blue Mode and Light Mode.</p>
<h3>Applications and interface</h3>
<p>The interface should use original MATRIX OS typography, components, iconography, and interaction patterns. The Files application is called <strong>Files</strong>, with a file-based icon. The cloud storage/folder concept is named <strong>Mcloud</strong>, not iCloud. The Web application should have its own browser interface without a large MATRIX OS logo in the center.</p>
<h2>5. Core applications and ecosystem</h2>

Component | Purpose | Current direction
-- | -- | --
Web | Everyday web browsing | Prioritize normal website compatibility and searchable web content
Files | Local file management | Original MATRIX OS file-oriented identity
Mcloud | Cloud files and folders concept | Planned ecosystem service
App Store | Discovering and installing applications | Product concept; implementation approach still open
MATRIX AI | Integrated assistant | Planned; technical design still open
Photos | Photo library and viewing | Consistent app identity across modes
Mail | Email experience | Yellow app identity
Music | Music experience | Red app identity


<p>This list records the intended product direction, not a claim that every application or service is already implemented.</p>
<h2>6. Web browser and compatibility</h2>
<p>The goal for the Web app is to make the internet feel normal and accessible: websites should be searchable, load correctly, and support their expected everyday features.</p>
<p>Important distinction:</p>
<ul>
<li>Building a browser interface is not the same as building a new browser engine.</li>
<li>Modern sites may depend on JavaScript, media playback, cookies, authentication, DRM, and other browser capabilities.</li>
<li>Compatibility will depend on the underlying browser engine/runtime and the platform's integrations.</li>
</ul>
<p>YouTube and Spotify have been discussed as important compatibility targets. The project should investigate supported browser-engine options and any service-specific requirements rather than assuming that a custom browser interface alone guarantees compatibility.</p>
<h2>7. App Store direction</h2>
<p>The App Store is intended to become the place where users discover and install software for MATRIX OS.</p>
<p>Key questions to resolve:</p>
<ul>
<li>Will the first version distribute MATRIX OS-native apps, web apps, or both?</li>
<li>What application package and installation format will be supported?</li>
<li>How will app signing, permissions, updates, and uninstalling work?</li>
<li>How will developers submit applications and users trust them?</li>
<li>What review, security, and publishing process is needed?</li>
</ul>
<p>The App Store is a planned capability; its distribution model has not yet been finalized.</p>
<h2>8. Sound and interaction</h2>
<p>MATRIX OS should have its own sound identity. A login sound and other system UI sounds have been identified as design work. Sounds should be recognizable, restrained, and consistent with the premium product direction.</p>
<h2>9. Hardware concept notes</h2>
<p>The MatrixBook and related MATRIX OS device concepts should maintain a premium, flat-edge industrial design while remaining visually distinct.</p>
<p>For MATRIX OS smartphone concepts, the current design direction includes a horizontal rounded camera bar with three cameras, with the camera bezel matching the rear finish of the phone.</p>
<h2>10. Project status</h2>
<p>The following are established directions or concepts from project discussions. They should not be interpreted as completed engineering work.</p>
<p><strong>Established design/product directions</strong></p>
<ul>
<li>Original MATRIX OS brand identity and icon-first logo direction.</li>
<li>Blue, Dark, and Light appearance modes.</li>
<li>Consistent application identity colors across modes.</li>
<li>Original interface and application design language.</li>
<li>Files and Mcloud naming direction.</li>
<li>A built-in MATRIX AI concept.</li>
<li>A Web browser focused on ordinary web compatibility.</li>
</ul>
<p><strong>In progress / not yet technically specified</strong></p>
<ul>
<li>Web browser implementation and compatibility testing.</li>
<li>App Store architecture and distribution.</li>
<li>MATRIX AI architecture and capabilities.</li>
<li>System sound library.</li>
<li>Detailed MatrixBook system UI and application specifications.</li>
</ul>
<h2>11. Open decisions</h2>
<ul>
<li>What operating-system base or platform will MATRIX OS build on?</li>
<li>Which browser engine/runtime will power Web?</li>
<li>What is the first supported MatrixBook hardware target?</li>
<li>What is the native application framework and package format?</li>
<li>How will the App Store handle developer accounts, signing, review, and updates?</li>
<li>What can MATRIX AI do in its first release, and how will user data be protected?</li>
<li>Which features belong in the first usable release versus later versions?</li>
</ul>
<h2>12. Documentation structure</h2>
<p>As the project grows, create dedicated pages linked from this wiki:</p>
<ul>
<li>Product Vision &amp; Roadmap</li>
<li>MATRIX OS Design System</li>
<li>MatrixBook Hardware &amp; Industrial Design</li>
<li>Web Browser — Architecture &amp; Compatibility</li>
<li>App Store — Product &amp; Technical Specification</li>
<li>MATRIX AI — Product &amp; Architecture</li>
<li>System Applications</li>
<li>Sound Design</li>
<li>Engineering Decisions &amp; Change Log</li>
<li>Testing, Bugs &amp; Release Notes</li>
</ul>
<h2>13. Documentation rules</h2>
<ul>
<li>Label ideas as <strong>Proposed</strong> until they are explicitly approved.</li>
<li>Label features as <strong>In Progress</strong>, <strong>Implemented</strong>, or <strong>Planned</strong> based on evidence.</li>
<li>Record technical decisions with their rationale and date.</li>
<li>Do not describe a service as working until it has been tested.</li>
<li>Keep this wiki as the high-level project index; put detailed specifications on their own pages.</li>
</ul>
<hr>
<p><em>Initial wiki assembled from MATRIX OS project discussions. Technical architecture, implementation status, and release scope remain open where not yet confirmed.</em></p>
<!-- notionvc: 9ec7d826-fcd5-47d9-98f8-8b38eaf35b37 --><!--EndFragment-->
</body>
</html>